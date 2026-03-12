# Search Code Examples

Production-ready code patterns for this Next.js 16 + Prisma 6 + Supabase boilerplate.

---

## PostgreSQL Full-Text Search

### 1. Add a Generated `tsvector` Column via Raw SQL

Prisma does not natively manage `tsvector` columns. Add it via a custom migration to prevent drift.

```bash
# Create an empty migration file
npx prisma migrate dev --create-only --name add_post_fts
```

Edit the generated SQL file in `prisma/migrations/`:

```sql
-- Add a generated tsvector column to the Post table
ALTER TABLE "posts"
  ADD COLUMN "search_vector" tsvector
  GENERATED ALWAYS AS (
    to_tsvector('english',
      coalesce(title, '') || ' ' ||
      coalesce(content, '') || ' ' ||
      coalesce(tags, '')
    )
  ) STORED;

-- Create a GIN index for fast full-text search
CREATE INDEX "posts_search_vector_idx" ON "posts" USING GIN ("search_vector");
```

Then apply:
```bash
npx prisma migrate deploy
```

**Important**: In your `schema.prisma`, mark the column as `@ignore` or use `Unsupported("tsvector")` to prevent Prisma from trying to manage it:

```prisma
model Post {
  id           String   @id @default(cuid())
  title        String
  content      String
  tags         String?
  searchVector Unsupported("tsvector")? @map("search_vector")
  createdAt    DateTime @default(now()) @map("created_at")

  @@index([searchVector], type: Gin, map: "posts_search_vector_idx")
  @@map("posts")
}
```

### 2. Search Function with Prisma `$queryRaw`

```typescript
// src/lib/search/postgres-fts.ts
import 'server-only'
import { prisma } from '@/lib/prisma'

interface SearchResult {
  id: string
  title: string
  content: string
  rank: number
}

export async function searchPosts(
  query: string,
  limit = 20,
  offset = 0
): Promise<SearchResult[]> {
  if (!query.trim()) return []

  const results = await prisma.$queryRaw<SearchResult[]>`
    SELECT
      id,
      title,
      content,
      ts_rank_cd(search_vector, websearch_to_tsquery('english', ${query})) AS rank
    FROM "posts"
    WHERE search_vector @@ websearch_to_tsquery('english', ${query})
    ORDER BY rank DESC
    LIMIT ${limit}
    OFFSET ${offset}
  `

  return results
}

// With additional filter (e.g., by authenticated user)
export async function searchUserPosts(
  userId: string,
  query: string,
  limit = 20
): Promise<SearchResult[]> {
  if (!query.trim()) return []

  return prisma.$queryRaw<SearchResult[]>`
    SELECT
      id,
      title,
      content,
      ts_rank_cd(search_vector, websearch_to_tsquery('english', ${query})) AS rank
    FROM "posts"
    WHERE
      search_vector @@ websearch_to_tsquery('english', ${query})
      AND user_id = ${userId}
    ORDER BY rank DESC
    LIMIT ${limit}
  `
}
```

### 3. Count Results for Pagination

```typescript
export async function countSearchResults(query: string): Promise<number> {
  if (!query.trim()) return 0

  const result = await prisma.$queryRaw<[{ count: bigint }]>`
    SELECT COUNT(*) as count
    FROM "posts"
    WHERE search_vector @@ websearch_to_tsquery('english', ${query})
  `
  return Number(result[0].count)
}
```

---

## Algolia

### Install

```bash
npm install algoliasearch react-instantsearch
```

### Client Setup (`src/lib/search/algolia.ts`)

```typescript
import 'server-only'
import { algoliasearch } from 'algoliasearch'

export const algolia = algoliasearch(
  process.env.ALGOLIA_APP_ID!,
  process.env.ALGOLIA_ADMIN_KEY!,
)

export const postsIndexName = 'posts'
```

### Save Records with the Current JavaScript Client

