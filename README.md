# Cigar Butler Microservices Architecture

**Organization-wide documentation for the Cigar Butler platform**

This repository contains shared CI/CD workflows, documentation, and templates for all Cigar Butler microservices.

---

## 🏗️ System Overview

Cigar Butler is a microservices-based platform for cigar enthusiasts to track, review, and explore their cigar experiences. The platform is decomposed into focused services, each with a single responsibility.

> **Current state (being migrated):** `CB-Gateway` is today a single **Cloudflare Worker** on **MySQL**. The target below — focused services on **cPanel** backed by **PostgreSQL** — is the architecture this repo documents. See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) §9 for the migration plan and [`docs/SPRINT_PLAN.md`](./docs/SPRINT_PLAN.md) for execution.

### Architecture Diagram

```
┌─────────────────────────────────────────────┐   ┌─────────────────────────────┐
│             CLIENT APPLICATIONS              │   │      CB-Mobile (future)     │
│  CB-Frontend (Next.js 15, Cloudflare Pages)  │   │      OCR app (native)       │
└───────────────────────┬──────────────────────┘   └─────────────┬───────────────┘
                        │      HTTPS: api.cigarbutler.com         │
                        └────────────────────┬────────────────────┘
                                             ▼
╔══════════════════════════════════ cPanel / WHM host ══════════════════════════════════╗
║  Apache reverse-proxy  →  127.0.0.1:5001                                              ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐    ║
║  │                       CB-Gateway (API Gateway, :5001)                         │    ║
║  │  • JWT Verification   • Rate Limiting   • CORS   • GraphQL Stitching          │    ║
║  │  • Request Routing    • Health Aggregation   • Logging & Tracing              │    ║
║  └─────┬──────────┬──────────┬──────────┬──────────┬─────────────────────────────┘    ║
║        │ :5010    │ :5020    │ :5030    │ :5040    │ :5050   (internal, localhost)    ║
║        ▼          ▼          ▼          ▼          ▼                                  ║
║  ┌──────────┐┌──────────┐┌──────────┐┌──────────┐┌──────────┐                        ║
║  │  Auth    ││ Catalog  ││ Humidor  ││ Review   ││   OCR    │                        ║
║  │ Service  ││ Service  ││ Service  ││ Service  ││ Service  │                        ║
║  └────┬─────┘└────┬─────┘└────┬─────┘└────┬─────┘└────┬─────┘                        ║
║       └───────────┴─────┬─────┴───────────┴───────────┘                              ║
║                         ▼                                                            ║
║          ┌─────────────────────────────┐   ┌──────────────────────────┐             ║
║          │ PgBouncer :6432 → PostgreSQL│ ◄─│ CB-Website_Scrapper       │             ║
║          │ schemas: auth · cigars ·    │   │ (Python, cPanel cron)     │             ║
║          │ humidors · reviews ·        │   └──────────────────────────┘             ║
║          │ ocr_cache                   │                                             ║
║          └─────────────────────────────┘                                             ║
║                         │                                                            ║
║                         ▼                                                            ║
║                    Redis :6379  (cache · rate-limit · queues)                        ║
╚════════════════════════════════════════════════════════════════════════════════════╝
```

---

## 📦 Repository Catalog

### **Frontend Applications**

| Repository | Technology | Deployment | Purpose |
|------------|-----------|------------|---------|
| **CB-Frontend** | Next.js 15, React 19, TypeScript | Cloudflare Pages | Public web + authenticated dashboard |
| **CB-Mobile** | React Native, Expo | App Stores | iOS/Android mobile app with OCR scanner |

**Communication:** Both apps communicate **only** with `CB-Gateway`. They never call internal services directly.

---

### **Backend Microservices**

All backend services are built with **Node.js 20**, **Hono**, and **TypeScript**. They run under **PM2 on the WHM/cPanel host**; only `CB-Gateway` is exposed publicly (via Apache reverse-proxy), and all other services bind to `127.0.0.1`.

#### **CB-Gateway** (API Gateway)
- **Port:** 5001 — public via Apache reverse-proxy (api.cigarbutler.com)
- **Purpose:** Single entry point for all client requests
- **Responsibilities:**
  - JWT verification and authentication
  - Rate limiting (per-IP and per-user)
  - CORS policy enforcement
  - Request routing to downstream services
  - GraphQL schema stitching
  - Aggregated health checks
  - Request/response logging and tracing
- **Dependencies:** Calls all other services
- **Database:** None (stateless)

#### **CB-Auth-Service** (Authentication & Identity)
- **Purpose:** User authentication, authorization, and identity management
- **Responsibilities:**
  - User registration and login
  - JWT issuance and refresh
  - Password reset flows
  - OAuth integration (Google, etc.)
  - User profile management
  - Session management
