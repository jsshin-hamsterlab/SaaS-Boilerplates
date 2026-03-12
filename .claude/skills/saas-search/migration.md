# Search Migration Guides

Migration paths between search engines and strategies for adding search to existing models.

---

## Adding Search to Existing Prisma Models

### When you have no search yet

The safest starting point is PostgreSQL FTS — no new infrastructure, works immediately.

#### Step 1: Identify Searchable Models

```bash
# Find models with string fields that users would search
grep -A 20 "^model " prisma/schema.prisma | grep "String"
```

Common candidates: `Post`, `Product`, `Article`, `User`, `Document`, `Note`

#### Step 2: Create FTS Migration

```bash
npx prisma migrate dev --create-only --name add_search_vector
```

Edit the migration file:

```sql
-- For a Post model with title + content
ALTER TABLE "posts"
  ADD COLUMN IF NOT EXISTS "search_vector" tsvector
  GENERATED ALWAYS AS (
    to_tsvector('english',
      coalesce(title, '') || ' ' || coalesce(content, '')
    )
  ) STORED;

CREATE INDEX IF NOT EXISTS "posts_search_vector_idx"
  ON "posts" USING GIN ("search_vector");

-- For a Product model with name + description + tags
ALTER TABLE "products"
  ADD COLUMN IF NOT EXISTS "search_vector" tsvector
  GENERATED ALWAYS AS (
    to_tsvector('english',
      coalesce(name, '') || ' ' ||
      coalesce(description, '') || ' ' ||
      coalesce(tags, '')
    )
  ) STORED;

CREATE INDEX IF NOT EXISTS "products_search_vector_idx"
  ON "products" USING GIN ("search_vector");
```

#### Step 3: Update schema.prisma

```prisma
model Post {
  id           String                   @id @default(cuid())
  title        String
  content      String
  searchVector Unsupported("tsvector")? @map("search_vector")
  @@map("posts")
}
```

#### Step 4: Create Server Action

```typescript
// src/actions/search.ts
'use server'
import { requireAuth } from '@/lib/supabase/server'
import { checkRateLimit } from '@/lib/rate-limit'
import { prisma } from '@/lib/prisma'

export async function search(query: string) {
  const user = await requireAuth()
  await checkRateLimit(user.id, 'api')

  if (!query.trim()) return []

  const tsQuery = query
    .trim()
    .split(/\s+/)
    .filter(Boolean)
    .map(w => `${w}:*`)
    .join(' & ')

  return prisma.$queryRaw`
    SELECT id, title, ts_rank(search_vector, to_tsquery('english', ${tsQuery})) AS rank
    FROM "posts"
    WHERE search_vector @@ to_tsquery('english', ${tsQuery})
      AND user_id = ${user.id}
    ORDER BY rank DESC
    LIMIT 20
  `
}
```

---

## Algolia → Meilisearch

### When to migrate

- Algolia costs become prohibitive at scale (>100K requests/month)
- You want open-source with self-hosting option
- You prefer predictable monthly pricing

### Step 1: Export Algolia Index

```typescript
// scripts/export-algolia.ts
import { algoliasearch } from 'algoliasearch'
import * as fs from 'fs'

const client = algoliasearch(
  process.env.ALGOLIA_APP_ID!,
  process.env.ALGOLIA_ADMIN_KEY!
)

async function exportIndex(indexName: string) {
  const allRecords: any[] = []

  await client.browseObjects({
    indexName,
    batch: (objects) => {
      allRecords.push(...objects)
    },
  })

  fs.writeFileSync(`./exports/${indexName}.json`, JSON.stringify(allRecords, null, 2))
  console.log(`Exported ${allRecords.length} records from ${indexName}`)
}

await exportIndex('posts')
```

### Step 2: Set Up Meilisearch

Follow [setup-guide.md](./setup-guide.md) for Meilisearch Cloud or Docker setup.

### Step 3: Import Data to Meilisearch

```typescript
// scripts/import-to-meilisearch.ts
import { MeiliSearch } from 'meilisearch'
import * as fs from 'fs'

const client = new MeiliSearch({
  host: process.env.MEILISEARCH_HOST!,
  apiKey: process.env.MEILISEARCH_ADMIN_KEY!,
})

const records = JSON.parse(fs.readFileSync('./exports/posts.json', 'utf-8'))

// Algolia uses objectID — Meilisearch uses id (or configurable primaryKey)
const documents = records.map((r: any) => ({
  id: r.objectID,  // Map objectID → id
  title: r.title,
  content: r.content,
  userId: r.userId,
  createdAt: r.createdAt,
}))

const task = await client.index('posts').addDocuments(documents, { primaryKey: 'id' })
await client.waitForTask(task.taskUid)
console.log(`Imported ${documents.length} documents`)
```

### Step 4: Map Algolia Settings to Meilisearch

| Algolia Setting | Meilisearch Equivalent |
|----------------|----------------------|
| `searchableAttributes` | `updateSearchableAttributes()` |
| `attributesForFaceting` | `updateFilterableAttributes()` |
| `customRanking` | `updateRankingRules()` / `updateSortableAttributes()` |
| `highlightPreTag` / `highlightPostTag` | `highlightPreTag` / `highlightPostTag` in search params |
| `hitsPerPage` | `limit` in search params |
| `filters` | `filter` in search params |
| AI ranking / merchandising | Usually re-model manually after migration |

```typescript
// Migrate index settings
await client.index('posts').updateSettings({
  searchableAttributes: ['title', 'tags', 'content'], // was searchableAttributes
  filterableAttributes: ['userId', 'status'],          // was attributesForFaceting
  sortableAttributes: ['createdAt'],
})
```

