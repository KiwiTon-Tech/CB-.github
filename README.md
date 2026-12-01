# Cigar Butler

Shared documentation for the Cigar Butler platform: scan a cigar band, identify the cigar, and keep it in a humidor synced between [mycigarbutler.com](https://mycigarbutler.com) and the iOS app.

*Every Cigar Has a Story. Keep Yours.*

## Docs

- [Architecture](./docs/ARCHITECTURE.md): how production is set up, and current status
- [cPanel deployment](./docs/CPANEL_DEPLOYMENT.md): installing and updating the backend services
- [Sprint plan](./docs/SPRINT_PLAN.md)

## At a glance

| Layer | Runs on |
|---|---|
| Website (`CB-Frontend`) | Cloudflare Pages, `mycigarbutler.com` |
| iOS app (`CB-Mobile`) | Expo |
| Public API (`CB-Gateway`) | Cloudflare Worker, `api.mycigarbutler.com` |
| Services (`CB-Auth-Service`, `CB-Catalog-Service`, `CB-Humidor-Service`, `CB-OCR-Service`) | cPanel host, token-protected `*-api.mycigarbutler.com` |
| Database (`CB-DB`) | PostgreSQL `cigar_butler` on the cPanel host |
| Catalog data and photos (`CB-Website_Scrapper`) | Python, run on the host |

Apps call only `https://api.mycigarbutler.com`.
