# Setup Guide

Step-by-step implementation guide for adding caching to the Next.js 16 App Router + Prisma 6 + Supabase SaaS boilerplate.

---

## Step 0: Scan Current State

Run before any changes to understand what is already configured:

```bash
# Cache scan
echo "=== Cache state ===" && \
  test -d src/lib/cache && echo "src/lib/cache/: found (caching already set up)" || echo "src/lib/cache/: missing (not yet set up)" && \
  grep -E "^(UPSTASH_REDIS_REST_URL|UPSTASH_REDIS_REST_TOKEN)" .env 2>/dev/null | sed 's/=.*/=<set>/' || echo "UPSTASH keys: check .env" && \
  grep -E "cacheComponents" next.config.ts 2>/dev/null && echo "cacheComponents: found" || echo "cacheComponents: not set" && \
  grep -E "^(CACHE_DEFAULT_TTL|CACHE_SUBSCRIPTION_TTL)" .env 2>/dev/null | sed 's/=.*/=<set>/' || echo "Cache TTL env vars: not set"
```

---

## Path A: Zero-Cost Wins (ISR + PPR) — No External Service

Best starting point. No new dependencies, no new services.

### A1. Enable ISR on Marketing Pages

Add `export const revalidate` to public pages:

```ts
// src/app/page.tsx
export const revalidate = 3600; // revalidate at most every hour
```

```ts
// src/app/pricing/page.tsx (if it exists)
export const revalidate = 86400; // revalidate once per day
```

Verify: `npm run build` — the build output should show these routes as `○ Static` with a revalidation interval.

### A2. Enable PPR on Dashboard

1. Enable `cacheComponents` in `next.config.ts`:

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  cacheComponents: true,
  serverExternalPackages: ["@polar-sh/sdk"], // preserve existing config
};

export default nextConfig;
```

2. Wrap the static shell of the dashboard with `'use cache'` and add `Suspense` around dynamic sections. See `examples.md` section 7 for the full pattern.

3. Verify type-check passes: `npm run type-check`

### A3. (Optional) On-Demand Revalidation

If you have a CMS or admin panel that updates content, add a revalidation endpoint:

```ts
// src/app/api/revalidate/route.ts
import { revalidateTag } from "next/cache";
import { NextResponse } from "next/server";

export async function POST(request: Request) {
  const authHeader = request.headers.get("Authorization");
  if (authHeader !== `Bearer ${process.env.REVALIDATION_SECRET}`) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }
  const { tag } = await request.json();
  revalidateTag(tag);
  return NextResponse.json({ revalidated: true, tag });
}
```

Add to `.env`:
```
REVALIDATION_SECRET=your-secret-here
```

---

## Path B: Redis Cache-Aside — Upstash (Same Instance as Rate Limiting)

Extends the existing Upstash Redis instance used for rate limiting.

### B1. Verify Upstash Credentials

The rate limiter already uses Upstash. Confirm the same env vars will serve caching:

```bash
grep -E "UPSTASH_REDIS_REST" .env 2>/dev/null | sed 's/=.*/=<set>'
```

If missing, get credentials from [Upstash Console](https://console.upstash.com) and add to `.env`:

```
UPSTASH_REDIS_REST_URL=https://your-db.upstash.io
UPSTASH_REDIS_REST_TOKEN=your-token-here
```

No new Upstash database needed — the existing one works.

### B2. Install Dependency (Already Present)

`@upstash/redis` is already a dependency because of rate limiting. Confirm:

```bash
grep "@upstash/redis" package.json
```

If missing: `npm install @upstash/redis`

### B3. Create Cache Library Files

Create the directory and files following the patterns in `examples.md`:

```bash
mkdir -p src/lib/cache
```

Create these files (full source in `examples.md`):

1. `src/lib/cache/redis.ts` — `getCacheRedis()` singleton
2. `src/lib/cache/keys.ts` — `cacheKeys` factory
3. `src/lib/cache/index.ts` — `cacheGet`, `cacheSet`, `cacheDel`, `cacheDelPattern`
4. `src/lib/cache/subscription.ts` — `getCachedSubscription`, `invalidateSubscriptionCache`
5. `src/lib/cache/user.ts` — `getCachedProfile`, `invalidateProfileCache` (optional)

### B4. Integrate with Existing Server Actions

In `src/actions/subscription.ts`, extend `cancelSubscription` and `getSubscriptionStatus` to use the cache. See `examples.md` section 10 for the full pattern.

**Key rule**: Always invalidate cache after every Prisma write. Never read from cache in mutation paths.

### B5. Extend Polar Webhook Handler

In `src/app/api/webhooks/polar/route.ts`, call `invalidateSubscriptionCache(userId)` after updating subscription state in Prisma. See `examples.md` section 10.

### B6. Add Optional Cache TTL Env Vars

```
# .env — add these (optional, for future configurability)
CACHE_DEFAULT_TTL=300
CACHE_SUBSCRIPTION_TTL=300
CACHE_PROFILE_TTL=600
```

### B7. Verify

```bash
npm run type-check
```

Then manually test:
1. Load a dashboard page — check Upstash console for `cache:subscription:*` keys populated
2. Cancel subscription — confirm the key is deleted immediately
3. Load the dashboard again — confirm the key is re-populated

---

## Path C: Dragonfly Cloud (Self-Hosted Next.js Only)

Dragonfly requires TCP/TLS connections, which are incompatible with Vercel serverless. Only use this path if deploying Next.js on a persistent server (Docker, Railway, Coolify).

### C1. Create a Dragonfly Cloud Instance

1. Sign up at [console.dragonflydb.io](https://console.dragonflydb.io)
2. Create a managed instance (Business plan, minimum 1GB recommended)
3. Note the connection string: `redis://default:password@hostname:port`

