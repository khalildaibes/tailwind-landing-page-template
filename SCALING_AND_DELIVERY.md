# 🚀 Scaling & Delivery Blueprint — From “it works” to “click → 20 min → live, on a subscription”

> **The goal (your words):** a customer fills in the form, waits ~20 minutes, and *voilà* — a brand-new, fully deployed store is live. Sold as a **subscription** to merchants in **Israel, Europe, and the US** (tiers per the pricing page in `tailwind-landing-page-template-main`).
>
> This document is the practical path to get there. It assumes the architecture documented in `PLATFORM_README.md`.

---

## 0. TL;DR — the five levers that matter most

If you only do five things, do these. Everything else in this doc supports them.

1. **Prebake & containerize the backend.** The biggest threat to both the *20-minute promise* and reliability is the current cold build (apt + nvm + `npm ci` + `strapi build` over SSH on every provision). Ship a **prebaked Docker image / VM snapshot** so a store boots in minutes, deterministically. *(You already publish `khalil123er/ecomstrapi` — lean into it.)*
2. **Build a control-plane “tenant registry” + Stripe-gated provisioning.** A central database of every tenant (plan, status, URL, owner, Stripe customer). Provisioning is **triggered by a paid Stripe subscription**, not an open form. This is the spine of the SaaS and it doesn’t exist yet.
3. **Replace branch-per-store with a config-driven, multi-tenant storefront.** Cloning `maisamstore`, string-replacing placeholders, committing a branch, and creating a Vercel project *per customer* is the most fragile and least scalable part. One Next.js app that reads tenant config by hostname fixes bugs for everyone at once and removes the whole clone/replace/push/deploy step.
4. **Internationalize for EU/US.** Card payments (turn on Stripe), multi-currency (ILS/EUR/USD), international address/phone, tax (Stripe Tax / VAT), and GDPR. Without this, the expansion cannot legally or practically happen.
5. **Make the pipeline a real state machine with status UX.** Move orchestration off ad-hoc Jenkins+SSH+regex onto a **queue + workers** with idempotent, retryable steps, structured outputs, and a **live provisioning status page** the customer watches for 20 minutes.

---

## 1. What is missing today (gap analysis)

Grouped by theme, with severity. “🔴 = blocks the goal”, “🟠 = needed soon”, “🟡 = scale/maturity”.

