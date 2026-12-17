# Architecture

A Nuxt application with client-side composables, route middleware, and Pinia stores; server-side REST handlers backed by Drizzle and PostgreSQL; and shared Zod schemas, types, and utilities. Root configuration connects the runtime, database tooling, linting, and Sentry monitoring.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `(root)` | Configures Nuxt, runtime settings, Drizzle, ESLint, and client/server Sentry monitoring. | — |
| `app/composables` | Provides modal controls and route-query-driven toast notifications. | — |
| `app/middleware` | Protects routes by checking session authentication and email verification. | — |
| `app/stores` | Fetches and caches cases, solutions, and application version state. | — |
| `app/utils` | Normalizes API errors into readable messages. | — |
| `server/api` | Implements REST endpoints for authentication, users, cases, solutions, uploads, and version information. | — |
| `server/db` | Defines the PostgreSQL schema and Drizzle relationships for application data. | — |
| `server/utils` | Provides database resource access, sessions, tokens, uploads, S3 operations, and email utilities. | — |
| `shared/schemas` | Defines shared Zod validation schemas for user actions, cases, and solutions. | — |
| `shared/types` | Declares shared resource, authentication, and API error types. | — |
| `shared/utils` | Supplies cross-environment formatting, validation, encoding, and domain-label helpers. | — |

## Module dependencies

```mermaid
graph LR
  m0["(root)"] --> m6["server/db"]
  m0["(root)"] --> m7["server/utils"]
  m0["(root)"] --> m5["server/api"]
  m0["(root)"] --> m2["app/middleware"]
  m3["app/stores"] --> m5["server/api"]
  m3["app/stores"] --> m9["shared/types"]
  m4["app/utils"] --> m9["shared/types"]
  m2["app/middleware"] --> m7["server/utils"]
  m5["server/api"] --> m7["server/utils"]
  m5["server/api"] --> m6["server/db"]
  m5["server/api"] --> m8["shared/schemas"]
  m5["server/api"] --> m9["shared/types"]
  m7["server/utils"] --> m6["server/db"]
  m7["server/utils"] --> m9["shared/types"]
  m8["shared/schemas"] --> m9["shared/types"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
