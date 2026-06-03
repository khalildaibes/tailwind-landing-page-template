# 🛍️ Auto-Provisioned SaaS E-Commerce Platform

> **One-line pitch:** A business owner fills in a form, clicks **“Build my store,”** and a few minutes later they have a fully working, branded, tri-lingual (Arabic / Hebrew / English) online shop — backend, automation, and storefront all provisioned automatically — that they then run day-to-day **from a Telegram chat**.

This document is the single source of truth for how the whole platform fits together. It spans **six repositories** that each own one slice of the stack. It describes what exists today (verified against the code), the gaps between the vision and the current implementation, and a prioritized plan for what to build next.

---

## 1. What this platform is

This is a **“done-for-you store factory.”** Instead of a customer using a drag-and-drop builder, the platform **clones and customizes a proven storefront template per business** and stands up dedicated infrastructure for each one. The result is a real, independently-deployed e-commerce site (its own domain, its own backend, its own database) rather than a tenant row in a shared app.

The model is already **live and generating revenue**, with ~27 customer branches across verticals: **makeup/beauty, clothing/fashion, restaurants, auto-parts, and cleaning supplies** — primarily serving the **Arabic- and Hebrew-speaking SMB market in Israel & the West Bank** (currency is ILS ₪, delivery zones `ARAB_48` and `West_Bank`).

---

## 2. The six repositories at a glance

| Repo | Role | State |
|------|------|-------|
| **`tailwind-landing-page-template`** | Public marketing / sign-up site (the “front door”) | Next.js 15 / React 19 / Tailwind 4 — currently the **stock Cruip template**; the build-a-store form is **not yet wired** here |
| **`Ecom`** | **Control plane** — Jenkins pipelines + Python automation that orchestrate everything. Also hosts the Telegram↔Strapi↔AI n8n workflow JSON | Active. Real logic lives on the **`Jenkins-master`** branch |
| **`ecommerce-strapi`** | The **Strapi 5 CMS backend** deployed per-store on its own droplet | Active. **Branch-per-store** model. Dockerized (`khalil123er/ecomstrapi`) |
| **`maisamstore`** | The customer-facing **storefront template** (Next.js) cloned & customized per business | Active. ~27 customer branches. Two backend generations (Sanity → Strapi) |
| **`n8n_workflow`** | Intended home for n8n automation exports | **Empty** — workflows currently live in `Ecom`, not here |
| **`ecommerce`** | Legacy name placeholder from 2021 | **Empty** — safe to ignore/archive |

---

## 3. End-to-end provisioning flow

When a business signs up, the master Jenkins pipeline **`create_from_template`** (in `Ecom`, branch `Jenkins-master`) runs the following:

