# Search FAQ

Common questions about adding and managing search in this boilerplate.

---

### Q: How do I keep my search index in sync with Prisma database mutations?

The most reliable approach depends on your tolerance for complexity and consistency lag.

**Option 1: Fire-and-forget in Server Actions (simplest)**

Call index sync after every Prisma mutation in your Server Actions. Non-blocking — search index may lag a few seconds, but the user action completes immediately.

```typescript
// src/actions/posts.ts
export async function createPost(data: CreatePostInput) {
  const user = await requireAuth()
  const post = await prisma.post.create({ data: { ...data, userId: user.id } })

  // Fire-and-forget: don't await, don't block the user
  indexPost(post.id).catch(err => console.error('Search sync failed:', err))

  revalidatePath('/dashboard/posts')
  return { success: true, id: post.id }
}
```

**Option 2: Background queue (reliable, recommended for production)**

Use Upstash QStash to enqueue an index update job. The queue retries on failure.

```typescript
import { Client } from '@upstash/qstash'
const qstash = new Client({ token: process.env.QSTASH_TOKEN! })

// In Server Action
await qstash.publishJSON({
  url: `${process.env.NEXT_PUBLIC_URL}/api/search-sync`,
  body: { action: 'index', postId: post.id },
})
```

```typescript
// src/app/api/search-sync/route.ts
export async function POST(req: Request) {
  const { action, postId } = await req.json()
  if (action === 'index') await indexPost(postId)
  return new Response('ok')
}
```

**Option 3: PostgreSQL FTS (no sync needed)**

`tsvector` columns with `GENERATED ALWAYS AS ... STORED` update automatically when the row is written. No external sync required — this is the primary advantage of PostgreSQL FTS.

---

### Q: Should I use PostgreSQL FTS or a dedicated search engine for my SaaS?

Start with PostgreSQL FTS if:
- Your dataset is under 100K records
- You don't need typo tolerance (or can accept `LIKE '%term%'` fuzzy matching via `pg_trgm`)
- You want zero additional infrastructure cost
- Search is not a core differentiating feature

Migrate to Meilisearch or Typesense when:
- Users complain about missing results due to typos
- You need faceted filtering (e.g., filter by category + price range)
- Search response time becomes noticeable (>200ms on complex queries)
- You need search analytics to understand what users are looking for

Migrate to Algolia when:
- You need AI-powered relevance, synonyms, and personalization
- You want a managed service with 99.999% SLA and dedicated support
- You need InstantSearch UI components with minimal frontend work

---

### Q: How do I implement faceted search (filters + counts)?

Faceted search shows filter options with result counts (e.g., "Category: Articles (42), Tutorials (18)").

**PostgreSQL FTS (manual aggregation)**:

```typescript
const facets = await prisma.$queryRaw`
  SELECT
    category,
    COUNT(*) as count
  FROM "posts"
  WHERE search_vector @@ to_tsquery('english', ${tsQuery})
  GROUP BY category
  ORDER BY count DESC
`
```

**Meilisearch (built-in)**:

```typescript
const results = await meiliIndex.search(query, {
  facets: ['category', 'status'],  // Returns counts automatically
  filter: selectedCategory ? `category = "${selectedCategory}"` : undefined,
})
// results.facetDistribution: { category: { articles: 42, tutorials: 18 } }
```

**Typesense (built-in, with InstantSearch adapter)**:

```typescript
const results = await typesenseSearch.collections('posts').documents().search({
  q: query,
  query_by: 'title,content',
  facet_by: 'category,status',
  filter_by: selectedCategory ? `category:=${selectedCategory}` : undefined,
})
// results.facet_counts: [{ field_name: 'category', counts: [...] }]
```

---

### Q: How do I implement autocomplete / search-as-you-type?

Autocomplete requires fast responses (<100ms) and prefix matching.

**PostgreSQL FTS with prefix search**:

```typescript
// Use :* suffix for prefix matching in tsquery
const tsQuery = query.trim() + ':*'  // "prog" matches "programming", "progress"
```

**Meilisearch** — autocomplete works by default. Just call `.search(partialQuery)` — Meilisearch handles prefix matching automatically. As of v1.13, AI-powered semantic search is stable (no experimental flag needed). Use a debounced input to avoid too many requests.

**Typesense** — also handles prefix matching automatically. Set `query_by` to the fields you want to search.

**Algolia** — use `searchClient.search()` with the Autocomplete.js library:

```bash
npm install @algolia/autocomplete-js @algolia/autocomplete-theme-classic
```

```typescript
import { autocomplete } from '@algolia/autocomplete-js'

autocomplete({
  container: '#autocomplete',
  getSources({ query }) {
    return [{
      sourceId: 'posts',
      getItems() {
        return postsIndex.search(query, { hitsPerPage: 5 })
          .then(({ hits }) => hits)
      },
      templates: {
        item({ item }) {
          return item.title
        },
      },
    }]
  },
})
```

