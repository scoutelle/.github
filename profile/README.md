# Scoutelle

Curated US outlet deals for shoppers in Georgia — a retro-arcade, Georgian and English storefront ([scoutelle.com](https://scoutelle.com)) paired with multi-agent LangGraph deal intelligence. It combines exact-size discovery, live landed-cost estimates in GEL, and Keepz checkout with a Telegram-approved fulfillment pipeline. Orders ship via U.S. forwarding addresses under a cross-border mediator model with no customer returns.

---

## Repositories

| Repository | Visibility | Stack | Description |
|---|---|---|---|
| **[`scoutelle/scoutelle`](https://github.com/scoutelle/scoutelle)** | Private | Go 1.27 · React 19 · TanStack Router · Tailwind CSS 4 | Core monorepo — retro-arcade bilingual storefront, Go API (Chi + Huma v2), native identity (`/api/auth/v1`), RediSearch catalog, Keepz checkout, and River fulfillment workers |
| **[`scoutelle/scoutelle-agent`](https://github.com/scoutelle/scoutelle-agent)** | Public | Python 3.15+ · LangGraph · Gemini API · uv | Autonomous deal intelligence service — UCP catalog discovery (`agentsku-ucp`), buyer evidence research with Gemini, deterministic consensus labeling, and direct `/internal/agent/v1` publishing |
| **[`scoutelle/.github`](https://github.com/scoutelle/.github)** | Public | Markdown | Organization profile and platform architecture documentation |

---

## Platform Architecture

```mermaid
flowchart TB
    Shopper["Shopper browser"] -->|HTTPS| Nginx["Nginx reverse proxy"]
    Nginx -->|Storefront| Frontend["React 19 · TanStack Router · Tailwind CSS 4"]
    Nginx -->|"/api/* · /api/auth/v1/* · webhooks · sitemap · robots"| API["Go 1.27 API · Chi and Huma v2<br/>Native Identity · Catalog · Cart · Keepz Checkout"]
    API -->|Catalog, carts & session cache| Redis[("Redis 8 (AOF) · RediSearch")]
    API -->|Users, sessions, orders, coins & River jobs| Postgres[("PostgreSQL 19 · River job queue")]
    API <-->|Payment links and webhooks| Keepz["Keepz"]
    API -->|Payment FX| BOG["Bank of Georgia"]
    API -->|Customs FX| NBG["National Bank of Georgia"]
    Agent["scoutelle-agent (Python · LangGraph, Gemini & UCP)"] -->|"/internal/agent/v1: leases, research, watchlist, publish"| API
    Agent -->|UCP catalog discovery via MCP| Retailers["Vetted U.S. retailers"]
    Agent -->|Buyer evidence| Sources["Retailer pages and web sources"]
    Worker["scoutelle-worker (Go River workers)<br/>Fulfillment · price alerts · catalog sync · cleanup"] -->|Jobs & state machine| Postgres
    Worker -->|Catalog price sync| Redis
    Worker -->|Stock checks and UCP checkout| Retailers
    Worker -->|Tariff and flight data| Forwarders["Georgian forwarders"]
    Worker <-->|Purchase cards and approvals| Telegram["Private Telegram chat"]
```

---

## Checkout, Fulfillment & UCP

```mermaid
sequenceDiagram
    autonumber
    actor Shopper
    participant Storefront as Scoutelle storefront and API
    participant Keepz
    participant Queue as PostgreSQL and River
    participant Worker as Fulfillment worker
    actor Operator as Telegram operator
    participant Retailer as U.S. retailer

    Shopper->>Storefront: Sign in (/api/auth/v1) and add an exact variant
    Storefront-->>Shopper: Freeze the GEL quote with shipping, freight and service fee
    Shopper->>Storefront: Start Keepz payment
    Storefront->>Retailer: Verify live variant availability and price
    Storefront->>Keepz: Create payment link
    Shopper->>Keepz: Pay
    Keepz->>Storefront: Confirm payment by webhook
    Storefront->>Queue: Record payment and enqueue fulfillment (InsertTx)
    Worker->>Queue: Claim fulfillment job
    Worker->>Retailer: Recheck variants and request UCP checkout
    Worker-->>Operator: Send purchase card for approval
    Operator->>Worker: Approve purchase
    Worker-->>Operator: Provide checkout link and forwarding address
    Operator->>Retailer: Pay on the retailer's checkout page
    Worker->>Queue: Record retailer order number and close the job
```

- **Live UCP (`2026-08-25`):** Catalog search (`search_catalog`), live variant/price verification (`lookup_catalog`), and checkout session creation (`create_checkout`) run over UCP after resolving each store's `/.well-known/ucp` profile. The worker falls back to a prefilled retailer cart permalink when a store refuses a session, and operators can enter the retailer order number in Telegram when manual confirmation is needed.
- **Planned AP2 (`v0.2`):** As vetted U.S. retailers advertise AP2 in their UCP profiles, fulfillment payment will transition from manual operator checkout to signed AP2 mandates.

---

## Deal Intelligence & Platform Capabilities

```mermaid
flowchart LR
    Discover["Discover candidates via UCP (agentsku-ucp)"] --> Dedupe["Deduplicate by product model"]
    Dedupe --> PreFilter["Pre-filter offers in code"]
    PreFilter --> Research["Gather buyer evidence and extract quoted claims with Gemini"]
    Research --> Verify["Verify quotes and assign evidence labels in code"]
    Verify --> Gate["Score discount, quality, fit and landed cost"]
    Gate -->|Qualifying offers| Publish["POST /internal/agent/v1/catalog/publish → Redis Search"]
    Gate -->|Near misses| Watch["Watchlist sync → Hourly no-LLM store rechecks"]
    Watch -->|Passes gates| Publish
```

- **Evidence-backed labels:** The agent ([`scoutelle-agent`](https://github.com/scoutelle/scoutelle-agent)) verifies extracted buyer quotes against their sources. Labels such as *runs small*, *durable*, and *pilling* require agreement across at least three independent sources.
- **Deterministic publishing:** Code evaluates discount, fit, quality, and estimated landed cost before publishing synchronously through `/internal/agent/v1`. Near misses go onto a watchlist for hourly no-LLM rechecks, and sold-out or repriced sizes are hidden automatically.
- **Native Go Identity:** Session cookies (hashed in PostgreSQL and cached in Redis), Argon2id passwords, 6-digit email codes, and Google & Facebook OAuth with PKCE are handled natively by the Go backend under `/api/auth/v1`.
- **Curated retailers:** Vetted U.S. outlets including ShopWSS, Gymshark, Hat Club, Vera Bradley Outlet, and BaubleBar.
- **Landed costs & customs transparency in GEL:** Payments use the live **Bank of Georgia (BOG)** commercial USD sell rate plus daily-scraped Georgian forwarder air-freight tariffs. Customs warnings use the official **National Bank of Georgia (NBG)** rate against Georgia's **300 GEL** threshold.
- **Scout Coins loyalty ledger:** Append-only PostgreSQL ledger awarding +50 Coins on signup (`signup_bonus`) and 1 Coin per $1 spent, redeemable (250 Coins) for a 0% service fee pass at checkout.

---

## Monorepo Workspaces

The private [main repository](https://github.com/scoutelle/scoutelle) contains the storefront, Go backend API, River workers, and Docker Compose orchestration (`compose.yaml` / `DEPLOY.md`). See the [main README](https://github.com/scoutelle/scoutelle/blob/main/README.md) for local setup and verification commands.

| Workspace | Purpose |
|---|---|
| **[`frontend/`](https://github.com/scoutelle/scoutelle/tree/main/frontend)** | Standalone pnpm project for the bilingual (GE/EN) storefront built with React 19, Vite, TanStack Router, TanStack Query, and Tailwind CSS 4. Shared domain models, pricing logic, and translations live in `src/shared/`; Nginx reverse proxy config lives in `deploy/` |
| **[`backend/`](https://github.com/scoutelle/scoutelle/tree/main/backend)** | Layered Go 1.27 API (Chi + Huma v2), native identity (`/api/auth/v1`), `/internal/agent/v1` agent boundary, RediSearch catalog, Keepz checkout, unified River worker (`scoutelle-worker`), and Telegram fulfillment bot |
