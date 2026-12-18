# Architecture

A Nuxt application for browsing and managing sociological cases and their solutions. The frontend provides routes, reusable components, Pinia stores, and shared UI utilities. Nitro API routes implement authentication, account management, case and solution operations, and file delivery. Server utilities connect the API to PostgreSQL via Drizzle, S3 storage, SMTP email, and session/token services. Shared schemas and utilities support validation and domain formatting across the application.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `(root)` | Configures Nuxt, runtime settings, telemetry, database tooling, and linting. | — |
| `app` | Provides the application shell, global layout, header, footer, and route outlet. | — |
| `app/components` | Contains reusable browsing, case and solution, account, form, and layout UI components. | — |
| `app/composables` | Manages modal flows and route-driven toast notifications. | — |
| `app/layouts` | Wraps page content in the default full-height layout. | — |
| `app/middleware` | Protects routes by checking session and email-verification status. | — |
| `app/pages` | Defines public, account, case, and solution routes. | — |
| `app/stores` | Fetches and caches case, solution, and version data for the frontend. | — |
| `app/utils` | Normalizes API and validation errors into readable messages. | — |
| `server/api` | Implements REST endpoints for authentication, users, cases, solutions, and files. | — |
| `server/db` | Defines PostgreSQL tables and relations using Drizzle ORM. | — |
| `server/utils` | Provides database, resource, storage, email, session, token, upload, and serialization services. | — |
| `shared/schemas` | Defines shared Zod schemas and types for case, solution, and email-change inputs. | — |
| `shared/types` | Declares shared authentication, API error, and serialized resource types. | — |
| `shared/utils` | Provides shared domain constants, validation, encoding, and formatting helpers. | — |

## Module dependencies

```mermaid
graph LR
  m0["(root)"] --> m1["app"]
  m0["(root)"] --> m9["server/api"]
  m0["(root)"] --> m10["server/db"]
  m0["(root)"] --> m11["server/utils"]
  m1["app"] --> m2["app/components"]
  m1["app"] --> m4["app/layouts"]
  m1["app"] --> m6["app/pages"]
  m6["app/pages"] --> m2["app/components"]
  m6["app/pages"] --> m7["app/stores"]
  m6["app/pages"] --> m3["app/composables"]
  m2["app/components"] --> m3["app/composables"]
  m2["app/components"] --> m12["shared/schemas"]
  m2["app/components"] --> m14["shared/utils"]
  m5["app/middleware"] --> m9["server/api"]
  m7["app/stores"] --> m9["server/api"]
  m9["server/api"] --> m10["server/db"]
  m9["server/api"] --> m11["server/utils"]
  m9["server/api"] --> m12["shared/schemas"]
  m9["server/api"] --> m14["shared/utils"]
  m11["server/utils"] --> m10["server/db"]
  m11["server/utils"] --> m12["shared/schemas"]
  m11["server/utils"] --> m14["shared/utils"]
  m13["shared/types"] --> m11["server/utils"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
