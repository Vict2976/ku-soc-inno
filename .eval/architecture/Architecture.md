# Architecture

A Nuxt application for browsing and managing sociological cases and their solutions. The frontend is organized around routed pages, reusable UI components, Pinia stores, and shared validation/domain utilities. Nitro API handlers provide authentication, user, case, and solution endpoints; server utilities implement database access, business logic, email, sessions, tokens, and S3 file handling. Drizzle defines the PostgreSQL schema and migrations, while root configuration integrates the framework, runtime settings, telemetry, and linting.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `(root)` | Configures Nuxt, runtime settings, telemetry, Drizzle, and ESLint. | — |
| `app` | Composes the global UI shell with navigation, routed content, and footer. | — |
| `app/components` | Provides reusable UI for case and solution workflows, authentication, uploads, and site layout. | — |
| `app/composables` | Manages modal flows and route-driven toast notifications. | — |
| `app/layouts` | Wraps routed page content in the default layout. | — |
| `app/middleware` | Protects routes based on user authentication and email verification status. | — |
| `app/pages` | Implements application routes and user-facing case, solution, and account workflows. | — |
| `app/stores` | Fetches and caches case, solution, and version data in Pinia stores. | — |
| `app/utils` | Normalizes API and validation errors into readable messages. | — |
| `server/api` | Implements Nitro endpoints for authentication, users, cases, solutions, and file delivery. | — |
| `server/db` | Defines the PostgreSQL schema, relations, and database seeding entrypoint. | — |
| `server/utils` | Provides database-backed business logic and integrations for storage, email, sessions, tokens, and serialization. | — |
| `shared/schemas` | Defines shared Zod schemas and types for case, solution, and email inputs. | — |
| `shared/types` | Provides shared ambient types and resource response aliases. | — |
| `shared/utils` | Contains shared validation, formatting, encoding, and domain-label utilities. | — |

## Module dependencies

```mermaid
graph LR
  m0["(root)"] --> m1["app"]
  m0["(root)"] --> m10["server/db"]
  m1["app"] --> m2["app/components"]
  m1["app"] --> m4["app/layouts"]
  m1["app"] --> m6["app/pages"]
  m6["app/pages"] --> m2["app/components"]
  m6["app/pages"] --> m7["app/stores"]
  m6["app/pages"] --> m5["app/middleware"]
  m2["app/components"] --> m3["app/composables"]
  m2["app/components"] --> m12["shared/schemas"]
  m2["app/components"] --> m14["shared/utils"]
  m7["app/stores"] --> m9["server/api"]
  m7["app/stores"] --> m13["shared/types"]
  m8["app/utils"] --> m13["shared/types"]
  m9["server/api"] --> m10["server/db"]
  m9["server/api"] --> m11["server/utils"]
  m9["server/api"] --> m12["shared/schemas"]
  m9["server/api"] --> m14["shared/utils"]
  m10["server/db"] --> m11["server/utils"]
  m11["server/utils"] --> m10["server/db"]
  m11["server/utils"] --> m12["shared/schemas"]
  m11["server/utils"] --> m14["shared/utils"]
  m13["shared/types"] --> m11["server/utils"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
