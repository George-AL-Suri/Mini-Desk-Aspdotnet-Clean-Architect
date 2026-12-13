# MiniDesk

A helpdesk ticketing REST API built with **ASP.NET Core (.NET 10)**, **Clean Architecture**, **EF Core 10** and **SQL Server**.

Users register, open tickets, comment on them, and staff (Agents/Admins) assign and resolve them. The project is a learning-to-production exercise: the goal is not only a working API, but clear architectural decisions, each documented below.

![.NET](https://img.shields.io/badge/.NET-10-512BD4) ![EF Core](https://img.shields.io/badge/EF%20Core-10-512BD4) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927) ![License](https://img.shields.io/badge/license-MIT-green)

---

## Table of contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Key design decisions](#key-design-decisions)
- [Getting started](#getting-started)
- [Configuration and secrets](#configuration-and-secrets)
- [API overview](#api-overview)
- [Authentication flow](#authentication-flow)
- [Database](#database)
- [Cross-cutting concerns](#cross-cutting-concerns)
- [Status and roadmap](#status-and-roadmap)

---

## Features

**Tickets**
- Create, view, update, assign, change status, comment
- Pagination, filtering (status, priority, category, assignee, text search) and sorting
- Status workflow with enforced transitions: `Open -> InProgress -> Resolved -> Closed`
- Optimistic concurrency (`RowVersion`) on updates

**Categories and comments**
- Admin-managed categories with unique names, delete blocked while in use
- Comments edited by the author, deleted by the author or an Admin

**Authentication and authorization**
- Register, login, JWT access tokens, **rotating refresh tokens** with reuse detection, logout
- Roles: `Admin`, `Agent`, `User`
- Role-based rules (`[Authorize(Roles = ...)]`) plus per-record rules in the service layer (for example, a plain user only sees their own tickets)
- Admin endpoint to change a user's role

**Platform**
- Global exception handling middleware returning RFC 7807 `ProblemDetails`
- FluentValidation, Options pattern with startup validation
- Serilog structured logging (console and rolling file) with a per-request `TraceId`
- Health checks (`/health/live`, `/health/ready`), CORS, built-in rate limiting
- OpenAPI document with a Scalar UI (JWT-aware, lock icons only on protected endpoints)

---

## Tech stack

| Area | Technology |
|---|---|
| Framework | ASP.NET Core Web API, .NET 10 |
| Data | EF Core 10, SQL Server, ASP.NET Core Identity |
| Validation | FluentValidation |
| Mapping | Mapperly (compile-time source generator) |
| Auth | JWT bearer, refresh tokens (SHA-256 hashed in DB) |
| Logging | Serilog |
| API docs | Microsoft.AspNetCore.OpenApi, Scalar |

---

## Architecture

Dependencies point **inward only**. Domain knows nothing about the other layers.

```mermaid
flowchart LR
    Api --> Infrastructure
    Api --> Application
    Infrastructure --> Application
    Application --> Domain
    Infrastructure --> Domain
```

| Layer | Responsibility | Depends on |
|---|---|---|
| **Domain** | Entities, enums, constants. No packages. | nothing |
| **Application** | Use cases (services), DTOs, validators, mappers, and the **interfaces** it needs (repositories, queries, `ICurrentUser`, `IUnitOfWork`, `IIdentityService`) | Domain |
| **Infrastructure** | `AppDbContext`, EF configurations, migrations, repositories, queries, Identity, JWT and refresh token logic | Application, Domain |
| **Api** | Controllers, middleware, auth and OpenAPI setup, `ICurrentUser` implementation, `Program.cs` | Application, Infrastructure |

### Request flow

```
HTTP request
  -> Middleware (logging, exception handling, CORS, auth, rate limiting)
  -> Controller (thin: calls one service method)
  -> Service (validate -> load -> 404/403/409 checks -> change -> SaveChanges once -> DTO)
  -> Repository (write side) / Queries (read side)
  -> EF Core -> SQL Server
```

---

## Project structure

```
MiniDesk/
├── src/
│   ├── MiniDesk.Domain/
│   │   ├── Common/            IAuditable
│   │   ├── Constants/         length constraints shared by validators and EF
│   │   ├── Entities/          Ticket, Comment, Category
│   │   └── Enums/             TicketPriority, TicketStatus
│   ├── MiniDesk.Application/
│   │   ├── Auth/              DTOs, validators, IAuthService
│   │   ├── Categories/        DTOs, validators, mapper, repository/queries/service
│   │   ├── Comments/          DTOs, validators, mapper, repository/service
│   │   ├── Tickets/           DTOs, validators, mapper, repository/queries/service
│   │   ├── Users/             role management, staff list
│   │   └── Common/            Roles, exceptions, interfaces, PagedResult
│   ├── MiniDesk.Infrastructure/
│   │   ├── Auth/              JwtOptions, RefreshToken, AuthService, cleanup job
│   │   ├── Identity/          ApplicationUser/Role, IdentityService, Seed/
│   │   ├── Persistence/       AppDbContext, Configurations/, Migrations/,
│   │   │                      Repositories/, Queries/
│   │   └── DependencyInjection.cs
│   └── MiniDesk.Api/
│       ├── Controllers/       Auth, Tickets, Categories, Comments, Users
│       ├── Extensions/        JWT auth, rate limiting
│       ├── Middleware/        ExceptionHandlingMiddleware
│       ├── OpenApi/           Bearer scheme and per-endpoint security transformers
│       ├── Services/          CurrentUser
│       └── Program.cs
└── tests/                     (planned, see roadmap)
```

---

## Key design decisions

These are the choices worth discussing, and why they were made.

**1. Domain stays free of Identity.**
`Ticket` stores plain `Guid` foreign keys (`CreatedById`, `AssignedToId`). The relationships to `ApplicationUser` are defined in the EF configuration in Infrastructure. Trade-off: no `ticket.CreatedBy` navigation, so user names are fetched with explicit joins in the read side.

**2. Repository (write) and Queries (read) are separate.**
Repositories return tracked entities for modification and never call `SaveChanges`. Queries return DTOs with `AsNoTracking`, projection, joins, filtering, sorting and paging. The service layer calls `IUnitOfWork.SaveChangesAsync` **once** per use case.

**3. Business rules live in the service layer.**
Role-only rules use `[Authorize]`. Rules about *this record* (owner, assignee, status transitions) are in the service and throw typed exceptions (`NotFound`, `Forbidden`, `Conflict`), which one middleware maps to 404, 403 and 409.

**4. EF Fluent API is not validation.**
Fluent API defines the schema (`HasMaxLength`, indexes, relationships). FluentValidation checks incoming requests and returns clean 400 responses. Both use the same constants from Domain.

**5. Enums are stored as integers.**
This keeps `ORDER BY Priority` and range comparisons correct. JSON uses names through `JsonStringEnumConverter`, so the API stays readable.

**6. Refresh tokens are rotated and hashed.**
Only the SHA-256 hash is stored. Each refresh revokes the old token and issues a new one. If a revoked token is presented again, all of that user's tokens are revoked (theft detection).

**7. Avoid unnecessary round trips.**
After creating a ticket or comment, the response DTO is built from values already known (saved entity, category lookup, user name from the token) instead of re-querying.

**8. Concurrency control.**
`Ticket.RowVersion` (SQL Server `rowversion`) is sent to clients as base64. A stale update raises `DbUpdateConcurrencyException`, returned as 409.

**9. Mapperly only where it pays off.**
Used for write-side mappings and fully mappable entities. Read DTOs that need user names are projected by hand, because the names come from a join EF mappers cannot infer.

**10. Free, maintained libraries.**
Mapperly instead of AutoMapper, and plain services instead of MediatR (both are now commercially licensed).

---

## Getting started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- SQL Server (LocalDB, a local instance, or Docker)

### Run

```bash
git clone https://github.com/George-AL-Suri/Mini-Desk-Aspdotnet-Clean-Architect.git
cd Mini-Desk-Aspdotnet-Clean-Architect

dotnet tool restore
dotnet user-secrets init --project src/MiniDesk.Api
dotnet user-secrets set 'Jwt:Key' 'replace-with-a-random-string-of-32-or-more-chars' --project src/MiniDesk.Api
dotnet user-secrets set 'SeedAdmin:Password' 'Admin123!ChangeMe' --project src/MiniDesk.Api

dotnet run --project src/MiniDesk.Api
```

In Development the app **applies migrations and seeds the roles and the first admin automatically**, then opens Scalar at `/scalar`.

SQL Server in Docker (optional):

```bash
docker run -e ACCEPT_EULA=Y -e 'MSSQL_SA_PASSWORD=YourStrong!Passw0rd' -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
```

Then set `ConnectionStrings:DefaultConnection` to
`Server=localhost,1433;Database=MiniDesk;User Id=sa;Password=YourStrong!Passw0rd;TrustServerCertificate=True`.

### Try it in Scalar

1. `POST /api/auth/login` with `admin@minidesk.local` and your seed password.
2. Click **Authentication**, choose **Bearer**, paste the `accessToken`.
3. `POST /api/categories` -> `POST /api/tickets` -> assign, comment, change status.

---

## Configuration and secrets

Non-secret values live in `appsettings.json`. Secrets never go in Git.

| Key | Where | Purpose |
|---|---|---|
| `ConnectionStrings:DefaultConnection` | appsettings / env | SQL Server |
| `Jwt:Issuer`, `Jwt:Audience`, `Jwt:AccessTokenMinutes`, `Jwt:RefreshTokenDays` | appsettings | Token settings |
| `Jwt:Key` | **user-secrets / env** | Signing key, 32+ characters |
| `SeedAdmin:Email` | appsettings | First admin email |
| `SeedAdmin:Password` | **user-secrets / env** | First admin password |
| `Cors:AllowedOrigins` | appsettings / env | Allowed frontend origins |
| `RateLimiting:*` | appsettings | Auth and global limits |

In production use environment variables with a double underscore, for example `Jwt__Key`. Options classes are validated at startup (`ValidateOnStart`), so a missing secret stops the app with a clear message.

---

## API overview

| Area | Endpoints | Access |
|---|---|---|
| Auth | `POST /api/auth/register`, `login`, `refresh`, `logout`; `GET /api/auth/me` | Public (me: authenticated) |
| Categories | `GET /api/categories`, `GET /{id}` | Authenticated |
| | `POST`, `PUT /{id}`, `DELETE /{id}` | Admin |
| Tickets | `GET /api/tickets` (filter, sort, page), `GET /{id}`, `POST`, `PUT /{id}` | Authenticated (record rules in service) |
| | `PATCH /{id}/status` | Assignee or Admin |
| | `PUT /{id}/assignee` | Admin, Agent |
| | `POST /{id}/comments` | Anyone who can see the ticket |
| Comments | `PUT /api/comments/{id}`, `DELETE /api/comments/{id}` | Author (delete: author or Admin) |
| Users | `GET /api/users/staff` | Admin, Agent |
| | `PUT /api/users/{id}/role` | Admin |
| Ops | `GET /health/live`, `/health/ready` | Public |

Ticket list query parameters: `search`, `status`, `priority`, `categoryId`, `assignedToId`, `sortBy` (`CreatedAt`, `Priority`, `Status`, `Title`), `descending`, `page`, `pageSize` (1 to 100).

Errors use `ProblemDetails` with a `traceId`:

| Status | Meaning |
|---|---|
| 400 | Validation failed (field errors listed) |
| 401 | Missing, invalid or expired credentials |
| 403 | Authenticated but not allowed on this record |
| 404 | Resource not found |
| 409 | Conflict: invalid status transition, duplicate name, stale `RowVersion` |
| 429 | Rate limit exceeded (`Retry-After` header) |

---

## Authentication flow

```
register / login  -> accessToken (15 min) + refreshToken (7 days)
request           -> Authorization: Bearer <accessToken>
401 (expired)     -> POST /api/auth/refresh { refreshToken }
                     -> new access token + NEW refresh token (old one revoked)
logout            -> POST /api/auth/logout { refreshToken } (revokes it)
```

Roles are embedded in the access token. A role change applies at the next login or refresh.

---

## Database

- EF Core Fluent API configurations per entity, applied with `ApplyConfigurationsFromAssembly`
- Relationships: Category 1-* Ticket, Ticket 1-* Comment (cascade), User 1-* Ticket and Comment (restrict, avoiding multiple cascade paths)
- Indexes matched to real queries: `(Status, Priority)`, `(AssignedToId, Status)`, `(TicketId, CreatedAt)`, unique `Category.Name`, unique `RefreshToken.TokenHash`
- `CreatedAt` / `UpdatedAt` set in a `SaveChangesAsync` override through `IAuditable`
- Transactions for registration and role changes (user and role written together)
- `ExecuteUpdate` for token revocation, `ExecuteDelete` in a background job that purges expired refresh tokens
- Migrations live in `src/MiniDesk.Infrastructure/Persistence/Migrations`

```bash
dotnet ef migrations add <Name> \
  --project src/MiniDesk.Infrastructure \
  --startup-project src/MiniDesk.Api \
  --output-dir Persistence/Migrations

dotnet ef database update \
  --project src/MiniDesk.Infrastructure \
  --startup-project src/MiniDesk.Api
```

---

## Cross-cutting concerns

| Concern | Implementation |
|---|---|
| Exceptions | `ExceptionHandlingMiddleware` maps typed exceptions to `ProblemDetails`; 500 details are hidden outside Development |
| Logging | Serilog, console plus rolling files in `logs/`, `TraceId` on every line |
| Validation | FluentValidation validators auto-registered by assembly scan |
| Rate limiting | Strict per-IP policy on auth endpoints, general per-user or per-IP limiter, JSON 429 |
| CORS | Origins from configuration, no wildcard |
| Health | Liveness (process) and readiness (database) probes |
| Config | Options pattern with data annotations and `ValidateOnStart` |

---

## Status and roadmap

**Done**
- [x] Clean Architecture solution (Domain, Application, Infrastructure, Api)
- [x] EF Core 10, SQL Server, Fluent API, migrations, seed data
- [x] Tickets, categories, comments with pagination, filtering, sorting, projection
- [x] JWT, refresh token rotation, roles and authorization
- [x] Global exception handling, logging, health checks, CORS, rate limiting
- [x] OpenAPI and Scalar
- [x] Concurrency control, transactions, bulk operations

**Planned**
- [ ] Unit tests (service rules, validators)
- [ ] Integration tests (`WebApplicationFactory` with Testcontainers)
- [ ] Dockerfile and `docker-compose`
- [ ] GitHub Actions CI/CD
- [ ] Frontend: Vite, TypeScript, Tailwind, Fetch API client
- [ ] Deployment

---

## Author

**George Al Suri**: backend developer focused on .NET and clean, maintainable architecture.
[GitHub](https://github.com/George-AL-Suri)
