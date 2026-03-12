# Caching Examples

All examples use `@/` imports, follow the boilerplate's Server Action pattern, and are compatible with Next.js 16 App Router + Prisma 6 + Upstash Redis.

---

## 1. Redis Cache Client (`src/lib/cache/redis.ts`)

Singleton Upstash Redis client for caching — separate from rate limiting to allow independent key namespacing. Falls back gracefully when env vars are absent (local dev without Redis).

```ts
// src/lib/cache/redis.ts
import "server-only";
import { Redis } from "@upstash/redis";

let _redis: Redis | null = null;

export function getCacheRedis(): Redis | null {
  if (
    process.env.UPSTASH_REDIS_REST_URL &&
    process.env.UPSTASH_REDIS_REST_TOKEN
  ) {
    if (!_redis) {
      _redis = Redis.fromEnv();
    }
    return _redis;
  }
  return null;
}
```

---

## 2. Cache Key Factory (`src/lib/cache/keys.ts`)

Typed key factory prevents typos and namespace collisions with the rate limiter (`rl:` prefix).

```ts
// src/lib/cache/keys.ts

export const cacheKeys = {
  subscription: (userId: string) => `cache:subscription:${userId}`,
  profile: (userId: string) => `cache:profile:${userId}`,
  plans: () => `cache:plans`,
  userStats: (userId: string) => `cache:stats:${userId}`,
} as const;
```

---

## 3. Main Cache API (`src/lib/cache/index.ts`)

Generic get/set/del with TTL support and a no-op fallback when Redis is unavailable.

```ts
// src/lib/cache/index.ts
import "server-only";
import { getCacheRedis } from "./redis";

const DEFAULT_TTL = 300; // 5 minutes

export async function cacheGet<T>(key: string): Promise<T | null> {
  const redis = getCacheRedis();
  if (!redis) return null;
  try {
    return await redis.get<T>(key);
  } catch {
    return null;
  }
}

export async function cacheSet<T>(
  key: string,
  value: T,
  ttlSeconds = DEFAULT_TTL
): Promise<void> {
  const redis = getCacheRedis();
  if (!redis) return;
  try {
    await redis.set(key, value, { ex: ttlSeconds });
  } catch {
    // Silently degrade — never let a cache write fail a request
  }
}

export async function cacheDel(key: string): Promise<void> {
  const redis = getCacheRedis();
  if (!redis) return;
  try {
    await redis.del(key);
  } catch {
    // Silently degrade
  }
}

export async function cacheDelPattern(pattern: string): Promise<void> {
  const redis = getCacheRedis();
  if (!redis) return;
  try {
    // Upstash Redis supports SCAN — use pipeline for efficiency
    let cursor = 0;
    do {
      const result = await redis.scan(cursor, { match: pattern, count: 100 });
      cursor = result[0];
      const keys = result[1];
      if (keys.length > 0) {
        await redis.del(...(keys as [string, ...string[]]));
      }
    } while (cursor !== 0);
  } catch {
    // Silently degrade
  }
}
```

---

## 4. Redis Cache-Aside Pattern for Prisma Queries

Cache subscription status, which is read on every dashboard load but only changes when a Polar webhook fires.

```ts
// src/lib/cache/subscription.ts
import "server-only";
import { prisma } from "@/lib/prisma";
import { cacheGet, cacheSet, cacheDel } from "@/lib/cache";
import { cacheKeys } from "@/lib/cache/keys";

const SUBSCRIPTION_TTL = 300; // 5 minutes

export type CachedSubscription = {
  planId: string;
  status: string;
  cancelAtPeriodEnd: boolean;
  currentPeriodEnd: Date | null;
} | null;

export async function getCachedSubscription(
  userId: string
): Promise<CachedSubscription> {
  const key = cacheKeys.subscription(userId);

  // 1. Check cache
  const cached = await cacheGet<CachedSubscription>(key);
  if (cached !== null) return cached;

  // 2. Cache miss — query Prisma
  const subscription = await prisma.subscription.findUnique({
    where: { userId },
    select: {
      planId: true,
      status: true,
      cancelAtPeriodEnd: true,
      currentPeriodEnd: true,
    },
  });

  // 3. Populate cache (store null to avoid repeated misses)
  await cacheSet(key, subscription ?? null, SUBSCRIPTION_TTL);

  return subscription ?? null;
}

export async function invalidateSubscriptionCache(userId: string): Promise<void> {
  await cacheDel(cacheKeys.subscription(userId));
}
```

