# AgroPay & Hedge Management System

Educational portfolio backend for receivables-style credit simulation (CRA/FIDC-inspired). This repository is **not** financial advice or a production system.

## Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0) (or compatible; target framework is `net9.0`)

## Run the API

From the repository root:

```bash
dotnet restore
dotnet run --project src/AgroPay.Api/AgroPay.Api.csproj
```

The listen URL is printed in the console (see `src/AgroPay.Api/Properties/launchSettings.json` for HTTP/HTTPS ports).

### Useful endpoints (Phase 0)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Health check |
| GET | `/weatherforecast` | Template sample route (to be replaced by domain APIs) |

In **Development**, OpenAPI metadata is mapped via `MapOpenApi()` (see Microsoft docs for the exact document URL your SDK exposes).

## Architecture

Clean Architecture-style layering: dependencies point **inward**; the domain has no infrastructure references.

```mermaid
flowchart TB
  subgraph presentation [Presentation]
    Api[AgroPay.Api]
  end
  subgraph application [Application]
    App[AgroPay.Application]
  end
  subgraph domain [Domain]
    Dom[AgroPay.Domain]
  end
  subgraph infra [Infrastructure]
    Infra[AgroPay.Infrastructure]
  end
  Api --> App
  Api --> Infra
  Infra --> App
  Infra --> Dom
  App --> Dom
```

## Phase 0 (foundation) — implemented

- Solution split into **Domain**, **Application**, **Infrastructure**, **Api**
- Nullable reference types enabled on projects
- **Health checks** at `/health`
- **Global exception handling** with RFC 7807-style **`ProblemDetails`** (`application/problem+json`); safe `Detail` in non-development environments
- **OpenAPI** in Development

## Next steps (roadmap)

See `PLANO-AGROPAY.md` for the full teaching plan (domain model, EF Core, simulations, secrets, background jobs, Vue dashboard).

## License

Private / portfolio use unless you add a license file.
