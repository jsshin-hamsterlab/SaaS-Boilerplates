# /search

Full-text and hybrid search configuration skill for this Next.js 16 + Prisma 6 + Supabase SaaS boilerplate.

## Services Covered

| Service | Type | Best For |
|---------|------|----------|
| PostgreSQL FTS | Built-in | Small-to-medium SaaS apps already on Supabase/Postgres |
| Algolia | Hosted SaaS | Managed enterprise search, InstantSearch UI, AI merchandising |
| Meilisearch | Managed + Self-hosted | Open-source search with typo tolerance and growing AI/hybrid features |
| Typesense | Managed + Self-hosted | Predictable resource pricing, facets, vector/hybrid/RAG search |
| Orama | Browser + Edge + Cloud | Zero-infra search, docs/help centers, AI answers, offline-capable apps |

---

## Decision Flowchart

```text
How many searchable records do you have?
├── < 50K records
│   ├── Want zero extra infrastructure? → PostgreSQL FTS
│   ├── Need typo tolerance / facets? → Meilisearch or Typesense
│   └── Need browser-only / offline search? → Orama OSS
└── > 50K records
    ├── Want fully managed search with strong UI tooling? → Algolia
    ├── Want open-source + cloud/self-host flexibility? → Meilisearch
    ├── Want fixed resource pricing + RAG/vector search? → Typesense
    └── Mostly docs / help center / AI answers? → Orama Cloud
```

```text
Deployment preference?
├── No extra infrastructure → PostgreSQL FTS or Orama OSS
├── Managed cloud → Algolia, Meilisearch Cloud, Typesense Cloud, Orama Cloud
└── Self-hosted → Meilisearch or Typesense
```

```text
Special requirements?
├── InstantSearch UI + merchandising → Algolia
├── Open-source typo-tolerant search → Meilisearch
├── Vector / hybrid / RAG / natural-language search → Typesense
├── Browser / edge / offline search → Orama
└── SQL-native tenant-aware search → PostgreSQL FTS
```

---

## Recommendation for This Boilerplate

**Start with PostgreSQL FTS** when search is useful but not yet product-defining. It keeps everything inside Supabase/Postgres, works well with Prisma `$queryRaw`, and makes tenant scoping straightforward.

**Upgrade to Meilisearch** when you want open-source typo tolerance, faster autocomplete, faceting, and a clear migration path from pure keyword search into hybrid or semantic search.

**Choose Typesense** when you want open-source search with predictable cluster pricing plus modern features like vector search, conversational search (RAG), natural-language query parsing, and strong faceting.

**Choose Algolia** when you want the most polished managed experience: InstantSearch, merchandising, analytics, recommendations, and AI features without running your own cluster.

**Choose Orama** when you want an edge/browser-first search stack, AI answers for docs or knowledge bases, or the option to ship a search experience with almost no backend infrastructure.

---

## Interactive Setup Flow

When invoked without arguments, show this menu:

```text
Which search engine do you want to add?

  1. PostgreSQL FTS  — Free, uses the existing Prisma + Postgres stack
                       Best for: < 50K records, strict tenant isolation, no extra infra
  2. Meilisearch     — Open-source, typo-tolerant, $30/mo Build cloud entry
                       Best for: app search, autocomplete, open-source-first teams
  3. Typesense       — Open-source, faceted, vector / RAG / NL search, resource-priced cloud
                       Best for: faceted SaaS search with predictable infra cost
  4. Algolia         — Managed SaaS, Build free tier, strong UI + AI merchandising
                       Best for: enterprise UX, merchandising, managed operations
  5. Orama           — Browser + edge + cloud, OSS + hosted plans, AI answers
                       Best for: docs, help centers, offline search, zero-infra prototypes

Enter a number or service name (for example: "meilisearch", "typesense", "postgres-fts"):
```

After selection, scan project state, then configure the chosen service.

---

## Project State Scan

```bash
# Check for existing search setup
test -f src/lib/search.ts && echo "src/lib/search.ts: found" || echo "src/lib/search.ts: not found"
grep -E "^(ALGOLIA_|MEILISEARCH_|TYPESENSE_|ORAMA_)" .env.local 2>/dev/null | sed 's/=.*/=<set>/'
grep -E "(algoliasearch|meilisearch|typesense|@orama)" package.json 2>/dev/null || echo "No search packages installed"

# Check Prisma schema for FTS candidates
grep -n "String" prisma/schema.prisma | head -20
```

---

## Competitor Watchlist

These are not the primary recommendations for this boilerplate, but they are worth knowing about in 2026:

- **Azure AI Search** for Microsoft-heavy stacks that want managed hybrid + vector search.
- **Amazon OpenSearch Serverless** for AWS-native teams that want Lucene/OpenSearch compatibility.
- **Elastic Cloud** for observability-heavy teams that also need advanced search.
- **Turbopuffer** for teams evaluating newer vector-plus-search infrastructure.

For detailed comparisons, see [comparison.md](./comparison.md).
For code examples, see [examples.md](./examples.md).
For step-by-step setup, see [setup-guide.md](./setup-guide.md).
For pricing details, see [pricing.md](./pricing.md).
For migration guides, see [migration.md](./migration.md).
For common questions, see [faq.md](./faq.md).
