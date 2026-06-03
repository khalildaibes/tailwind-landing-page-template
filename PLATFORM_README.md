# 🛍️ Auto-Provisioned SaaS E-Commerce Platform

> **One-line pitch:** A business owner fills in a form, clicks **“Build my store,”** and a few minutes later they have a fully working, branded, tri-lingual (Arabic / Hebrew / English) online shop — backend, automation, and storefront all provisioned automatically — that they then run day-to-day **from a Telegram chat**.

This document is the single source of truth for how the whole platform fits together. It spans **several repositories** that each own one slice of the stack. It describes what exists today (verified against the code), the gaps between the vision and the current implementation, and a prioritized plan for what to build next.

---

## 1. What this platform is

This is a **“done-for-you store factory.”** Instead of a customer using a drag-and-drop builder, the platform **clones and customizes a proven storefront template per business** and stands up dedicated infrastructure for each one. The result is a real, independently-deployed e-commerce site (its own domain, its own backend, its own database) rather than a tenant row in a shared app.

The model is already **live and generating revenue**, with ~27 customer branches across verticals: **makeup/beauty, clothing/fashion, restaurants, auto-parts, and cleaning supplies** — primarily serving the **Arabic- and Hebrew-speaking SMB market in Israel & the West Bank** (currency is ILS ₪, delivery zones `ARAB_48` and `West_Bank`).

---

## 2. The repositories at a glance

| Repo | Role | State |
|------|------|-------|
| **`tailwind-landing-page-template-main`** | **The LIVE marketing / sign-up site** — contains the real `create-website` form + `api/proxy-jenkins` that triggers provisioning | Active. *(Not in this analysis session’s repo scope — documented from maintainer pointers; add it to scope to read directly.)* |
| **`tailwind-landing-page-template`** | Older landing repo — currently the **stock Cruip template** (no form). This is where these analysis docs live | Stock template + this documentation |
| **`Ecom`** | **Control plane** — Jenkins pipelines + Python automation that orchestrate everything. Also hosts a copy of the Telegram↔Strapi↔AI n8n workflow JSON | Active. Real logic lives on the **`Jenkins-master`** branch |
| **`ecommerce-strapi`** | The **Strapi 5 CMS backend** deployed per-store on its own droplet | Active. **Branch-per-store** model. Dockerized (`khalil123er/ecomstrapi`) |
| **`maisamstore`** | The customer-facing **storefront template** cloned & customized per business. The **`fluffy` branch holds the full n8n/Telegram workflow suite** under `n8n/` | Active. ~27 customer branches. Two backend generations (Sanity → Strapi) |
| **`n8n_workflow`** | Intended canonical home for n8n automation exports | **Empty** — workflows currently live in `maisamstore@fluffy/n8n` and `Ecom`, not here |
| **`ecommerce`** | Legacy name placeholder from 2021 | **Empty** — safe to ignore/archive |

> ⚠️ **Two landing repos exist** (`…-template` and `…-template-main`). The `-main` one is the live front door with the working form; the other is a stock template. **Consolidating these is a recommended cleanup** (see §7).

---

## 3. End-to-end provisioning flow

When a business signs up, the **`create-website` form** (in `tailwind-landing-page-template-main`, `app/(default)/create-website/page.tsx`) posts the business details to a Next.js API route **`app/api/proxy-jenkins/`**, which proxies the request to the Jenkins master pipeline **`create_from_template`** (in `Ecom`, branch `Jenkins-master`). The proxy pattern keeps the Jenkins URL/credentials server-side and avoids CORS. The pipeline then runs:

```
  ┌─────────────────────────────┐
  │ create-website form        │  business name, email, phone, address,
  │ (tailwind-…-template-main) │  logo, products file, CSS, category,
  └──────────────┬──────────────┘  backend choice (Stripe=Strapi / Sanity)
                 │  POST → app/api/proxy-jenkins/ → Jenkins buildWithParameters
                 ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  Ecom / create_from_template  (Jenkins + Python control plane)   │
  └───────┬───────────────┬───────────────┬───────────────┬─────────┘
          │               │               │               │
          ▼               ▼               ▼               ▼
   (1) Generate     (2) Provision    (3) Install      (4) Clone &
   business config   backend          automation       deploy storefront
   JSON (AI-         (Strapi path)    (n8n + Telegram) (maisamstore)
   translated)      │                │                │
                    ▼                ▼                ▼
          DigitalOcean droplet   n8n on :5678     git clone maisamstore
          (Frankfurt, 2vCPU)     (PM2, OpenAI/    → new feature/<biz>
          ubuntu-22-04           Gemini key)      branch → replace
          ──────────────────   + import        placeholders (Strapi
          setup_strapi.sh:       Telegram         URL+token, business
          • clone ecommerce-strapi workflows       name, phone, logo) →
          • PostgreSQL + DB      (from            commit + push →
          • Node 20 (nvm) + PM2   maisamstore/     ┌──────────────┐
          • Nginx :80 → :1337     n8n/)            │ Vercel deploy│
          • write .env, build, start                │ (production) │
          • register admin + mint                   └──────────────┘
            full-access API token
          • run add_collections.js
            (blog template → store schema)
```

**Inter-stage “contracts”** are passed by scraping Jenkins console output with regex markers:
- `DROPLET_RESULT … DROPLET_RESULT` — droplet JSON
- `START_DROPLET_IP_ADDRESS_<ip>_END_DROPLET_IP_ADDRESS` — backend IP
- `API_TOKEN_START <token> API_TOKEN_END` — the Strapi API token injected into the storefront

**Two backend paths exist:**
- **Stripe path** → full Strapi-on-DigitalOcean deploy (described above).
- **Sanity path** → uses hosted Sanity (`SanityManager`), no droplet. This is the older generation.

Provisioning is **idempotent-ish**: passing an existing `ip` parameter reuses a backend and skips the deploy stage.

---

## 4. Feature inventory (what exists today)

### 4.1 Storefront (`maisamstore`)
- **Catalog** with brands & categories, product detail pages (`/product/[slug]`), category pages.
- **Cart** with stock validation, color/variant selection, quantity controls (`context/StateContext.js`).
- **Checkout / order submission** (`pages/submitOrder.js`): name, phone (regex `^05\d{8}$`), address type, city, street, notes.
- **Delivery-fee logic** hardcoded per zone: `ARAB_48` = ₪35, `West_Bank` = ₪55.
- **Payments:** Stripe is fully wired (`lib/getStripe.js`, `pages/api/stripe.js`) but **disabled in checkout** — the live method is **Cash on Delivery**.
- **Order persistence + inventory decrement** to Strapi (`pages/api/orders.js`) or Sanity (older branches).
- **Admin/staff dashboards** (`pages/dashboards_page.js`, product dashboards on customer branches).
- **Tri-lingual i18n + RTL**: English, Arabic, Hebrew (`translations/translations.js`); `dir=rtl` auto-set for ar/he.
- **Rich SEO**: `next-seo`, JSON-LD, Open Graph (WhatsApp/Telegram link previews), `next-sitemap`, Vercel Analytics.
- **Notifications**: EmailJS order emails + **WhatsApp Cloud API** (`pages/api/sendWhatsAppMessage.js`).

### 4.2 Backend CMS (`ecommerce-strapi`)
- **Strapi 5.1**, TypeScript, Node 18–22; SQLite/PostgreSQL/MySQL (prod uses Postgres).
- **Content types**: Product, Store (the tenant), Orderdetails (orders, with `cart` JSON + `paymentMethod`), Service, Part, Coupon, extended User (with `balance`), plus vertical-specific types (e.g. `meal` + `ingredient` for restaurants).
- **Multi-tenant by branch-per-store** — each business is a Strapi branch materialized from the `main` template via `add_collections.js`.
- **Analytics counters** baked into content types (clicks / visits / shares).
- Dockerized production image published as `khalil123er/ecomstrapi`.

### 4.3 Automation & Telegram control — the “run your store from a chat” layer

**Where it lives:** `maisamstore@fluffy:/n8n/` (the canonical, richest copy — 20+ workflow JSONs + `README.md` + `DEPLOYMENT_GUIDE.md` + `config-template.env`), with an additional copy in the `Ecom` repo root. The (empty) `n8n_workflow` repo is the intended home but isn’t populated yet.

**The model:** the support team creates a **Telegram bot** (via @BotFather) and registers its token + the store’s Strapi/WhatsApp/AI credentials in n8n. The merchant then manages the entire store **by texting the bot** — no admin panel. Natural-language and photo messages are parsed by **AI (OpenAI / Google Gemini / Anthropic)** and turned into Strapi API calls.

