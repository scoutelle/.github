# Scoutelle

Scoutelle curates U.S. outlet deals for shoppers in Georgia. Its Georgian and English storefront combines exact-size discovery, landed-cost estimates in GEL, and Keepz checkout. A LangGraph and Gemini deal scout researches fit and quality before publication. Operators approve retailer purchases in Telegram, and orders ship via U.S. forwarding addresses. The cross-border model does not offer customer returns. [Visit Scoutelle](https://scoutelle.ge)

## Platform Architecture

```mermaid
flowchart TB
    Shopper["Shopper browser"] -->|HTTPS| Nginx["Nginx reverse proxy"]
    Nginx -->|Storefront| Frontend["React 19 · TanStack Router · Tailwind CSS 4"]
    Nginx -->|"/api/auth/*"| Auth["Better Auth · email OTP and sessions"]
    Nginx -->|"/api/* · sitemap · robots"| API["Go API · Chi and Huma"]
    API -->|Session validation| Auth
    Auth -->|User and session records| Postgres[("PostgreSQL · River job queue")]
    Auth -->|Session cache| Redis[("Redis · catalog search and carts")]
    API -->|Catalog and carts| Redis
    API -->|Orders, coin ledger and jobs| Postgres
    API <-->|Payment links and webhooks| Keepz["Keepz"]
    API -->|Payment FX| BOG["Bank of Georgia"]
    API -->|Customs FX| NBG["National Bank of Georgia"]
    Agent["Python · LangGraph and Gemini"] -->|Feeds, research and catalog outbox| Postgres
    Agent -->|UCP catalog discovery| Retailers["Vetted U.S. retailers"]
    Agent -->|Buyer evidence| Sources["Retailer pages and web sources"]
    Worker["Go workers · catalog, fulfillment, price alerts and checkout cleanup"] -->|Jobs and catalog outbox| Postgres
    Worker -->|Publish catalog updates| Redis
    Worker -->|Stock checks and UCP checkout| Retailers
    Worker -->|Tariff and flight data| Forwarders["Georgian forwarders"]
    Worker <-->|Purchase cards and approvals| Telegram["Private Telegram chat"]
```

## Checkout and Fulfillment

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

The worker can fall back to a prefilled retailer cart link. The operator can enter the retailer order number in Telegram when manual confirmation is needed.

## Deal Intelligence

```mermaid
flowchart LR
    Discover["Discover candidates through UCP"] --> Dedupe["Deduplicate by product model"]
    Dedupe --> Research["Gather buyer evidence and extract quoted claims with Gemini"]
    Research --> Verify["Verify quotes and assign evidence labels in code"]
    Verify --> Gate["Score discount, quality, fit and landed cost"]
    Gate -->|Qualifying offers| Outbox["PostgreSQL catalog outbox"]
    Outbox --> Catalog["Go catalog worker → Redis Search"]
    Recheck["Hourly stock and price checks without LLM calls"] --> Catalog
```

- **Evidence-backed labels.** The agent verifies extracted quotes against their sources. Labels such as *runs small* and *pilling* require agreement across at least three independent sources.
- **Deterministic publishing.** Code evaluates discount, fit, quality, and estimated landed cost. The storefront translates the resulting evidence labels into Georgian and English.
- **Curated retailers.** The retailer list includes ShopWSS, Gymshark, Hat Club, Vera Bradley Outlet, and BaubleBar.
- **Landed costs in GEL.** Checkout uses the Bank of Georgia commercial USD sell rate. Customs estimates use the official National Bank of Georgia rate, and the storefront flags offers near or above the configured 300 GEL threshold.

## Monorepo

The [main repository](https://github.com/bitumland/bitumland) contains the application, workers, and deployment configuration. See the [main README](https://github.com/bitumland/bitumland/blob/main/README.md) for local setup and verification commands.

| Workspace | Purpose |
|---|---|
| [`frontend/`](https://github.com/bitumland/bitumland/tree/main/frontend) | Bilingual storefront built with React, Vite, TanStack Router, TanStack Query, and Tailwind CSS |
| [`backend/`](https://github.com/bitumland/bitumland/tree/main/backend) | Go API, Redis Search catalog, Keepz checkout, River jobs, and Telegram fulfillment |
| [`auth/`](https://github.com/bitumland/bitumland/tree/main/auth) | Better Auth, email OTP, and session verification |
| [`agent/`](https://github.com/bitumland/bitumland/tree/main/agent) | Python deal discovery, LangGraph workflows, Gemini evidence extraction, and UCP catalog adapters |
| [`shared/`](https://github.com/bitumland/bitumland/tree/main/shared) | Shared TypeScript schemas, pricing logic, and Georgian and English translations |
| [`deploy/`](https://github.com/bitumland/bitumland/tree/main/deploy) | Deployment configuration, Nginx proxy, and Redis durability checks |
