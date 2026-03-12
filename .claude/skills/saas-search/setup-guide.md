# Search Setup Guide

Step-by-step setup for each search service in this Next.js 16 + Prisma 6 + Supabase boilerplate.

---

## PostgreSQL Full-Text Search

No additional services required — uses the existing Prisma + Supabase PostgreSQL stack.

### 1. Add GIN Index via Custom Migration

```bash
# Create an empty migration (do NOT use prisma migrate dev to auto-generate)
npx prisma migrate dev --create-only --name add_fts_index
```

Edit the generated file in `prisma/migrations/<timestamp>_add_fts_index/migration.sql`:

```sql
-- Full-text search index on posts table
-- Adjust column names to match your actual schema

ALTER TABLE "posts"
  ADD COLUMN IF NOT EXISTS "search_vector" tsvector
  GENERATED ALWAYS AS (
    to_tsvector('english',
      coalesce(title, '') || ' ' ||
      coalesce(content, '')
    )
  ) STORED;

CREATE INDEX IF NOT EXISTS "posts_search_vector_idx"
  ON "posts" USING GIN ("search_vector");
```

Apply the migration:

```bash
npx prisma migrate deploy  # production
# or
npx prisma migrate dev     # local dev (will prompt for shadow DB)
```

### 2. Update `schema.prisma`

Add the `Unsupported` column to prevent Prisma from deleting the GIN index on next migration:

```prisma
model Post {
  id           String                    @id @default(cuid())
  title        String
  content      String
  searchVector Unsupported("tsvector")?  @map("search_vector")

  @@map("posts")
}
```

### 3. Create the Search Function

Create `src/lib/search/postgres-fts.ts` — see [examples.md](./examples.md) for the full implementation.

### Troubleshooting PostgreSQL FTS

| Issue | Cause | Fix |
|-------|-------|-----|
| GIN index missing after `prisma migrate` | Prisma regenerated migration | Use `--create-only` and add index manually |
| `syntax error at or near ":"` | Raw `to_tsquery()` input was malformed | Prefer `websearch_to_tsquery()` for user-entered strings |
| Search returns no results | Wrong text search config (language) | Try `simple` instead of `english` for multilingual |
| Search is slow | GIN index not used | Run `EXPLAIN ANALYZE` — verify index scan is used |
| `column "search_vector" of relation does not exist` | Migration not applied | Run `npx prisma migrate deploy` |

---

## Algolia

### 1. Create Account and Index

