# cPanel Deployment (Cigar Butler)

How the Cigar Butler backend services are installed and updated on the cPanel host. The design is in [`ARCHITECTURE.md`](./ARCHITECTURE.md) §8.

| Item | Value |
|---|---|
| cPanel account | `mycigarbutler` |
| Apps folder | `/home/mycigarbutler/apps/<Repo>` |
| Node | `source /opt/alt/alt-nodejs20/enable` |
| Database | PostgreSQL `127.0.0.1:5432`, database `cigar_butler` |
| Service secrets | `/home/mycigarbutler/apps/<Repo>/.env`, mode 600, owned by `mycigarbutler` |
| Cigar photos | `/home/mycigarbutler/apps/cigar-images` |

## 1. Pulling code

The host pulls from GitHub with a short-lived GitHub App token, so no credentials are stored in `.git/config`. The helper reads its App settings from `apps/CB-DB/.env`.

```bash
source /opt/alt/alt-nodejs20/enable
cd ~/apps/CB-Auth-Service
~/apps/CB-DB/scripts/gh-app-git.sh pull --ff-only
```

Before pulling, check that `git status --porcelain --untracked-files=no` is empty. Never edit tracked files on the server.

## 2. Node.js Selector apps (Auth, Humidor, OCR)

Each runs as a CloudLinux Node.js Selector (Passenger) app on its own subdomain:

| App root | Domain | Startup file |
|---|---|---|
| `apps/CB-Auth-Service` | `auth-api.mycigarbutler.com` | `dist/index.js` |
| `apps/CB-Humidor-Service` | `humidor-api.mycigarbutler.com` | `dist/index.js` |
| `apps/CB-OCR-Service` | `ocr-api.mycigarbutler.com` | `dist/index.js` |

Update after a pull. The Selector keeps dependencies in its own virtual environment, so remove the local `node_modules` after building:

```bash
source /opt/alt/alt-nodejs20/enable
cd ~/apps/CB-Auth-Service
npm ci && npm run build && rm -rf node_modules
cloudlinux-selector install-modules --json --interpreter nodejs --app-root apps/CB-Auth-Service
cloudlinux-selector restart --json --interpreter nodejs --app-root apps/CB-Auth-Service
curl -s https://auth-api.mycigarbutler.com/health
```

First-time setup of a new service:

1. Add an `A` record `<name>-api` → the host IP in Cloudflare, **DNS only**.
2. Create the subdomain: `uapi SubDomain addsubdomain domain=<name>-api rootdomain=mycigarbutler.com dir=<name>-api.mycigarbutler.com`. cPanel puts its docroot at `public_html/<name>-api.mycigarbutler.com`.
3. Clone and **build first** (`npm ci && npm run build`). If `dist/index.js` is missing when the app is created, cPanel writes a CommonJS hello-world there that crashes under `"type": "module"`.
4. Register the app in cPanel → **Setup Node.js App → Create Application**: app root `apps/<Repo>`, URL `<name>-api.mycigarbutler.com` with an empty path, startup file `dist/index.js`, mode Production. (`cloudlinux-selector create` from the CLI returned "Invalid parameter" here.) The "404 Not Found … content type" error after module install is harmless: the app answers JSON at `/`.
5. Prepend `RewriteEngine Off` to the docroot's `.htaccess`, above the CloudLinux block. Without it the main site's rewrites in `public_html/.htaccess` loop and every request returns Apache 500 ("exceeded the limit of 10 internal redirects").
6. Run AutoSSL for the account so the subdomain gets a certificate, then check `https://<name>-api.mycigarbutler.com/health`.
7. Set the Worker secrets `<NAME>_SERVICE_URL` and `<NAME>_INTERNAL_TOKEN` (`wrangler secret put … --env production`). Keep the URL a secret, not a `wrangler.toml` var: a name can't be both.

## 3. Catalog (systemd)

`CB-Catalog-Service` runs as a systemd service on port 5020 behind `catalog-api.mycigarbutler.com`. After a pull or a `.env` change, as root:

```bash
systemctl restart <catalog unit>
curl -s https://catalog-api.mycigarbutler.com/health
```

Find the unit with `ps -o unit= -p <catalog pid>`.

## 4. Service `.env` files

| Service | Keys |
|---|---|
| Auth | `NODE_ENV`, `PORT=5010`, `DATABASE_URL` (role `cb_auth_svc`), `INTERNAL_TOKEN`, `JWT_PRIVATE_KEY`, `APP_URL` |
| Humidor | `NODE_ENV`, `PORT=5030`, `DATABASE_URL` (role `humidor_svc`), `INTERNAL_TOKEN` |
| Catalog | `DATABASE_URL` (role `catalog_svc`), `CATALOG_INTERNAL_TOKEN`, `CIGAR_IMAGE_DIR`, `CIGAR_IMAGE_BASE_URL=https://catalog-api.mycigarbutler.com` |

Each `INTERNAL_TOKEN` must equal the Gateway's matching Worker secret. Role passwords are SCRAM; the root-only copy is `/root/cb-service-db-passwords.env`.

## 5. Database changes

```bash
cd ~/apps/CB-DB && ~/apps/CB-DB/scripts/gh-app-git.sh pull --ff-only
npx prisma migrate deploy                                          # as db_migrate
sudo -u postgres psql -d cigar_butler -f postgres/10_app_grants.sql # as root
```

Always pass `-d cigar_butler`. The server also hosts KiwiTon databases and roles (for example `auth_svc`); never change them from Cigar Butler scripts.

## 6. Commands pasted into the terminal

Wrap them in a shell function, check preconditions, use `return` instead of `exit`, make reruns safe, print `OK:` / `FAIL:` lines, and never print secret values.
