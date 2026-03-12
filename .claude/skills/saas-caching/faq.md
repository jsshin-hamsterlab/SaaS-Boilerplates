# FAQ

Common questions and pitfalls when adding caching to the Next.js 16 App Router + Prisma 6 + Supabase SaaS boilerplate.

---

## General

**Q: Do I need Redis to add caching to this boilerplate?**

No. The fastest wins are framework-native and require no external service:
- Add `export const revalidate = 3600` to marketing and pricing pages (ISR) — zero config, zero cost.
- Enable `cacheComponents: true` in `next.config.ts` and add `'use cache'` to expensive data functions.
- Use `React.cache()` for deduplicating repeated Prisma calls within a single request (already used in the boilerplate for `getCurrentUser()`).

Redis cache-aside (`src/lib/cache/`) is only needed when you want to share cached data across serverless function invocations, or when you need manual TTL-controlled key invalidation.

---

**Q: Can I use the same Upstash Redis instance for both rate limiting and caching?**

Yes. The rate limiter uses the `rl:` key prefix. The cache layer uses the `cache:` prefix. They share the same `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` env vars. There are no key collisions.

The only risk is command quota exhaustion on the free tier (500K commands/month). Monitor Upstash dashboard usage — if rate limit counters and cache reads together exceed the free quota, upgrade to the PAYG plan ($0.20/100K commands) or a $10 fixed plan.

---

**Q: What happened to Vercel KV?**

Vercel KV was deprecated in December 2024. All existing stores were automatically migrated to Upstash Redis. For new projects, install [Upstash from the Vercel Marketplace](https://vercel.com/marketplace/upstash). If you have old `@vercel/kv` code, see `migration.md` for the migration steps.

---

**Q: Is `unstable_cache` still supported in Next.js 16?**

Yes, it still works in Next.js 16 but is deprecated. It emits a deprecation warning at build time. The replacement is the `use cache` directive. See `migration.md` for the step-by-step migration.

---

## Next.js Caching

**Q: Why is my cached data not updating after I call `revalidatePath()`?**

`revalidatePath()` clears the Next.js Data Cache and Full Route Cache for that path. However:
- The client-side **Router Cache** may still serve stale content for up to 5 minutes for prefetched routes.
- Call `router.refresh()` on the client side to force a Router Cache clear for the current route.
- If you're also using Redis cache-aside, call `invalidateSubscriptionCache(userId)` too — `revalidatePath` does not touch Redis.

---

**Q: `use cache` causes a build timeout. What's wrong?**

Build timeout (after 50 seconds) means a cached function is waiting for runtime-only data that cannot resolve at build time. The most common causes:

1. You called `cookies()` or `headers()` inside a `'use cache'` function.
2. You passed a `Promise` that depends on request-time data as a prop to a `'use cache'` component.

**Fix**: Read `cookies()` / `headers()` outside the cached scope and pass the resolved value as a plain argument. See `examples.md` section 5 and `migration.md` section 1 for the correct pattern.

---

**Q: PPR is not working — the page still renders dynamically. Why?**

Check these in order:
1. `cacheComponents: true` must be in `next.config.ts`.
2. The page file itself must NOT use dynamic APIs (`cookies()`, `headers()`, `searchParams`) at the top level — those make the entire route dynamic.
3. Dynamic data must be inside a `<Suspense>` boundary. Content outside `<Suspense>` is part of the static shell and must be cacheable.
4. Run `npm run build` and check the route is listed as `◐ Partial` in the build output.

---

**Q: My ISR page shows stale data longer than the `revalidate` interval. Why?**

ISR uses stale-while-revalidate semantics: after the interval expires, the **next request** triggers a background revalidation. The first request after expiry still gets the stale cached response. The fresh data is served to the **following** request after revalidation completes. This is by design and is correct behavior for ISR.

For truly on-demand freshness (e.g., after a content update), call `revalidateTag('your-tag')` or `revalidatePath('/your-path')` from a webhook or Server Action immediately after the data changes.

---

## Redis Caching

**Q: Should I cache per-user data in Redis?**

Yes, with these constraints:
- Always use user-scoped keys: `cache:subscription:${userId}` — never `cache:subscription:latest`.
- Set short TTLs (5–10 minutes) for sensitive data.
- Never store payment card details, auth tokens, or passwords in Redis cache.
- Always invalidate the Redis key immediately after a mutation, before calling `revalidatePath`.

---

**Q: My Redis cache is returning stale data after a subscription change.**

The most common cause is forgetting to call both invalidation paths after a Prisma write. Check that your Server Action or webhook handler calls:

```ts
await invalidateSubscriptionCache(userId); // 1. Redis key deletion
revalidateTag("subscription");             // 2. Next.js Data Cache tag
revalidatePath("/billing");                // 3. Next.js Full Route Cache path
```

All three must be called. Missing any one means one layer still serves stale data.

---

**Q: The cache works locally but not in production. Why?**

In local development, if `UPSTASH_REDIS_REST_URL` is not set, `getCacheRedis()` returns `null` and all cache operations are no-ops. Data always comes from Prisma. In production with Upstash configured, the first request populates the cache and subsequent requests hit Redis. This is expected behavior — local dev always shows "real" data without caching overhead.

If production is showing unexpectedly stale data, check:
1. Are TTLs too long? Reduce `CACHE_SUBSCRIPTION_TTL`.
2. Is the invalidation code in the webhook handler actually running? Add a `console.log` to confirm.
3. Did a deployment clear the Next.js Full Route Cache but leave Redis keys populated? Redis keys persist across deployments — ensure your webhook fires after deployments if needed.

---

**Q: Can I use Dragonfly with Vercel?**

No. Dragonfly Cloud uses TCP/TLS connections. Vercel serverless functions do not support persistent TCP connections to external services (except via HTTP). Dragonfly is only suitable when running Next.js on a persistent server (Docker, Railway, Coolify, self-hosted VPS).

For Vercel deployments, Upstash Redis is the correct Redis-compatible option — it uses HTTP REST, which works in any serverless or Edge Runtime.

---

**Q: How do I debug cache hits and misses in Next.js?**

Set the environment variable before running dev or start:

```bash
NEXT_PRIVATE_DEBUG_CACHE=1 npm run dev
```

This logs `Cache HIT` and `Cache MISS` events for the Data Cache, Full Route Cache, and ISR to the server terminal. It also logs ISR revalidation events.

For Redis cache-aside debugging, add a `console.log` inside the cache miss branch of `getCachedSubscription()` during development, and remove it before committing.

---

**Q: What is the `saas-status` detection marker for caching?**

The `saas-status` skill detects Redis general caching (vs. rate-limiting-only Upstash usage) by checking for the existence of `src/lib/cache/`. This is why cache utilities MUST be created at that path — not `src/lib/redis-cache/` or any other location.