### C2. Install Redis Client

```bash
npm install ioredis
```

### C3. Create Dragonfly Client

```ts
// src/lib/cache/dragonfly.ts
import "server-only";
import Redis from "ioredis";

let _client: Redis | null = null;

export function getDragonflyClient(): Redis | null {
  if (!process.env.DRAGONFLY_URL) return null;
  if (!_client) {
    _client = new Redis(process.env.DRAGONFLY_URL, {
      maxRetriesPerRequest: 1,
      connectTimeout: 2000,
      lazyConnect: true,
    });
    _client.on("error", () => {
      // Silently degrade — never let cache errors surface to users
    });
  }
  return _client;
}
```

Replace the `getCacheRedis()` import in `src/lib/cache/index.ts` with `getDragonflyClient()` and update the get/set/del methods to use ioredis API (`client.get`, `client.set`, `client.del`).

### C4. Add Env Var

```
DRAGONFLY_URL=redis://default:password@hostname:6379
```

### C5. Verify

```bash
npm run type-check
redis-cli -u $DRAGONFLY_URL PING  # Should return PONG
```

---

## Path D: `use cache` Directive for Data Functions

Upgrades bare Prisma calls in Server Components to use the Next.js 16 Data Cache.

### D1. Enable in `next.config.ts`

Already done if you completed Path A2. The `cacheComponents: true` flag enables both PPR and `use cache`.

### D2. Wrap Expensive Data Functions

For data that is shared across users (plans, public stats):

```ts
// src/lib/data/plans.ts
import { cacheLife, cacheTag } from "next/cache";

export async function getCachedPlans() {
  "use cache";
  cacheLife("hours");
  cacheTag("plans");
  return []; // replace with your actual Prisma query
}
```

For per-user data, pass userId as an argument so the cache key includes it:

```ts
// src/lib/data/subscription.ts
import { cacheLife, cacheTag } from "next/cache";
import { prisma } from "@/lib/prisma";

export async function getCachedUserSubscription(userId: string) {
  "use cache";
  cacheLife({ stale: 60, revalidate: 300 }); // custom profile
  cacheTag(`subscription:${userId}`);
  return prisma.subscription.findUnique({ where: { userId } });
}
```

### D3. Invalidate from Server Actions

```ts
import { revalidateTag } from "next/cache";

// After subscription change:
revalidateTag(`subscription:${userId}`);
```

### D4. Verify

```bash
npm run type-check
NEXT_PRIVATE_DEBUG_CACHE=1 npm run dev
# On first load you should see "cache MISS", on second load "cache HIT"
```

---

## CDN Cache Headers

Add to `next.config.ts` to set `Cache-Control` headers for public routes:

```ts
// next.config.ts
const nextConfig: NextConfig = {
  cacheComponents: true,
  serverExternalPackages: ["@polar-sh/sdk"],
  async headers() {
    return [
      {
        source: "/(.*)",
        headers: [
          {
            key: "X-Content-Type-Options",
            value: "nosniff",
          },
        ],
      },
      {
        // Public static assets — cache aggressively
        source: "/(.*)\\.(js|css|png|jpg|jpeg|gif|ico|svg|woff2)",
        headers: [
          {
            key: "Cache-Control",
            value: "public, max-age=31536000, immutable",
          },
        ],
      },
    ];
  },
};
```

---

## Verification Checklist

- [ ] `npm run type-check` passes with zero errors
- [ ] ISR routes show revalidation interval in `npm run build` output
- [ ] `NEXT_PRIVATE_DEBUG_CACHE=1 npm run dev` shows cache HIT/MISS logs
- [ ] Redis keys populated: check Upstash dashboard or `redis-cli KEYS "cache:*"`
- [ ] Cache invalidated after subscription change: key deleted from Redis, revalidateTag called
- [ ] No sensitive user data (PII, payment details) stored without user-scoped keys
- [ ] `.env` does not contain hardcoded secrets — all values use env var references
