# Caching Overview

Caching guide for the Next.js 16 App Router + Prisma 6 + Supabase SaaS boilerplate.

---

## Why Caching Matters for SaaS

Every database query, Supabase Auth call, and Prisma lookup adds latency and costs money at scale. A well-placed cache layer can:

- Reduce p99 API response times from 200–400ms to under 10ms for repeated reads
- Cut Supabase/Postgres query costs by 60–90% for read-heavy dashboards
- Absorb traffic spikes without scaling the database
- Improve Core Web Vitals (LCP, TTFB) for marketing and pricing pages

The boilerplate already uses Upstash Redis for rate limiting. Adding a general-purpose cache layer extends that investment.

---

## Caching Landscape for Next.js 16

Next.js 16 provides four built-in caching layers plus external Redis as an optional fifth:

| Layer | Where | Scope | Best For |
|-------|-------|-------|----------|
| Request Memoization (`React.cache`) | Server, per-request | Single render tree | Deduplicating Prisma/Supabase calls within one request |
| Data Cache (`use cache` / `fetch` + `force-cache`) | Server, persistent | Cross-request, cross-deployment | DB query results, API responses |
| Full Route Cache | Server, persistent | Rendered HTML + RSC payload | Static and ISR pages |
| Router Cache | Client, in-memory | User session | Navigation speed |
| Redis Cache-Aside (`src/lib/cache/`) | External, persistent | Cross-request, cross-instance | Complex queries, session data, computed results |

---

## Decision Flowchart

```
What are you trying to cache?
│
├── Rendered page output (HTML)
│   ├── Content rarely changes (marketing, pricing, blog)
│   │   └── ISR — revalidate every N seconds or on-demand
│   │       Add: export const revalidate = 3600 in page.tsx
│   │
│   ├── Dashboard with static shell + dynamic user data
│   │   └── PPR (Partial Prerendering) — static shell + Suspense boundaries
│   │       Requires: cacheComponents: true in next.config.ts
│   │
│   └── Fully dynamic (user-specific, cookie-dependent)
│       └── Skip Full Route Cache; use Data Cache + Redis instead
│
├── Data fetching results (Prisma queries, API calls)
│   ├── Single server component or function
│   │   └── use cache directive (Next.js 16, replaces unstable_cache)
│   │       Scope: function-level, component-level, or file-level
│   │
│   ├── Shared across multiple components in one request
│   │   └── React.cache() — memoization within the render tree
│   │
│   └── Shared across requests / serverless instances
│       └── Redis cache-aside (src/lib/cache/)
│           Provider: Upstash (already configured) or Dragonfly Cloud
│
├── User session / auth data
│   ├── getCurrentUser() called many times per request
│   │   └── React.cache() — already used in boilerplate (free, no setup)
│   │
│   └── Session data needed across serverless invocations
│       └── Redis with short TTL (e.g., 5 min, keyed by userId)
│
├── Subscription / billing status
│   ├── Read-heavy, changes only on webhook
│   │   └── Redis cache-aside + invalidate on Polar webhook
│   │       Key: cache:subscription:{userId}
│   │
│   └── Always fresh (billing-sensitive operations)
│       └── Skip cache; query Prisma directly with requireAuth()
│
└── Static assets (images, JS, CSS)
    └── CDN caching via Vercel Edge Network / Cloudflare
        Configured via Cache-Control headers in next.config.ts
```

---

## Strategy Recommendations by App Stage

### Early Stage (0–1K users)

**Priority: Zero-cost wins first**

1. `React.cache()` — already in the boilerplate for `getCurrentUser()`. Extend to other repeated Prisma calls.
2. ISR on marketing pages — add `export const revalidate = 3600` to `/app/page.tsx`. Zero configuration.
3. Next.js Data Cache via `fetch` with `force-cache` or `next.revalidate` for non-Prisma API calls.
4. Skip Redis general caching until query latency is measurable.

### Growth Stage (1K–50K users)

**Priority: Database offloading**

1. Redis cache-aside for expensive Prisma aggregations (subscription counts, analytics).
2. PPR for dashboard pages — static shell renders instantly, dynamic data streams in.
3. Session caching for auth checks in API routes.
4. CDN cache headers for public assets.

### Scale Stage (50K+ users)

**Priority: Full-stack cache coherence**

1. Multi-tier caching: Redis (hot) + Next.js Data Cache (warm) + CDN (cold).
2. Cache warming on deploy via revalidation webhooks.
3. Per-user cache segmentation to prevent cache poisoning.
4. Dragonfly Cloud if Upstash command costs become significant.

---

## Next.js 16 Caching API Quick Reference

### `use cache` directive (recommended for Next.js 16)

Replaces `unstable_cache`. Requires `cacheComponents: true` in `next.config.ts`.

```ts
// Function level
async function getPlans() {
  'use cache'
  cacheLife('hours')  // stale: 5min client, revalidate: 1hr server
  cacheTag('plans')
  return prisma.plan.findMany()
}

// Component level
async function PricingSection() {
  'use cache'
  cacheLife('days')
  const plans = await getPlans()
  return <PlanList plans={plans} />
}
```

### `unstable_cache` (legacy, Next.js 14/15 compatible)

Still works in Next.js 16 but deprecated. Migration path in `migration.md`.

```ts
import { unstable_cache } from 'next/cache'

const getCachedPlans = unstable_cache(
  () => prisma.plan.findMany(),
  ['plans'],
  { revalidate: 3600, tags: ['plans'] }
)
```

### ISR (Incremental Static Regeneration)

```ts
// app/pricing/page.tsx
export const revalidate = 3600  // revalidate every hour

// On-demand revalidation from a webhook:
import { revalidateTag } from 'next/cache'
revalidateTag('pricing')
```

### PPR (Partial Prerendering)

```ts
// next.config.ts — enable PPR
export default { cacheComponents: true } satisfies NextConfig

// app/(dashboard)/dashboard/page.tsx
import { Suspense } from 'react'

export default function DashboardPage() {
  return (
    <div>
      <StaticShell />          {/* cached at build time */}
      <Suspense fallback={<Skeleton />}>
        <UserStats />          {/* dynamic, streams in */}
      </Suspense>
    </div>
  )
}
```

---

## Cache Invalidation Signals

| Event | Invalidation Method | Scope |
|-------|--------------------|----|
| Subscription created/updated | `revalidateTag('subscription')` in webhook handler | User subscription data |
| Profile updated | `revalidatePath('/settings')` in Server Action | Settings page |
| Plan changed | `revalidateTag('plans')` | Pricing/billing pages |
| User deleted | `redis.del('cache:subscription:' + userId)` | Redis + Next.js cache |
| New deployment | Full Route Cache auto-clears | All static routes |

---

## What This Skill Creates

Running this skill adds:

```
src/lib/cache/
├── index.ts          # Main cache API (get/set/del/invalidate)
├── redis.ts          # Upstash Redis client singleton for caching
└── keys.ts           # Typed cache key factory functions
```

These files follow the same patterns as `src/lib/rate-limit.ts` and `src/lib/prisma.ts` — singleton clients, graceful fallback to no-op in development without Redis credentials.

For detailed comparisons, see [comparison.md](./comparison.md).
For code examples, see [examples.md](./examples.md).
For step-by-step setup, see [setup-guide.md](./setup-guide.md).
For pricing details, see [pricing.md](./pricing.md).
For migration guides, see [migration.md](./migration.md).
For common questions, see [faq.md](./faq.md).
