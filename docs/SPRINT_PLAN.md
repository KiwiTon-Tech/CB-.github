# Cigar Butler — Sprint Plan

**Status:** Draft (v1.0)
**Last updated:** 2026-06-08
**Owner:** Zander Bolyanatz
**Audience:** Backend/full-stack developer
**Companion doc:** [`ARCHITECTURE.md`](./ARCHITECTURE.md)

> **Historical plan.** This is the June 2026 plan. Production ended up on a Cloudflare Worker Gateway with token-protected `*-api.mycigarbutler.com` services, PostgreSQL on 5432 and no PM2, PgBouncer or Redis. [`ARCHITECTURE.md`](./ARCHITECTURE.md) describes what runs today and wins where the two differ.

This document turns the migration plan in `ARCHITECTURE.md` §9 into executable sprints. It assumes **one developer working ~2-week sprints**. Adjust scope per sprint to your actual velocity — the **dependency order matters more than the calendar**.

---

## 0. How to Read This Document

- **Sprint** — a 2-week block with a single theme and a shippable outcome.
- **Story** — a unit of work with acceptance criteria. Sized in points (Fibonacci: 1, 2, 3, 5, 8, 13).
- **DoD (Definition of Done)** applies to *every* story unless noted otherwise (see §1).
- **Blocked by** — must be complete before this story starts.
- **Status legend:** 🔲 Not started · 🟡 In progress · ✅ Done

### Architecture recap (target)

```
CB-Frontend (Cloudflare Pages)  ──►  CB-Gateway :5001 (cPanel, public)
                                        │
        ┌───────────────┬───────────────┼───────────────┬───────────────┐
        ▼               ▼               ▼               ▼               ▼
   auth :5010     catalog :5020   humidor :5030    review :5040     ocr :5050
        └───────────────┴──────► PgBouncer :6432 ─► PostgreSQL ◄── CB-Website_Scrapper (cron)
                                        Redis :6379
```

---

## 1. Global Definition of Done (DoD)

Every story is "done" only when **all** of the following hold:

- Code merged to `main` via PR with at least one review (self-review acceptable for solo, but PR must exist).
- Lint passes (`npm run lint`) and type-check passes where applicable.
- Unit tests written for new logic; **CI green** (lint + test + build).
- `GET /health` still returns `{status:"ok"}` for any touched service.
- No secrets committed; new env vars documented in the service `README.md` and `.env.example`.
- Endpoints validated with **zod** (schemas from `CB-Contracts`).
- Errors use the shared error classes and map to correct HTTP status codes.
- Structured logging (Pino) added for new request paths, with `x-request-id` propagated.
- Relevant docs updated (`ARCHITECTURE.md` if a pattern changes, service `README.md` otherwise).

---

## 2. Tech Baseline (apply to all Node services)

| Concern | Choice |
|---|---|
| Runtime | Node.js 20 LTS, ESM |
| HTTP | Hono (`@hono/node-server`) |
| Validation | Zod (from `CB-Contracts`) |
| ORM | Prisma (client generated from `CB-DB`) |
| DB | PostgreSQL via PgBouncer (`:6432`, transaction mode, `pgbouncer=true`) |
| Cache/Queues | Redis (`:6379`) |
| Logging | Pino → stdout (JSON) |
| Process mgr | PM2 (cPanel) |
| Auth (end-user) | RS256 JWT, 15-min access + 30-day refresh |
| Auth (internal) | HS256 JWT, 60s TTL, `{svc, aud, exp}` |

---

## 3. Sprint Overview

| Sprint | Theme | Outcome | Maps to ARCH §9 |
|---|---|---|---|
| **0** | Foundations & cPanel provisioning | Server ready: Postgres, PgBouncer, Redis, Node, PM2, deploy bot | Steps 2, 6 |
| **1** | Data layer on PostgreSQL | Prisma multi-schema + 8,717 cigars imported | Steps 3, 4 |
| **2** | Shared contracts + Gateway re-home | `CB-Contracts` published; Gateway on cPanel | Steps 5, 7 |
| **3** | Auth service | Accounts, JWT, preferences live behind gateway | Step 8 |
| **4** | Catalog service + scraper cutover | Search/filter API on Postgres; scraper on cron | Steps 9, 10 |
| **5** | Humidor service | Users track owned cigars, purchases, smoking log | Step 11 |
| **6** | Review service | Reviews, ratings, comments, favorites | Step 12 |
| **7** | OCR service | Identify cigar from image, match to catalog | Step 13 |
| **8** | Mobile app + MySQL decommission | `CB-Mobile` OCR app; legacy DB retired | Steps 14, 15 |

