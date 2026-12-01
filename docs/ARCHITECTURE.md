# Cigar Butler Platform Architecture

**Status:** Live (v1)
**Last updated:** 2026-12-01
**Owner:** Zander Bolyanatz

This is the single source of truth for how Cigar Butler runs in production. A deviation from these patterns needs an update to this file in the same PR.

---

## 1. Goals and Non-Goals

### Goals

- Let cigar enthusiasts **create an account**, **identify a cigar from a photo of its band**, and **keep it in a humidor** that stays in sync between the website and the iOS app.
- Keep each backend capability (auth, catalog, humidor, OCR) in a small single-purpose service that owns its own PostgreSQL schema.
- Keep CORS, end-user token checks and rate limiting in one public **API Gateway**.
- Stay cheap to run: Cloudflare (Pages + one Worker) in front, one cPanel host behind.

### Non-Goals (v1)

- No social sign-in. v1 is **email + password only**; Google and Apple come later.
- No containers or Kubernetes. No multi-region.
- No Redis or PgBouncer yet (see §9).

---

## 2. Topology

```
  browser ──► CB-Frontend (Cloudflare Pages)       CB-Mobile (Expo iOS app)
               mycigarbutler.com                          │
                     │                                    │
                     └──────── HTTPS api.mycigarbutler.com ┘
                                      │
                     ┌────────────────▼─────────────────┐
                     │ CB-Gateway (Cloudflare Worker)    │
                     │ CORS · JWT verify · rate limit    │
                     │ adds a per-service x-*-token      │
                     └──┬──────────┬──────────┬────────┬─┘
                        │ HTTPS    │          │        │
     auth-api.          ▼ catalog-api.  humidor-api.  ocr-api.   (mycigarbutler.com,
     ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌────────────┐  DNS-only → cPanel host)
     │ CB-Auth      │ │ CB-Catalog   │ │ CB-Humidor   │ │ CB-OCR     │
     │ Service      │ │ Service      │ │ Service      │ │ Service    │
     └──────┬───────┘ └──────┬───────┘ └──────┬───────┘ └─────┬──────┘
            └────────────────┴───────┬────────┴───────────────┘
                                     ▼
                  PostgreSQL 127.0.0.1:5432, database cigar_butler
                  schemas: auth · cigars · humidors · (reviews, ocr_cache reserved)
                                     ▲
                          CB-Website_Scrapper (Python, run on the host)
```

**Public clients only call `api.mycigarbutler.com`.** The Gateway is a Cloudflare Worker, and a Worker can't reach a server's localhost. So each service has its own `*-api.mycigarbutler.com` hostname on the cPanel host, and **every service rejects requests without its shared token** (`x-auth-token`, `x-catalog-token`, `x-humidor-token`, `x-ocr-token`). The tokens are Worker secrets, so only the Gateway can call the services. Clients must never call a `*-api` hostname directly.

---

## 3. Repositories

