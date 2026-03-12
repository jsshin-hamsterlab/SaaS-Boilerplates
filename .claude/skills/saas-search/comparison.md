# Search Engine Comparison

> Verified against official product and pricing pages in March 2026. Re-check vendor pricing before making a production commitment.

---

## Overview

| Feature | PostgreSQL FTS | Algolia | Meilisearch | Typesense | Orama |
|---------|---------------|---------|-------------|-----------|-------|
| **Hosting** | Supabase / self-managed Postgres | Managed SaaS | Managed + self-host | Managed + self-host | Browser + edge + cloud |
| **License** | PostgreSQL | Proprietary | MIT | GPL-3.0 | Apache 2.0 |
| **Entry pricing** | Uses existing DB | Build free tier | Build $30/mo | Resource-based cloud | Free + paid cloud tiers |
| **Typo tolerance** | Manual (`pg_trgm`) | Excellent | Excellent | Excellent | Good |
| **Facets / filters** | Manual SQL | Excellent | Strong | Excellent | Good |
| **Vector / hybrid search** | Via `pgvector`, separate setup | AI search features on paid plans | Supported, especially in cloud / embedders workflows | Native vector + hybrid search | Native hybrid / answer flows |
| **RAG / conversational** | Build it yourself | Partial via ecosystem / AI products | Cloud AI features | Native conversational search in v29 | Core platform focus |
| **Natural-language query parsing** | Manual | Partial via AI features | Limited / custom | Native in v29 | Custom / platform-driven |
| **React UI ecosystem** | None | InstantSearch | Bring your own UI | InstantSearch adapter + UI libs | Bring your own UI |
| **Tenant isolation** | SQL filters + RLS | Secured API keys | Tenant tokens | Scoped API keys | App-level filters / separate indexes |
| **Best fit** | SQL-native SaaS search | Managed product search | Open-source app search | Open-source hybrid search | Docs / help center / AI answers |

---

## PostgreSQL Full-Text Search

**Type**: Built into your existing Postgres / Supabase stack  
**Cost**: $0 beyond the database resources you already pay for

### Pros

- Zero new infrastructure and zero vendor lock-in
- Easy to keep multi-tenant with SQL filters and Supabase RLS
- Works well with Prisma 6 via `$queryRaw`
- Great for internal dashboards, admin search, and early-stage SaaS search
- Can be extended with `pg_trgm` or `pgvector` if requirements grow

### Cons

- Typo tolerance and autocomplete require extra work
- Facets, analytics, synonyms, and relevance tuning are manual
- Large-scale search workloads compete with OLTP database traffic
- Search UX features arrive slower than with dedicated engines

### Best for

SaaS products with modest search volumes, strict tenant scoping, and a strong preference for staying inside the existing Supabase/Postgres architecture.

---

## Algolia

**Type**: Fully managed SaaS  
**Website**: `algolia.com`

### Pricing snapshot

| Plan | Current public positioning |
|------|----------------------------|
| Build | Free tier with 10K search requests/month and 1M records |
| Grow | Usage-based, 10K searches + 100K records included, up to 10 rules/index |
| Grow Plus | Usage-based, same baseline, adds AI Synonyms, AI Ranking, Advanced Personalization, 10,000 rules/index (announced October 2025) |
| Elevate | Custom pricing (annual contract), NeuralSearch, AI collections, smart groups, real-time personalization, 99.999% SLA |

Algolia’s public pricing page currently shows Grow search overages at `$0.50 / 1K` requests and Grow Plus at `$1.75 / 1K`, with records overage at `$0.40 / 1K` beyond the included record quota. A startup program offers $10,000 in free search credits.

### Pros

- Best managed developer experience in this set
- InstantSearch remains the fastest way to ship polished search UI
- Strong analytics, merchandising, synonyms, recommendations, and relevance tooling
- Secured API keys and index controls are mature
- Good option when search is customer-facing and revenue-critical

### Cons

- Becomes the most expensive option at scale
- No self-hosting path
- AI-heavy features are concentrated in the higher tiers
- Vendor lock-in is real if you rely heavily on ranking rules and merchandising workflows

### Best for

Teams that want the most turnkey managed experience and can justify paying for premium search UX.

---

## Meilisearch

**Type**: Open-source + managed cloud  
**License**: MIT  
**Website**: `meilisearch.com`

### Pricing snapshot

| Plan | Price | Included usage |
|------|-------|----------------|
| Build | $30/month | 50K searches, 100K documents |
| Pro | $300/month | 250K searches, 1M documents |
| Resource-based | Variable | Provision CPU/RAM directly |
| Self-hosted | Free | Unlimited, infra cost only |
| Trial | 14 days | No credit card |