---

## Sprint 0 — Foundations & cPanel Provisioning

**Goal:** A reproducible cPanel environment and a working pull-deploy pipeline, so every later sprint can ship.

### Stories

**S0.1 — Provision PostgreSQL + PgBouncer (5 pts)** 🔲
- Install PostgreSQL 16 on the cPanel host; create database `cigar_butler`.
- Install PgBouncer on `127.0.0.1:6432`, transaction mode.
- Create the per-service roles (`auth_svc`, `catalog_svc`, `humidor_svc`, `review_svc`, `ocr_svc`) with schema-scoped grants.
- **Acceptance:** `psql` connects through PgBouncer as each role; each role can only see its own schema.

**S0.2 — Provision Redis (2 pts)** 🔲
- Install Redis on `127.0.0.1:6379`, firewalled to localhost.
- **Acceptance:** `redis-cli ping` returns `PONG`; not reachable externally.

**S0.3 — Node 20 + PM2 + ecosystem file (3 pts)** 🔲
- Install Node 20 LTS and PM2; create `/home/cigarbutler/apps/ecosystem.config.js` with placeholders for all six services.
- **Acceptance:** `pm2 list` runs; a hello-world Hono app starts under PM2 and survives reboot (`pm2 startup` + `pm2 save`).

**S0.4 — Apache reverse proxy + TLS (3 pts)** 🔲
- Configure Apache/LiteSpeed to proxy `api.cigarbutler.com` → `127.0.0.1:5001`.
- Enable AutoSSL; firewall all other service ports to localhost (CSF/iptables).
- **Acceptance:** `https://api.cigarbutler.com/health` reaches a localhost test app; ports 5010–5050 are not externally reachable.

**S0.5 — `CB-Deploy-Bot` GitHub App + pull-deploy scripts (5 pts)** 🔲
- Create GitHub App with `contents:read` on `CB-*` repos.
- Write `bin/cb-token.sh` (mint installation token) and `bin/cb-deploy.sh` (pull one repo + `pm2 reload`).
- **Acceptance:** running `cb-deploy.sh CB-Gateway` pulls latest `main` and reloads the PM2 process with zero manual token handling.

**S0.6 — Secrets layout (2 pts)** 🔲
- Create `/home/cigarbutler/env/*.env` (mode 600) for each service; document required keys in each repo's `.env.example`.
- **Acceptance:** no secret is present in any git repo; `.gitignore` enforces it.

**Sprint 0 deliverable:** A documented runbook in `docs/CPANEL_DEPLOYMENT.md` and a server that can host and reload services.

---

## Sprint 1 — Data Layer on PostgreSQL

**Goal:** PostgreSQL is the source of truth with the full catalog imported. **Blocked by:** Sprint 0.

### Stories

**S1.1 — Prisma multi-schema in `CB-DB` (5 pts)** 🔲
- Convert `CB-DB` to a Prisma `schema.prisma` with `multiSchema` and schemas `auth, cigars, humidors, reviews, ocr_cache`.
- Define models for the `cigars` schema first (see ARCH §5.3).
- **Acceptance:** `prisma migrate dev` creates all tables; `prisma generate` produces a client.

**S1.2 — Migration workflow (3 pts)** 🔲
- Add a manual GitHub Actions workflow in `CB-DB` that runs `prisma migrate deploy` against staging/prod (env-selected).
- **Acceptance:** `gh workflow run migrate.yml` applies migrations to the cPanel Postgres via a CI-held connection string.

**S1.3 — Search indexes (3 pts)** 🔲
- Enable `pg_trgm`; add a generated `tsvector` column + GIN index on `cigars`; add trigram indexes on `name`/`brand`.
- **Acceptance:** `EXPLAIN ANALYZE` shows index usage for a full-text query; query < 50 ms on the full dataset.

**S1.4 — Catalog import script (5 pts)** 🔲
- Port the existing import script to write the **8,717 cigars** from `Master Cigar list.csv` (and/or MySQL) into the Postgres `cigars` schema.
- Parse multi-country fields into arrays; normalize price/currency.
- **Acceptance:** row count matches source; spot-check 10 records for fidelity; re-running is idempotent (upsert).