- **Database Schema:** `auth` (users, sessions, oauth_tokens, password_resets, user_profiles, user_preferences)
- **Called By:** CB-Gateway
- **Calls:** None

#### **CB-Catalog-Service** (Cigar Catalog)
- **Purpose:** Cigar catalog management and search
- **Responsibilities:**
  - Cigar CRUD operations
  - Advanced search and filtering
  - Brand, manufacturer, country management
  - Reference data (shapes, strengths, colors, flavors)
  - Cache management for search results
- **Database Schema:** `cigars` (cigars, brands, manufacturers, countries, wrappers, shapes, strengths, flavors, cigar_flavors)
- **Data:** 8,717+ cigars from scrapers
- **Called By:** CB-Gateway, CB-Humidor-Service, CB-Review-Service
- **Calls:** None

#### **CB-Humidor-Service** (Personal Collections)
- **Purpose:** User's personal cigar collections and inventory
- **Responsibilities:**
  - Humidor CRUD operations
  - Add/remove cigars from humidors
  - Purchase history tracking
  - Smoking history and logs
  - Inventory management
- **Database Schema:** `humidors` (humidors, humidor_cigars, purchases, smoking_history)
- **Called By:** CB-Gateway
- **Calls:** CB-Catalog-Service (to fetch cigar metadata)

#### **CB-Review-Service** (Reviews & Community)
- **Purpose:** User reviews, ratings, and social features
- **Responsibilities:**
  - Review CRUD operations
  - Rating aggregation
  - Comments on reviews
  - User follows and favorites
  - Content moderation (admin)
- **Database Schema:** `reviews` (reviews, ratings, comments, follows, favorites)
- **Called By:** CB-Gateway
- **Calls:** CB-Catalog-Service (to update average ratings)

#### **CB-OCR-Service** (Image Recognition)
- **Purpose:** AI-powered cigar identification from images
- **Responsibilities:**
  - Image analysis (Tesseract.js)
  - Band text extraction (OCR)
  - Wrapper color detection
  - Shape classification
  - Brand pattern matching (20+ brands)
  - Vitola type recognition (16+ types)
- **Database Schema:** `ocr_cache` (ocr_results, image_metadata)
- **Called By:** CB-Gateway
- **Calls:** CB-Catalog-Service (to match identified cigars)

#### **CB-Website_Scrapper** (Data Collection)
- **Technology:** Python, Selenium, BeautifulSoup
- **Purpose:** Automated cigar data collection
- **Responsibilities:**
  - Scrape Cigar Aficionado ratings
  - Scrape Neptune Cigars catalog
  - Extract cigar details, images, ratings
  - Write data to PostgreSQL (`cigars` schema)
  - Trigger cache invalidation
- **Database Schema:** Writes to `cigars` schema
- **Deployment:** cPanel cron job (not a long-running microservice)
- **Called By:** cPanel cron (nightly) or manual trigger
- **Calls:** CB-Catalog-Service (internal API to invalidate cache)

---

### **Shared Libraries & Infrastructure**

#### **CB-DB** (Database)
- **Technology:** PostgreSQL 16+, Prisma (multi-schema)
- **Purpose:** Single source of truth for database schema
- **Contents:**
  - Prisma schema (multi-schema)
  - Migration scripts (`prisma migrate`)
  - Seed data
  - Catalog import scripts
- **Schemas:**
  - `auth` → CB-Auth-Service
  - `cigars` → CB-Catalog-Service
  - `humidors` → CB-Humidor-Service
  - `reviews` → CB-Review-Service
  - `ocr_cache` → CB-OCR-Service
- **Access:** Via PgBouncer (`127.0.0.1:6432`, transaction mode) on the cPanel host

#### **CB-Contracts** (Shared Types)
- **Technology:** TypeScript, Zod
- **Purpose:** Shared contracts between all services
- **Contents:**
  - TypeScript type definitions
  - Zod validation schemas
  - GraphQL SDL fragments
  - JWT helper functions
  - Error classes
  - API client types
- **Published:** npm package `@cigar-butler/contracts`
- **Versioning:** Semantic versioning (semver)
- **Used By:** All services and frontend apps

#### **CB-.github** (This Repository)
- **Purpose:** Organization-wide CI/CD and documentation
- **Contents:**
  - Shared GitHub Actions workflows
  - Service templates
  - Architecture documentation
  - Contribution guidelines

---

## 🔄 Service Communication Patterns

### **Request Flow Example: User Adds Cigar to Humidor**

