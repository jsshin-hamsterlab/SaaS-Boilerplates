# Infrastructure FAQ

Common questions covering BaaS, rate limiting, and object storage.

---

## BaaS / Database + Auth

### Q: Should I use `DATABASE_URL` with pgbouncer or the direct connection for Prisma?

Use **both** — they serve different purposes:

- `DATABASE_URL` (Transaction pooler, port 6543) — add `?pgbouncer=true&connection_limit=1`. Use this for all runtime queries in serverless/Next.js. PgBouncer pools connections so your app doesn't exhaust Postgres's connection limit.

- `DIRECT_URL` (Session pooler or direct, port 5432) — use this for `prisma migrate deploy` and `prisma db pull`. Migrations require a persistent session connection; pgbouncer's transaction-mode pooling breaks migration commands.

```bash
# prisma/schema.prisma
datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")   # pgbouncer for queries
  directUrl = env("DIRECT_URL")     # direct for migrations
}
```

Failing to separate these is the #1 cause of `P1001` and `prepared statement already exists` errors in Prisma on Supabase.

---

### Q: Is Prisma compatible with Edge Runtime (Vercel Edge Functions, Cloudflare Workers)?

Standard `@prisma/client` uses Node.js TCP connections and is **not** compatible with Edge Runtime. Options:

1. **Neon + `@neondatabase/serverless`**: Uses WebSockets instead of TCP. Works in Edge Runtime. Pair with Prisma 6's `@prisma/adapter-neon`.

2. **Prisma Accelerate**: Prisma's connection proxy that adds Edge Runtime support to any database. Adds latency but works with existing Supabase.

3. **Move to Server Components / Route Handlers**: Keep database calls in Node.js runtime; only push UI/auth logic to Edge. This is the simplest option for most Next.js apps — use `export const runtime = 'nodejs'` (the default) and avoid the Edge runtime for DB-touching routes.

4. **Turso + libSQL**: SQLite-based, designed for edge with embedded sync mode.

For this boilerplate, the recommended approach is to keep Prisma in the Node.js runtime. In Next.js 16, the auth/session entrypoint is `proxy.ts` and it runs in Node.js too, so you no longer need to force an Edge-first setup just to refresh Supabase sessions.

---

### Q: My Supabase free project keeps pausing. How do I prevent it?

Free plan projects pause after **1 week of inactivity**. Options:

1. **Upgrade to Pro ($25/month)** — Pro projects never auto-pause.

2. **Add a keep-alive ping**: Use a cron job (Vercel Cron, GitHub Actions, or Upstash QStash) to make a lightweight request every few days.

3. **Use Neon instead**: Neon's Free plan does not pause projects. Compute scales down, but the project itself remains available.

```yaml
# .github/workflows/keep-alive.yml
name: Keep Supabase Alive
on:
  schedule:
    - cron: '0 12 * * 1'  # Every Monday at noon
jobs:
  ping:
    runs-on: ubuntu-latest
    steps:
      - run: curl -s ${{ secrets.NEXT_PUBLIC_SUPABASE_URL }}/rest/v1/ > /dev/null
```

---

### Q: Can I use Neon's database branching with this boilerplate?

Yes. Neon branching lets you create instant copy-on-write database branches — ideal for preview deployments.

```bash
# Create a branch for a PR
neon branches create --name preview/pr-123 --parent main

# Get connection string for the branch
neon connection-string preview/pr-123
```

In Vercel, use the Neon Vercel Integration to automatically create a branch for each preview deployment and tear it down when the PR closes. If you also use Neon Auth or the Neon Data API, keep preview deployments branch-scoped so auth/data behavior matches the preview database.

Update `schema.prisma` to use the branch URL during preview:
```bash
# Vercel preview environment
DATABASE_URL="postgresql://...@ep-branch-xxx.neon.tech/neondb?sslmode=require"
DIRECT_URL="postgresql://...@ep-branch-xxx.neon.tech/neondb?sslmode=require"
```

---

### Q: Supabase shows a "publishable key" now — what happened to the anon key?

Supabase rolled out a new API key model in late 2025:

- **New key format**: `sb_publishable_xxx` (publishable) and `sb_secret_xxx` (secret) — replaces the old `anon` and `service_role` keys
- **New projects** (created after November 2025) no longer have `NEXT_PUBLIC_SUPABASE_ANON_KEY`; use `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` instead
- **Legacy projects** continue to work with anon keys during the transition; new examples in this skill use the publishable key naming

