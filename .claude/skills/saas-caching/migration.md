# Migration Guide

Migration paths for caching changes in the Next.js 16 App Router + Prisma 6 + Upstash Redis boilerplate.

---

## Migration 1: `unstable_cache` → `use cache` (Next.js 14/15 → 16)

`unstable_cache` was the standard caching API in Next.js 14 and 15. In Next.js 16 it is deprecated and replaced by the `use cache` directive. The existing API still works in Next.js 16 but will emit a deprecation warning.

### Why Migrate

- `use cache` is type-safe and composable at function, component, and file levels
- Automatic cache key generation from arguments (no manual `keyParts` array)
- `cacheLife` profiles offer cleaner stale/revalidate/expire control vs a single `revalidate` number
- `cacheTag` integrates with the same `revalidateTag` / `updateTag` API

### How to Migrate

**Before (unstable_cache, Next.js 14/15)**

```ts
// src/lib/data/plans.ts
import { unstable_cache } from "next/cache";
import { prisma } from "@/lib/prisma";

export const getCachedPlans = unstable_cache(
  async () => prisma.plan.findMany(),
  ["plans"],
  { revalidate: 3600, tags: ["plans"] }
);
```

**After (`use cache`, Next.js 16)**

```ts
// src/lib/data/plans.ts
import { cacheLife, cacheTag } from "next/cache";
import { prisma } from "@/lib/prisma";

export async function getCachedPlans() {
  "use cache";
  cacheLife("hours"); // built-in profile: stale 5min client, revalidate 1hr server
  cacheTag("plans");
  return prisma.plan.findMany();
}
```

1. Enable `cacheComponents: true` in `next.config.ts` first.
2. Replace `unstable_cache` wrappers one function at a time.
3. Remove the `keyParts` array — `use cache` derives cache keys from arguments automatically.
4. Replace `revalidate: N` options with `cacheLife(profile)` calls.
5. `tags` remain the same — `cacheTag("plans")` instead of `{ tags: ["plans"] }`.
6. Run `npm run type-check` after each file change.

### Built-in `cacheLife` Profiles

| Profile | stale (client) | revalidate (server) | expire |
|---------|:--------------:|:-------------------:|--------|
| `seconds` | 0s | 15s | 1min |
| `minutes` | 5min | 1min | 5min |
| `hours` | 5min | 1hr | 4hr |
| `days` | 5min | 1day | 2days |
| `weeks` | 5min | 1week | 4weeks |
| `max` | 5min | 1month | 1year |

Custom profile:

```ts
cacheLife({ stale: 60, revalidate: 300, expire: 3600 }); // all in seconds
```

### Handling `headers()` / `cookies()` Inside Cached Functions

`unstable_cache` blocked access to dynamic APIs silently. `use cache` raises a build-time error. The fix is the same in both cases — read dynamic values outside the cache scope and pass them as arguments:

```ts
// Wrong — will fail at build time
async function getUser() {
  "use cache";
  const cookieStore = await cookies(); // Error: cannot use cookies() inside use cache
  return cookieStore.get("session");
}

// Correct — read outside, pass as argument
import { cookies } from "next/headers";

async function getUserById(sessionToken: string) {
  "use cache";
  cacheTag(`user:${sessionToken}`);
  return prisma.profile.findFirst({ where: { sessionToken } });
}

// Caller:
const cookieStore = await cookies();
const sessionToken = cookieStore.get("session")?.value ?? "";
const user = await getUserById(sessionToken);
```

---

## Migration 2: Vercel KV → Upstash Redis (December 2024)

Vercel KV was deprecated in December 2024 and all existing stores were automatically migrated to Upstash Redis. If you have old `@vercel/kv` code, migrate it.

### Package Migration

```bash
npm uninstall @vercel/kv
npm install @upstash/redis  # likely already installed for rate limiting
```

### API Migration

The APIs are nearly identical. The main difference is the client initialization.

**Before (`@vercel/kv`)**

```ts
import { kv } from "@vercel/kv";

await kv.set("key", "value", { ex: 300 });
const value = await kv.get("key");
await kv.del("key");
```