```typescript
// src/lib/search/algolia-sync.ts
import { prisma } from '@/lib/prisma'
import { algolia, postsIndexName } from '@/lib/search/algolia'

export async function syncPostToAlgolia(postId: string) {
  const post = await prisma.post.findUnique({
    where: { id: postId },
    select: {
      id: true,
      title: true,
      content: true,
      tags: true,
      userId: true,
      status: true,
      createdAt: true,
    },
  })

  if (!post) return

  await algolia.saveObjects({
    indexName: postsIndexName,
    objects: [{
      objectID: post.id,
      title: post.title,
      content: post.content,
      tags: post.tags,
      userId: post.userId,
      status: post.status,
      createdAt: post.createdAt.getTime(),
    }],
  })
}
```

### Search with Tenant Filters

```typescript
import 'server-only'
import { algolia, postsIndexName } from '@/lib/search/algolia'

interface AlgoliaHit {
  objectID: string
  title: string
  content: string
  userId: string
}

export async function searchPosts(query: string, userId: string) {
  const response = await algolia.searchSingleIndex<AlgoliaHit>({
    indexName: postsIndexName,
    searchParams: {
      query,
      filters: `userId:${userId}`,
      attributesToHighlight: ['title', 'content'],
      hitsPerPage: 20,
    },
  })

  return response.hits
}
```

---

## Meilisearch

### Install

```bash
npm install meilisearch
```

### Client Setup (`src/lib/search/meilisearch.ts`)

```typescript
import 'server-only'
import { MeiliSearch } from 'meilisearch'

export const meili = new MeiliSearch({
  host: process.env.MEILISEARCH_HOST!,
  apiKey: process.env.MEILISEARCH_ADMIN_KEY!,
})

// Search-only client (safe for Server Actions that only read)
export const meiliSearch = new MeiliSearch({
  host: process.env.MEILISEARCH_HOST!,
  apiKey: process.env.MEILISEARCH_SEARCH_KEY!,
})

export const postsIndex = meili.index('posts')
```

### Index Configuration

```typescript
// scripts/setup-meilisearch.ts — run once after deployment
import { meili } from '@/lib/search/meilisearch'

async function setupMeilisearch() {
  const index = meili.index('posts')

  // Define searchable attributes (order matters for relevance)
  await index.updateSearchableAttributes(['title', 'tags', 'content'])

  // Define filterable attributes for faceted search
  await index.updateFilterableAttributes(['userId', 'status', 'createdAt'])

  // Define sortable attributes
  await index.updateSortableAttributes(['createdAt', 'title'])

  await index.updateDistinctAttribute('id')

  // Configure typo tolerance
  await index.updateTypoTolerance({
    enabled: true,
    minWordSizeForTypos: { oneTypo: 5, twoTypos: 9 },
  })

  console.log('Meilisearch configured')
}
```

### Hybrid Search Configuration (Stable since Meilisearch v1.13)

AI-powered / hybrid search is no longer experimental as of v1.13 — no experimental flag needed.

```typescript
await meili.index('posts').updateSettings({
  embedders: {
    default: {
      source: 'openAi',
      apiKey: process.env.OPENAI_API_KEY!,
      model: 'text-embedding-3-small',
      documentTemplate: '{{doc.title}} {{doc.content}} {{doc.tags}}',
    },
  },
})
```

### Sync Prisma Data to Meilisearch

```typescript
// src/lib/search/sync.ts
import { prisma } from '@/lib/prisma'
import { meili } from './meilisearch'

export async function indexPost(postId: string) {
  const post = await prisma.post.findUnique({
    where: { id: postId },
    select: { id: true, title: true, content: true, tags: true, userId: true, status: true, createdAt: true },
  })
  if (!post) return

  await meili.index('posts').addDocuments([{
    ...post,
    createdAt: post.createdAt.toISOString(),
  }])
}

export async function deletePostFromIndex(postId: string) {
  await meili.index('posts').deleteDocument(postId)
}

// Full re-index
export async function reindexAllPosts() {
  const posts = await prisma.post.findMany({
    where: { status: 'published' },
    select: { id: true, title: true, content: true, tags: true, userId: true, createdAt: true },
  })

  const documents = posts.map(p => ({
    ...p,
    createdAt: p.createdAt.toISOString(),
  }))

  const task = await meili.index('posts').addDocuments(documents, { primaryKey: 'id' })
  console.log(`Reindex task: ${task.taskUid}`)
}
```

### Search Function