### Business / SaaS layer
| | Missing | Why it matters |
|---|---|---|
| 🔴 | **Subscription billing** (Stripe Billing: plans, Checkout, Customer Portal, webhooks, dunning) | There is no way to *charge recurringly* or *gate provisioning on payment*. This is the product. |
| 🔴 | **Tenant registry / control-plane DB** (every store: owner, plan, status, region, URL, droplet, Stripe IDs) | Nothing tracks the fleet. You can’t bill, suspend, observe, or scale without it. (`STRAPI_CENTRAL_URL` is referenced but there’s no real registry.) |
| 🔴 | **Entitlements / plan gating** (features per tier: # products, custom domain, AI, card payments) | Tiers on the pricing page need to actually unlock/lock features. |
| 🟠 | **Provisioning status UX** (queued → infra → backend → automation → storefront → live + final URL) | A 20-minute blind wait is a terrible experience and a support magnet. |
| 🟠 | **Self-service lifecycle** (upgrade/downgrade, cancel, pause, delete, re-deploy) | Subscriptions require self-serve management or support drowns. |

### Internationalization (the EU/US blocker)
| | Missing | Why it matters |
|---|---|---|
| 🔴 | **Card payments enabled** (Stripe is wired but disabled; COD-only) | COD doesn’t work for EU/US e-commerce. |
| 🔴 | **Multi-currency** (hardcoded ILS ₪) | EU=EUR, US=USD, IL=ILS. |
| 🔴 | **Tax/VAT** (none) | EU VAT + US sales tax are legally required. Use **Stripe Tax**. |
| 🔴 | **GDPR/privacy** (storefronts collect name/phone/address) | EU customers → consent, DPA, data residency, right-to-delete. |
| 🟠 | **Locale-agnostic checkout** (hardcoded `^05\d{8}$` phone, `ARAB_48`/`West_Bank` delivery, IL address shape) | Won’t accept EU/US phones, addresses, or shipping. |
| 🟠 | **Languages beyond ar/he/en** (e.g. add EU languages as needed) | Market-fit in Europe. |

### Reliability / the “20-minute” promise
| | Missing | Why it matters |
|---|---|---|
| 🔴 | **Prebaked images / containers** (today: cold apt+npm build per store) | Cold builds are slow *and* the #1 source of flaky provisions. |
| 🔴 | **Idempotent, retryable pipeline with structured I/O** (today: regex-scraped console output, no retries) | One transient failure wedges the whole build; impossible to safely re-run. |
| 🟠 | **Job queue + workers** (today: single Jenkins box, hardcoded IP `134.122.63.218`) | Concurrent signups collide; Jenkins is a CI tool, not a provisioning state machine; single point of failure. |
| 🟠 | **Automated DNS + SSL** (per-store subdomain + cert) | Required for every new store to be reachable over HTTPS immediately. |
| 🟠 | **Automated n8n import + Telegram bot setup** (today: manual per store) | The killer feature is hand-assembled today — doesn’t scale. |
| 🟡 | **Canary / smoke test of the golden path** (auto-provision a throwaway store on every change, then tear down) | Catch “provisioning is broken” before a customer does. |

### Operations / best practices
| | Missing | Why it matters |
|---|---|---|
| 🔴 | **Secrets management** (passwords/tokens committed in git & docs) | Security incident waiting to happen — see `PLATFORM_README.md` §8. |
| 🟠 | **Centralized observability** (logs, metrics, error tracking, uptime per store) | Can’t run a fleet you can’t see. Sentry + Grafana/Loki + uptime checks. |
| 🟠 | **Automated backups + tested restore (DR)** per tenant | Losing a paying merchant’s catalog/orders is fatal to trust. |
| 🟠 | **CI/CD + tests** (lint/test/build on PR, preview envs) | Today the only “pipeline” is provisioning; the apps have no test gate. |
| 🟡 | **Repo consolidation** (two landing repos; Sanity vs Strapi; scattered n8n copies) | Duplication → drift, confusion, double maintenance. |
| 🟡 | **IaC** (Terraform for droplets/DNS/firewall; Packer for images) | Reproducible, reviewable infra instead of imperative bash. |

---

## 2. Target architecture

```
                       ┌──────────────────────────────────┐
                       │  Marketing site + pricing (Vercel)   │
                       │  create-website form → Stripe Checkout│
                       └───────────────────┬──────────────┘
                                          │ Stripe webhook: subscription created/paid
                                          ▼
  ┌──────────────────────────────────────────────────────────────┐
  │                   CONTROL PLANE (the new core)                       │
  │  • Tenant registry DB (Postgres)  • Billing service (Stripe)         │
  │  • Provisioning orchestrator = queue + idempotent workers            │
  │    (Temporal / BullMQ / SQS) replacing Jenkins-as-orchestrator       │
  │  • Status API (SSE/WebSocket) → customer status page                 │
  └──┬──────────────────────────────────────────────────────┘
     │ provisions per region (IL via EU, EU=Frankfurt, US=NYC/SF)
     ▼
  ┌─────────────────────┐   ┌──────────────────┐   ┌────────────────────┐
  │ BACKEND (per tenant) │   │ AUTOMATION       │   │ STOREFRONT          │
  │ Strapi container     │   │ n8n (shared      │   │ Option A: 1 multi-  │
  │ (prebaked image)     │   │ multi-tenant) +  │   │ tenant Next.js app, │
  │ + Managed Postgres   │   │ Telegram bot     │   │ routes by hostname  │
  │ (DO Managed / Neon)  │   │ auto-imported    │   │ (recommended)       │
  │ on a shared cluster  │   │ via n8n REST API │   │ Option B: per-store │
  │ (DOKS / Fly / App    │   │                  │   │ Vercel (today)      │
  │ Platform)            │   │                  │   │                     │
  └─────────────────────┘   └──────────────────┘   └────────────────────┘
  │  Observability: Sentry (errors) + Grafana/Loki (logs/metrics) +      │
  │  uptime monitoring + automated backups, across the whole fleet      │
  └────────────────────────────────────────────────────────┘
```

### The one strategic decision: multi-tenant storefront vs branch-per-store
Moving from **branch-per-store on Vercel** (today) to a **single multi-tenant Next.js app keyed by hostname** (Option A) is the highest-leverage refactor in this whole document:
- **Provision time drops to near-zero** for the frontend (no clone/replace/commit/push/deploy — just insert a tenant row + point DNS).
- **One bug fix ships to all stores** instead of re-applying to 27+ branches.
- **Vastly cheaper & simpler ops** (no per-store Vercel project / git branch sprawl).
- Trade-off: a real refactor, and weaker “each store is its own repo” isolation. Recommended anyway — keep per-tenant *backends* isolated, make the *storefront* shared.

---

## 3. Hitting “click → ~20 minutes → live” (reliability engineering)

### A realistic time budget (target)
| Stage | Today (cold) | Target (prebaked) |
|---|---|---|
| Provision infra (droplet/cluster slot) | 1–2 min | 30–60 s (or instant on shared cluster) |
| Backend up (Strapi + DB + schema) | **8–15 min** (apt, nvm, `npm ci`, build) | **2–4 min** (prebaked image + managed DB + seed) |
| DNS + SSL | manual/var | < 1 min (Cloudflare API + auto-cert) |
| n8n + Telegram bot | manual | 1–2 min (REST import + bot from pool) |
| Storefront live | 2–5 min (Vercel build) | **~0** (multi-tenant: insert row) or 2–3 min (per-store) |
| Smoke test + mark live | none | 30–60 s |
| **Total** | unpredictable, often >20 | **~5–10 min with margin** |

> Prebaking the backend is what turns an unpredictable >20-minute cold build into a predictable sub-10-minute provision. Aim well under 20 so you always keep the promise.

### Make every step safe to re-run
- **Idempotency keys** per provision; each step checks “already done?” before acting.
- **Structured step I/O** (JSON in/out) instead of regex-scraping console logs.
- **Retries with backoff** on transient failures (network, API rate limits); **rollback/cleanup** on hard failure (destroy half-built droplet, free the subdomain).
- **Timeouts** per step so nothing hangs forever; surface a clear failure to the status page + ops alert.
- **Queue + workers** so N concurrent signups run in parallel without colliding on one box.

### Orchestrator recommendation
Keep Jenkins only if you must; better is a **durable workflow engine**:
- **Temporal** (best for complex, long-running, retryable provisioning — purpose-built for exactly this), or
- a lighter **queue + workers** (BullMQ/Redis, or AWS SQS + Lambda/ECS) if you want minimal moving parts.
Either gives you retries, visibility, concurrency, and idempotency that Jenkins+SSH+regex cannot.

---

## 4. Subscription model (IL / EU / US)

### Billing architecture (Stripe)
- **Stripe Billing** with a Product per tier and Prices per currency/interval (monthly/annual × ILS/EUR/USD).
- **Stripe Checkout** for signup; **Customer Portal** for self-serve upgrade/downgrade/cancel/payment-method.
- **Webhooks** drive the lifecycle:
  - `checkout.session.completed` / `customer.subscription.created` → **enqueue provisioning**.
  - `invoice.payment_failed` → dunning → grace period → **suspend store**.
  - `customer.subscription.deleted` → **deprovision** (after retention window + backup).
- **Stripe Tax** for EU VAT + US sales tax; collect business/VAT IDs at checkout.
- **Provisioning is gated on payment** (or a trial): form → pay/trial → provision. No more open trigger.

### Entitlements (map tiers → features)
Store the plan on the tenant row; gate features by it. Typical levers (align to *your* pricing page):

| Capability | Starter | Growth | Pro/Scale |
|---|---|---|---|
| Storefront + Telegram management + COD | ✅ | ✅ | ✅ |
| Product limit | low | high | unlimited |
| Custom domain | — | ✅ | ✅ |
| **Card payments** (Stripe) | — | ✅ | ✅ |
| AI features (Gemini product pipeline, AI pricing, insights) | basic | ✅ | ✅ + priority |
| Staff seats / dashboards | 1 | few | many |
| Support SLA | community | standard | priority |

> ⚠️ I couldn’t read the pricing page (`tailwind-landing-page-template-main` isn’t in this analysis session’s repo scope). **Share the exact tiers/prices (or add that repo to scope)** and I’ll map plan → entitlements → Stripe Prices precisely.

### Regional concerns
| Region | Currency | Payments | Tax | Data/compliance | Infra region |
|---|---|---|---|---|---|
| **Israel** | ILS ₪ | Card + COD (keep COD here) | Israeli VAT | — | EU (Frankfurt) is closest |
| **Europe** | EUR (+ local) | Card, SEPA, iDEAL, etc. via Stripe | **VAT (Stripe Tax)** | **GDPR**: consent, DPA, EU data residency, deletion | Frankfurt/Amsterdam |
| **US** | USD | Card (Stripe) | **Sales tax (Stripe Tax)** | CCPA (CA) | NYC/SF |

---

## 5. Engineering best practices to make build/ship easy

- **Consolidate repos.** One landing repo (keep `-main`), one backend (standardize on **Strapi**, retire Sanity), and make **`n8n_workflow` the single source of truth** for automations (move `maisamstore@fluffy/n8n` there). Consider a **monorepo** (Turborepo/Nx) for landing + storefront + shared libs + control plane.
- **Config over customization.** Replace per-store string-replacement + git branches with **tenant config** (JSON/DB) read at runtime. This single change removes the most fragile step in the system and makes the storefront a normal, testable app.
- **Infrastructure as Code.** Terraform for droplets/DNS/firewall/managed-DB; **Packer** to bake the Strapi+n8n image. Review infra in PRs; no more imperative SSH bash.
- **CI/CD.** GitHub Actions: lint + typecheck + unit/e2e tests + build on every PR; preview deployments; protected `main`. A nightly **canary** that provisions a throwaway store end-to-end and tears it down — your early-warning system.
- **Secrets management.** Doppler / Vault / Infisical (or at least GitHub + DO secrets). **Zero secrets in git.** Rotate everything currently committed (see `PLATFORM_README.md` §8).
- **Observability.** Sentry (errors) across storefront/control-plane/n8n; Grafana + Loki/Prometheus (logs/metrics); uptime checks per store; a **fleet dashboard** fed by the tenant registry + the per-store health/security n8n workflows you already have.
- **Backups & DR.** Automated per-tenant DB backups (managed-DB snapshots), periodic **restore drills**, documented runbooks.
- **Testing the template.** Unit + Playwright e2e on the storefront; contract tests against Strapi; schema migrations versioned.
- **Versioned templates/themes** as data, with a safe rollout (canary → cohort → fleet).

---

## 6. Phased migration plan (don’t boil the ocean)

### Phase 0 — Security & hygiene (days)
- Rotate + purge all committed secrets; move to a secrets manager.
- Consolidate the two landing repos; make `n8n_workflow` canonical.
- Add CI (lint/test/build) to the active repos.

### Phase 1 — Make the SaaS real (2–4 weeks)
- Stand up the **tenant registry DB** + a minimal **control-plane service**.
- Wire **Stripe Billing** (Checkout + Portal + webhooks); **gate provisioning on payment**.
- Add the **provisioning status page** (even if the pipeline underneath is still Jenkins for now).
- Implement **entitlements** from the plan.

### Phase 2 — Make it fast & reliable (3–6 weeks)
- **Prebake** the backend image (Packer/Docker); switch to **managed Postgres**.
- Move orchestration to **queue + workers / Temporal**; idempotent steps, retries, structured I/O, rollback.
- **Automate DNS+SSL** and **n8n workflow import + Telegram bot** provisioning.
- Add **observability + backups + canary**.

### Phase 3 — Internationalize for EU/US (parallel with Phase 2)
- Enable **Stripe card payments**, **multi-currency**, **Stripe Tax**, **GDPR** (consent/DPA/residency), and **locale-agnostic checkout** (phone/address/shipping). Add EU regions.

### Phase 4 — Scale economically (6–12 weeks)
- Migrate storefront to **single multi-tenant app keyed by hostname** (Option A).
- Move per-tenant backends onto a **shared cluster** (DOKS/Fly/App Platform); **multi-region** (EU/US/IL).
- Retire Sanity; one backend, one storefront, one automation source.
- Fleet dashboard + merchant-facing analytics; cost per store trending down.

---

## 7. Recommended stack (decisions, with alternatives)

| Concern | Recommended | Alternatives / notes |
|---|---|---|
| Provisioning orchestrator | **Temporal** | BullMQ+Redis, AWS Step Functions/SQS. Anything but “Jenkins + regex” for the long run. |
| Backend hosting | **Containers on DOKS / Fly.io / DO App Platform** | Keep per-store droplets short-term; cluster for scale. |
| Database | **Managed Postgres** (DO Managed / Neon / Supabase) | Stop self-hosting PG per droplet. |
| Image baking | **Packer + Docker** | Bake Strapi + deps; boot, don’t build. |
| IaC | **Terraform** | Pulumi if you prefer TS. |
| DNS + SSL | **Cloudflare API** | Route53; Let’s Encrypt for certs. |
| Storefront | **Single multi-tenant Next.js (hostname routing) on Vercel** | Per-store Vercel only as a stopgap. |
| Billing | **Stripe Billing + Tax + Customer Portal** | Paddle (handles tax as merchant-of-record — worth considering for EU/US VAT simplicity). |
| Secrets | **Doppler / Vault / Infisical** | GitHub + DO secrets at minimum. |
| Observability | **Sentry + Grafana/Loki + uptime checks** | Datadog (pricier, all-in-one). |
| Automation | **n8n (shared, multi-tenant) + per-tenant credentials** | Keep the Telegram-first UX — it’s your moat. |

---

## 8. Definition of done for the “20-minute” promise

A provision is “done” when, automatically and within the time budget:
- [ ] Payment confirmed → tenant row created (status tracked throughout).
- [ ] Backend reachable over **HTTPS** with schema + seed data + a scoped API token.
- [ ] Storefront live at the tenant’s domain (HTTPS), wired to the backend.
- [ ] n8n workflows imported and the **Telegram bot answering `/start`**.
- [ ] Automated **smoke test** passes (homepage 200, product API 200, place-test-order ok).
- [ ] Customer notified (email/WhatsApp/Telegram) with the live URL + bot link.
- [ ] Backups enabled; store registered in monitoring.
- [ ] On any failure: clean rollback + clear status + ops alert (no half-built zombies).

---

*Companion to `PLATFORM_README.md` (architecture & feature inventory) and `MARKETING.md` (positioning & growth). Billing/entitlement specifics are intentionally generic until the exact tiers from the `tailwind-landing-page-template-main` pricing page are provided.*