**After (`@upstash/redis`)**

```ts
import { Redis } from "@upstash/redis";
const redis = Redis.fromEnv();

await redis.set("key", "value", { ex: 300 });
const value = await redis.get("key");
await redis.del("key");
```

### Environment Variables

Vercel KV auto-injected `KV_REST_API_URL` and `KV_REST_API_TOKEN`. The Upstash integration injects `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`. Check your Vercel project settings — Vercel migrated the environment variables automatically, but verify they are present:

```bash
vercel env ls  # or check Vercel Dashboard > Settings > Environment Variables
```

---

## Migration 3: Self-Hosted Redis / Redis Cloud → Upstash

If you were using `ioredis` or `redis` npm package with a TCP Redis connection and are migrating to Upstash for serverless compatibility:

### Package Migration

```bash
npm uninstall ioredis redis
npm install @upstash/redis
```

### API Differences

| Operation | ioredis / redis | @upstash/redis |
|-----------|:--------------:|:--------------:|
| Set with TTL | `client.set(key, val, 'EX', 300)` | `redis.set(key, val, { ex: 300 })` |
| Get | `client.get(key)` | `redis.get<T>(key)` (generic) |
| Delete | `client.del(key)` | `redis.del(key)` |
| Pipeline | `client.pipeline()` | `redis.pipeline()` |
| Scan | `client.scan(cursor, 'MATCH', pattern)` | `redis.scan(cursor, { match: pattern })` |
| JSON | `JSON.stringify(val)` manually | Auto-serialized by `@upstash/redis` |

**Important**: `@upstash/redis` automatically serializes/deserializes JSON values. If you previously stored JSON strings with `JSON.stringify`, remove that wrapping — Upstash will double-serialize if you don't.

```ts
// Before (ioredis with manual JSON):
await client.set(key, JSON.stringify({ name: "Alice" }));
const raw = await client.get(key);
const user = JSON.parse(raw ?? "null");

// After (Upstash — auto-serializes):
await redis.set(key, { name: "Alice" });
const user = await redis.get<{ name: string }>(key);
```

---

## Migration 4: Adding Cache to an Existing Server Action

When you have an existing Server Action that calls Prisma directly and want to add caching without breaking the existing behavior:

**Before (no cache)**

```ts
// src/actions/settings.ts
export async function getProfile() {
  const user = await requireAuth();
  return prisma.profile.findUnique({ where: { userId: user.id } });
}
```

**After (with Redis cache-aside)**

```ts
// src/actions/settings.ts
import { getCachedProfile, invalidateProfileCache } from "@/lib/cache/user";

export async function getProfile() {
  const user = await requireAuth();
  return getCachedProfile(user.id); // cache-aside: Redis → Prisma fallback
}

export async function updateProfile(data: { name: string }) {
  const user = await requireAuth();
  // ... existing validation and prisma update ...

  // Add cache invalidation after the write:
  await invalidateProfileCache(user.id);
  revalidatePath("/settings");

  return { success: true };
}
```

This is purely additive. The existing `requireAuth()` + `checkRateLimit()` + `zod` + Prisma pattern is preserved.

---

## Rollback

If caching causes incorrect data to be served:

1. **Emergency rollback** — Delete all `cache:*` keys from Redis:
   ```bash
   # Upstash dashboard: click "Flush Database" button
   # Or via CLI:
   redis-cli -u $UPSTASH_REDIS_REST_URL FLUSHDB
   ```

2. **Disable Redis caching** — Remove or comment `UPSTASH_REDIS_REST_URL` from `.env`. The `getCacheRedis()` function returns `null` and all cache operations become no-ops.

3. **Disable `use cache`** — Set `cacheComponents: false` in `next.config.ts`. `use cache` directives will be ignored.

4. **Disable ISR** — Remove `export const revalidate` from page files. Routes return to dynamic rendering.

5. **Full git rollback**:
   ```bash
   git stash  # or git checkout main
   npm uninstall @upstash/redis  # only if rate-limit doesn't use it
   ```