If you are migrating an existing project:
```bash
# .env.local — set both during transition
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<sb_publishable_xxx>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<legacy eyJ...>  # remove once code is fully updated
```

The new publishable key hides the OpenAPI schema from public view (the old anon key exposed all table/column names publicly).

---

### Q: How do I handle Supabase Auth + Prisma together? Should I duplicate user data?

The recommended pattern for this boilerplate:

1. **Supabase Auth owns identity** (`auth.users` table — managed by Supabase, don't touch directly)
2. **Prisma `Profile` model owns app data** (`public.profiles` table — managed by your schema)
3. **SQL trigger auto-creates a Profile** on every new `auth.users` insert

```sql
-- prisma/sql/auth_profile_trigger.sql
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS trigger AS $$
BEGIN
  INSERT INTO public.profiles (id, user_id, created_at)
  VALUES (gen_random_uuid(), NEW.id, NOW())
  ON CONFLICT (user_id) DO NOTHING;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE OR REPLACE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

In Server Actions, always get the Supabase user first, then query Prisma by `userId`:

```typescript
const user = await requireAuth()  // Supabase Auth user
const profile = await prisma.profile.findUnique({ where: { userId: user.id } })
```

---

## Rate Limiting / Caching

### Q: What rate limit algorithm should I use — Sliding Window, Fixed Window, or Token Bucket?

- **Sliding Window** (recommended for this boilerplate): Counts requests in a rolling window. Prevents the "window boundary burst" issue of Fixed Window (e.g., 100 requests at 11:59:59 + 100 at 12:00:01 = 200 in 2 seconds). `@upstash/ratelimit` uses this by default.

- **Fixed Window**: Simpler, lower Redis overhead. Susceptible to edge-of-window bursts. Use when slight burst tolerance is acceptable.

- **Token Bucket**: Best for bursty traffic with a refill rate. Users can burst and then are throttled. More complex to implement.

For Server Actions in this boilerplate, Sliding Window via `@upstash/ratelimit` is the right choice. It provides fairness without complex configuration.

---

### Q: Can I use Cloudflare Workers KV as a rate limiter?

Not reliably. KV has **eventual consistency** — writes propagate globally within seconds to minutes. This means a rate limit counter incremented at one edge location may not be visible at another for a short period, allowing requests to slip through the limit.

Use KV for read-heavy, low-write use cases: feature flags, configuration, CDN caching. For rate limiting, use Upstash Redis (strong consistency via HTTP) or Redis Cloud.

---

### Q: Is PlanetScale now a Postgres provider or still Vitess/MySQL?

Both. PlanetScale now offers:

- **PlanetScale Postgres** for straightforward managed Postgres workloads
- **PlanetScale Vitess** for MySQL-compatible sharded workloads

It is no longer "Vitess only", but it is still not a bundled BaaS. You still need separate Auth, Storage, and Realtime services.

---

### Q: Is Momento still a realistic starter-cache option?

Usually no. Momento's public pricing is now enterprise-oriented:

- Flex starts around $5,000/month
- Provisioned starts around $10,000/month

That makes it a niche option for very high-throughput or compliance-heavy enterprise workloads, not the default recommendation for an early-stage SaaS.

---

### Q: How does the in-memory rate limiter fallback work?

When `UPSTASH_REDIS_REST_URL` is not set (typically in local dev or when Upstash is misconfigured), `src/lib/rate-limit.ts` falls back to an `InMemoryRateLimiter`. This limiter:

- Stores counters in a `Map` in the Node.js process memory
- **Resets on every server restart** (not persistent)
- **Does not share state across multiple server instances** — in production with multiple pods/workers, each instance has independent counters

The in-memory fallback is intentional for local development convenience. In production, always configure Upstash credentials to ensure consistent rate limiting across all server instances.

---

## Object Storage

### Q: How do I configure CORS correctly for R2 browser uploads?

Browser uploads to R2 via presigned URLs require CORS configuration on the bucket. The browser issues a PUT request directly to R2, which triggers a CORS preflight.

Minimum required CORS config for browser uploads:

```json
[
  {
    "AllowedOrigins": ["https://yourdomain.com", "http://localhost:3000"],
    "AllowedMethods": ["PUT"],
    "AllowedHeaders": ["Content-Type"],
    "MaxAgeSeconds": 3600
  }
]
```

If you see `Access to fetch at 'https://...' from origin '...' has been blocked by CORS policy`:
1. Verify the CORS rules are saved in Cloudflare Dashboard → R2 → your bucket → Settings → CORS Policy
2. Check `AllowedOrigins` exactly matches your domain (no trailing slash)
3. Check `AllowedHeaders` includes `Content-Type`
4. Wait up to 60 seconds for CORS changes to propagate

---

### Q: Should I store file URLs or file keys in my database?

Always store the **file key** (relative path), not the full URL. Reasons:

1. Your CDN domain (`R2_PUBLIC_URL`) can change when you add a custom domain or switch storage providers
2. You can generate fresh presigned URLs (for private files) or construct public URLs from the key at query time
3. Keys are shorter and storage-provider-agnostic

```typescript
// Store the key
await prisma.file.create({
  data: {
    key: 'uploads/user-id/abc123.jpg',  // Store this
    // NOT: url: 'https://pub-xxx.r2.dev/uploads/user-id/abc123.jpg'
  }
})

// Reconstruct URL at read time
const url = `${process.env.R2_PUBLIC_URL}/${file.key}`
// Or for private files:
const signedUrl = await getPresignedDownloadUrl(file.key)
```

---

### Q: How do I add image transformation/resizing to R2?

R2 does not natively transform images. Options:

1. **Cloudflare Images** (separate product, $5/month for 100K images): First-class image transformation, resizing, format conversion (WebP/AVIF), accessed via URL parameters.

2. **Cloudflare Workers + `CF-Resize-Image`**: Process images at the edge using Cloudflare's Image Resizing feature (requires Business/Enterprise plan or Workers Images add-on).

3. **Supabase Storage** (if already using Supabase): Has built-in image transformation API at `/storage/v1/render/image/` supporting width, height, quality, format parameters.

4. **`sharp` in a Next.js Route Handler**: Process images server-side on demand. Add a cache layer (R2 or Vercel CDN) to avoid reprocessing.

```typescript
// Next.js API route: /api/image/[...path]/route.ts
import sharp from 'sharp'
import { getPresignedDownloadUrl } from '@/lib/r2'

export async function GET(request: Request, { params }: { params: { path: string[] } }) {
  const key = params.path.join('/')
  const { searchParams } = new URL(request.url)
  const width = parseInt(searchParams.get('w') ?? '800')

  const signedUrl = await getPresignedDownloadUrl(key)
  const original = await fetch(signedUrl).then(r => r.arrayBuffer())
  const resized = await sharp(Buffer.from(original)).resize(width).webp().toBuffer()

  return new Response(resized, {
    headers: {
      'Content-Type': 'image/webp',
      'Cache-Control': 'public, max-age=31536000, immutable',
    },
  })
}
```

---

### Q: What is the difference between Supabase Storage RLS policies and R2 access control?

**Supabase Storage** uses PostgreSQL Row Level Security policies — access control is defined in SQL and evaluated against the authenticated user's JWT. This allows very fine-grained per-file, per-user, per-role access rules:

```sql
-- Users can only read files in their own folder
CREATE POLICY "read own files"
ON storage.objects FOR SELECT
USING (
  bucket_id = 'uploads'
  AND (storage.foldername(name))[1] = auth.uid()::text
);
```

**Cloudflare R2** uses IAM-style API token permissions (read/write on a bucket level) and presigned URLs for time-limited access. Access control logic lives in your application code (Server Action generates a presigned URL only for authorized users).

For this boilerplate, R2 + presigned URLs is simpler and more portable. Supabase Storage + RLS is preferable when you want database-level enforcement without custom application logic.

---

## Official References

- Supabase + Next.js SSR: https://supabase.com/docs/guides/auth/server-side/nextjs
- Firebase Auth: https://firebase.google.com/docs/auth
- Firebase Storage changes: https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024
- Neon docs: https://neon.com/docs
- PlanetScale pricing/docs: https://planetscale.com/pricing
- Cloudflare R2 docs: https://developers.cloudflare.com/r2/
- Vercel Blob docs: https://vercel.com/docs/vercel-blob
