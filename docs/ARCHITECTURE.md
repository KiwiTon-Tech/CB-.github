# Cigar Butler Platform Architecture

**Status:** In Progress (v1.0)
**Last updated:** 2026-06-08
**Owner:** Zander Bolyanatz

This document is the single source of truth for how the Cigar Butler platform is structured: the frontend, backend microservices, data layer, deployment, and the migration path from the current state (a single Cloudflare Worker on MySQL) to the target architecture (focused services on cPanel backed by PostgreSQL).

---

## 1. Goals & Non-Goals

### Goals

- Let cigar enthusiasts **create accounts**, **track their humidors and cigars**, **save preferences**, **review and rate** cigars, and **identify cigars from photos** (OCR).
- Decompose the current `CB-Gateway` monolith into focused **microservices** with single responsibilities (auth, catalog, humidor, review, OCR).
- Centralize cross-cutting concerns (auth, rate limiting, CORS, observability) in a single **API gateway**.
- Standardize on **PostgreSQL + Prisma** for persistence, **Redis** for cache/rate-limiting/queues, and **Node.js + Hono** for services.
- Keep deployment pragmatic: **frontend on Cloudflare Pages**, **API + microservices + PostgreSQL on WHM/cPanel** (Node + PM2 + PgBouncer).
- Migrate the existing **8,717-cigar catalog** from MySQL to PostgreSQL without data loss.

### Non-Goals

- No Kubernetes / container orchestration in v1. PM2 on a single cPanel host is sufficient.
- No GraphQL federation. The gateway exposes one stitched GraphQL schema (plus REST); internal calls are REST + zod over localhost.
- No multi-region active-active. A single PostgreSQL primary on the cPanel box.
- No MySQL in the target state — MySQL is the **legacy** database being migrated away from.

---

## 2. High-Level Topology

```
                 ┌──────────────────────┐                  ┌──────────────────────┐
  public ──────► │  CB-Frontend         │                  │  CB-Mobile (future)  │
  visitors       │  (Cloudflare Pages)  │                  │  OCR app (native)    │
                 └──────────┬───────────┘                  └──────────┬───────────┘
                            │                                         │
                            │      HTTPS (api.cigarbutler.com)        │
                            ▼                                         ▼
                 ┌─────────────────────────────────────────────────────────────────┐
                 │                     CB-Gateway  (port 5001)                       │
                 │  JWT verify · CORS · rate-limit · request-id · GraphQL · /health  │
                 └─────┬──────────┬──────────┬──────────┬──────────┬────────────────┘
                       │          │          │          │          │
                       ▼          ▼          ▼          ▼          ▼
                 ┌──────────┐┌──────────┐┌──────────┐┌──────────┐┌──────────┐
                 │ auth-svc ││ catalog- ││ humidor- ││ review-  ││ ocr-svc  │
                 │  :5010   ││ svc :5020││ svc :5030││ svc :5040││  :5050   │
                 └────┬─────┘└────┬─────┘└────┬─────┘└────┬─────┘└────┬─────┘
                      │           │           │           │           │
                      └───────────┴─────┬─────┴───────────┴───────────┘
                                        ▼
                        ┌─────────────────────────────────┐         ┌──────────────────────┐
                        │  PgBouncer :6432  →  Postgres   │ ◄────── │ CB-Website_Scrapper  │
                        │  one DB, schemas:               │  writes │ (Python, cron)       │
                        │  auth · cigars · humidors ·     │         └──────────────────────┘
                        │  reviews · ocr_cache            │
                        └─────────────────────────────────┘
                                        │
                                        ▼
                                   Redis :6379
                              (cache · rate-limit · queues)
```

**Only `CB-Gateway` is exposed publicly.** All other services bind to `127.0.0.1` and are firewalled to localhost. Apache/LiteSpeed in cPanel reverse-proxies `api.cigarbutler.com` → `127.0.0.1:5001`. The **frontend** is served from Cloudflare Pages and only knows the gateway URL.

> **Current state (being migrated):** today `CB-Gateway` is a single **Cloudflare Worker** (`cigar-butler-api.alex-bolyanatz.workers.dev`) talking to **MySQL** over an SSH tunnel. See §9 for the migration to cPanel + PostgreSQL.

---

## 3. Repository Layout (Polyrepo)

