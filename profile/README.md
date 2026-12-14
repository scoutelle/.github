# Scoutelle

Curated US outlet deals for shoppers in Georgia — a retro-arcade, Georgian and English storefront ([scoutelle.com](https://scoutelle.com)) paired with multi-agent LangGraph deal intelligence. It combines exact-size discovery, live landed-cost estimates in GEL, and Keepz checkout with a Telegram-approved fulfillment pipeline. Orders ship via U.S. forwarding addresses under a cross-border mediator model with no customer returns.

Alongside the platform, Scoutelle builds open-source agentic commerce tooling for **UCP (Universal Commerce Protocol)** and **AP2 (Agent Payments Protocol)**.

---

## Repositories

| Repository | Visibility | Stack | Description |
|---|---|---|---|
| **[`scoutelle/ucp-ap2`](https://github.com/scoutelle/ucp-ap2)** | Public (MIT) | Python 3.15+ | Isolated protocol framework for **UCP (`2026-08-25`)** and **AP2 (`v0.2`)** with MCP/REST transports, RFC 9421 signatures, and SD-JWT mandates |
| **[`scoutelle/scoutelle`](https://github.com/scoutelle/scoutelle)** | Private | TypeScript · Go 1.27 · Python | Core monorepo — retro-arcade bilingual storefront, Go API & River workers, Better Auth service, multi-agent LangGraph deal intelligence, shared schemas, and deployment config |
| **[`scoutelle/.github`](https://github.com/scoutelle/.github)** | Public | Markdown | Organization profile and platform architecture documentation |

---

## Open-Source SDK: `ucp-ap2`

[`scoutelle/ucp-ap2`](https://github.com/scoutelle/ucp-ap2) is a standalone, zero-coupling Python **3.15+** runtime for building UCP and AP2 clients and servers on top of official `ucp-sdk` Pydantic models. Scoutelle's deal agent adopts `ucp-ap2` for UCP discovery and MCP transport, while keeping the library free of hardcoded stores, currencies, or storefront rules.

- **UCP `2026-08-25`:** SSRF-guarded `/.well-known/ucp` discovery (`SafeHTTPSHostPolicy` / `AllowlistHostPolicy`), version and capability negotiation, checkout state machine, **MCP (Streamable HTTP)** and **REST** transports behind a unified `UCPTransport` protocol, and **RFC 9421** HTTP Message Signatures with **RFC 9530** `Content-Digest` for requests and order webhooks.
- **AP2 `v0.2`:** Human-Present and Human-Not-Present delegated checkout and payment mandates using **SD-JWT** (`dc+sd-jwt` / `kb+sd-jwt`, `ES256`/`ES384`/`ES512`), detached JWS merchant authorization over **RFC 8785** JCS, constraint verification, atomic payment ledger, and receipt JWTs.
- **Hexagonal Architecture:** Dependencies point inward (`core`, `ucp`, `ap2`, `jose` never import web frameworks or adapters). Includes the `Shop` facade, a 12-step `RequestPipeline`, Starlette ASGI factories (`mcp.create_app` / `rest.create_app`), high-level async `UCPClient` with `CircuitBreaker`, exact ISO 4217 minor-unit `Money`, and reusable contract test suites.

See the [`ucp-ap2` README](https://github.com/scoutelle/ucp-ap2/blob/main/README.md) for installation, quick-start examples, API reference, and architecture diagrams.

---

## Platform Architecture

```mermaid
flowchart TB
    Shopper["Shopper browser"] -->|HTTPS| Nginx["Nginx reverse proxy"]
    Nginx -->|Storefront| Frontend["React 19 · TanStack Router · Tailwind CSS 4"]
    Nginx -->|"/api/auth/*"| Auth["Better Auth · email OTP and sessions"]
    Nginx -->|"/api/* · sitemap · robots"| API["Go 1.27 API · Chi and Huma v2"]
    API -->|Session validation| Auth
    Auth -->|User and session records| Postgres[("PostgreSQL 19 · River job queue")]
    Auth -->|Session cache| Redis[("Redis 8 · catalog search and carts")]
    API -->|Catalog and carts| Redis
    API -->|Orders, coin ledger and jobs| Postgres
    API <-->|Payment links and webhooks| Keepz["Keepz"]
    API -->|Payment FX| BOG["Bank of Georgia"]
    API -->|Customs FX| NBG["National Bank of Georgia"]
    Agent["Python · LangGraph, Gemini & ucp-ap2"] -->|Feeds, research and catalog outbox| Postgres
    Agent -->|UCP catalog discovery via MCP| Retailers["Vetted U.S. retailers"]
    Agent -->|Buyer evidence| Sources["Retailer pages and web sources"]
    Worker["Go workers · catalog, fulfillment, price alerts and checkout cleanup"] -->|Jobs and catalog outbox| Postgres
    Worker -->|Publish catalog updates| Redis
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

    Shopper->>Storefront: Sign in and add an exact variant
    Storefront-->>Shopper: Freeze the GEL quote with shipping, freight and service fee
    Shopper->>Storefront: Start Keepz payment
    Storefront->>Retailer: Verify live variant availability and price
    Storefront->>Keepz: Create payment link
    Shopper->>Keepz: Pay
    Keepz->>Storefront: Confirm payment by webhook
    Storefront->>Queue: Record payment and enqueue fulfillment
    Worker->>Queue: Claim fulfillment job
    Worker->>Retailer: Recheck variants and request UCP checkout
    Worker-->>Operator: Send purchase card for approval
    Operator->>Worker: Approve purchase
    Worker-->>Operator: Provide checkout link and forwarding address
    Operator->>Retailer: Pay on the retailer's checkout page
    Worker->>Queue: Record retailer order number and close the job
```

- **Live UCP (`2026-08-25`):** Catalog search (`search_catalog`), live variant/price verification (`lookup_catalog`), and checkout session creation (`create_checkout`) run over UCP after resolving each store's `/.well-known/ucp` profile. The worker falls back to a prefilled retailer cart permalink when a store refuses a session, and operators can enter the retailer order number in Telegram when manual confirmation is needed.
- **Planned AP2 (`v0.2`):** As vetted U.S. retailers advertise AP2 in their UCP profiles, fulfillment payment will transition from manual operator checkout to signed AP2 mandates powered by `ucp-ap2`.

---

## Deal Intelligence & Platform Capabilities

```mermaid
flowchart LR
    Discover["Discover candidates via UCP (ucp-ap2)"] --> Dedupe["Deduplicate by product model"]
    Dedupe --> Research["Gather buyer evidence and extract quoted claims with Gemini"]
    Research --> Verify["Verify quotes and assign evidence labels in code"]
    Verify --> Gate["Score discount, quality, fit and landed cost"]
    Gate -->|Qualifying offers| Outbox["PostgreSQL catalog outbox"]
    Outbox --> Catalog["Go catalog worker → Redis Search"]
    Recheck["Hourly stock and price checks without LLM calls"] --> Catalog
```

- **Evidence-backed labels:** The agent verifies extracted buyer quotes against their sources. Labels such as *runs small*, *durable*, and *pilling* require agreement across at least three independent sources.
- **Deterministic publishing:** Code evaluates discount, fit, quality, and estimated landed cost before publishing, and hourly no-LLM rechecks hide sold-out or repriced sizes automatically.
- **Curated retailers:** Vetted U.S. outlets including ShopWSS, Gymshark, Hat Club, Vera Bradley Outlet, and BaubleBar.
- **Landed costs & customs transparency in GEL:** Payments use the live **Bank of Georgia (BOG)** commercial USD sell rate plus daily-scraped Georgian forwarder air-freight tariffs. Customs warnings use the official **National Bank of Georgia (NBG)** rate against Georgia's **300 GEL** threshold.
- **Scout Coins loyalty ledger:** Append-only PostgreSQL ledger awarding +50 Coins on signup and 1 Coin per $1 spent, redeemable (250 Coins) for a 0% service fee pass at checkout.

---

## Monorepo Workspaces

The private [main repository](https://github.com/scoutelle/scoutelle) contains the platform services, workers, and deployment configuration. See the [main README](https://github.com/scoutelle/scoutelle/blob/main/README.md) for local setup and verification commands.

| Workspace | Purpose |
|---|---|
| [`frontend/`](https://github.com/scoutelle/scoutelle/tree/main/frontend) | Bilingual (GE/EN) storefront built with React 19, Vite, TanStack Router, TanStack Query, and Tailwind CSS 4 |
| [`backend/`](https://github.com/scoutelle/scoutelle/tree/main/backend) | Go 1.27 API (Chi + Huma v2), Redis Search catalog, Keepz checkout, River workers, and Telegram fulfillment bot |
| [`auth/`](https://github.com/scoutelle/scoutelle/tree/main/auth) | Better Auth microservice with passwordless email OTP and session verification |
| [`agent/`](https://github.com/scoutelle/scoutelle/tree/main/agent) | Python deal discovery, LangGraph workflows, Gemini evidence extraction, and UCP adapters built on `ucp-ap2` |
| [`shared/`](https://github.com/scoutelle/scoutelle/tree/main/shared) | Shared TypeScript schemas (Zod), pricing/fee logic, and Georgian/English translations |
| [`deploy/`](https://github.com/scoutelle/scoutelle/tree/main/deploy) | Docker Compose orchestration, Nginx reverse proxy, and Redis durability checks |
