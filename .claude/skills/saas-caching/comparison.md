# Caching Options Comparison

> Pricing as of March 2026 from official documentation. Always verify current pricing before making production decisions.

---

## Options Compared

| Option | Type | External Service? | Works Serverless? | Free Tier |
|--------|------|:-----------------:|:-----------------:|-----------|
| **Upstash Redis** | Redis-compatible KV | Yes (HTTP) | Yes | 256MB, 500K cmds/mo |
| **Vercel KV** | Deprecated → Upstash | N/A | N/A | N/A |
| **Dragonfly Cloud** | Redis-compatible KV | Yes (TCP) | Limited | No (trial credits) |
| **Next.js Data Cache** | Framework-native | No | Yes | Free (built-in) |
| **Next.js ISR** | Framework-native | No | Yes | Free (built-in) |
| **PPR** | Framework-native | No | Yes | Free (built-in) |
| **CDN caching** | Network-level | Via Vercel/CF | Yes | Included with hosting |

---

## Criterion 1: Serverless / Edge Compatibility

The boilerplate deploys to Vercel (serverless). Serverless functions have no persistent memory between invocations, so an in-process cache is useless for cross-request sharing.

| Option | Serverless | Edge Runtime | Notes |
|--------|:----------:|:------------:|-------|
| Upstash Redis | **Yes** | **Yes** | HTTP REST — no TCP connection required |
| Dragonfly Cloud | No | No | TCP/TLS only; requires persistent connection or connection pooling |
| Next.js Data Cache | **Yes** | **Yes** | Stored on the server filesystem / Vercel Data Cache layer |
| ISR | **Yes** | **Yes** | Full Route Cache persists across deployments on Vercel |
| PPR | **Yes** | **Yes** | Static shell cached; dynamic parts stream per-request |
| CDN | **Yes** | **Yes** | Handled at network edge, no app involvement |

**Verdict**: For the Vercel-hosted boilerplate, Upstash Redis is the only viable external Redis option. Dragonfly requires a persistent connection pool (e.g., self-hosted Next.js in Docker) or a proxy layer.

---

## Criterion 2: Next.js 16 Integration Depth

| Option | Next.js Integration | API |
|--------|---------------------|-----|
| Upstash Redis | Native via `@upstash/redis` + `cacheHandlers` | `redis.get/set/del`, can back `use cache: remote` |
| Dragonfly Cloud | Via `ioredis` / `redis` npm package | Full Redis protocol |
| Next.js Data Cache | **Native** | `use cache`, `fetch + force-cache`, `unstable_cache` |
| ISR | **Native** | `export const revalidate`, `revalidatePath`, `revalidateTag` |
| PPR | **Native** | `cacheComponents: true`, `Suspense` boundaries |
| CDN | Via `Cache-Control` headers | `next.config.ts` headers config |

**Next.js 16 key changes**:
- `use cache` directive is now stable (enabled via `cacheComponents: true`)
- `unstable_cache` is deprecated but still functional — migration path in `migration.md`
- Vercel KV was deprecated in December 2024 and auto-migrated to Upstash
- `use cache: remote` allows plugging in a custom `cacheHandler` (e.g., Upstash) as the persistence layer

---

## Criterion 3: Pricing at SaaS Scale

### Tier 1: 0–10K monthly active users

| Option | Monthly Cost | Notes |
|--------|-------------|-------|
| Upstash Redis (free) | **$0** | 500K commands/mo typically sufficient |
| Dragonfly Cloud | ~$8–24/month | No free tier; $100 trial credits |
| Next.js Data Cache | **$0** | Built-in; no extra cost on Vercel |
| ISR / PPR | **$0** | Framework-native |
| CDN | **$0** | Included in Vercel Hobby/Pro |

### Tier 2: 10K–100K MAU

| Option | Monthly Cost | Notes |
|--------|-------------|-------|
| Upstash Redis (PAYG) | $2–20/mo | ~1–10M commands at $0.20/100K |
| Upstash Fixed $10 plan | $10/mo | Predictable cost, 250MB |
| Dragonfly Cloud (2GB) | ~$16/mo | Single managed instance |
| Next.js Data Cache | $0 | No change |
| ISR / PPR | $0 | No change |

### Tier 3: 100K+ MAU

| Option | Monthly Cost | Notes |
|--------|-------------|-------|
| Upstash Redis (PAYG) | $20–200+/mo | Command-based; monitor usage |
| Upstash Fixed 5GB plan | ~$50/mo | Better value at this scale |
| Dragonfly Cloud (10–50GB) | $80–400/mo | Fewer nodes, higher memory efficiency |
| Next.js Data Cache | $0 | Built-in |

**Key insight**: Dragonfly's 40% memory efficiency advantage (vs. Redis) means it costs roughly 60% of an equivalent Redis instance at the same data size. But it requires TCP connections, making it incompatible with serverless unless paired with a connection proxy.

---