The platform is a **polyrepo** currently under the personal account [`github.com/Zanderesque`](https://github.com/Zanderesque). It may move to a dedicated `Cigar-Butler` GitHub org later; when that happens, only remote URLs change.

### Repository Catalog

| Repo | Kind | Deployed to | Port | Status |
|---|---|---|---|---|
| [`CB-.github`](https://github.com/Zanderesque/CB-.github) | org template + docs | n/a (public) | — | ✅ Exists |
| [`CB-Frontend`](https://github.com/Zanderesque/CB-Frontend) | Next.js 15 app | Cloudflare Pages | — | ✅ Exists |
| [`CB-Gateway`](https://github.com/Zanderesque/CB-Gateway) | Node service | cPanel (currently CF Workers) | 5001 (public via Apache) | ✅ Exists (re-homing) |
| `CB-Auth-Service` | Node service | cPanel | 5010 (internal) | 🔲 Planned |
| `CB-Catalog-Service` | Node service | cPanel | 5020 (internal) | 🔲 Planned |
| `CB-Humidor-Service` | Node service | cPanel | 5030 (internal) | 🔲 Planned |
| `CB-Review-Service` | Node service | cPanel | 5040 (internal) | 🔲 Planned |
| `CB-OCR-Service` | Node service | cPanel | 5050 (internal) | 🔲 Planned |
| [`CB-Website_Scrapper`](https://github.com/Zanderesque/CB-Website_Scrapper) | Python batch job | cPanel (cron) | — | ✅ Exists |
| [`CB-Mobile`](https://github.com/Zanderesque/CB-Mobile) | OCR app | App stores (future) | — | 🔲 Planned |
| [`CB-DB`](https://github.com/Zanderesque/CB-DB) | shared (Prisma schema + migrations) | run from CI | — | ✅ Exists |
| `CB-Contracts` | shared lib (types/zod/JWT) | published to GH Packages | — | 🔲 Planned |

### Per-repo Layout (typical Node service)

```
CB-<Service>/
├─ src/
│  ├─ index.js            # Hono app entrypoint
│  ├─ routes/             # HTTP route handlers
│  ├─ lib/                # internal helpers
│  └─ env.js              # zod-validated env loader
├─ test/
├─ .github/workflows/ci.yml   # consumes CB-.github/node-cpanel.yml
├─ package.json
└─ README.md              # service-specific setup
```

### Cross-Repo Rules

- **Apps** (`CB-Frontend`, `CB-Mobile`) talk only to `CB-Gateway`. They never call internal services or the database directly.
- **Services** never import each other's source. Cross-service calls go over HTTP using clients/types from `CB-Contracts`.
- **`CB-DB`** is the only repo that owns the Prisma schema and migration files. CI runs `prisma migrate deploy` from this repo before any service depending on a new schema version is deployed.
- **`CB-Contracts`** is published as `@cigar-butler/contracts` and consumed by every other repo. It contains zod schemas, GraphQL SDL fragments, JWT helpers, error classes, and TypeScript types — nothing runtime-heavy.
- **No circular dependencies.** `CB-Contracts` depends on nothing in the project. Services depend only on `CB-Contracts`. Apps depend only on `CB-Contracts`.
- **Versioning** — `CB-Contracts` follows semver. Breaking changes require a major bump and a coordinated rollout.

---

## 4. Frontend & App Clients

| Client | URL | Purpose | Stack |
|---|---|---|---|
| `CB-Frontend` | `cigarbutler.com` | Public site + authenticated dashboard (browse catalog, humidors, reviews, OCR scanner) | Next.js 15, React 19, TypeScript, Tailwind v4, GraphQL |
| `CB-Mobile` *(future)* | iOS / Android | Dedicated **OCR app** to photograph a cigar, identify it, and look it up against the catalog | TBD (see Open Questions) |

### Frontend Conventions

- `CB-Frontend` deploys to **Cloudflare Pages** and builds on push to `main`.
- The frontend uses the typed `@cigar-butler/contracts` client for backend calls — no raw `fetch` scattered across components.
- Authentication uses JWTs issued by `auth-svc` (via the gateway), stored in HTTP-only secure cookies.
- The only backend URL the frontend knows is `NEXT_PUBLIC_API_URL=https://api.cigarbutler.com`.
- `CB-Mobile` will authenticate the same way and call the same gateway endpoints; it does **not** connect to PostgreSQL directly — OCR results and catalog lookups go through `CB-Gateway` → `ocr-svc`/`catalog-svc`.

---

## 5. Backend Services

All services share the same baseline stack so they are interchangeable to operate:

- **Runtime:** Node.js 20 LTS, ESM.
- **HTTP framework:** Hono (`@hono/node-server`).
- **Validation:** Zod (schemas live in `CB-Contracts`).
- **ORM:** Prisma client generated from `CB-DB`.
- **Logging:** Pino → stdout (JSON), PM2 rotates files.
- **Config:** `.env` loaded from outside the repo (`/home/<cpaneluser>/env/<service>.env`, mode 600).
- **Health:** every service exposes `GET /health` returning `{status, checks: {...}}`.
- **Comms:** internal calls are **REST-over-HTTPS on localhost** with a short-lived internal JWT. (Cloudflare Service Bindings are not used because the API runs on cPanel, not Workers.)

### 5.1 `CB-Gateway` — Public API Gateway (port 5001)

**Status:** ✅ Exists (currently a Cloudflare Worker; re-homing to cPanel)

- **Only** service exposed to the internet (`api.cigarbutler.com`).
- Responsibilities:
  - Terminate end-user JWTs (verify RS256 JWTs against `auth-svc`).
  - CORS for the frontend origin(s) only.
  - Per-IP and per-user **rate limiting** via Redis.
  - Request-ID injection, client IP detection, structured access logs.
  - REST proxies + **GraphQL stitching** in front of the downstream services.
  - Aggregated `/health` polling each downstream service.
- Mints short-lived **internal JWTs** (HS256, 60s TTL) when proxying to internal services.
- **Does NOT** talk to PostgreSQL directly.

### 5.2 `CB-Auth-Service` — Authentication & Identity (port 5010, internal)

**Status:** 🔲 Planned — biggest correctness priority

- Owns PostgreSQL schema **`auth`**: `users`, `sessions`, `oauth_tokens`, `password_resets`, `user_profiles`, `user_preferences`.
- Handles account creation, login, JWT issuance/refresh, password reset, and **user preferences** (favorite strengths, wrappers, price range, notification settings).
- Endpoints:
  - `POST /register`, `POST /login`, `POST /refresh`, `POST /logout`
  - `POST /password/reset/request`, `POST /password/reset/confirm`
  - `GET /me`, `PUT /me`, `PUT /me/preferences`
  - `GET /internal/verify` — gateway uses this to validate JWTs / revocation
  - `GET /internal/users/:id` — service-to-service user lookup

### 5.3 `CB-Catalog-Service` — Cigar Catalog & Search (port 5020, internal)

**Status:** 🔲 Planned

- Owns PostgreSQL schema **`cigars`**: `cigars`, `brands`, `manufacturers`, `countries`, `wrappers`, `shapes`, `strengths`, `flavors`, `cigar_flavors`.
- Home of the **8,717-cigar catalog** imported from the scraper/CSV.
- Full-text + fuzzy search using Postgres `tsvector` (GIN) and `pg_trgm`.
- Endpoints: `GET /cigars`, `GET /cigars/:id`, `GET /cigars/search`, plus reference-data routes (`/brands`, `/countries`, `/shapes`, etc.).
- Internal: `POST /internal/cigars` (scraper writes), `POST /internal/cache/invalidate`, `POST /internal/cigars/:id/rating` (review-svc updates aggregate rating).
- **Two-tier cache:** Redis L1 (search results, 5–15 min) + Postgres as L2 source of truth.

### 5.4 `CB-Humidor-Service` — Collections & Inventory (port 5030, internal)

**Status:** 🔲 Planned

- Owns PostgreSQL schema **`humidors`**: `humidors`, `humidor_cigars`, `purchases`, `smoking_history`.
- Tracks **which cigars a user owns**, purchase history, and smoking/tasting logs — the core "track their cigars" requirement.
- Endpoints: `GET/POST /humidors`, `GET/PUT/DELETE /humidors/:id`, `GET/POST /humidors/:id/cigars`, `POST /smoking-history`, `GET /humidors/:id/stats`.
- Calls `catalog-svc` (`/internal/cigars/:id`) to enrich entries with cigar metadata.

### 5.5 `CB-Review-Service` — Reviews & Community (port 5040, internal)

**Status:** 🔲 Planned

- Owns PostgreSQL schema **`reviews`**: `reviews`, `ratings`, `comments`, `follows`, `favorites`.
- Endpoints for creating reviews/ratings, comments, follows, and favorites.
- On new rating, recomputes the aggregate and calls `catalog-svc` `/internal/cigars/:id/rating`.

### 5.6 `CB-OCR-Service` — Image Recognition (port 5050, internal)

**Status:** 🔲 Planned

- Owns PostgreSQL schema **`ocr_cache`**: `ocr_results`, `image_metadata`.
- Extracts band text (OCR), wrapper color, and shape from an uploaded photo, then matches against `catalog-svc`.
- Backs the OCR scanner in `CB-Frontend` and the future `CB-Mobile` app.
- Images stored in Cloudflare R2 or cPanel disk (see Open Questions).

### 5.7 `CB-Website_Scrapper` — Data Collection (Python, cron)

**Status:** ✅ Exists

- Python (Selenium + BeautifulSoup) scraper for Cigar Aficionado and Neptune Cigars.
- **Runs via cron on the cPanel server** (e.g. nightly), writing into the `cigars` schema in PostgreSQL.
- After a run, calls `catalog-svc` `/internal/cache/invalidate` to refresh search caches.
- Not a long-running service — a scheduled batch job.

---

## 6. Data Layer (PostgreSQL)

### 6.1 Single Database, Schema per Service

- **One PostgreSQL instance** on the WHM/cPanel host.
- **Database name:** `cigar_butler`
- **Schema per service:**

| Schema | Owner service | Tables |
|---|---|---|
| `auth` | `CB-Auth-Service` | `users`, `sessions`, `oauth_tokens`, `password_resets`, `user_profiles`, `user_preferences` |
| `cigars` | `CB-Catalog-Service` | `cigars`, `brands`, `manufacturers`, `countries`, `wrappers`, `shapes`, `strengths`, `flavors`, `cigar_flavors` |
| `humidors` | `CB-Humidor-Service` | `humidors`, `humidor_cigars`, `purchases`, `smoking_history` |
| `reviews` | `CB-Review-Service` | `reviews`, `ratings`, `comments`, `follows`, `favorites` |
| `ocr_cache` | `CB-OCR-Service` | `ocr_results`, `image_metadata` |

### 6.2 Per-Service PostgreSQL Roles

Each service connects with its own role that has privileges only on its own schema:

```sql
CREATE ROLE catalog_svc LOGIN PASSWORD '...';
GRANT USAGE ON SCHEMA cigars TO catalog_svc;
GRANT ALL   ON ALL TABLES IN SCHEMA cigars TO catalog_svc;
-- repeat per service/schema
```

The scraper writes through the `catalog_svc` role (or a dedicated `scraper` role with INSERT/UPDATE on `cigars`). This prevents accidental cross-service writes even though everything shares one instance.

### 6.3 Prisma Multi-Schema

A single `CB-DB/prisma/schema.prisma`:

```prisma
generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["multiSchema"]
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
  schemas  = ["auth", "cigars", "humidors", "reviews", "ocr_cache"]
}

model Cigar {
  id     String  @id @default(dbgenerated("uuid_generate_v4()")) @db.Uuid
  name   String
  brand  String?
  rating Decimal? @db.Decimal(5, 2)
  // ...
  @@map("cigars")
  @@schema("cigars")
}
```

### 6.4 Migrations

- `prisma migrate deploy` runs from `CB-DB` via a manual GitHub Actions workflow only.
- **No service runs migrations at boot.**
- Migration history is committed to `CB-DB/prisma/migrations/`.
- The MySQL schema and one-off SQL in `CB-DB` are retired once Prisma/PostgreSQL is the source of truth.

### 6.5 Connection Pooling

- **PgBouncer** on `127.0.0.1:6432` in transaction mode.
- All services connect through PgBouncer, not directly to PostgreSQL — keeps total connections sane across the PM2 processes.

### 6.6 Backups

- cPanel nightly PostgreSQL dump (built-in).
- Weekly `pg_dump --format=custom` shipped off-box (Cloudflare R2 or S3).
- Restore drill quarterly.

### 6.7 Caching, Rate-Limiting & Queues (Redis)

- **One Redis instance** on the cPanel box, `127.0.0.1:6379`.
- Logical separation by key prefix:
  - `cache:cigars:*` — catalog search/result cache.
  - `rl:*` — rate limiter buckets.
  - `bull:ocr-queue:*` — OCR processing jobs (if async).

---

## 7. Cross-Cutting Concerns

### 7.1 Authentication

- **End-user JWTs** issued by `auth-svc`, RS256, 15-min access + 30-day refresh, stored in HTTP-only secure cookies (web) / secure storage (mobile).
- **Service-to-service JWTs** signed by the gateway, HS256, 60s TTL, claims `{svc, aud, exp}`, verified by every internal service. Shared `INTERNAL_JWT_SECRET` rotated quarterly.
- **No service trusts the network.** Even on localhost, every internal request must carry an internal JWT.

### 7.2 Authorization

- Roles: `USER`, `ADMIN`, `SUPER_ADMIN`.
- Per-route role checks live in each service, not just the gateway.

### 7.3 CORS

- Allowed origins (gateway only): `https://cigarbutler.com` (and the mobile app origin if applicable).
- Internal services reject browser origins entirely.

### 7.4 Rate Limiting

- Centralized at the gateway, backed by Redis.
- Default: 100 req/min per IP (unauth), 600 req/min per user (auth).
- Stricter buckets on `/register`, `/login`, `/password/reset` (5 req/min per IP).

### 7.5 Observability

- **Logs:** structured JSON via Pino; PM2 log rotation.
- **Tracing:** `x-request-id` injected at the gateway, propagated through every internal hop.
- **Health:** gateway aggregates each service's `/health` into a single response.

### 7.6 Secrets Management

- Secrets live in `/home/<cpaneluser>/env/<service>.env`, mode 600. **Never committed.**
- JWT signing keys and DB passwords are set per service; CI-time secrets via `gh secret set`.

### 7.7 Error Handling

- Shared error classes in `CB-Contracts`: `BadRequestError`, `UnauthorizedError`, `ForbiddenError`, `NotFoundError`, `ConflictError`, `RateLimitError`, `UpstreamError`, `InternalError`.
- Each service maps these to consistent HTTP status codes via a Hono middleware; the gateway translates internal errors into stable GraphQL/REST error codes.

---

## 8. Deployment

### 8.1 Frontend — Cloudflare Pages

- `CB-Frontend` is a Cloudflare Pages project connected to the repo; builds on push to `main`.
- Its only backend URL is `NEXT_PUBLIC_API_URL=https://api.cigarbutler.com`.

### 8.2 Backend + Database — WHM/cPanel

- PostgreSQL, PgBouncer, Redis, Node 20, and PM2 all run on the cPanel host.
- Deployments are **pulled by cPanel** (the shared host blocks inbound SSH):
  1. A GitHub App (`CB-Deploy-Bot`) with `contents:read` on the `CB-*` repos.
  2. A helper script on the box mints a short-lived installation token.
  3. `git pull` runs on the box over HTTPS; PM2 reloads the affected service.

Layout on the cPanel host:

```
/home/cigarbutler/
├─ apps/
│  ├─ CB-Gateway/
│  ├─ CB-Auth-Service/
│  ├─ CB-Catalog-Service/
│  ├─ CB-Humidor-Service/
│  ├─ CB-Review-Service/
│  ├─ CB-OCR-Service/
│  ├─ CB-Website_Scrapper/      # invoked by cron, not PM2
│  └─ ecosystem.config.js       # PM2 process map
├─ env/                         # mode 600, never in git
│  ├─ gateway.env
│  ├─ auth.env
│  └─ ...
└─ bin/
   ├─ cb-token.sh               # mints an installation token
   └─ cb-deploy.sh              # pulls one repo + reloads its PM2 process
```

- Apache/LiteSpeed reverse-proxies `api.cigarbutler.com` → `127.0.0.1:5001` only.
- All other ports firewalled to localhost (CSF / iptables). TLS via AutoSSL.
- The scraper is scheduled with cPanel **cron** (e.g. nightly).

### 8.3 CI — Reusable Workflows

GitHub Actions runs **lint + test + build only**. Deploys are not in CI.

```yaml
name: CI
on: [push, pull_request]
jobs:
  ci:
    uses: Zanderesque/CB-.github/.github/workflows/node-cpanel.yml@main
    with:
      node_version: "20"
      run_tests: true
    secrets: inherit
```

- `CB-.github` must be **public** so private service repos can consume the reusable workflow on the Free plan.

### 8.4 Database Migrations

- `CB-DB` is the only repo that owns the Prisma schema.
- A manual workflow runs `prisma migrate deploy` against staging or production.
- Service deploys assume the schema is already in the right state. **Never** auto-migrate from a service's startup.

### 8.5 Release Order for a Schema-Affecting Change

1. PR `CB-Contracts` (if API surface changes), version-bump, publish.
2. PR `CB-DB` with the new migration. Run the migration workflow against staging, verify, then production.
3. PR each affected service to consume the new contracts version, lowest-level first (`CB-Auth-Service`/`CB-Catalog-Service`), then `CB-Gateway` last.
4. PR the frontend. Cloudflare Pages deploys automatically.

---

## 9. Migration Plan (from current state)

Ordered lowest-risk → highest-risk. Each step is independently shippable. The current working tree lives under `/Users/zanderbolyanatz/Documents/Cigar Butler/`, where each folder is a separate git repo on `github.com/Zanderesque`.

| # | Step | Status | Why | Risk |
|---|---|---|---|---|
| 1 | **Push all repos to GitHub** (`CB-.github`, `CB-Frontend`, `CB-Gateway`, `CB-DB`, `CB-Website_Scrapper`) | ✅ Done | Foundation | Low |
| 2 | **Provision the cPanel box:** PostgreSQL + PgBouncer + Redis + Node 20 + PM2 | 🔲 Pending | Target runtime | Medium |
| 3 | **Convert `CB-DB` to Prisma multi-schema for PostgreSQL**; port the MySQL schema | 🔲 Pending | Single source of truth | Medium |
| 4 | **Import the 8,717-cigar catalog** from MySQL/CSV into the Postgres `cigars` schema | 🔲 Pending | Preserve data | Medium |
| 5 | **Create `CB-Contracts`** (zod schemas, JWT helpers, error classes, types); publish | 🔲 Pending | Shared types | Low |
| 6 | **Set up `CB-Deploy-Bot` GitHub App + cPanel pull-deploy** | 🔲 Pending | Foundation | Low |
| 7 | **Re-home `CB-Gateway`** from Cloudflare Workers → cPanel (Hono + PM2, port 5001); Apache proxy `api.cigarbutler.com` | 🔲 Pending | Public ingress on target | High |
| 8 | **Scaffold `CB-Auth-Service`** — registration, login, JWT issuance, preferences | 🔲 Pending | Accounts + biggest correctness risk | High |
| 9 | **Scaffold `CB-Catalog-Service`** — search/filter over Postgres (tsvector + pg_trgm) | 🔲 Pending | Core read path | Medium |
| 10 | **Point `CB-Website_Scrapper` at Postgres** and schedule it via cPanel cron | 🔲 Pending | Keep catalog fresh | Medium |
| 11 | **Scaffold `CB-Humidor-Service`** — humidors, owned cigars, smoking history | 🔲 Pending | "Track their cigars" | Medium |
| 12 | **Scaffold `CB-Review-Service`** — reviews, ratings, comments, favorites | 🔲 Pending | Community | Medium |
| 13 | **Scaffold `CB-OCR-Service`** — band/shape/color recognition + catalog match | 🔲 Pending | OCR backend | Medium |
| 14 | **Build `CB-Mobile`** OCR app on the now-stable gateway APIs | 🔲 Pending | New surface | Medium |
| 15 | **Decommission MySQL** once Postgres is validated; keep a backup 30 days | 🔲 Pending | Cleanup | Medium |

---

## 10. Open Questions

1. **Service-to-service comms (decided):** REST-over-HTTPS on localhost with 60s internal JWTs. (Cloudflare Service Bindings don't apply since the API is on cPanel.)
2. **OCR app framework** for `CB-Mobile` — React Native/Expo, Flutter, or a PWA wrapper? On-device OCR vs. upload-and-process server-side?
3. **Image storage** for OCR uploads — Cloudflare R2 (off-box, signed URLs) or cPanel local disk?
4. **PgBouncer mode** with Prisma — transaction mode (recommended) plus `pgbouncer=true` in the connection string; confirm no use of session-level features.
5. **Custom domain** — register `cigarbutler.com` / `api.cigarbutler.com` and point Apache + Cloudflare accordingly (currently `*.workers.dev`).
6. **Move to a GitHub org** (`Cigar-Butler`) — when, and update all remotes + reusable-workflow references.

---

## 11. Glossary

- **Gateway** — the single public-facing service; everything ingresses through it.
- **Internal JWT** — short-lived service-to-service token, distinct from end-user JWTs.
- **Schema (PostgreSQL)** — namespace within a database; each service owns one.
- **PgBouncer** — connection pooler in front of PostgreSQL.
- **Humidor** — a user's personal cigar collection/inventory.
- **OCR** — optical character recognition used to identify a cigar from a photo of its band.

---

*This document is intentionally opinionated. Deviating from these patterns requires updating this file in the same PR that introduces the deviation.*