---

## 5. `use cache` Directive for Server Component Data (Next.js 16)

`use cache` replaces `unstable_cache`. Requires `cacheComponents: true` in `next.config.ts`.

```ts
// src/lib/data/plans.ts
import { cacheLife, cacheTag } from "next/cache";
import { prisma } from "@/lib/prisma";

// Plans rarely change — cache for 1 hour, tagged for on-demand invalidation
export async function getCachedPlans() {
  "use cache";
  cacheLife("hours"); // stale: 5min client, revalidate: 1hr server
  cacheTag("plans");
  return prisma.plan?.findMany() ?? [];
}
```

```tsx
// src/app/(dashboard)/billing/page.tsx
import { getCachedPlans } from "@/lib/data/plans";

export default async function BillingPage() {
  const plans = await getCachedPlans();
  return <PlanSelector plans={plans} />;
}
```

---

## 6. ISR for Marketing and Pricing Pages

Static generation with time-based revalidation. No external service required.

```tsx
// src/app/page.tsx (landing page)
export const revalidate = 3600; // Revalidate at most every hour

export default async function LandingPage() {
  // This fetch result is cached in the Full Route Cache
  const stats = await fetch("https://api.example.com/stats", {
    next: { revalidate: 3600, tags: ["public-stats"] },
  }).then((r) => r.json());

  return <LandingContent stats={stats} />;
}
```

```tsx
// src/app/pricing/page.tsx
export const revalidate = 86400; // Revalidate once per day

export default async function PricingPage() {
  return <PricingContent />;
}
```

On-demand revalidation from a webhook (e.g., when you update pricing in a CMS):

```ts
// src/app/api/webhooks/cms/route.ts
import { revalidateTag } from "next/cache";
import { NextResponse } from "next/server";

export async function POST(request: Request) {
  const { tag } = await request.json();
  revalidateTag(tag); // e.g., tag = 'plans'
  return NextResponse.json({ revalidated: true });
}
```

---

## 7. PPR (Partial Prerendering) for Dashboard

Combines a cached static shell with dynamic per-user content via Suspense.

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  cacheComponents: true, // enables PPR + use cache directive
  serverExternalPackages: ["@polar-sh/sdk"],
};

export default nextConfig;
```

```tsx
// src/app/(dashboard)/dashboard/page.tsx
import { Suspense } from "react";
import { DashboardSkeleton } from "@/components/dashboard-skeleton";

// Static shell — cached at build time, served instantly
function DashboardShell({ children }: { children: React.ReactNode }) {
  "use cache";
  return (
    <div className="flex min-h-screen flex-col">
      <nav className="border-b px-6 py-4">
        <h1 className="text-xl font-semibold">Dashboard</h1>
      </nav>
      <main className="flex-1 p-6">{children}</main>
    </div>
  );
}

// Dynamic user stats — rendered per-request, not cached
async function UserStats() {
  const { requireAuth } = await import("@/lib/supabase/server");
  const user = await requireAuth();
  const subscription = await import("@/lib/cache/subscription").then((m) =>
    m.getCachedSubscription(user.id)
  );
  return <StatsCard subscription={subscription} />;
}

export default function DashboardPage() {
  return (
    <DashboardShell>
      <Suspense fallback={<DashboardSkeleton />}>
        <UserStats />
      </Suspense>
    </DashboardShell>
  );
}
```

---

## 8. Session Caching for `getCurrentUser()` Optimization

The boilerplate already wraps `getCurrentUser()` with React `cache()`. This example extends it with Redis for cross-request caching of profile data.

```ts
// src/lib/supabase/server.ts (existing pattern — do not replace)
import { cache } from "react";
// getCurrentUser() is already memoized with React.cache() for per-request deduplication
```

For cross-request session data (e.g., user display name shown in a shared layout):

```ts
// src/lib/cache/user.ts
import "server-only";
import { cacheGet, cacheSet } from "@/lib/cache";
import { cacheKeys } from "@/lib/cache/keys";
import { prisma } from "@/lib/prisma";

const PROFILE_TTL = 600; // 10 minutes

export async function getCachedProfile(userId: string) {
  const key = cacheKeys.profile(userId);
  const cached = await cacheGet<{ name: string; email: string }>(key);
  if (cached) return cached;

  const profile = await prisma.profile.findUnique({
    where: { userId },
    select: { name: true, email: true },
  });
  if (profile) {
    await cacheSet(key, profile, PROFILE_TTL);
  }
  return profile;
}