```
  ┌─────────────────────────────┐
  │ Landing page “Build store”  │  business name, email, phone, address,
  │ form  (tailwind-landing-…)  │  logo, products file, CSS, category,
  └──────────────┬──────────────┘  backend choice (Stripe=Strapi / Sanity)
                 │  triggers Jenkins job
                 ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  Ecom / create_from_template  (Jenkins + Python control plane)   │
  └───────┬───────────────┬───────────────┬───────────────┬─────────┘
          │               │               │               │
          ▼               ▼               ▼               ▼
   (1) Generate     (2) Provision    (3) Install      (4) Clone &
   business config   backend          automation       deploy storefront
   JSON (AI-         (Strapi path)    (n8n)            (maisamstore)
   translated)      │                │                │
                    ▼                ▼                ▼
          DigitalOcean droplet   n8n on :5678     git clone maisamstore
          (Frankfurt, 2vCPU)     (PM2, OpenAI     → new feature/<biz>
          ubuntu-22-04           key injected)    branch → replace
          ──────────────────                      placeholders (Strapi
          setup_strapi.sh:                         URL+token, business
          • clone ecommerce-strapi                 name, phone, logo) →
          • PostgreSQL + DB                         commit + push →
          • Node 20 (nvm) + PM2                     ┌──────────────┐
          • Nginx :80 → :1337                       │ Vercel deploy│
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

### 4.3 Automation & Telegram CRUD (`Ecom` repo: `n8n-telegram-strapi-ai-workflow.json`, `strapi-telegram-crud-system/`)
- An **n8n workflow** lets the business owner manage the store **entirely from a Telegram chat** — the support team creates a Telegram bot and hands its token to n8n.
- Supported chat operations: **add product, update product, resolve issues/orders, and manage sales** — using natural-language messages parsed by an **OpenAI/LLM node**, which then calls the store’s Strapi API.
- This is the platform’s **killer differentiator**: the merchant never logs into an admin panel; they just text the bot.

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
9. **Integration creds** — EmailJS, WhatsApp Cloud API, Stripe.

---

## 6. Known gaps & technical debt (honest assessment)

These are the deltas between the described vision and what is actually committed:

| # | Gap | Impact |
|---|-----|--------|
| G1 | **Landing page is the stock Cruip template** — no build-store form, no Jenkins trigger | The funnel’s front door doesn’t exist in code; sign-ups must currently be done manually / via Jenkins directly |
| G2 | **`n8n_workflow` repo is empty**; the Telegram workflow lives in `Ecom` and is **not auto-imported** by any Jenkins job (only the OpenAI key is injected) | Telegram automation is a **manual setup step** per store, not provisioned |
| G3 | **Two backend generations coexist** (Sanity vs Strapi) across maisamstore branches | Maintenance burden; inconsistent behavior; harder onboarding |
| G4 | **Hardcoded secrets committed in plain text** across `Ecom` and Gen-1 `maisamstore` branches: SSH/DB/n8n password `KHALIL123er`, Strapi admin creds, a Vercel token, Strapi app keys/JWT secrets, and live API/WhatsApp tokens in source | **Critical security risk** — see §8 |
| G5 | **Inter-stage data passed via regex-scraped console output** | Brittle; a log-format change silently breaks provisioning |
| G6 | **One droplet per store** (2 vCPU / 2 GB) with Strapi+Postgres(+sometimes n8n) co-located | Cost scales linearly; no resource pooling; n8n on the Strapi box competes for RAM |
| G7 | **No central observability** of deployed stores (health, uptime, sales) | Can’t see fleet status; failures discovered reactively |
| G8 | **Payments are Cash-on-Delivery only**; Stripe wired but disabled | Leaves card revenue + automated reconciliation on the table |

---

## 7. What to do next — prioritized roadmap (with recommended approach)

### 🔴 P0 — Stop the bleeding (security & reliability)
1. **Rotate every committed secret immediately** and purge them from history (`git filter-repo`/BFG). Move all secrets to Jenkins credentials + per-droplet env files generated at runtime. *Best way:* introduce a secrets manager (Doppler, HashiCorp Vault, or at minimum DigitalOcean + GitHub Actions secrets) and a single `provision.env` template rendered per build — never commit real values.
2. **Replace the regex-console-output contracts** with a small JSON artifact written to a known path / returned via the Jenkins REST API. *Best way:* have each job emit `result.json` and have the parent read it as a build artifact instead of scraping stdout.

### 🟠 P1 — Close the funnel (make the product self-serve)
3. **Build the real “Build my store” form** in `tailwind-landing-page-template` and wire it to the Jenkins pipeline. *Best way:* add a Next.js API route (`app/api/build-store/route.ts`) that authenticates and calls the Jenkins `buildWithParameters` endpoint (or, better, an intermediary queue — see #5). Collect: business name, vertical/template, contact, logo upload, language, domain.
4. **Add a provisioning status page** so the customer sees progress (queued → backend ready → storefront deploying → live) instead of waiting blind.

### 🟠 P1 — Productize the automation
5. **Auto-import the n8n Telegram workflow during provisioning.** Move the workflow JSON into the (currently empty) `n8n_workflow` repo as the source of truth, then have `install_n8n` import it via the **n8n REST API / CLI** and inject the per-store Telegram bot token + Strapi token as n8n credentials programmatically. This turns the platform’s best feature from a manual step into a guaranteed one.
6. **Self-service Telegram bot creation** (via BotFather automation or a pre-provisioned bot pool) to remove the support-team bottleneck.

### 🟡 P2 — Consolidate & scale economically
7. **Standardize on Strapi; deprecate the Sanity path.** Migrate remaining Sanity stores; delete Gen-1 hardcoded-token code. One backend = far less maintenance.
8. **Introduce a fleet dashboard / control center**: a central Strapi (already referenced as `STRAPI_CENTRAL_URL`) that logs every deployment and polls each store’s `/healthz`, sales totals, and droplet status. Surface it to ops *and* (a slice of it) to merchants.
9. **Reduce per-store cost**: move n8n off the Strapi droplet onto one shared automation host (multi-tenant n8n), and/or containerize stores onto a shared cluster (DOKS/Kubernetes) instead of one droplet each.
10. **Turn on real payments**: enable the existing Stripe integration as an opt-in per store (and add a local processor for the region), with automated order reconciliation.

### 🟢 P3 — Differentiate further
11. **Template gallery & theming**: expose multiple verticals/themes in the build form; let merchants pick colors/fonts.
12. **AI everywhere the merchant already is**: product description/translation generation, image background removal, and sales insights pushed to Telegram weekly.
13. **Custom domains self-serve** (the README mentions HeapNames DNS) with automated SSL.

---

## 8. Security hardening checklist (do this first)

- [ ] Rotate: `KHALIL123er` (SSH/DB/n8n), Strapi admin `khalildaibes1@gmail.com` / `Yy123456`, the committed **Vercel token**, Strapi `APP_KEYS`/`JWT_SECRET`/salts, and any **WhatsApp / Strapi API tokens** committed in `maisamstore` Gen-1 branches.
- [ ] Purge secrets from git history across all repos (BFG / `git filter-repo`).
- [ ] Unique, generated credentials **per droplet** (no shared static password).
- [ ] n8n: set a strong basic-auth password, enable `N8N_SECURE_COOKIE=true`, and put it behind HTTPS.
- [ ] Strapi: do not pre-seed a full-access API token via SQL with predictable values; scope tokens to least privilege.
- [ ] Make all repos with infra code **private** and add secret-scanning + push protection.
- [ ] Firewall: don’t expose Postgres `5432` to the world (`ufw allow 5432` + `listen_addresses='*'` is currently open) — restrict to the app host.

---

## 9. Repo-by-repo quick reference

**`Ecom`** (control plane) — work on branch `Jenkins-master`:
- `ecommerce/jobs/create_from_template/{jenkinsfile,create_from_template.py}` — master pipeline
- `ecommerce/jobs/set_up_strapi/…` + `ecommerce/common/api/digitalOcean/setup_strapi.sh` — backend provisioning
- `ecommerce/jobs/install_n8n/…` — n8n install
- `n8n-telegram-strapi-ai-workflow.json`, `strapi-telegram-crud-system/` — Telegram CRUD automation

**`ecommerce-strapi`** — `maisam-makeup-ecommerce-strapi/`:
- `config/{database,server,plugins,middlewares}.ts`, `add_collections.js` (schema generator), `Dockerfile`
- Store schemas on per-store branches (`aroob-clothes-project`, `wafa_beauty`, `restorant`, …)

**`maisamstore`** — storefront:
- `lib/strapiClient.js`, `pages/api/strapi.js` (secure proxy), `pages/api/orders.js`, `pages/submitOrder.js`
- `lib/seo.js` (per-business identity), `translations/translations.js`, `context/StateContext.js`
- Per-directory `AGENTS.md` files document the architecture

**`tailwind-landing-page-template`** — marketing front door (this repo):
- `components/hero-home.tsx`, `components/cta.tsx`, `app/(auth)/…` — where the build-store form should be wired

---

*This document was generated from a full read-through of all six repositories (default + representative branches). Where the live system diverges from the original description, the divergence is called out explicitly in §6 so the roadmap reflects reality, not assumptions.*
