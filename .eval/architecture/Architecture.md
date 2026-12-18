# Architecture

A Nuxt application for browsing and managing sociological cases and their solutions. The frontend is organized around pages, reusable components, composables, and Pinia stores; Nitro API routes handle authentication, user management, case and solution operations, and file delivery. Shared schemas and utilities support validation and domain logic, while server utilities coordinate Drizzle/PostgreSQL, S3 storage, email, and sessions.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `(root)` | Configures Nuxt, runtime settings, telemetry, database tooling, and linting. | — |
| `app` | Defines the top-level application shell, header, footer, layout, and page outlet. | — |
| `app/components` | Provides reusable UI for case and solution workflows, authentication, account management, and site navigation. | — |
| `app/composables` | Manages modal workflows and route-query-driven toast notifications. | — |
| `app/layouts` | Wraps page content in the default full-height layout. | — |
| `app/middleware` | Protects routes by checking authentication and email verification. | — |
| `app/pages` | Implements routes for public pages, account flows, and case and solution CRUD views. | — |
| `app/stores` | Fetches and caches case, solution, and version data, with Sentry error reporting. | — |
| `app/utils` | Normalizes API and validation errors into readable messages. | — |
| `server/api` | Implements REST handlers for authentication, users, cases, solutions, and files. | — |
| `server/db` | Defines the PostgreSQL schema and Drizzle relations for platform resources. | — |
| `server/utils` | Provides backend services for database operations, resources, storage, email, tokens, and sessions. | — |
| `shared/schemas` | Defines shared Zod schemas and types for case, solution, and email-change validation. | — |
| `shared/types` | Declares shared authentication, error, and serialized resource types. | — |
| `shared/utils` | Provides shared domain constants, validation, encoding, and formatting helpers. | — |

## Module dependencies

```mermaid
graph LR
  m0["(root)"] --> m1["app"]
  m0["(root)"] --> m10["server/db"]
  m1["app"] --> m2["app/components"]
  m1["app"] --> m4["app/layouts"]
  m1["app"] --> m6["app/pages"]
  m1["app"] --> m3["app/composables"]
  m6["app/pages"] --> m2["app/components"]
  m6["app/pages"] --> m7["app/stores"]
  m6["app/pages"] --> m5["app/middleware"]
  m2["app/components"] --> m12["shared/schemas"]
  m2["app/components"] --> m14["shared/utils"]
  m3["app/composables"] --> m2["app/components"]
  m7["app/stores"] --> m9["server/api"]
  m8["app/utils"] --> m6["app/pages"]
  m9["server/api"] --> m11["server/utils"]
  m9["server/api"] --> m10["server/db"]
  m9["server/api"] --> m12["shared/schemas"]
  m11["server/utils"] --> m10["server/db"]
  m11["server/utils"] --> m12["shared/schemas"]
  m11["server/utils"] --> m14["shared/utils"]
  m13["shared/types"] --> m11["server/utils"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