### Step 5: Update Search Client Code

```typescript
// Before (Algolia JavaScript client)
const results = await client.searchSingleIndex({
  indexName: 'posts',
  searchParams: {
    query,
    filters: `userId:${userId}`,
    attributesToHighlight: ['title'],
  },
})

// After (Meilisearch)
const results = await meiliIndex.search(query, {
  filter: `userId = "${userId}"`,
  attributesToHighlight: ['title'],
  highlightPreTag: '<mark>',
  highlightPostTag: '</mark>',
})
```

---

## Algolia → Typesense

### When to migrate

- You want open-source + Algolia InstantSearch UI compatibility
- Lower per-resource pricing vs. per-request Algolia pricing

### Step 1: Export Algolia Data

Same as Algolia → Meilisearch Step 1 above.

### Step 2: Set Up Typesense Collection

```typescript
// Map Algolia index settings to Typesense collection schema
await typesense.collections().create({
  name: 'posts',
  fields: [
    { name: 'id', type: 'string' },
    { name: 'title', type: 'string' },
    { name: 'content', type: 'string' },
    { name: 'userId', type: 'string', facet: true }, // was attributesForFaceting
    { name: 'createdAt', type: 'int64' },
    { name: 'embedding', type: 'float[]', num_dim: 1536, optional: true },
  ],
  default_sorting_field: 'createdAt',
})
```

### Step 3: Import Data

```typescript
const records = JSON.parse(fs.readFileSync('./exports/posts.json', 'utf-8'))

const documents = records.map((r: any) => ({
  id: r.objectID,
  title: r.title,
  content: r.content,
  userId: r.userId,
  createdAt: typeof r.createdAt === 'number' ? r.createdAt : new Date(r.createdAt).getTime(),
}))

await typesense.collections('posts').documents().import(documents, { action: 'create' })
```

### Step 4: Use Typesense InstantSearch Adapter

Typesense provides an Algolia InstantSearch adapter — minimal UI code changes needed:

```bash
npm install typesense-instantsearch-adapter react-instantsearch
```

```typescript
// Before (Algolia InstantSearch)
import algoliasearch from 'algoliasearch/lite'
import { InstantSearch, SearchBox, Hits } from 'react-instantsearch'

const searchClient = algoliasearch(APP_ID, SEARCH_KEY)

// After (Typesense adapter — near drop-in replacement)
import TypesenseInstantSearchAdapter from 'typesense-instantsearch-adapter'
import { InstantSearch, SearchBox, Hits } from 'react-instantsearch' // Same components

const adapter = new TypesenseInstantSearchAdapter({
  server: {
    apiKey: process.env.NEXT_PUBLIC_TYPESENSE_SEARCH_KEY!,
    nodes: [{ host: process.env.NEXT_PUBLIC_TYPESENSE_HOST!, port: 443, protocol: 'https' }],
  },
  additionalSearchParameters: {
    query_by: 'title,content',
  },
})

const searchClient = adapter.searchClient
// InstantSearch, SearchBox, Hits components are IDENTICAL
```

If you relied on Algolia AI ranking, re-implement the relevance layer explicitly with Typesense vector search, overrides, synonyms, or conversational search instead of expecting a one-click parity migration.

---

## Index Rebuild Strategies

### When to rebuild an index

- Schema changes (new searchable fields added)
- Ranking rule changes
- After bulk data import
- After data corruption or sync drift

### Safe Rebuild Pattern (Zero Downtime)

```typescript
// scripts/rebuild-index.ts
// Use an aliased index to rebuild without downtime

async function rebuildMeilisearchIndex() {
  const client = new MeiliSearch({ host: process.env.MEILISEARCH_HOST!, apiKey: process.env.MEILISEARCH_ADMIN_KEY! })

  const tempIndexName = `posts_rebuild_${Date.now()}`

  // 1. Create new temp index with correct settings
  await client.createIndex(tempIndexName, { primaryKey: 'id' })
  await client.index(tempIndexName).updateSettings({
    searchableAttributes: ['title', 'tags', 'content'],
    filterableAttributes: ['userId', 'status'],
  })

  // 2. Populate temp index from database
  const posts = await prisma.post.findMany({ where: { status: 'published' } })
  const task = await client.index(tempIndexName).addDocuments(
    posts.map(p => ({ ...p, createdAt: p.createdAt.toISOString() }))
  )
  await client.waitForTask(task.taskUid)

  // 3. Swap indexes atomically — no downtime
  await client.swapIndexes([{ indexes: ['posts', tempIndexName] }])

  // 4. Delete old index (now named tempIndexName after swap)
  await client.deleteIndex(tempIndexName)

  console.log(`Rebuilt posts index with ${posts.length} documents`)
}
```

### Keeping Index in Sync with Prisma

Add index sync calls in Server Actions after mutations:

```typescript
// src/actions/posts.ts
'use server'
import { prisma } from '@/lib/prisma'
import { indexPost, deletePostFromIndex } from '@/lib/search/sync'

export async function createPost(data: CreatePostInput) {
  const user = await requireAuth()

  const post = await prisma.post.create({ data: { ...data, userId: user.id } })

  // Sync to search index (non-blocking — don't await in critical path)
  indexPost(post.id).catch(err => console.error('Search index sync failed:', err))

  return { success: true, id: post.id }
}

export async function deletePost(postId: string) {
  const user = await requireAuth()
  await prisma.post.delete({ where: { id: postId, userId: user.id } })

  deletePostFromIndex(postId).catch(err => console.error('Search index delete failed:', err))
  return { success: true }
}
```

For higher reliability, use a queue (Upstash QStash) instead of fire-and-forget.