**Architecture:** `Telegram Bot → n8n Workflows → AI Processing → Website/Strapi APIs → Actions`, routed through a central **`telegram-bot-controller`** + **`telegram-main-router`** / **`telegram-operations-router`**.

**Key workflows (selected from 20+):**

| Workflow file | What it does |
|---|---|
| `telegram-bot-controller.json` / `telegram-main-router.json` | Central command hub — receives Telegram updates, routes commands |
| `telegram-add-product.json` | Add a product from a chat message |
| `telegram-gemini-product-pipeline.json` | **Send a product photo → Gemini** extracts a professional Hebrew/Arabic product JSON → uploads image + `POST /api/products` to Strapi (mirrors `scripts/gemini-products-pipeline.js`) |
| `telegram-product-price-update.json` | Update a price by texting `<product-link> <price>` (price can also be a photo caption) |
| `03-product-management-ai.json` / `product-ai-manager.json` | AI product management (descriptions, categorization) |
| `04-smart-pricing-optimizer.json` | Dynamic pricing engine |
| `06-order-management-ai.json` | Smart order processing / resolution |
| `05-customer-service-ai.json` / `customer-service-ai.json` | Automated multilingual customer support (Telegram + WhatsApp) |
| `08-marketing-automation.json` / `marketing-ai.json` | Campaigns, social, email/WhatsApp broadcasts |
| `07-seo-content-optimizer.json` | SEO automation |
| `10-inventory-management.json` | Inventory intelligence |
| `02-website-performance-analyzer.json` / `performance-monitor.json` | Site performance tracking |
| `09-security-monitoring.json` / `system-health-checker.json` | Security + health monitoring, admin alerts |
| `analytics-dashboard.json` | Sales & traffic analytics |

**Telegram command surface** (from `DEPLOYMENT_GUIDE.md`): `/products`, `/inventory`, `/price_update`, `/add_product`, `/sale_start`, `/best_sellers`, `/analytics`, `/sales_report`, `/customer_insights`, `/create_campaign`, `/whatsapp_broadcast`, `/seo_optimize`, `/system_status`, `/backup_data`, `/security_scan`, `/ai_insights`, `/predict_trends`, `/optimize_all`, and more.