1. Go to [algolia.com](https://algolia.com) → Sign up → Create application
2. Dashboard → **Indices** → **Create Index** → name it (e.g., `posts`)
3. Dashboard → **Settings → API Keys** → copy:
   - **Application ID**
   - **Search-Only API Key** (public, safe for client-side)
   - **Admin API Key** (private, server-side only)

### 2. Install

```bash
npm install algoliasearch react-instantsearch
```

### 3. Environment Variables

```bash
# .env.local
ALGOLIA_APP_ID=your_app_id
ALGOLIA_ADMIN_KEY=your_admin_api_key   # Server-side only
NEXT_PUBLIC_ALGOLIA_APP_ID=your_app_id
NEXT_PUBLIC_ALGOLIA_SEARCH_KEY=your_search_only_key  # Safe for browser
```

### 4. Initialize Client

```typescript
// src/lib/search/algolia.ts
import 'server-only'
import { algoliasearch } from 'algoliasearch'

export const algoliaAdmin = algoliasearch(
  process.env.ALGOLIA_APP_ID!,
  process.env.ALGOLIA_ADMIN_KEY!
)

export const postsIndexName = 'posts'
```

### 5. Configure Index Settings

```typescript
// Run once: scripts/setup-algolia.ts
import { algoliaAdmin, postsIndexName } from '@/lib/search/algolia'

await algoliaAdmin.setSettings({
  indexName: postsIndexName,
  indexSettings: {
    searchableAttributes: ['title', 'tags', 'content'],
    attributesForFaceting: ['filterOnly(userId)', 'filterOnly(status)'],
    customRanking: ['desc(createdAt)'],
    highlightPreTag: '<mark>',
    highlightPostTag: '</mark>',
  },
})
```

### 6. Index Data

```typescript
// Index a single record
await algoliaAdmin.saveObjects({
  indexName: postsIndexName,
  objects: [{
    objectID: post.id,
    title: post.title,
    content: post.content,
    userId: post.userId,
    createdAt: post.createdAt.getTime(),
  }],
})

// Batch index
await algoliaAdmin.saveObjects({
  indexName: postsIndexName,
  objects: posts.map(p => ({
    objectID: p.id,
    ...p,
    createdAt: p.createdAt.getTime(),
  })),
})
```

### Troubleshooting Algolia

| Issue | Cause | Fix |
|-------|-------|-----|
| `403 Forbidden` | Using Search Key for admin ops | Use Admin API Key on server-side |
| Records not appearing | Wrong `objectID` | Ensure `objectID` is set (not `id`) |
| Search returns 0 results | Index empty | Run index population script |
| Quota exceeded | Over 10K requests on Build free tier | Upgrade to Grow or Grow Plus |

---

## Meilisearch

### Option A: Self-Hosted (Docker)

```bash
# docker-compose.yml addition
services:
  meilisearch:
    image: getmeili/meilisearch:latest
    ports:
      - "7700:7700"
    environment:
      MEILI_MASTER_KEY: "your-master-key-here"
      MEILI_ENV: "development"  # or "production"
    volumes:
      - meilisearch_data:/meili_data

volumes:
  meilisearch_data:
```

```bash
docker-compose up -d meilisearch
```

```bash
# .env.local
MEILISEARCH_HOST=http://localhost:7700
MEILISEARCH_ADMIN_KEY=your-master-key-here
MEILISEARCH_SEARCH_KEY=  # Generate a search-only key after setup
```

Generate a search-only key (run once):

```bash
curl -X POST 'http://localhost:7700/keys' \
  -H 'Authorization: Bearer your-master-key-here' \
  -H 'Content-Type: application/json' \
  --data-binary '{
    "description": "Search-only key",
    "actions": ["search"],
    "indexes": ["posts"],
    "expiresAt": null
  }'
```

### Option B: Meilisearch Cloud

1. Go to [cloud.meilisearch.com](https://cloud.meilisearch.com) → Create project
2. Choose **Build** ($30/month, 50K searches + 100K docs), **Pro** ($300/month, 250K searches + 1M docs), or a resource-based project
3. Copy **Host URL**, **Default Admin API Key**, **Default Search API Key**

```bash
# .env.local
MEILISEARCH_HOST=https://ms-xxx.sfo.meilisearch.io
MEILISEARCH_ADMIN_KEY=your_admin_key
MEILISEARCH_SEARCH_KEY=your_search_only_key
```

### Install

```bash
npm install meilisearch
```

### Configure Index

```typescript
// scripts/setup-meilisearch.ts
import { MeiliSearch } from 'meilisearch'

const client = new MeiliSearch({
  host: process.env.MEILISEARCH_HOST!,
  apiKey: process.env.MEILISEARCH_ADMIN_KEY!,
})

const task = await client.index('posts').updateSettings({
  searchableAttributes: ['title', 'tags', 'content'],
  filterableAttributes: ['userId', 'status'],
  sortableAttributes: ['createdAt'],
})

await client.waitForTask(task.taskUid)
console.log('Meilisearch configured')
```

Optional: if you are enabling hybrid search, add embedders in the same settings payload and keep the provider API key server-side only.

### Troubleshooting Meilisearch

| Issue | Cause | Fix |
|-------|-------|-----|
| `invalid_api_key` | Wrong key type | Use admin key for writes, search key for reads |
| `index_not_found` | Index doesn't exist | Call `addDocuments()` first — creates index implicitly |
| Search results stale | Index not updated | Call `addDocuments()` after Prisma mutations |
| Docker container exits | Low memory | Meilisearch needs ~512MB RAM minimum |
| `MEILI_ENV=production` blocks admin API | Correct behavior | Use master key for admin in production |

---

## Typesense

### Option A: Self-Hosted (Docker)

```bash
docker run -d \
  -p 8108:8108 \
  -v /tmp/typesense-data:/data \
  typesense/typesense:latest \
  --data-dir /data \
  --api-key=your-typesense-api-key \
  --enable-cors
```

```bash
# .env.local
TYPESENSE_HOST=localhost
TYPESENSE_PORT=8108
TYPESENSE_PROTOCOL=http
TYPESENSE_ADMIN_KEY=your-typesense-api-key
TYPESENSE_SEARCH_KEY=  # Create a scoped search-only key
```

### Option B: Typesense Cloud

1. Go to [cloud.typesense.org](https://cloud.typesense.org) → Create cluster
2. Choose RAM/CPU configuration (0.5GB RAM starts at ~$7/month)
3. New accounts get 720 free hours + 10GB bandwidth
4. Copy **Host**, **Port** (443), and **API Key**

If you want vector search, conversational search, or natural-language search, make sure the cluster is on a current v29-compatible release.

```bash
# .env.local
TYPESENSE_HOST=xxx.a1.typesense.net
TYPESENSE_ADMIN_KEY=your_admin_key
TYPESENSE_SEARCH_KEY=your_search_only_key
```

### Install

```bash
npm install typesense
```

### Create Collection

```typescript
// scripts/setup-typesense.ts
import Typesense from 'typesense'

const client = new Typesense.Client({
  nodes: [{ host: process.env.TYPESENSE_HOST!, port: 443, protocol: 'https' }],
  apiKey: process.env.TYPESENSE_ADMIN_KEY!,
  connectionTimeoutSeconds: 5,
})

// Delete existing collection if re-creating
try {
  await client.collections('posts').delete()
} catch {}

await client.collections().create({
  name: 'posts',
  fields: [
    { name: 'id', type: 'string' },
    { name: 'title', type: 'string' },
    { name: 'content', type: 'string' },
    { name: 'tags', type: 'string', optional: true },
    { name: 'userId', type: 'string', facet: true },
    { name: 'status', type: 'string', facet: true },
    { name: 'createdAt', type: 'int64' },
  ],
  default_sorting_field: 'createdAt',
})

console.log('Typesense collection created')
```

### Create Scoped Search Key

```typescript
// Generate a search-only key that can only search the 'posts' index
const searchKey = await client.keys().create({
  description: 'Search-only key for posts',
  actions: ['documents:search'],
  collections: ['posts'],
})
console.log('Search key:', searchKey.value)
```

### Troubleshooting Typesense

| Issue | Cause | Fix |
|-------|-------|-----|
| `Connection refused` (self-hosted) | Container not running | `docker ps` to verify, check logs |
| `ObjectNotFound: Collection posts not found` | Collection not created | Run `setup-typesense.ts` script |
| `Field \`id\` not found` | Schema mismatch | Delete collection and recreate with correct schema |
| Search returns empty | No documents indexed | Run full reindex |
| `Request failed with status code 429` | API rate limited | Upgrade cluster or reduce request frequency |

---

## Orama

### Option A: In-Browser (Zero Infrastructure)

```bash
npm install @orama/orama
```

No environment variables needed. Build the index from your data at runtime.

### Option B: Orama Cloud

1. Go to [orama.com](https://orama.com) → Create account
2. Create a new index → choose data source (REST API webhook, database, docs sync, and so on)
3. Copy **Endpoint**, **Private API Key** for indexing, and **Public API Key** for browser search

```bash
npm install @oramacloud/client
```

```bash
# .env.local
ORAMA_ENDPOINT=https://cloud.orama.run/v1/indexes/your-index-id
ORAMA_PRIVATE_API_KEY=your_private_api_key
NEXT_PUBLIC_ORAMA_PUBLIC_KEY=your_public_api_key
```

### Troubleshooting Orama

| Issue | Cause | Fix |
|-------|-------|-----|
| In-browser search slow on first load | Large index download | Reduce indexed fields, use cloud instead |
| Cloud plan limits reached | Free / paid tier limits | Re-check the live pricing calculator and right-size the plan |
| No results for short words | Stop word filtering | Use `english` tokenizer or adjust `threshold` |