```typescript
import { meiliSearch } from '@/lib/search/meilisearch'

export async function searchPosts(query: string, userId?: string) {
  const filter = userId ? `userId = "${userId}"` : undefined

  const results = await meiliSearch.index('posts').search(query, {
    limit: 20,
    attributesToHighlight: ['title', 'content'],
    highlightPreTag: '<mark>',
    highlightPostTag: '</mark>',
    filter,
  })

  return results.hits
}
```

### Hybrid Search Query

```typescript
const results = await meiliSearch.index('posts').search(query, {
  filter: `userId = "${userId}"`,
  hybrid: {
    embedder: 'default',
    semanticRatio: 0.35,
  },
  limit: 20,
})
```

---

## Typesense

### Install

```bash
npm install typesense
```

### Client Setup (`src/lib/search/typesense.ts`)

```typescript
import 'server-only'
import Typesense from 'typesense'

export const typesense = new Typesense.Client({
  nodes: [{ host: process.env.TYPESENSE_HOST!, port: 443, protocol: 'https' }],
  apiKey: process.env.TYPESENSE_ADMIN_KEY!,
  connectionTimeoutSeconds: 5,
})

// Search-only client for Server Actions
export const typesenseSearch = new Typesense.Client({
  nodes: [{ host: process.env.TYPESENSE_HOST!, port: 443, protocol: 'https' }],
  apiKey: process.env.TYPESENSE_SEARCH_KEY!,
  connectionTimeoutSeconds: 5,
})
```

### Collection Schema

```typescript
export async function createPostsCollection() {
  await typesense.collections().create({
    name: 'posts',
    fields: [
      { name: 'id', type: 'string' },
      { name: 'title', type: 'string' },
      { name: 'content', type: 'string' },
      { name: 'tags', type: 'string', optional: true },
      { name: 'userId', type: 'string', facet: true },
      { name: 'status', type: 'string', facet: true },
      { name: 'createdAt', type: 'int64' },
      { name: 'embedding', type: 'float[]', num_dim: 1536, optional: true },
    ],
    default_sorting_field: 'createdAt',
  })
}
```

### Search Function

```typescript
export async function searchPosts(query: string, userId?: string) {
  const filterBy = userId ? `userId:=${userId}` : undefined

  const results = await typesenseSearch.collections('posts').documents().search({
    q: query,
    query_by: 'title,tags,content',
    highlight_full_fields: 'title',
    filter_by: filterBy,
    sort_by: '_text_match:desc,createdAt:desc',
    per_page: 20,
  })

  return results.hits ?? []
}
```

Typesense v29 also adds dedicated APIs for natural-language search and conversational search. Reach for those APIs when plain keyword search is no longer enough, but keep your baseline document search path separate so the standard SaaS search experience stays predictable.

---

## Orama

### Install

```bash
npm install @orama/orama
# For cloud:
npm install @oramacloud/client
```

### In-Browser / Edge Search (`src/lib/search/orama.ts`)

```typescript
import { create, insert, search } from '@orama/orama'

// Build index from data (runs in browser or Edge)
export async function buildPostsIndex(posts: Array<{ id: string; title: string; content: string; tags?: string }>) {
  const db = await create({
    schema: {
      id: 'string',
      title: 'string',
      content: 'string',
      tags: 'string',
    } as const,
  })

  await insert(db, posts as any)
  return db
}

export async function searchInMemory(
  db: Awaited<ReturnType<typeof buildPostsIndex>>,
  query: string
) {
  return search(db, {
    term: query,
    properties: ['title', 'content', 'tags'],
    limit: 20,
    threshold: 0.8, // Typo tolerance
  })
}
```

### Orama Cloud (Server-side indexing)

```typescript
import { OramaClient } from '@oramacloud/client'

const orama = new OramaClient({
  endpoint: process.env.ORAMA_ENDPOINT!,
  api_key: process.env.ORAMA_PRIVATE_API_KEY!,
})

export async function searchOrama(query: string) {
  return orama.search({
    term: query,
    limit: 20,
  })
}
```

---

## Search UI Component (shadcn/ui Command Palette)

