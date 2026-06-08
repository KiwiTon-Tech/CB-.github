# Cigar Butler Platform Architecture

**Status:** Planning (v1.0)  
**Last updated:** 2026-06-05  
**Owners:** Cigar Butler Team

This document is the single source of truth for how the Cigar Butler platform is structured: frontends, backend microservices, data, deployment, and the migration path from the current structure.

---

## 1. Goals & Non-Goals

### Goals

- Cleanly separate the **public web frontend**, the **authenticated user dashboard**, and a **mobile application**.
- Decompose the current monolithic gateway into focused **microservices** with single responsibilities.
- Centralize cross-cutting concerns (auth, rate limiting, CORS, observability) in a single **API gateway**.
- Standardize on **MySQL + Prisma** for persistence, **Redis** for cache and queues, and **Node.js + Hono** for services.
- Keep deployment simple: **frontends on Cloudflare Pages**, **backends on Cloudflare Workers** (or WHM/cPanel fallback).
- Eliminate duplication (multiple database schemas, duplicate user models, scattered business logic).
- Maintain existing data scraping infrastructure as a separate, independent service.

### Non-Goals

- No migration away from MySQL (existing database with 8,717+ cigars stays).
- No Kubernetes / no container orchestration in v1. Cloudflare Workers or PM2 on a single host is sufficient.
- No GraphQL federation. The gateway exposes one GraphQL schema; internal calls are REST + zod.
- No multi-region active-active. Single MySQL primary with SSH tunnel access.

---

## 2. High-Level Topology

```
                        ┌──────────────────────┐         ┌─────────────────────┐         ┌────────────────────┐
   public visitors ───► │  web-public          │         │  web-dashboard      │         │  mobile-app        │
                        │  (Cloudflare Pages)  │         │  (Cloudflare Pages) │         │  (React Native)    │
                        └──────────┬───────────┘         └──────────┬──────────┘         └──────────┬─────────┘
                                   │                                │                               │
                                   │   HTTPS (api.cigarbutler.com)                                  │
                                   ▼                                ▼                               ▼
                        ┌─────────────────────────────────────────────────────────────────────────────────┐
                        │                          gateway-svc  (Cloudflare Worker)                       │
                        │   JWT verify · CORS · rate-limit · request-id · GraphQL stitching · /health     │
                        └─────┬───────────┬────────────┬────────────┬────────────┬────────────────────────┘
                              │           │            │            │            │
                              ▼           ▼            ▼            ▼            ▼
                       ┌───────────┐┌───────────┐┌───────────┐┌───────────┐┌───────────┐
                       │ auth-svc  ││ catalog-  ││ humidor-  ││ review-   ││ ocr-svc   │
                       │  (Worker) ││ svc       ││ svc       ││ svc       ││  (Worker) │
                       │           ││  (Worker) ││  (Worker) ││  (Worker) ││           │
                       └─────┬─────┘└─────┬─────┘└─────┬─────┘└─────┬─────┘└─────┬─────┘
                             │            │            │            │            │
                             └────────────┴────┬───────┴────────────┴────────────┘
                                               ▼
                                ┌─────────────────────────────────┐
                                │  MySQL :3306 (via SSH tunnel)   │
                                │  Schemas:                       │
                                │  auth · cigars · humidors ·     │
                                │  reviews · ocr_cache            │
                                └─────────────────────────────────┘
                                               │
                                               ▼
                                       Redis (Cloudflare KV/R2)
                                  (cache · rate limiting · sessions)

                                External: Tesseract.js · GA4 API · SMTP

                        ┌─────────────────────────────────────────┐
                        │  scraper-svc (Python, standalone)      │
                        │  Runs independently, writes to MySQL    │
                        │  Cigar Aficionado + Neptune scraping    │
                        └─────────────────────────────────────────┘
```

**Only `gateway-svc` is exposed publicly.** All other services are internal. The gateway routes requests to appropriate microservices.

---

## 3. Repository Layout (Polyrepo)

The platform is a **polyrepo** under the GitHub org. Each app, service, and shared library is its own repo.

### Service Catalog