## Criterion 4: Cache Invalidation Capabilities

| Option | Tag-based | Path-based | Manual Key Delete | TTL |
|--------|:---------:|:----------:|:-----------------:|:---:|
| Upstash Redis | No (manual pattern) | No (manual) | **Yes** | **Yes** |
| Dragonfly Cloud | No (manual pattern) | No (manual) | **Yes** | **Yes** |
| Next.js Data Cache | **Yes** (`revalidateTag`) | **Yes** (`revalidatePath`) | Limited | **Yes** |
| ISR | **Yes** (`revalidateTag`) | **Yes** (`revalidatePath`) | No | **Yes** (revalidate) |
| PPR | **Yes** (static shell) | **Yes** | No | Build-time |

**Best practice for this boilerplate**: Use `revalidateTag` + `revalidatePath` for Next.js Data Cache invalidation, and `redis.del(cacheKey(userId))` for Redis invalidation. Call both after Prisma writes in Server Actions.

---

## Criterion 5: Developer Experience

| Option | Setup Complexity | Type Safety | Local Dev | Debugging |
|--------|:---------------:|:-----------:|:---------:|:---------:|
| Upstash Redis | Low (already configured for rate limiting) | Partial (`@upstash/redis` types) | No-op fallback | Upstash console |
| Dragonfly Cloud | Medium (TCP, connection pool) | Full (ioredis types) | Docker compose | Redis CLI |
| Next.js Data Cache | **None** (framework default) | **Full** (TypeScript) | **Works in dev** | `NEXT_PRIVATE_DEBUG_CACHE=1` |
| ISR | **None** | **Full** | **Works in dev** | Next.js build output |
| PPR | Low (`cacheComponents: true`) | **Full** | **Works in dev** | React DevTools |
| CDN | Low (headers config) | N/A | Works locally | Browser DevTools |

**Local development note**: When `UPSTASH_REDIS_REST_URL` is not set, implement a no-op or in-memory fallback (same pattern as `InMemoryRateLimiter` in `src/lib/rate-limit.ts`). This means Redis caching silently degrades to no caching in local dev, which is the correct behavior.

---

## Criterion 6: Data Consistency and Freshness

| Option | Consistency Model | Stale Window | Suitable For |
|--------|------------------|:------------:|--------------|
| Upstash Redis | Strong (single region) | TTL-controlled | User-specific data, subscription status |
| Upstash Redis (multi-region) | Eventual | Replication lag | Read-heavy, globally distributed |
| Next.js Data Cache (`use cache`) | Stale-while-revalidate | `cacheLife` profile | Non-critical reads |
| ISR | Stale-while-revalidate | `revalidate` seconds | Public content, pricing |
| PPR static shell | Strong (build-time snapshot) | Until next deploy | Navigation, layout, branding |
| CDN | Stale | `Cache-Control: max-age` | Public static assets |

**Key risk**: Never cache per-user sensitive data (payment details, auth tokens) in a shared Redis key-space without user-scoped keys and appropriate TTLs.

---

## Vercel KV — Deprecation Notice

> Vercel KV was deprecated in December 2024. All existing Vercel KV stores were automatically migrated to Upstash Redis. New projects should install Upstash directly from the Vercel Marketplace.

If you have existing code using `@vercel/kv`, migrate to `@upstash/redis`:

```ts
// Before (Vercel KV — deprecated)
import { kv } from '@vercel/kv'
await kv.set('key', 'value')

// After (Upstash Redis — direct)
import { Redis } from '@upstash/redis'
const redis = Redis.fromEnv()
await redis.set('key', 'value')
```

The API surface is nearly identical. See `migration.md` for a complete guide.

---

## Summary Recommendation for This Boilerplate

| Use Case | Recommended Option | Rationale |
|----------|--------------------|-----------|
| Marketing / pricing pages | ISR | Zero cost, zero config, automatic stale-while-revalidate |
| Dashboard shell | PPR | Static shell + dynamic Suspense = best TTFB |
| Expensive Prisma queries | `use cache` directive | Native, type-safe, integrates with revalidateTag |
| Cross-request user data (subscription, profile) | Upstash Redis cache-aside | Already installed, works serverless |
| High-throughput 100GB+ cache | Dragonfly Cloud | Cost-efficient but requires self-hosted or Docker Next.js |
| Config / feature flags | Next.js Data Cache | Low write frequency, tag-based invalidation sufficient |

---

## Official Pricing References

- Upstash Redis: https://upstash.com/pricing/redis
- Dragonfly Cloud: https://www.dragonflydb.io/pricing
- Vercel KV (deprecated → Upstash): https://vercel.com/docs/redis
- Next.js Caching: https://nextjs.org/docs/app/guides/caching
- Next.js `use cache`: https://nextjs.org/docs/app/api-reference/directives/use-cache
- Next.js ISR: https://nextjs.org/docs/app/guides/incremental-static-regeneration