```
1. User clicks "Add to Humidor" in CB-Frontend
   ↓
2. Frontend sends POST to CB-Gateway
   POST https://api.cigarbutler.com/humidors/123/cigars
   Headers: Authorization: Bearer <JWT>
   ↓
3. CB-Gateway validates JWT with CB-Auth-Service
   GET https://internal/auth/verify
   ↓
4. CB-Gateway routes to CB-Humidor-Service
   POST https://internal/humidors/123/cigars
   Headers: X-Internal-JWT: <short-lived-token>
   ↓
5. CB-Humidor-Service fetches cigar details from CB-Catalog-Service
   GET https://internal/cigars/456
   ↓
6. CB-Humidor-Service saves to database (humidors schema)
   INSERT INTO humidor_cigars ...
   ↓
7. Response flows back through CB-Gateway to CB-Frontend
   200 OK { humidor_cigar: {...} }
```

### **Authentication Flow**

```
1. User submits login form in CB-Frontend
   ↓
2. Frontend sends POST to CB-Gateway
   POST https://api.cigarbutler.com/auth/login
   Body: { email, password }
   ↓
3. CB-Gateway routes to CB-Auth-Service
   POST https://internal/auth/login
   ↓
4. CB-Auth-Service validates credentials
   SELECT * FROM users WHERE email = ?
   ↓
5. CB-Auth-Service issues RS256 JWT
   - Access token (15 min)
   - Refresh token (30 days)
   ↓
6. CB-Gateway sets HTTP-only cookies
   Set-Cookie: access_token=...; HttpOnly; Secure
   ↓
7. Frontend receives success response
   200 OK { user: {...} }
```

### **Data Scraping Flow**

```
1. Cron triggers CB-Website_Scrapper
   python src/scrapers/cigarA/CigarAficionadoHybrid.py
   ↓
2. Scraper collects cigar data
   - Selenium + BeautifulSoup
   - Extract ratings, details, images
   ↓
3. Scraper writes directly to PostgreSQL
   INSERT INTO cigars.cigars ...
   ↓
4. Scraper calls CB-Catalog-Service to invalidate cache
   POST https://internal/catalog/cache/invalidate
   Headers: X-Internal-JWT: <scraper-token>
   ↓
5. CB-Catalog-Service clears Redis cache
   DEL cache:cigars:*
```

---

## 🔐 Security & Authentication

### **End-User Authentication**
- **Algorithm:** RS256 (asymmetric)
- **Access Token:** 15 minutes
- **Refresh Token:** 30 days
- **Storage:** HTTP-only secure cookies (web), secure storage (mobile)
- **Issuer:** CB-Auth-Service
- **Verifier:** CB-Gateway

### **Service-to-Service Authentication**
- **Algorithm:** HS256 (symmetric)
- **TTL:** 60 seconds
- **Claims:** `{svc, aud, exp}`
- **Issuer:** CB-Gateway
- **Verifier:** All internal services
- **Secret:** `INTERNAL_JWT_SECRET` (rotated quarterly)

### **Database Access**
- Each service has its own PostgreSQL role
- Role has privileges only on its own schema
- Prevents accidental cross-service writes
- Connection via PgBouncer on localhost (`127.0.0.1:6432`)

---

## 📊 Data Ownership

| Data Domain | Owner Service | Schema | Tables |
|-------------|---------------|--------|--------|
| **Users & Auth** | CB-Auth-Service | `auth` | users, sessions, oauth_tokens, password_resets, user_profiles, user_preferences |
| **Cigar Catalog** | CB-Catalog-Service | `cigars` | cigars, brands, manufacturers, countries, wrappers, shapes, strengths, flavors, cigar_flavors |
| **Collections** | CB-Humidor-Service | `humidors` | humidors, humidor_cigars, purchases, smoking_history |
| **Reviews & Social** | CB-Review-Service | `reviews` | reviews, ratings, comments, follows, favorites |
| **Image Recognition** | CB-OCR-Service | `ocr_cache` | ocr_results, image_metadata |

**Rule:** Services **never** write to another service's schema. Cross-service data access is via internal APIs only.

---

## 🚀 Deployment Strategy

### **Frontend**
- **Platform:** Cloudflare Pages
- **Trigger:** Push to `main` branch
- **Build:** Automatic via Cloudflare
- **Domain:** `cigarbutler.com` → CB-Frontend
- **Backend URL:** `NEXT_PUBLIC_API_URL=https://api.cigarbutler.com`

### **Backend Services**
- **Platform:** WHM/cPanel (Node 20 + PM2)
- **Deployment:** Pulled by cPanel via `CB-Deploy-Bot` GitHub App (`git pull` + `pm2 reload`)
- **Ingress:** Apache reverse-proxies `api.cigarbutler.com` → `127.0.0.1:5001`; other ports firewalled to localhost
- **Secrets:** `/home/<cpaneluser>/env/<service>.env` (mode 600, never in git)