| Repo | Kind | Deployed to | Port/Worker | Purpose |
|---|---|---|---|---|
| `CB-.github` | org template | n/a (public) | — | Shared CI/CD workflows |
| `CB-Frontend` | Next.js app | Cloudflare Pages | — | Public web + authenticated dashboard |
| `CB-Mobile` | React Native | App Stores | — | iOS/Android mobile app |
| `CB-Gateway` | Node service | Cloudflare Worker | — | Public API gateway, GraphQL stitching |
| `CB-Auth-Service` | Node service | Cloudflare Worker | — | Authentication, JWT, user management |
| `CB-Catalog-Service` | Node service | Cloudflare Worker | — | Cigar catalog, search, filtering |
| `CB-Humidor-Service` | Node service | Cloudflare Worker | — | Personal collections, inventory |
| `CB-Review-Service` | Node service | Cloudflare Worker | — | Reviews, ratings, community features |
| `CB-OCR-Service` | Node service | Cloudflare Worker | — | Image recognition, cigar identification |
| `CB-DB` | shared | MySQL (SSH) | 3306 | Database schema, migrations, seeds |
| `CB-Website_Scrapper` | Python service | Standalone cron | — | Data collection (Cigar Aficionado, Neptune) |
| `CB-Contracts` | shared lib | published to npm | — | Shared types, schemas, validation |

### Per-repo Layout (typical Node service)

```
CB-<Service>/
├─ src/
│  ├─ index.ts            # Hono app entrypoint
│  ├─ routes/             # HTTP route handlers
│  ├─ lib/                # internal helpers
│  └─ env.ts              # zod-validated env loader
├─ test/
├─ .github/workflows/ci.yml   # consumes CB-.github workflows
├─ wrangler.toml          # Cloudflare Worker config
├─ package.json
├─ tsconfig.json
└─ README.md              # service-specific setup
```

### Cross-Repo Rules

- **Apps** (`CB-Frontend`, `CB-Mobile`) talk only to `CB-Gateway`. They never call internal services directly.
- **Services** never import each other's source. Cross-service calls go over HTTP using clients generated from `CB-Contracts`.
- **`CB-DB`** is the only repo that owns the database schema and migration files. Migrations run manually before service deploys.
- **`CB-Contracts`** is published as `@cigar-butler/contracts` to npm and consumed by every other repo. It contains zod schemas, GraphQL SDL fragments, JWT helpers, error classes, and TypeScript types.
- **No circular dependencies.** `CB-Contracts` depends on nothing. Services depend only on `CB-Contracts`. Apps depend only on `CB-Contracts`.
- **Versioning** — `CB-Contracts` follows semver. Breaking changes require a major bump and coordinated rollout.

---

## 4. Frontends

| App | URL | Purpose | Stack |
|---|---|---|---|
| `web-public` | `cigarbutler.com` | Marketing, public cigar catalog, education center | Next.js 15, Tailwind v4, React 19 |
| `web-dashboard` | `app.cigarbutler.com` | Authenticated user dashboard, humidor, reviews | Next.js 15, Apollo Client, React Query |
| `mobile-app` | iOS/Android | Mobile app with OCR scanner, offline support | React Native, Expo |

### Frontend Conventions

- **Web apps** deploy to **Cloudflare Pages** via `@cloudflare/next-on-pages`.
- All three import the typed `@cigar-butler/sdk` for backend calls — no raw `fetch` to the gateway.
- `web-dashboard` and `mobile-app` use **JWT authentication** via the gateway. JWTs stored in HTTP-only cookies (web) or secure storage (mobile).
- Public env (`NEXT_PUBLIC_API_URL=https://api.cigarbutler.com`) is the only backend URL the frontends know.

---

## 5. Backend Services

All services share the same baseline stack:

- **Runtime:** Node.js 20 LTS, ESM.
- **HTTP framework:** Hono (optimized for Cloudflare Workers).
- **Validation:** Zod (schemas live in `CB-Contracts`).
- **Database:** MySQL client with connection pooling via SSH tunnel.
- **Logging:** Structured JSON logs.
- **Config:** Environment variables via Cloudflare secrets or `.env`.
- **Health:** every service exposes `GET /health` returning `{status, checks: {...}}`.

### 5.1 `gateway-svc` — Public API Gateway (Cloudflare Worker)