**S1.5 — Data validation report (2 pts)** 🔲
- Script that reports null rates, distinct brands/countries, rating distribution.
- **Acceptance:** report committed to `CB-DB/docs/`; no unexpected nulls in required columns.

**Sprint 1 deliverable:** `cigars` schema populated and searchable in Postgres; migration pipeline working.

---

## Sprint 2 — Shared Contracts + Gateway Re-home

**Goal:** Publish shared types and move the public API off Cloudflare Workers onto cPanel. **Blocked by:** Sprint 1.

### Stories

**S2.1 — Scaffold & publish `CB-Contracts` (5 pts)** 🔲
- Create the package `@cigar-butler/contracts`: zod schemas (cigar, search filters, auth inputs), error classes, JWT helpers (sign/verify RS256 + HS256), shared TS types.
- Publish to GitHub Packages; set up semver.
- **Acceptance:** another repo can `npm install @cigar-butler/contracts` and import a zod schema + an error class.

**S2.2 — Re-home `CB-Gateway` to cPanel (8 pts)** 🔲 **(High risk)**
- Adapt the gateway to run as a Hono + `@hono/node-server` app under PM2 on port 5001 (replacing the Workers entrypoint).
- Keep REST proxying + GraphQL stitching; wire CORS for `cigarbutler.com`.
- **Acceptance:** `https://api.cigarbutler.com/health` served from cPanel; existing frontend calls succeed against the new host.

**S2.3 — Rate limiting via Redis (3 pts)** 🔲
- Implement per-IP and per-user fixed-window limiter at the gateway (`rl:*` keys).
- **Acceptance:** exceeding the limit returns `429` with a `RateLimitError` body; `/login` bucket is stricter.

**S2.4 — Internal JWT minting + request-id (3 pts)** 🔲
- Gateway mints 60s HS256 internal JWTs for downstream calls; injects/propagates `x-request-id`.
- **Acceptance:** a downstream test endpoint rejects requests without a valid internal JWT.

**S2.5 — Aggregated `/health` (2 pts)** 🔲
- Gateway polls each registered service `/health` and returns a combined status.
- **Acceptance:** combined response reflects a deliberately-downed service as `degraded`.

**Sprint 2 deliverable:** Public API live on cPanel with rate limiting, internal-JWT plumbing, and shared contracts available.

---

## Sprint 3 — Auth Service (accounts, JWT, preferences)

**Goal:** Users can register, log in, and store preferences. **Blocked by:** Sprint 2. **Highest correctness priority.**

### Stories

**S3.1 — `auth` schema + models (3 pts)** 🔲
- Models: `users`, `sessions`, `oauth_tokens`, `password_resets`, `user_profiles`, `user_preferences`.
- **Acceptance:** migration applied; FK constraints + indexes in place.

**S3.2 — Registration & login (5 pts)** 🔲
- `POST /register` (bcrypt 12 rounds), `POST /login`, issue RS256 access (15m) + refresh (30d).
- **Acceptance:** duplicate email → `409`; bad credentials → `401`; success returns tokens + user.

**S3.3 — Refresh, logout, sessions (3 pts)** 🔲
- `POST /refresh`, `POST /logout`; persist + revoke sessions; max 5 active sessions/user.
- **Acceptance:** revoked refresh token → `401`; logout invalidates the session row.

**S3.4 — Password reset (3 pts)** 🔲
- `POST /password/reset/request` + `/confirm` with hashed, expiring tokens.
- **Acceptance:** used/expired token → `400`; reset invalidates existing sessions.

**S3.5 — Profile & preferences (3 pts)** 🔲
- `GET /me`, `PUT /me`, `PUT /me/preferences` (favorite strengths, wrappers, price range, notifications).
- **Acceptance:** preferences persist and round-trip through the gateway.

**S3.6 — Internal verify + user lookup (2 pts)** 🔲
- `GET /internal/verify`, `GET /internal/users/:id` (internal JWT required).
- **Acceptance:** gateway uses `/internal/verify` to validate end-user JWTs.

**S3.7 — Frontend auth wiring (5 pts)** 🔲
- Connect `CB-Frontend` login/signup pages to the gateway; store JWTs in HTTP-only cookies.
- **Acceptance:** full register → login → see `/me` → logout flow works in the browser.

**Sprint 3 deliverable:** End-to-end authentication with persisted preferences.

---