### **Database**
- **Platform:** PostgreSQL 16+ on the cPanel host
- **Pooling:** PgBouncer (`127.0.0.1:6432`, transaction mode)
- **Migrations:** Manual via `CB-DB` repository (`prisma migrate deploy`)
- **Backups:** Daily dumps + weekly off-box backups (R2/S3)

### **Cache / Queues**
- **Platform:** Redis (`127.0.0.1:6379`) on the cPanel host
- **Uses:** Catalog cache (`cache:cigars:*`), rate limiting (`rl:*`), async queues

### **Scraper**
- **Platform:** cPanel cron job
- **Schedule:** Nightly or on-demand
- **Language:** Python 3.7+
- **Deployment:** Pulled with the other repos; invoked by cron

---

## 🔄 Development Workflow

### **Making Changes to a Service**

1. **Clone the service repository**
   ```bash
   git clone https://github.com/Zanderesque/CB-Auth-Service.git
   cd CB-Auth-Service
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment**
   ```bash
   cp .env.example .env
   # Edit .env with your credentials
   ```

4. **Run locally**
   ```bash
   npm run dev
   ```

5. **Make changes and test**
   ```bash
   npm test
   npm run lint
   ```

6. **Commit and push**
   ```bash
   git checkout -b feature/my-feature
   git commit -m "feat: add new feature"
   git push origin feature/my-feature
   ```

7. **Create pull request**
   - CI runs automatically (lint, test, build)
   - Review and merge
   - Deploy to staging, then production

### **Making Schema Changes**

1. **Update `CB-DB` repository**
   ```bash
   cd CB-DB
   # Edit schema/tables/*.sql or prisma/schema.prisma
   ```

2. **Create migration**
   ```bash
   npm run migrate:create -- add_new_column
   ```

3. **Test migration**
   ```bash
   npm run migrate:up
   ```

4. **Commit and merge**
   ```bash
   git commit -m "feat: add new column to users table"
   git push
   ```

5. **Run migration in production**
   ```bash
   gh workflow run migrate.yml --ref main
   ```

6. **Update affected services**
   - Update `CB-Contracts` if API changes
   - Update services that use the changed schema
   - Deploy services in order (lowest-level first)

---

## 📈 Monitoring & Observability

### **Health Checks**
- **Endpoint:** `GET /health` on every service
- **Aggregated:** `GET https://api.cigarbutler.com/health`
- **Response:**
  ```json
  {
    "status": "healthy",
    "services": {
      "auth": "healthy",
      "catalog": "healthy",
      "humidor": "healthy",
      "review": "healthy",
      "ocr": "healthy"
    },
    "timestamp": "2026-06-05T14:30:00Z"
  }
  ```

### **Logging**
- **Format:** Structured JSON (Pino)
- **Fields:** timestamp, level, service, request_id, message, metadata
- **Destination:** stdout → PM2 log files (rotated)
- **Aggregation:** Optional shipping to a log aggregator (Better Stack/Loki) later

### **Tracing**
- **Request ID:** `x-request-id` header
- **Propagation:** Gateway → all downstream services
- **Use:** Track requests across service boundaries

### **Metrics**
- **Format:** Prometheus (future)
- **Endpoint:** `GET /metrics` on each service
- **Metrics:** Request count, latency, error rate, cache hit rate

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | Next.js 15, React 19, TypeScript, Tailwind CSS 4 |
| **Mobile** | React Native, Expo |
| **Backend** | Node.js 20, Hono, TypeScript |
| **Database** | PostgreSQL 16+, Prisma, PgBouncer |
| **Cache / Queues** | Redis |
| **Storage** | Cloudflare R2 (or cPanel disk) |
| **Deployment** | cPanel + PM2 (backend), Cloudflare Pages (frontend) |
| **Process Manager** | PM2 |
| **CI/CD** | GitHub Actions (lint + test + build) |
| **Validation** | Zod |
| **Testing** | Jest, React Testing Library |
| **Scraping** | Python, Selenium, BeautifulSoup |

---

## 📚 Additional Resources

- **Architecture Diagram:** See diagram above
- **API Documentation:** [Coming soon]
- **Contributing Guide:** [CONTRIBUTING.md](./CONTRIBUTING.md)
- **Code Style Guide:** [CODE_STYLE.md](./CODE_STYLE.md)
- **Security Policy:** [SECURITY.md](./SECURITY.md)

---

## 🤝 Contributing

See individual service repositories for contribution guidelines. All services follow the same patterns:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request
6. Wait for CI to pass and review

---

## 📝 License

All Cigar Butler repositories are licensed under the MIT License.

---

**Last Updated:** June 5, 2026  
**Maintained By:** Cigar Butler Team
