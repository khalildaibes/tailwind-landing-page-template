# 🛠️ Implementation Status

Tracks the blueprint in `SCALING_AND_DELIVERY.md` against what has been
scaffolded in code. All work is on branch **`claude/tailwind-template-analysis-tjxQq`**
in each repo. Scaffolds were authored without a runtime in this session — **run &
review before production**.

## What was built (this session)

### 1. Control plane — tenant registry + Stripe billing + provisioning
**Repo:** `Ecom` · **Path:** `control-plane/`
- Postgres tenant registry (`tenants`, `provisions`, `provision_events`).
- Stripe Billing: Checkout (subscription), Customer Portal, webhook that gates
  provisioning on payment + dunning/suspend/deprovision.
- Plans + entitlements (`src/plans.ts`) — Starter/Growth/Pro × ILS/EUR/USD
  (**placeholder prices — align to the real pricing page**).
- Orchestrator with `mock` (no infra, simulates the 5 stages) and `jenkins`
  (triggers `create_from_template`, completes via callback) providers.
- SSE status stream for the “click → ~20 min → live” wait UX.
- Worker, Dockerfile, docker-compose, README.
- **To finish:** create Stripe products/prices + set IDs; point the frontend
  pricing page at `POST /api/checkout`; build the `/provisioning` status page;
  for real infra set `PROVISIONER=jenkins` and add the callback POST to the
  Jenkins job; graduate the worker to Temporal/BullMQ.

### 2. Prebaked, containerized backend (the “20-minute” lever)
**Repo:** `ecommerce-strapi` · **Path:** `deploy/`, `.github/workflows/`
- `deploy/docker-compose.yml`: per-store stack (Strapi + Postgres + n8n).
- `deploy/packer/`: bakes a DO snapshot with Docker + pre-pulled images.
- `.github/workflows/build-strapi-image.yml`: build/push image to GHCR.
- README + `.env.example` (unique-secrets-per-store guidance).
- **To finish:** run the Packer build to produce the base snapshot; switch the
  provisioner to create droplets from it + `compose up` instead of the legacy
  SSH bash; pin image tags.

### 3. Storefront internationalization (EU/US readiness)
**Repo:** `maisamstore` · **Paths:** `lib/`, `pages/api/`, `docs/`
- `lib/currency.js`, `lib/checkout/countryConfig.js`, `lib/storeConfig.js`.
- `pages/api/create-checkout-session.js` + `pages/api/stripe-webhook.js`
  (turn on the already-wired Stripe; COD stays for IL).
- `docs/I18N_MIGRATION.md`: surgical guide to swap the hardcoded IL spots
  (price `₪`, phone `^05\d{8}$`, `ARAB_48`/`West_Bank` delivery) to config.
- **To finish (needs running the app):** refactor `pages/submitOrder.js` and
  price displays per the guide; enable Stripe Tax; add GDPR consent; stand up
  one `country=DE` store to validate.

## Still open (from the blueprint, not yet started)
- P0 security: rotate + purge all committed secrets; move to a secrets manager.
- Consolidate the two landing repos; make `n8n_workflow` the single source of
  truth; auto-import n8n workflows + wire the Telegram bot during provisioning.
- Replace regex console-output contracts with structured JSON/REST.
- Observability (Sentry + Grafana/Loki + uptime), automated backups + DR, canary.
- Strategic refactor: branch-per-store → single multi-tenant storefront by hostname.
- Retire the Sanity backend path.

## Blocked / needs you
- **Exact pricing tiers** (couldn’t read `tailwind-landing-page-template-main`’s
  pricing page — out of this session’s repo scope). Share them or add that repo
  to scope to finalize billing.