## Sprint 4 — Catalog Service + Scraper Cutover

**Goal:** A fast search/browse API over the imported catalog, kept fresh by the scraper. **Blocked by:** Sprint 1 (data), Sprint 2 (gateway).

### Stories

**S4.1 — Catalog read API (5 pts)** 🔲
- `GET /cigars`, `GET /cigars/:id`, reference-data routes (`/brands`, `/countries`, `/shapes`, `/strengths`).
- **Acceptance:** pagination works; 404 for unknown id.

**S4.2 — Search & filter (8 pts)** 🔲
- `GET /cigars/search` with full-text (tsvector), fuzzy (pg_trgm), and filters (brand, country, strength, rating range, price range, flavors); sorting + pagination.
- **Acceptance:** representative queries return correct results < 100 ms; filters compose correctly.

**S4.3 — Redis result cache + invalidation (3 pts)** 🔲
- L1 cache search results (`cache:cigars:*`, 5–15 min); `POST /internal/cache/invalidate`.
- **Acceptance:** cache hit avoids a DB query (verified via logs); invalidation clears keys.

**S4.4 — Scraper → Postgres (5 pts)** 🔲
- Repoint `CB-Website_Scrapper` to write into the Postgres `cigars` schema; call cache invalidation after a run.
- **Acceptance:** a dry run inserts/updates rows and triggers invalidation.

**S4.5 — Scraper cron on cPanel (2 pts)** 🔲
- Schedule the scraper via cPanel cron (nightly); log output to a rotating file.
- **Acceptance:** cron entry exists; a scheduled run completes and is logged.

**S4.6 — `/internal/cigars/:id/rating` hook (2 pts)** 🔲
- Endpoint for `review-svc` to update a cigar's aggregate rating.
- **Acceptance:** posting an aggregate updates the cigar row.

**Sprint 4 deliverable:** Public catalog search live and self-refreshing via cron.

---

## Sprint 5 — Humidor Service (track owned cigars)

**Goal:** Users manage personal collections, purchases, and smoking logs. **Blocked by:** Sprint 3 (auth), Sprint 4 (catalog metadata).

### Stories

**S5.1 — `humidors` schema + models (3 pts)** 🔲 — `humidors`, `humidor_cigars`, `purchases`, `smoking_history`.
**S5.2 — Humidor CRUD (5 pts)** 🔲 — create/list/update/delete; enforce ownership via JWT `sub`.
**S5.3 — Add/remove cigars (5 pts)** 🔲 — `POST/PUT/DELETE /humidors/:id/cigars`; enrich via `catalog-svc` `/internal/cigars/:id`.
**S5.4 — Purchases & smoking history (3 pts)** 🔲 — log purchases and smokes; decrement quantity on smoke.
**S5.5 — Stats endpoint (3 pts)** 🔲 — `GET /humidors/:id/stats` (count, total value, capacity used).
**S5.6 — Frontend humidor UI (5 pts)** 🔲 — dashboard pages to manage a humidor.

**Acceptance (sprint):** a logged-in user adds a catalog cigar to a humidor, logs a smoke, and sees updated stats.

**Sprint 5 deliverable:** Working personal collections tied to real users and catalog data.

---

## Sprint 6 — Review Service (reviews, ratings, community)

**Goal:** Users review and rate cigars; aggregates flow back to the catalog. **Blocked by:** Sprint 3, Sprint 4.

### Stories

**S6.1 — `reviews` schema + models (3 pts)** 🔲 — `reviews`, `ratings`, `comments`, `follows`, `favorites`.
**S6.2 — Review CRUD + one-per-user rule (5 pts)** 🔲 — unique `(user, cigar)`; status `published/flagged/removed`.
**S6.3 — Rating aggregation → catalog (3 pts)** 🔲 — recompute average; call `catalog-svc` rating hook.
**S6.4 — Comments (3 pts)** 🔲 — threaded comments on reviews.
**S6.5 — Follows & favorites (3 pts)** 🔲 — follow users; favorite cigars.
**S6.6 — Frontend reviews UI (5 pts)** 🔲 — review form + list on cigar detail page.

**Acceptance (sprint):** posting a review updates the cigar's average rating shown in catalog results.

**Sprint 6 deliverable:** Community review/rating loop closed end-to-end.

---

## Sprint 7 — OCR Service (identify cigar from image)

**Goal:** Identify a cigar from a band photo and match it to the catalog. **Blocked by:** Sprint 4 (catalog match).

