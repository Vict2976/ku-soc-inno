# Architecture

A Nuxt application for browsing and managing sociological cases and solutions. The frontend provides routed pages, reusable Vue components, Pinia stores, and authentication flows. Nitro API routes handle business operations, backed by Drizzle/PostgreSQL and server utilities for sessions, email, tokens, and S3 files. Shared schemas, types, and utilities support validation and consistent domain data across layers. An Eva SDK script is injected during server rendering.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `(root)` | Configures Nuxt, runtime settings, telemetry, Drizzle, and linting. | — |
| `app` | Defines the top-level application shell and global layout structure. | — |
| `app/components` | Reusable UI for case and solution workflows, authentication, profiles, and layout. | — |
| `app/composables` | Manages modal flows and route-driven toast notifications. | — |
| `app/layouts` | Provides the default full-height page content wrapper. | — |
| `app/middleware` | Protects routes based on authentication and email verification status. | — |
| `app/pages` | Defines routes for public pages, account flows, cases, and solutions. | — |
| `app/stores` | Fetches and caches case, solution, and version data in Pinia stores. | — |
| `app/utils` | Normalizes API and validation errors into readable messages. | — |
| `server/api` | Implements REST endpoints for authentication, users, cases, solutions, and files. | — |
| `server/db` | Defines the PostgreSQL schema and relational mappings with Drizzle. | — |
| `server/plugins` | Adds the Eva evaluation-bot script to server-rendered HTML. | — |
| `server/utils` | Provides backend services for data access, storage, uploads, email, tokens, and sessions. | — |
| `shared/schemas` | Defines shared Zod schemas and types for request validation. | — |
| `shared/types` | Declares shared resource, authentication, and API error types. | — |
| `shared/utils` | Provides shared domain constants, formatting, and validation helpers. | — |

## Module dependencies

```mermaid
graph LR
  m0["(root)"] --> m1["app"]
  m0["(root)"] --> m9["server/api"]
  m0["(root)"] --> m10["server/db"]
  m1["app"] --> m2["app/components"]
  m1["app"] --> m4["app/layouts"]
  m1["app"] --> m6["app/pages"]
  m3["app/composables"] --> m2["app/components"]
  m6["app/pages"] --> m2["app/components"]
  m6["app/pages"] --> m7["app/stores"]
  m7["app/stores"] --> m9["server/api"]
  m8["app/utils"] --> m9["server/api"]
  m2["app/components"] --> m13["shared/schemas"]
  m2["app/components"] --> m14["shared/types"]
  m2["app/components"] --> m15["shared/utils"]
  m2["app/components"] --> m12["server/utils"]
  m9["server/api"] --> m10["server/db"]
  m9["server/api"] --> m12["server/utils"]
  m9["server/api"] --> m13["shared/schemas"]
  m10["server/db"] --> m12["server/utils"]
  m12["server/utils"] --> m10["server/db"]
  m12["server/utils"] --> m13["shared/schemas"]
  m12["server/utils"] --> m15["shared/utils"]
  m14["shared/types"] --> m12["server/utils"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