**Status:** ✅ Partially scaffolded

- **Only** service exposed to the internet (`api.cigarbutler.com`).
- Responsibilities:
  - Terminate JWTs (verify end-user RS256 JWTs against `auth-svc`'s JWKS endpoint).
  - CORS for the frontend origins only.
  - Per-IP and per-user **rate limiting** via Cloudflare KV.
  - Request ID injection, client IP detection, and structured access logs.
  - Thin REST proxies to downstream services.
  - GraphQL schema stitching (combines schemas from all services).
  - Aggregated `/health` polling each downstream service.
- Mints short-lived **internal JWTs** (HS256, 60s TTL) when proxying to internal services.
- **Does NOT** talk to MySQL, OCR, or SMTP directly.
- Implementation: Hono + service registry + proxy middleware + rate limiting.

### 5.2 `auth-svc` — Authentication & Identity (Cloudflare Worker)

**Status:** 🔲 To be created

- Owns MySQL schema **`auth`**: `users`, `sessions`, `oauth_tokens`, `password_resets`, `user_profiles`, `user_preferences`.
- Endpoints:
  - `POST /login`, `POST /register`, `POST /refresh`, `POST /logout`
  - `POST /password/reset/request`, `POST /password/reset/confirm`
  - `GET  /oauth/google`, `GET /oauth/google/callback`
  - `GET  /me`
  - `GET  /internal/verify` — gateway uses this to validate JWTs
  - `GET  /internal/users/:id` — service-to-service user lookup
- Migrates the existing `users` table from `CB-DB`.
- Issues RS256 JWTs (15-min access + 30-day refresh).

### 5.3 `catalog-svc` — Cigar Catalog (Cloudflare Worker)

**Status:** 🔲 To be created

- Owns MySQL schema **`cigars`**: `cigars`, `brands`, `manufacturers`, `countries`, `wrappers`, `sizes`, `strengths`, `cigar_color`, `cigar_shape`, `cigar_flavor`, `cigar_countries`.
- Endpoints (REST, called by gateway):
  - `GET /cigars` — list cigars with pagination
  - `GET /cigars/:id` — get single cigar
  - `GET /cigars/search` — advanced search with filters
  - `GET /brands`, `GET /countries`, `GET /shapes`, etc. — reference data
  - `POST /internal/cigars` — admin-only cigar creation (for scraper integration)
- **Two-tier cache:**
  - L1 — Cloudflare KV, 5-15 min for search results.
  - L2 — MySQL for authoritative data.
- Cache key: `sha256(searchParams)`.
- **Read-heavy** — optimized for fast lookups.

### 5.4 `humidor-svc` — Personal Collections (Cloudflare Worker)

**Status:** 🔲 To be created

- Owns MySQL schema **`humidors`**: `humidors`, `humidor_cigars`, `purchases`, `smoking_history`.
- Endpoints:
  - `GET /humidors` — user's humidors
  - `POST /humidors` — create humidor
  - `GET /humidors/:id/cigars` — cigars in humidor
  - `POST /humidors/:id/cigars` — add cigar to humidor
  - `DELETE /humidors/:id/cigars/:cigarId` — remove cigar
  - `GET /smoking-history` — user's smoking log
  - `POST /smoking-history` — log a smoke
- **User-scoped** — all queries filtered by authenticated user ID.
- Pulls cigar metadata from `catalog-svc`. **Never** duplicates cigar data.

### 5.5 `review-svc` — Reviews & Ratings (Cloudflare Worker)

**Status:** 🔲 To be created

- Owns MySQL schema **`reviews`**: `reviews`, `ratings`, `comments`, `follows`, `favorites`.
- Endpoints:
  - `GET /cigars/:id/reviews` — reviews for a cigar
  - `POST /cigars/:id/reviews` — create review
  - `PUT /reviews/:id` — update review
  - `DELETE /reviews/:id` — delete review
  - `POST /reviews/:id/comments` — comment on review
  - `POST /cigars/:id/favorite` — favorite a cigar
  - `GET /users/:id/reviews` — user's reviews
- **Moderation** — admin endpoints for flagging/removing inappropriate content.
- Aggregates ratings and updates cigar average rating in `catalog-svc` via internal API.

### 5.6 `ocr-svc` — Image Recognition (Cloudflare Worker)

**Status:** 🔲 To be created

- Owns MySQL schema **`ocr_cache`**: `ocr_results`, `image_metadata`.
- Uses **Tesseract.js** (client-side in frontend, but also server-side for batch processing).
- Endpoints:
  - `POST /ocr/analyze` — analyze cigar image, extract band text, wrapper color, shape
  - `GET /ocr/results/:id` — retrieve cached OCR result
- **Cache:** Results cached in MySQL + Cloudflare KV for 30 days.
- **Pattern matching:** 20+ brand recognition, 16+ vitola types.
- **Future:** Integrate with ML model for shape classification (MobileNet).

### 5.7 `scraper-svc` — Data Collection (Python, standalone)

**Status:** ✅ Existing, needs integration

- **Separate Python service** that runs independently.
- Scrapes Cigar Aficionado and Neptune Cigars.
- Writes directly to MySQL `cigars` schema.
- **Not a microservice** — runs as a cron job or manual script.
- **Integration point:** After scraping, calls `catalog-svc` internal API to trigger cache invalidation.

---

## 6. Data Layer (MySQL only)

### 6.1 Single Database, Schema per Service

- **One MySQL instance** accessible via SSH tunnel.
- **Database name**: `cigar_butler` (production)
- **Database user**: `cigar_butler_user`
- **Schema per service**:

| Schema | Owner service | Tables |
|---|---|---|
| `auth` | `auth-svc` | `users`, `sessions`, `oauth_tokens`, `password_resets`, `user_profiles`, `user_preferences` |
| `cigars` | `catalog-svc` | `cigars`, `brands`, `manufacturers`, `countries`, `wrappers`, `sizes`, `strengths`, `cigar_color`, `cigar_shape`, `cigar_flavor`, `cigar_countries` |
| `humidors` | `humidor-svc` | `humidors`, `humidor_cigars`, `purchases`, `smoking_history` |
| `reviews` | `review-svc` | `reviews`, `ratings`, `comments`, `follows`, `favorites` |
| `ocr_cache` | `ocr-svc` | `ocr_results`, `image_metadata` |

### 6.2 Per-Service MySQL Roles

Each service connects with its own role that has privileges only on its own schema:

```sql
-- Connect as cigar_butler_user (superuser for this database)
CREATE ROLE auth_svc      LOGIN PASSWORD '...';
GRANT USAGE   ON SCHEMA auth      TO auth_svc;
GRANT ALL     ON ALL TABLES IN SCHEMA auth TO auth_svc;
-- repeat per service/schema
```

This prevents accidental cross-service writes even though they share an instance.

**Connection strings:**
```bash
# Gateway (read-only access to auth schema for JWT verification)
DATABASE_URL="mysql://gateway_svc:***@ssh-tunnel-host:3306/cigar_butler?schema=auth"

# Auth Service (full access to auth schema)
DATABASE_URL="mysql://auth_svc:***@ssh-tunnel-host:3306/cigar_butler?schema=auth"

# Catalog Service (full access to cigars schema)
DATABASE_URL="mysql://catalog_svc:***@ssh-tunnel-host:3306/cigar_butler?schema=cigars"

# Humidor Service (full access to humidors schema)
DATABASE_URL="mysql://humidor_svc:***@ssh-tunnel-host:3306/cigar_butler?schema=humidors"

# Review Service (full access to reviews schema)
DATABASE_URL="mysql://review_svc:***@ssh-tunnel-host:3306/cigar_butler?schema=reviews"

# OCR Service (full access to ocr_cache schema)
DATABASE_URL="mysql://ocr_svc:***@ssh-tunnel-host:3306/cigar_butler?schema=ocr_cache"
```

### 6.3 Prisma Multi-Schema

Single `CB-DB/schema.prisma`:

```prisma
generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["multiSchema"]
}

datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
  schemas  = ["auth", "cigars", "humidors", "reviews", "ocr_cache"]
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  // ...
  @@map("users")
  @@schema("auth")
}

model Cigar {
  id        String   @id @default(uuid())
  name      String
  brand     String
  // ...
  @@map("cigars")
  @@schema("cigars")
}
// ...
```

### 6.4 Migrations

- Migrations run from `CB-DB` via a manual script or GitHub Actions workflow.
- **No service runs migrations at boot.**
- Migration history committed to `CB-DB/migrations/`.
- Existing SQL files in `CB-DB/schema/` are the source of truth until Prisma migration is complete.

### 6.5 Connection Pooling

- **SSH Tunnel** to MySQL server (existing setup in `CB-DB`).
- All services connect through the tunnel.
- Connection pooling handled by MySQL client library.

### 6.6 Backups

- Daily MySQL dumps via cron.
- Weekly full backups shipped to Cloudflare R2 or S3.
- Restore drill quarterly.

### 6.7 Caching (Cloudflare KV / Redis)

- **Cloudflare KV** for rate limiting, session storage, and cache.
- Logical separation by key prefix:
  - `cache:cigars:*` — Cigar catalog cache.
  - `cache:ocr:*` — OCR results cache.
  - `rl:*` — Rate limiter buckets.
  - `session:*` — User sessions.

---

## 7. Cross-Cutting Concerns

### 7.1 Authentication

- **End-user JWTs** issued by `auth-svc`, RS256, 15-min access + 30-day refresh, stored in HTTP-only secure cookies on the web dashboard.
- **Service-to-service JWTs** signed by the gateway, HS256, 60-second TTL, claims `{svc, aud, exp}`. Verified by every internal service. Shared `INTERNAL_JWT_SECRET` rotated quarterly.
- **No service trusts the network.** Even on localhost, every internal request must carry an internal JWT.

### 7.2 Authorization

- Roles: `USER`, `ADMIN`, `SUPER_ADMIN`.
- `web-admin` features require `ADMIN` or `SUPER_ADMIN`.
- Per-route role checks live in each service, not just the gateway.

### 7.3 CORS

- Allowed origins (gateway only):
  - `https://cigarbutler.com`
  - `https://app.cigarbutler.com`
  - `http://localhost:3000` (dev)
- Internal services do not set permissive CORS — they reject browser origins entirely.

### 7.4 Rate Limiting

- Centralized at the gateway, backed by Cloudflare KV.
- Default: 100 req/min per IP for unauth, 600 req/min per user for auth.
- Stricter buckets on `/login`, `/register`, `/password/reset` (5 req/min per IP).

### 7.5 Observability

- **Logs:** structured JSON via Pino. Cloudflare Workers log to console, aggregated in Cloudflare dashboard.
- **Tracing:** request-id (`x-request-id`) injected at the gateway, propagated through every internal hop.
- **Metrics:** each service exposes `/metrics` (Prometheus format) — scraped by Cloudflare Analytics.
- **Health:** gateway aggregates `/health` from each service into a single `/health` response.

### 7.6 Secrets Management

- Secrets stored in **Cloudflare Secrets** (for Workers) or `.env` files (for local dev).
- **Never committed.** `.gitignore` enforces this.
- SSH private key for MySQL tunnel stored in Cloudflare Secrets.

### 7.7 Error Handling

- Shared error classes in `CB-Contracts/src/errors.ts`: `BadRequestError`, `UnauthorizedError`, `ForbiddenError`, `NotFoundError`, `ConflictError`, `RateLimitError`, `UpstreamError`, `InternalError`.
- Every service maps these to consistent HTTP status codes via a Hono middleware.
- Gateway translates internal errors to GraphQL errors with stable codes.

---

## 8. Deployment

### 8.1 Frontends — Cloudflare Pages

- One Cloudflare Pages project per app (`CB-Frontend`, `CB-Mobile` web preview).
- Pages connects directly to each repo and builds on push to `main`.
- Each Pages project has its own `NEXT_PUBLIC_*` env vars and custom domain.
- The only backend URL the frontends know is `NEXT_PUBLIC_API_URL=https://api.cigarbutler.com`.

### 8.2 Backends — Cloudflare Workers

Deployments are **pushed via Wrangler CLI** from CI/CD or local dev.

```bash
# Deploy to production
wrangler deploy

# Deploy to staging
wrangler deploy --env staging
```

**Benefits:**
- ⚡ Global edge deployment (300+ locations)
- 🚀 Automatic scaling
- 💰 Free tier: 100,000 requests/day per service
- 🔒 Built-in DDoS protection
- 📊 Real-time analytics

### 8.3 CI — GitHub Actions

GitHub Actions runs **lint + test + build + deploy**.

Every service repo includes a single `.github/workflows/ci.yml` that consumes the shared workflow from `CB-.github`:

```yaml
name: CI
on: [push, pull_request]
jobs:
  ci:
    uses: cigar-butler/CB-.github/.github/workflows/node-worker.yml@main
    with:
      service_name: CB-Auth-Service
      node_version: "20"
      run_tests: true
    secrets: inherit
```

### 8.4 Database Migrations

- `CB-DB` is the only repo that owns the database schema.
- A separate manual workflow (`gh workflow run`) on that repo runs migrations against staging or production.
- Service deploys assume the schema is already in the right state. **Never** auto-migrate from a service's startup.

### 8.5 Release Order for a Schema-Affecting Change

1. PR `CB-Contracts` (if API surface changes), version-bump, publish.
2. PR `CB-DB` with the new migration. Merge and run the migration workflow against staging, verify, then production.
3. PR each affected service to consume the new contracts version. Merge and deploy (lowest-level service first: `CB-Auth-Service`, then `CB-Gateway` last).
4. PR each affected app. Merge — Cloudflare Pages deploys automatically.

---

## 9. Migration Plan (from current state)

Ordered lowest-risk → highest-risk. Each step is independently shippable.

| # | Step | Status | Why | Risk |
|---|---|---|---|---|
| 1 | **Create `CB-Contracts`** with zod schemas, error classes, JWT helpers. Publish to npm | 🔲 Pending | Shared types | Low |
| 2 | **Create `CB-Auth-Service`** — user registration, login, JWT issuance, JWKS endpoint | 🔲 Pending | Foundation for all services | High |
| 3 | **Refactor `CB-Gateway`** — add JWT verification, rate limiting, service registry | 🔲 Pending | Public ingress | Medium |
| 4 | **Create `CB-Catalog-Service`** — cigar catalog, search, filtering | 🔲 Pending | Core feature | Medium |
| 5 | **Integrate `CB-Website_Scrapper`** — call `catalog-svc` internal API after scraping | 🔲 Pending | Data pipeline | Low |
| 6 | **Create `CB-Humidor-Service`** — personal collections, inventory | 🔲 Pending | User feature | Medium |
| 7 | **Create `CB-Review-Service`** — reviews, ratings, community features | 🔲 Pending | User feature | Medium |
| 8 | **Create `CB-OCR-Service`** — image recognition, cigar identification | 🔲 Pending | Advanced feature | Medium |
| 9 | **Migrate `CB-Frontend`** to use new microservices via gateway | 🔲 Pending | Frontend integration | High |
| 10 | **Migrate `CB-Mobile`** to use new microservices via gateway | 🔲 Pending | Mobile integration | Medium |
| 11 | **Migrate database to Prisma multi-schema** | 🔲 Pending | Single source of truth | High |
| 12 | **Decommission old monolithic gateway code** | 🔲 Pending | Cleanup | Low |

---

## 10. Open Questions

1. Should we use **Cloudflare D1** (SQLite) instead of MySQL for some services? (Probably not — existing data is in MySQL)
2. Do we need a **billing service** in v1, or is that v2?
3. Should OCR run client-side only (Tesseract.js in browser) or also server-side?
4. Where do user-uploaded cigar images live? Cloudflare R2 or local disk?
5. Should we support **offline mode** in the mobile app? (Requires local SQLite + sync)

---

## 11. Glossary

- **Gateway** — the single public-facing service; everything ingresses through it.
- **Internal JWT** — short-lived service-to-service token, distinct from end-user JWTs.
- **Schema (MySQL)** — namespace within a database; each service owns one.
- **Cloudflare KV** — key-value store for caching and rate limiting.
- **Cloudflare R2** — object storage for images and backups.

---

*This document is intentionally opinionated. Deviating from these patterns requires updating this file in the same PR that introduces the deviation.*