### Stories

**S7.1 — `ocr_cache` schema + image storage decision (3 pts)** 🔲 — `ocr_results`, `image_metadata`; finalize R2 vs cPanel disk (ARCH §10).
**S7.2 — Image upload + validation (3 pts)** 🔲 — accept JPEG/PNG/WebP ≤ 10 MB; store + record metadata.
**S7.3 — OCR pipeline (8 pts)** 🔲 — band text extraction, wrapper color, shape classification; confidence scoring.
**S7.4 — Catalog matching (5 pts)** 🔲 — query `catalog-svc` with extracted features; return ranked matches.
**S7.5 — Result caching (2 pts)** 🔲 — cache by image hash (30-day TTL).
**S7.6 — Frontend scanner wiring (3 pts)** 🔲 — connect the existing scanner UI to the OCR endpoint.

**Acceptance (sprint):** uploading a band photo returns plausible catalog matches with confidence scores.

**Sprint 7 deliverable:** Working OCR identification in the web app.

---

## Sprint 8 — Mobile App + MySQL Decommission

**Goal:** Ship the dedicated OCR app and retire the legacy database. **Blocked by:** Sprint 7 (OCR API), all prior sprints stable.

### Stories

**S8.1 — Mobile framework decision (2 pts)** 🔲 — React Native/Expo vs Flutter vs PWA (ARCH §10); record in a short ADR.
**S8.2 — `CB-Mobile` scaffold + auth (5 pts)** 🔲 — app shell, login against the gateway, secure token storage.
**S8.3 — Camera + OCR flow (8 pts)** 🔲 — capture → upload → show matches; add to humidor.
**S8.4 — Catalog browse/search on mobile (5 pts)** 🔲 — reuse gateway search.
**S8.5 — MySQL parity check (3 pts)** 🔲 — confirm Postgres has full parity; 30-day backup taken.
**S8.6 — Decommission MySQL (2 pts)** 🔲 — remove SSH-tunnel code paths; archive the old DB.

**Sprint 8 deliverable:** Mobile OCR app in testing; Postgres is the sole datastore.

---

## 4. Cross-Sprint Tracking

### Dependency graph (critical path)

```
S0 ─► S1 ─► S2 ─► S3 ─► S5
              │     └──► S6
              └──► S4 ─► S7 ─► S8
```

### Risk register

| Risk | Sprint | Mitigation |
|---|---|---|
| Gateway re-home breaks live frontend | 2 | Keep the Worker live until cPanel `/health` + smoke tests pass; cut over via DNS only after verification |
| Catalog data fidelity loss on import | 1 | Idempotent upserts + validation report (S1.5) + 10-record spot check |
| Auth correctness/security bugs | 3 | Strict zod inputs, bcrypt 12, session revocation tests, rate-limited auth routes |
| OCR accuracy too low to be useful | 7 | Ship confidence scores + manual "pick the right match" UX; iterate on patterns |
| Single cPanel box = single point of failure | all | Nightly + weekly off-box backups (R2/S3); documented restore drill |

### Estimation summary (rough)

| Sprint | Points |
|---|---|
| 0 | 20 |
| 1 | 18 |
| 2 | 21 |
| 3 | 24 |
| 4 | 25 |
| 5 | 24 |
| 6 | 22 |
| 7 | 24 |
| 8 | 25 |

> Points are relative effort, not hours. Re-baseline after Sprint 1 once real velocity is known.

---

## 5. Ceremonies (lightweight, solo-friendly)

- **Sprint planning** (30 min): pull stories to the top of the sprint, confirm acceptance criteria.
- **Daily note** (5 min): one line on yesterday/today/blockers in `progress.txt`.
- **Sprint review** (30 min): demo the deliverable against its acceptance criteria.
- **Retro** (15 min): keep/stop/start; update estimates and this doc.

---

## 6. Open Decisions Needed Before / During Sprints

| Decision | Needed by | Source |
|---|---|---|
| OCR app framework | Sprint 8 (ideally 7) | ARCH §10.2 |
| OCR image storage (R2 vs disk) | Sprint 7 | ARCH §10.3 |
| Custom domain registration | Sprint 2 | ARCH §10.5 |
| Move to a GitHub org | Anytime | ARCH §10.6 |

---

*This plan is derived from `ARCHITECTURE.md`. If scope or sequencing changes, update both documents in the same PR.*