export async function invalidateProfileCache(userId: string) {
  await import("@/lib/cache").then((m) =>
    m.cacheDel(cacheKeys.profile(userId))
  );
}
```

---

## 9. Stale-While-Revalidate for API Routes

For Route Handlers that serve JSON to client components, use `Cache-Control` headers to enable CDN-level stale-while-revalidate.

```ts
// src/app/api/plans/route.ts
import { NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";

export const dynamic = "force-static"; // pre-render at build time

export async function GET() {
  const plans = await prisma.plan?.findMany() ?? [];
  return NextResponse.json(plans, {
    headers: {
      // CDN: serve stale for up to 1 day, revalidate in background for up to 1 week
      "Cache-Control": "public, s-maxage=86400, stale-while-revalidate=604800",
    },
  });
}
```

For authenticated API routes (never CDN-cached):

```ts
// src/app/api/subscription/route.ts
import { NextResponse } from "next/server";
import { getCurrentUser } from "@/lib/supabase/server";
import { getCachedSubscription } from "@/lib/cache/subscription";

export async function GET() {
  const user = await getCurrentUser();
  if (!user) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const subscription = await getCachedSubscription(user.id);
  return NextResponse.json(subscription, {
    headers: {
      // Private — never share across users in a CDN
      "Cache-Control": "private, no-store",
    },
  });
}
```

---

## 10. Cache Invalidation on Prisma Writes (Subscription Changes)

Invalidate both Redis and Next.js Data Cache after subscription webhook updates.

```ts
// src/app/api/webhooks/polar/route.ts (extend existing webhook handler)
import { revalidateTag } from "next/cache";
import { invalidateSubscriptionCache } from "@/lib/cache/subscription";

// Inside the webhook handler, after prisma.subscription.upsert():
async function afterSubscriptionUpdate(userId: string) {
  // 1. Invalidate Redis cache-aside entry
  await invalidateSubscriptionCache(userId);

  // 2. Invalidate Next.js Data Cache tags
  revalidateTag("subscription");
  revalidateTag(`subscription:${userId}`);

  // 3. Revalidate specific pages (invalidates Full Route Cache)
  revalidatePath("/billing");
  revalidatePath("/dashboard");
}
```

Invalidation in a Server Action (e.g., `cancelSubscription`):

```ts
// src/actions/subscription.ts (extend existing action)
import { revalidatePath } from "next/cache";
import { revalidateTag } from "next/cache";
import { invalidateSubscriptionCache } from "@/lib/cache/subscription";

export async function cancelSubscription() {
  const user = await requireAuth();
  const { success } = await checkRateLimit(user.id, "subscription");
  if (!success) return { error: "Too many requests." };

  const subscription = await prisma.subscription.findUnique({
    where: { userId: user.id },
  });
  if (!subscription || subscription.status !== "ACTIVE") {
    return { error: "No active subscription." };
  }

  await prisma.subscription.update({
    where: { id: subscription.id },
    data: { cancelAtPeriodEnd: true },
  });

  // Invalidate caches after write
  await invalidateSubscriptionCache(user.id);
  revalidateTag("subscription");
  revalidatePath("/billing");

  return { success: true };
}
```

---

## 11. Rate Limiter Cache (Extending Existing Upstash Pattern)

The boilerplate uses Upstash for rate limiting with a `rl:` key prefix. The cache layer uses a `cache:` prefix on the same instance, keeping them cleanly separated.

```ts
// src/lib/rate-limit.ts — existing code (do NOT modify)
// Uses prefix: "rl"

// src/lib/cache/redis.ts — new cache layer (separate singleton)
// Uses prefix: "cache:"
// Both share the same UPSTASH_REDIS_REST_URL and UPSTASH_REDIS_REST_TOKEN env vars
```

This works because:
1. Upstash Redis supports up to 100GB — the free 256MB tier is shared between rate limit counters (tiny, short-lived) and cache entries (larger, medium TTL).
2. No key collisions: `rl:auth:user123` vs `cache:subscription:user123`.
3. When you upgrade to a fixed Upstash plan, both rate limiting and caching benefit.

---

## File Structure Created by This Skill

```
src/lib/cache/
├── index.ts          # cacheGet, cacheSet, cacheDel, cacheDelPattern
├── redis.ts          # getCacheRedis() singleton
├── keys.ts           # cacheKeys factory
├── subscription.ts   # getCachedSubscription, invalidateSubscriptionCache
└── user.ts           # getCachedProfile, invalidateProfileCache
```
