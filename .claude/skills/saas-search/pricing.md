# Search Engine Pricing Reference

> Pricing verified from public vendor pages in March 2026 where available. Treat modeled infrastructure numbers as directional and re-check before budgeting.

---

## Public Pricing Snapshot

| Service | Public entry point | Notes |
|---------|--------------------|-------|
| PostgreSQL FTS | $0 | Uses your existing Supabase / Postgres plan |
| Algolia | Build free tier | 10K search requests/month, 1M records |
| Meilisearch | Build $30/month | 50K searches, 100K documents |
| Typesense | Resource-based cloud | 720 free hours for new accounts, then cluster pricing |
| Orama | Free + paid tiers | Pricing page lists Free, Pro, Scale, Enterprise |

---

## Free / Trial Comparison

| Service | Free / Trial Offer | Self-Host Option |
|---------|--------------------|------------------|
| PostgreSQL FTS | Unlimited within your DB | Yes |
| Algolia | Build free tier | No |
| Meilisearch | 14-day cloud trial, no card required | Yes |
| Typesense | 720 free cluster hours + 10GB bandwidth | Yes |
| Orama | Free cloud tier + free OSS/browser usage | Yes |

---

## Vendor-Specific Detail

### PostgreSQL FTS

- No direct search vendor bill
- Real cost is database compute, storage, and operational headroom
- Cheapest option until search traffic starts competing with core transactional workloads

### Practical budget guidance

Use PostgreSQL FTS first if search is not yet a core product surface. Move off it when:

- search latency starts affecting your database
- you need typo tolerance, facets, synonyms, or search analytics
- your team spends more engineering time tuning SQL than shipping product features

---

### Algolia

#### Public list pricing

| Plan | Included | Key Features |
|------|----------|--------------|
| Build | 10K search requests/month, 1M records | Free, development only, API rate limited |
| Grow | 10K searches + 100K records | Pay-as-you-go, up to 10 rules/index |
| Grow Plus | 10K searches + 100K records | AI Synonyms, AI Ranking, Advanced Personalization, 10,000 rules/index (launched Oct 2025) |
| Elevate | Custom (annual contract) | NeuralSearch, AI collections, smart groups, real-time personalization, 99.999% SLA |

#### Public overage pricing

- Grow searches: `$0.50 / 1K`
- Grow Plus searches: `$1.75 / 1K`
- Records overage: `$0.40 / 1K` beyond the included record allowance

#### Startup program

Algolia offers a startup program providing $10,000 in free search credits for pre-revenue startups.

#### Cost intuition

| Monthly search volume | Likely Algolia posture |
|-----------------------|------------------------|
| 10K | Build may be enough |
| 100K | Grow becomes a real monthly line item |
| 1M | Algolia is usually the most expensive option in this comparison |

#### When the price is worth it

Algolia makes sense when search UX directly affects conversion, revenue, or merchandising outcomes and the managed product surface is more valuable than raw infrastructure savings.

---

### Meilisearch

#### Public list pricing

| Plan | Price | Included |
|------|-------|----------|
| Build | $30/month | 50K searches, 100K documents |
| Pro | $300/month | 250K searches, 1M documents |
| Resource-based projects | Variable | Provision CPU/RAM directly |
| Self-hosted | Free software | Pay only infra |

#### Budget guidance

| Monthly search volume | Likely Meilisearch posture |
|-----------------------|----------------------------|
| 10K | Build is the normal cloud entry point |
| 100K | Compare Build overages vs Pro vs resource-based |
| 1M | Resource-based or self-hosted usually becomes the conversation |

#### Why teams pick it

- Much cheaper entry point than managed enterprise search
- Strong open-source fallback if cloud spend becomes an issue
- Good midpoint between PostgreSQL FTS and a heavier Lucene/OpenSearch deployment

---

### Typesense

#### Public cloud positioning

- Resource-priced clusters, not per-request billing
- Intro credit: `720` free hours + `10GB` bandwidth for new accounts
- Approximate shared-cluster prices:
  - `0.5GB`: about `$7/month`
  - `2GB`: about `$29/month`
  - `4GB`: about `$58/month`
  - `8GB`: about `$116/month`

#### Budget guidance

| Monthly search volume | Likely Typesense posture |
|-----------------------|--------------------------|
| 10K | Small shared cluster |
| 100K | Usually still cheap relative to request-priced vendors |
| 1M | Often remains cost-effective if the cluster size is right |

#### Why teams pick it

Typesense is easiest to justify financially when:

- traffic is high but query patterns are predictable
- you need facets plus hybrid/vector search
- you prefer infra pricing to usage-based pricing

---

### Orama

#### Public pricing posture

- Public page currently lists: `Free`, `Pro`, `Scale`, `Enterprise`
- Open-source / browser-first usage remains free
- The hosted pricing page is calculator-driven and can show additional usage components, so confirm exact totals before promising a budget

#### Budget guidance

| Use case | Likely Orama posture |
|----------|----------------------|
| Small docs/help center | Free tier or OSS may be enough |
| AI answer experiences | Paid cloud tiers become relevant quickly |
| Large fast-changing app search | Usually compare against Typesense / Meilisearch instead |

#### Why teams pick it

You are usually paying Orama for convenience around AI retrieval and hosted answer/search workflows, not just raw keyword search.

---

## Self-Hosted Cost Estimates

Self-hosting is still the cheapest path for sustained volume if your team can operate the service.

### Meilisearch self-hosting

| VPS | Approx monthly cost | Typical use |
|-----|----------------------|-------------|
| 4GB VPS | ~$6-24 | Small-to-medium search clusters |
| 8GB VPS | ~$12-30 | Higher document counts / heavier autocomplete |

### Typesense self-hosting

| Setup | Approx monthly cost | Typical use |
|-------|---------------------|-------------|
| Single 4GB node | ~$6-24 | Most early SaaS workloads |
| 3-node HA cluster | ~$18-72+ | Production HA |

---

## Budget Recommendation by Stage

| Stage | Recommended default |
|-------|---------------------|
| MVP / early SaaS | PostgreSQL FTS |
| Growth app search | Meilisearch Build or small Typesense cluster |
| High-volume faceted / hybrid search | Typesense |
| Managed premium search UX | Algolia |
| Docs / AI answers / zero-infra | Orama |

---

## Bottom Line

- **Cheapest to start**: PostgreSQL FTS
- **Best managed UX**: Algolia
- **Best open-source entry point**: Meilisearch
- **Best predictable high-volume pricing**: Typesense
- **Best docs / answer-engine angle**: Orama