### What changed recently

- **v1.12**: 2x faster document insertion, 4x faster incremental updates, 1.5x faster embedding generation; new `facetSearch` and `prefixSearch` index settings to skip unused data structures; new Batches API
- **v1.13**: AI-powered search (semantic and hybrid) is now **stable** — no longer behind the experimental flag. Dumpless upgrades from v1.12+. Federated search across multiple Meilisearch instances via `/multi-search`.
- Cloud positioning now emphasizes AI-powered search, including semantic, hybrid, conversational, and multimodal workflows
- The product is increasingly a bridge between classic app search and AI search

### Pros

- Excellent typo tolerance and developer ergonomics
- MIT license and strong self-host story
- Good managed entry point at $30/month
- Tenant tokens work well for SaaS isolation
- Easier than Elasticsearch/OpenSearch for most boilerplates

### Cons

- React UI ecosystem is still lighter than Algolia’s
- Advanced AI flows are strongest in cloud-oriented setups
- You still own ops if you self-host

### Best for

Teams that want open-source search first, with a clean path into hybrid or semantic search later.

---

## Typesense

**Type**: Open-source + managed cloud  
**License**: GPL-3.0  
**Website**: `typesense.org`

### Pricing snapshot

- Cloud pricing is resource-based, not per-search
- New accounts get `720` free cluster hours plus `10GB` bandwidth
- Small shared clusters start around `$7/month`
- A `4GB` shared cluster is roughly `$58/month`
- High-availability clusters multiply the base infrastructure cost

### What changed recently

Typesense v29 materially changes the comparison:

- Native **vector search**
- Native **conversational search (RAG)**
- Native **natural-language search**
- **Image search**, **voice query**, **federated multi-search**, **analytics**, and **JOINs**
- Expanded support for Azure OpenAI and Google Gemini in conversation models

### Pros

- Predictable infrastructure pricing compared with request-based vendors
- Excellent facets and filtering
- Strong modern feature set for hybrid search without leaving open source
- Scoped search keys make multi-tenant SaaS patterns straightforward
- InstantSearch adapter keeps migration friction low for Algolia-style UIs

### Cons

- GPL-3.0 requires legal review for some commercial use cases
- Smaller ecosystem than Algolia
- Managed UX is more infrastructure-oriented than product-oriented

### Best for

Teams that want open-source search with modern vector/RAG capabilities and cost control.

---

## Orama

**Type**: Browser + edge + managed cloud  
**License**: Apache 2.0  
**Website**: `orama.com`

### Pricing snapshot

- Public pricing now shows `Free`, `Pro`, `Scale`, and `Enterprise` tiers
- The pricing page is calculator-driven and highly interactive, so verify exact totals before budgeting
- Open-source / browser use remains free

### What changed recently

- Product messaging is now centered on **search + RAG**
- Cloud platform focuses on AI answers, retrieval, and developer-friendly deployment
- Orama is increasingly positioned as a search layer for docs, copilots, and knowledge bases rather than only tiny in-browser indexes

### Pros

- Great zero-infra story for browser and edge use cases
- Good fit for docs, support centers, and knowledge retrieval
- Apache 2.0 license for OSS usage
- Strong option when you want AI answers without building a full search cluster

### Cons

- Less mature ecosystem than Algolia / Meilisearch / Typesense
- Large mutable datasets are still a weaker fit than dedicated cluster-based engines
- Exact paid pricing often depends on calculator inputs and usage profile

### Best for

Documentation sites, help centers, AI answer layers, and offline-capable search experiences.

---

## Quick Selection Guide

| Need | Recommendation |
|------|---------------|
| Lowest complexity with current stack | PostgreSQL FTS |
| Managed enterprise search UX | Algolia |
| Open-source app search + typo tolerance | Meilisearch |
| Open-source hybrid search + fixed infra pricing | Typesense |
| Docs / AI answers / browser or edge search | Orama |
| Strict tenant-aware SQL filtering | PostgreSQL FTS |
| Strongest open-source future-proofing | Meilisearch or Typesense |

---

## Competitor Watchlist

These are worth mentioning in 2026 even though they are not the default recommendation for this boilerplate:

- **Azure AI Search**: managed hybrid/vector search for Azure-first teams
- **Amazon OpenSearch Serverless**: strong choice for AWS-native orgs that already know OpenSearch
- **Elastic Cloud**: powerful, broad, and usually heavier than this boilerplate needs
- **Turbopuffer**: newer vector-plus-search infrastructure to watch for AI-heavy products