**Editable Code nodes:** `n8n/code-nodes/*.js` are the source for the embedded JS nodes; `build-telegram-*.js` scripts regenerate the workflow JSON after editing. Telegram webhook wiring is in `setup-telegram-webhook.sh`; env contract in `config-template.env` (`TELEGRAM_BOT_TOKEN`, `GEMINI_API_KEY`, `STRAPI_BASE_URL`, `STRAPI_API_TOKEN`, `STRAPI_LOCALE`, `WEBSITE_URL`, `WHATSAPP_*`, `STRIPE_*`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`).

> Per the workflow docs, import is currently a **manual** step (import each JSON in the n8n UI, then set credentials). The Jenkins `install_n8n` job installs n8n and injects an OpenAI key but does **not** yet auto-import these workflows — see gap G2 and roadmap #5.

### 4.4 Control plane (`Ecom`)
- Jenkins (`http://134.122.63.218:8080`) + Python (`python-jenkins`, `paramiko`) orchestration.
- Jobs: `create_from_template` (master), `create_bussniss_config_file`, `deploy_new_droplet` / `create_new_droplet` (doctl), `setup_strapi_job` + `setup_strapi.sh`, `install_n8n` + `setup_n8n_script.sh`, `master_deploy_site` (standalone alt).
- Infra defaults: DigitalOcean Frankfurt, `s-2vcpu-2gb`, `ubuntu-22-04-x64`; Nginx reverse proxy; PM2 process management.
- **AI-assisted onboarding**: business descriptions are auto-translated (en/ar/he) and summarized during config generation.

---

## 5. Per-business customization points

These are the values the pipeline swaps when cloning the storefront for a new business:

1. **Branch name** = business identifier (`feature/<business>`).
2. **`package.json` `name`** → business name.
3. **Strapi connection** — modern branches use server-only env vars `STRAPI_API_URL` / `STRAPI_API_TOKEN` (via secure proxy `pages/api/strapi.js`); legacy branches string-replace a `JWT_TOKEN_HOLDER` placeholder + `--BACKEND_URL--`.
4. **Site identity** (`lib/seo.js`): name, description, keywords (×3 languages), URL/domain, OG logo, social links, per-page SEO map.
5. **`NEXT_PUBLIC_SITE_URL`** → the business domain.
6. **Branding assets** in `public/` and theme colors.
7. **`next.config.js` `images.domains`** → whitelisted to the business’s Strapi host.
8. **Vertical content** — brand list, categories, copy.
9. **Integration creds** — EmailJS, WhatsApp Cloud API, Stripe, Telegram bot token, AI keys.

---

## 6. Known gaps & technical debt (honest assessment)

These are the deltas between the described vision and what is actually committed:

| # | Gap | Impact |
|---|-----|--------|
| G1 | **Two landing repos.** The live form lives in `tailwind-landing-page-template-main` (`create-website` page + `api/proxy-jenkins`); the similarly-named `tailwind-landing-page-template` is just the stock Cruip template | Confusing duplication; risk of editing the wrong repo. Consolidate to one |
| G2 | **n8n workflows exist but aren’t auto-provisioned.** They live in `maisamstore@fluffy/n8n` (and `Ecom`), not the canonical `n8n_workflow` repo, and `install_n8n` does **not** import them or wire the Telegram bot automatically — it’s a manual per-store step | The platform’s best feature is manual to set up; slows onboarding and risks inconsistency |
| G3 | **Two backend generations coexist** (Sanity vs Strapi) across maisamstore branches | Maintenance burden; inconsistent behavior; harder onboarding |
| G4 | **Hardcoded secrets committed in plain text** across `Ecom`, Gen-1 `maisamstore` branches, **and the n8n docs** (a real-looking Strapi token `f378c3…` and WhatsApp token `EAANVrun…` appear in `n8n/DEPLOYMENT_GUIDE.md`) | **Critical security risk** — see §8 |
| G5 | **Inter-stage data passed via regex-scraped console output** | Brittle; a log-format change silently breaks provisioning |
| G6 | **One droplet per store** (2 vCPU / 2 GB) with Strapi+Postgres(+sometimes n8n) co-located | Cost scales linearly; no resource pooling; n8n on the Strapi box competes for RAM |
| G7 | **No central observability** of the fleet (some per-store health/security workflows exist, but no cross-store dashboard) | Can’t see fleet status at a glance; failures found reactively |
| G8 | **Payments are Cash-on-Delivery only**; Stripe wired but disabled | Leaves card revenue + automated reconciliation on the table |

---

## 7. What to do next — prioritized roadmap (with recommended approach)

### 🔴 P0 — Stop the bleeding (security & reliability)
1. **Rotate every committed secret immediately** and purge them from history (`git filter-repo`/BFG). This now includes the Strapi/WhatsApp tokens in `maisamstore@fluffy/n8n/DEPLOYMENT_GUIDE.md`. Move all secrets to Jenkins credentials / n8n credentials / per-droplet env files generated at runtime — never commit real values. *Best way:* a secrets manager (Doppler / Vault / DO + GitHub secrets) + a single `provision.env` rendered per build.
2. **Replace the regex-console-output contracts** with a JSON artifact written to a known path / returned via the Jenkins REST API.

### 🟠 P1 — Consolidate the front door & productize the automation
3. **Consolidate the two landing repos** into one (`-main` is the live one with the working `create-website` form + `api/proxy-jenkins`). Archive/redirect the stock one. Add a **provisioning status page** so customers see progress (queued → backend ready → storefront deploying → live).
4. **Make the n8n_workflow repo the single source of truth**: move the `maisamstore@fluffy/n8n` suite there, de-duplicate the copy in `Ecom`.
5. **Auto-import the Telegram workflows during provisioning.** Have `install_n8n` import the JSONs via the **n8n REST API / CLI** and inject the per-store **Telegram bot token + Strapi token + AI keys** as n8n credentials programmatically. This converts the killer feature from a manual step into a guaranteed one.
6. **Self-service / pooled Telegram bot creation** to remove the support-team bottleneck.

### 🟡 P2 — Consolidate & scale economically
7. **Standardize on Strapi; deprecate the Sanity path.** Migrate remaining Sanity stores; delete Gen-1 hardcoded-token code.
8. **Introduce a fleet dashboard / control center**: a central Strapi (already referenced as `STRAPI_CENTRAL_URL`) that logs every deployment and aggregates each store’s health/security/analytics workflows (which already exist per-store) into one ops view — plus a merchant-facing slice.
9. **Reduce per-store cost**: move n8n onto one shared multi-tenant automation host; and/or containerize stores onto a shared cluster (DOKS/Kubernetes) instead of one droplet each.
10. **Turn on real payments**: enable the existing Stripe integration as an opt-in per store (plus a local processor), with automated order reconciliation.

### 🟢 P3 — Differentiate further
11. **Template gallery & theming** exposed in the `create-website` form.
12. **Lean into the AI-in-chat advantage**: the Gemini photo→product pipeline, AI pricing, and weekly AI sales summaries pushed to Telegram are strong differentiators — polish and market them.
13. **Custom domains self-serve** (HeapNames DNS) with automated SSL.

---

## 8. Security hardening checklist (do this first)

- [ ] Rotate: `KHALIL123er` (SSH/DB/n8n), Strapi admin `khalildaibes1@gmail.com` / `Yy123456`, the committed **Vercel token**, Strapi `APP_KEYS`/`JWT_SECRET`/salts, and any **WhatsApp / Strapi / Telegram / AI tokens** committed in source or docs (including `n8n/DEPLOYMENT_GUIDE.md` and `maisamstore` Gen-1 branches).
- [ ] Purge secrets from git history across all repos (BFG / `git filter-repo`).
- [ ] Unique, generated credentials **per droplet** (no shared static password).
- [ ] n8n: strong basic-auth password, `N8N_SECURE_COOKIE=true`, HTTPS only, and webhook IP allow-listing (Telegram/WhatsApp ranges per the deployment guide).
- [ ] Strapi: don’t pre-seed a full-access API token via SQL with predictable values; scope tokens to least privilege.
- [ ] Make all repos with infra code **private** and enable secret-scanning + push protection.
- [ ] Firewall: don’t expose Postgres `5432` to the world (currently `ufw allow 5432` + `listen_addresses='*'`) — restrict to the app host.

---

## 9. Repo-by-repo quick reference

**`tailwind-landing-page-template-main`** (live front door — *not in this session’s scope*):
- `app/(default)/create-website/page.tsx` — the build-a-store form
- `app/api/proxy-jenkins/` — server-side proxy that triggers the Jenkins `create_from_template` pipeline

**`Ecom`** (control plane) — work on branch `Jenkins-master`:
- `ecommerce/jobs/create_from_template/{jenkinsfile,create_from_template.py}` — master pipeline
- `ecommerce/jobs/set_up_strapi/…` + `ecommerce/common/api/digitalOcean/setup_strapi.sh` — backend provisioning
- `ecommerce/jobs/install_n8n/…` — n8n install

**`maisamstore`** — storefront + automation:
- Storefront: `lib/strapiClient.js`, `pages/api/strapi.js` (secure proxy), `pages/api/orders.js`, `pages/submitOrder.js`, `lib/seo.js`, `translations/translations.js`, `context/StateContext.js`
- **Automation (branch `fluffy`)**: `n8n/` — 20+ Telegram/AI workflow JSONs, `README.md`, `DEPLOYMENT_GUIDE.md`, `config-template.env`, `code-nodes/`, `build-telegram-*.js`, `setup-telegram-webhook.sh`
- Per-directory `AGENTS.md` files document the architecture

**`ecommerce-strapi`** — `maisam-makeup-ecommerce-strapi/`:
- `config/{database,server,plugins,middlewares}.ts`, `add_collections.js` (schema generator), `Dockerfile`
- Store schemas on per-store branches (`aroob-clothes-project`, `wafa_beauty`, `restorant`, …)

**`tailwind-landing-page-template`** (this repo) — stock Cruip template; current home of this documentation.

---

*This document was generated from a full read-through of the accessible repositories (default + representative branches) plus maintainer-provided pointers to `tailwind-landing-page-template-main` (out of session scope) and `maisamstore@fluffy/n8n`. Where the live system diverges from the original description, the divergence is called out explicitly in §6 so the roadmap reflects reality, not assumptions.*