```typescript
// src/components/search/search-command.tsx
'use client'

import { useState, useEffect, useTransition } from 'react'
import { useRouter } from 'next/navigation'
import {
  CommandDialog,
  CommandEmpty,
  CommandGroup,
  CommandInput,
  CommandItem,
  CommandList,
} from '@/components/ui/command'
import { useDebounce } from '@/hooks/use-debounce'

interface SearchResult {
  id: string
  title: string
  url: string
}

interface SearchCommandProps {
  searchAction: (query: string) => Promise<SearchResult[]>
}

export function SearchCommand({ searchAction }: SearchCommandProps) {
  const [open, setOpen] = useState(false)
  const [query, setQuery] = useState('')
  const [results, setResults] = useState<SearchResult[]>([])
  const [isPending, startTransition] = useTransition()
  const debouncedQuery = useDebounce(query, 300)
  const router = useRouter()

  // Keyboard shortcut: Cmd+K / Ctrl+K
  useEffect(() => {
    const handler = (e: KeyboardEvent) => {
      if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
        e.preventDefault()
        setOpen(prev => !prev)
      }
    }
    document.addEventListener('keydown', handler)
    return () => document.removeEventListener('keydown', handler)
  }, [])

  // Debounced search
  useEffect(() => {
    if (!debouncedQuery.trim()) {
      setResults([])
      return
    }

    startTransition(async () => {
      const hits = await searchAction(debouncedQuery)
      setResults(hits)
    })
  }, [debouncedQuery, searchAction])

  return (
    <>
      <button
        onClick={() => setOpen(true)}
        className="flex items-center gap-2 rounded-md border px-3 py-1.5 text-sm text-muted-foreground hover:bg-accent"
      >
        Search...
        <kbd className="ml-auto pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground">
          <span className="text-xs">⌘</span>K
        </kbd>
      </button>

      <CommandDialog open={open} onOpenChange={setOpen}>
        <CommandInput
          placeholder="Search..."
          value={query}
          onValueChange={setQuery}
        />
        <CommandList>
          {isPending ? (
            <CommandEmpty>Searching...</CommandEmpty>
          ) : results.length === 0 && query ? (
            <CommandEmpty>No results for "{query}"</CommandEmpty>
          ) : (
            <CommandGroup heading="Results">
              {results.map(result => (
                <CommandItem
                  key={result.id}
                  value={result.title}
                  onSelect={() => {
                    router.push(result.url)
                    setOpen(false)
                    setQuery('')
                  }}
                >
                  {result.title}
                </CommandItem>
              ))}
            </CommandGroup>
          )}
        </CommandList>
      </CommandDialog>
    </>
  )
}
```

### Debounce Hook

```typescript
// src/hooks/use-debounce.ts
import { useState, useEffect } from 'react'

export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value)

  useEffect(() => {
    const handler = setTimeout(() => setDebouncedValue(value), delay)
    return () => clearTimeout(handler)
  }, [value, delay])

  return debouncedValue
}
```

### Server Action connecting search to the component

```typescript
// src/actions/search.ts
'use server'

import { requireAuth } from '@/lib/supabase/server'
import { checkRateLimit } from '@/lib/rate-limit'
import { searchUserPosts } from '@/lib/search/postgres-fts' // swap for meilisearch/typesense

export async function searchAction(query: string) {
  const user = await requireAuth()
  await checkRateLimit(user.id, 'api')

  const results = await searchUserPosts(user.id, query)

  return results.map(r => ({
    id: r.id,
    title: r.title,
    url: `/dashboard/posts/${r.id}`,
  }))
}
```

---

## Best Practices

### Index Management
- Store only searchable and filterable fields in the search index — not full document content
- Keep a reference to the database record ID in the index for joining with Prisma queries
- Run reindex during off-peak hours for large datasets
- Use a queue (e.g., Upstash QStash) to handle index updates asynchronously after DB writes

### Search Relevance Tuning
- Order `query_by` / `searchableAttributes` by importance (title first, content last)
- Use boost/weight if the search engine supports it (Typesense `query_by_weights`, Meilisearch ranking rules)
- Review search analytics (Algolia/Meilisearch dashboards) to identify zero-result queries

### Debounced Search Input
- Always debounce client-side input at 200–300ms before firing search requests
- Use `useTransition` in React to keep UI responsive during pending searches
- Show a loading indicator during `isPending` state
- For Server Actions, the debounce prevents excessive API calls and rate limit consumption