All repos live in the [`KiwiTon-Tech`](https://github.com/KiwiTon-Tech) GitHub org.

| Repo | What it is | Runs on | Public hostname |
|---|---|---|---|
| `CB-Frontend` | Next.js static export | Cloudflare Pages | `mycigarbutler.com` |
| `CB-Mobile` | Expo (React Native) iOS app: scan band → match → humidor | App Store / TestFlight | — |
| `CB-Gateway` | Cloudflare Worker, the only public API | Cloudflare Workers (`cigar-butler-api-production`) | `api.mycigarbutler.com` |
| `CB-Auth-Service` | Hono + TypeScript, accounts and tokens | cPanel, Node.js Selector app | `auth-api.mycigarbutler.com` |
| `CB-Catalog-Service` | Express, catalog search and cigar images | cPanel, systemd | `catalog-api.mycigarbutler.com` |
| `CB-Humidor-Service` | Hono + TypeScript, per-user humidors | cPanel, Node.js Selector app | `humidor-api.mycigarbutler.com` |
| `CB-OCR-Service` | Hono + TypeScript, band OCR + catalog match | cPanel, Node.js Selector app | `ocr-api.mycigarbutler.com` |
| `CB-DB` | Prisma schema, SQL grants, import scripts, deploy helper | run by hand on the host | — |
| `CB-Website_Scrapper` | Python scrapers (Neptune, Cigar Aficionado) and images | run by hand on the host | — |
| `CB-.github` | These docs | — | — |

`CB-Review-Service` and a shared `CB-Contracts` package are not built yet.

### Cross-repo rules

- Apps (`CB-Frontend`, `CB-Mobile`) talk only to `CB-Gateway`.
- Services never import each other's source and never write another service's schema.
- `CB-DB` is the only repo that owns the schema and migrations. No service migrates at startup.

---

## 4. Clients

| Client | URL | Notes |
|---|---|---|
| `CB-Frontend` | `https://mycigarbutler.com` | Static export on Cloudflare Pages (Free plan: keep the build under 20,000 files). One static page per catalog cigar at `/cigars/<slug>`. |
| `CB-Mobile` | iOS | Photographs a band, uploads it to `/ocr`, shows catalog matches, saves to a humidor. Today the humidor is on the device; sync uses `POST /api/humidors/import` after sign-in. |

Both use `https://api.mycigarbutler.com` and nothing else.

Brand: midnight navy `#101426`, electric cyan `#00D9F5`, ultraviolet `#8155FF`, warm ivory `#F5F1E9`. Tagline: *Every Cigar Has a Story. Keep Yours.*

---

## 5. Services

### 5.1 `CB-Gateway` (Cloudflare Worker)

| Route | Goes to | Auth |
|---|---|---|
| `GET /api/health`, `/api/health/ready`, `/api/health/live` | Gateway itself | none |
| `GET /api/cigars`, `/api/cigars/*` | catalog | none |
| `/ocr`, `/ocr/*` | OCR | none |
| `/auth/*` | auth | rate limited on login, register, refresh and password routes (10 per IP per minute, Cloudflare rate-limit binding) |
| `/api/humidors`, `/api/humidors/*` | humidor | `Authorization: Bearer <access token>`, verified with the auth service's JWKS |

- CORS: only listed origins (`https://mycigarbutler.com`, `https://www.mycigarbutler.com`, localhost for development) get credentialed CORS.
- Settings: `*_SERVICE_URL` are plain vars in `wrangler.toml`; `*_INTERNAL_TOKEN` are Worker secrets.
- Deploy: `.github/workflows/deploy.yml` runs `wrangler deploy --env production` on push to `main`. It needs the `CLOUDFLARE_API_TOKEN` repo secret.
- The Gateway never connects to PostgreSQL.

### 5.2 `CB-Auth-Service` (port 5010)

- Owns schema **`auth`**: users, refresh tokens, password resets.
- Email + password only. Passwords are hashed with scrypt.
- Access tokens are RS256 JWTs (15 minutes, issuer `cigar-butler-auth`, audience `cigar-butler-api`). Refresh tokens last 30 days and rotate on every use.
- Publishes its public key at `/.well-known/jwks.json` for the Gateway.
- Password-reset email goes through `@kiwiton-tech/email-sdk` (not wired yet).

### 5.3 `CB-Catalog-Service` (port 5020)

- Owns schema **`cigars`**: the catalog of about 6,300 cigars.
- `GET /api/cigars` (paginated; use `sort=name&order=asc` for stable pages) and `GET /api/cigars/search?q=`.
- Serves cigar photos from `/home/mycigarbutler/apps/cigar-images` at `/images/cigars/<slug>.jpg` and returns absolute `imageUrl`s built from `CIGAR_IMAGE_BASE_URL`. There is no R2 bucket.

### 5.4 `CB-Humidor-Service` (port 5030)

- Owns schema **`humidors`**: humidors and the cigars in them, per user.
- CRUD under `/api/humidors`, plus a retry-safe `POST /api/humidors/import` for uploading a device's local humidor.
- Trusts the `x-user-id` header the Gateway sets after verifying the access token (the Gateway strips any client-supplied copy).

### 5.5 `CB-OCR-Service`

- Accepts a band photo (at least 800×600), extracts text, and matches it against the catalog.

### 5.6 `CB-Website_Scrapper`

- Python scrapers that refresh catalog data and download band photos.
- Originals go to `apps/CB-Website_Scrapper/data/images/originals`; resized web images go to `apps/cigar-images` (`NEP_IMAGE_OUTPUT_DIR`, `NEP_ORIGINAL_OUTPUT_DIR`).

---

## 6. Data

- **PostgreSQL** on the cPanel host at `127.0.0.1:5432`, database **`cigar_butler`**. Prisma schema in `CB-DB/prisma/schema.prisma`.
- **One role per service**, with access only to its own schema (`CB-DB/postgres/10_app_grants.sql`):

| Schema | Owner service | Role |
|---|---|---|
| `cigars` | CB-Catalog-Service | `catalog_svc` (read), `scraper` (writes) |
| `auth` | CB-Auth-Service | `cb_auth_svc` |
| `humidors` | CB-Humidor-Service | `humidor_svc` |

- `auth_svc` belongs to the **KiwiTon** platform on the same server. Cigar Butler must not use, alter or reset it.
- Roles use SCRAM passwords, because the host's `pg_hba.conf` requires `scram-sha-256` for TCP logins.
- Migrations run by hand from `CB-DB` (`prisma migrate deploy`) before the services that need them are deployed.

---

## 7. Security

- **End users:** RS256 access token plus rotating refresh token, both from `CB-Auth-Service`. Planned client storage: web keeps the refresh token in an HTTP-only cookie, mobile in the iOS Keychain.
- **Gateway → service:** a static random token per service (`INTERNAL_TOKEN` in the service's `.env`, matching `*_INTERNAL_TOKEN` in the Worker), compared in constant time. Rotate by changing both together.
- **Secrets:** each service's `.env` sits in its app folder, mode 600, owned by `mycigarbutler`, and is never committed. Worker secrets are set with `wrangler secret put`.
- **Errors:** services never return stack traces or SQL to clients.

---

## 8. Deployment

See [`CPANEL_DEPLOYMENT.md`](./CPANEL_DEPLOYMENT.md) for commands.

| Part | Where | How it ships |
|---|---|---|
| Frontend | Cloudflare Pages | Builds on push to `main` |
| Gateway | Cloudflare Worker | GitHub Actions on push to `main` (or `wrangler deploy --env production`) |
| Auth, Humidor, OCR | cPanel Node.js Selector (Passenger) apps on `*-api` subdomains | Pull on the host, build, `cloudlinux-selector restart` |
| Catalog | cPanel, systemd unit | Pull on the host, `systemctl restart` |
| Database | PostgreSQL on the cPanel host | Migrations from `CB-DB`, run by hand |

- The host pulls code with `CB-DB/scripts/gh-app-git.sh` (a GitHub App token, no stored credentials).
- DNS is on Cloudflare. The `*-api` records point at the cPanel host as **DNS only** (grey cloud); AutoSSL issues their certificates.

---

## 9. Status and Next Steps

| Area | Status |
|---|---|
| Catalog search, cigar pages, photos | ✅ Live |
| OCR band scan (web and iOS) | ✅ Live |
| iOS scanner MVP with on-device humidor | ✅ Built |
| Auth and humidor services, DB schemas and roles | ✅ Built; going live on `auth-api` / `humidor-api` |
| Website sign-in and synced humidor | 🔲 In progress |
| iOS sign-in and humidor sync | 🔲 Next |
| Password-reset email | 🔲 Needs `@kiwiton-tech/email-sdk` wiring |
| Reviews service | 🔲 Not started |
| PgBouncer, Redis | 🔲 Add when connection count or caching needs them |
| Google / Apple sign-in | 🔲 After v1 |