**shadcn/ui Command palette** — see [examples.md](./examples.md) for a full debounced search-as-you-type component using `CommandDialog` that works with any search backend via a Server Action.

---

### Q: How do I implement multi-tenant search isolation (users only see their own data)?

Each service has a different mechanism:

**PostgreSQL FTS**: Add `AND user_id = ${userId}` to the WHERE clause. Simple and reliable.

**Meilisearch** — use tenant tokens:

```typescript
import { MeiliSearch } from 'meilisearch'

// Generate a tenant token server-side — valid only for this user's data
const tenantToken = client.generateTenantToken(
  searchApiKeyUid,           // UID of the search-only API key
  [{ indexesPattern: 'posts', filter: `userId = "${userId}"` }],
  { apiKey: adminKey, expiresAt: new Date(Date.now() + 3600 * 1000) }
)
// Send tenantToken to client — it can only search results where userId matches
```

**Typesense** — use scoped API keys:

```typescript
const scopedKey = client.keys().generateScopedSearchKey(
  process.env.TYPESENSE_SEARCH_KEY!,
  { filter_by: `userId:=${userId}`, expires_at: Math.floor(Date.now() / 1000) + 3600 }
)
// Send scopedKey to client
```

**Algolia** — use secured API keys:

```typescript
const securedKey = algoliaAdmin.generateSecuredApiKey(
  process.env.ALGOLIA_SEARCH_KEY!,
  { filters: `userId:${userId}`, validUntil: Math.round(Date.now() / 1000) + 3600 }
)
```

For all approaches, generate the tenant/scoped/secured key in a Server Action and pass it to the client component. Never expose the admin key to the browser.

---

### Q: What is the best approach for multi-language search?

Multi-language support varies significantly across search engines:

**Algolia**: Best support. Automatic language detection, 70+ language-specific tokenizers including CJK (Chinese, Japanese, Korean). Configure via `indexLanguages` setting.

**Meilisearch**: Uses the ICU tokenizer for CJK and other scripts. Specify languages per index:

```typescript
await client.index('posts').updateSettings({
  dictionary: ['en', 'ja', 'zh'],  // Custom dictionary words
  // ICU tokenizer handles CJK automatically in recent versions
})
```

**PostgreSQL FTS**: Configure text search dictionary per query. Use `simple` for multilingual content (no stemming), or install additional dictionaries:

```sql
-- Use 'simple' for multilingual (no language-specific stemming)
to_tsvector('simple', content)
to_tsquery('simple', query)

-- Or use language-specific dictionaries where available
to_tsvector('japanese', content)  -- requires pg_bigm or similar extension
```

**Orama**: Basic multilingual support. For CJK, use the `@orama/tokenizers` package:

```typescript
import { createTokenizer } from '@orama/tokenizers/japanese'
const db = await create({
  schema: { ... },
  components: { tokenizer: createTokenizer() }
})
```

**Recommendation for CJK**: Algolia provides the smoothest CJK experience with zero configuration. For self-hosted options, Meilisearch with ICU tokenizer is the best open-source choice.

---

### Q: How do I handle search indexing for large initial datasets?

When adding search to an existing application with a large dataset, bulk import efficiently.

**PostgreSQL FTS**: No initial import needed — the `GENERATED ALWAYS AS ... STORED` column auto-populates when you add it. Running the `ALTER TABLE` migration processes all existing rows (may take time on large tables; run during a maintenance window or with `CONCURRENTLY` for the index):

```sql
-- Create index without locking the table (takes longer but non-blocking)
CREATE INDEX CONCURRENTLY "posts_search_vector_idx" ON "posts" USING GIN ("search_vector");
```

**Meilisearch / Typesense / Algolia**: Use batch import with chunking to avoid timeouts:

```typescript
// scripts/reindex-all.ts
const BATCH_SIZE = 1000
let cursor: string | undefined

do {
  const posts = await prisma.post.findMany({
    take: BATCH_SIZE,
    skip: cursor ? 1 : 0,
    cursor: cursor ? { id: cursor } : undefined,
    orderBy: { id: 'asc' },
    where: { status: 'published' },
  })

  if (posts.length === 0) break

  await meiliIndex.addDocuments(
    posts.map(p => ({ id: p.id, title: p.title, content: p.content, userId: p.userId }))
  )

  cursor = posts[posts.length - 1].id
  console.log(`Indexed batch ending at ${cursor}`)
} while (true)
```

Run this script during off-peak hours. Meilisearch processes documents asynchronously — use `waitForTask(task.taskUid)` if you need to confirm completion before proceeding.
