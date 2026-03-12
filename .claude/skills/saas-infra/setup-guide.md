# Infrastructure Setup Guide

Step-by-step setup for each service in this boilerplate.

All examples assume Next.js 16 App Router, TypeScript, Prisma 6, and Server Actions / Route Handlers.

---

## Supabase

### Local Development Setup

**Prerequisites**: Docker Desktop running

```bash
# Start local Supabase stack
npm run supabase:start
# Equivalent to: npx supabase start

# Output will show:
#   API URL:  http://127.0.0.1:54321
#   DB URL:   postgresql://postgres:postgres@127.0.0.1:54322/postgres
#   Studio:   http://127.0.0.1:54323
#   Inbucket: http://127.0.0.1:54324  (email testing)
#   anon key / publishable key: eyJ...
#   service_role key: eyJ...
```

Add to `.env.local`:

```bash
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<publishable key from output>
SUPABASE_SERVICE_ROLE_KEY=<service_role key from output>

# Prisma — local Supabase PostgreSQL
DATABASE_URL="postgresql://postgres:postgres@127.0.0.1:54322/postgres?pgbouncer=true&connection_limit=1"
DIRECT_URL="postgresql://postgres:postgres@127.0.0.1:54322/postgres"
```

If the existing project still expects `NEXT_PUBLIC_SUPABASE_ANON_KEY`, set both variables during the transition period and remove the legacy name once the app is fully updated.

Run the auth trigger (creates Profile on user signup):

```bash
# Apply via Supabase Studio (http://127.0.0.1:54323) → SQL Editor
# Or via CLI:
npx supabase db execute --file prisma/sql/auth_profile_trigger.sql
```

Run Prisma migrations:

```bash
npm run db:migrate
# Equivalent to: npx prisma migrate dev
```

Verify connection:

```bash
npx prisma db pull
# Should show: "Introspected X models" without errors
```

---

### Cloud (Production) Setup

1. Create project at [supabase.com](https://supabase.com)
2. Go to **Connect → ORMs → Prisma** or **Settings → Database**
3. Copy the pooled runtime URL for `DATABASE_URL` and the direct connection string for `DIRECT_URL`

```bash
# .env.local (production values)
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<publishable key from Settings → API>
SUPABASE_SERVICE_ROLE_KEY=<service_role key from Settings → API>

# Transaction mode — use for runtime queries (pgbouncer)
DATABASE_URL="postgresql://postgres.[project-ref]:[password]@aws-0-ap-northeast-2.pooler.supabase.com:6543/postgres?pgbouncer=true&connection_limit=1"

# Direct connection — use for migrations
DIRECT_URL="postgresql://postgres.[project-ref]:[password]@db.[project-ref].supabase.co:5432/postgres"
```

For new Supabase SSR setups, prefer the publishable key. Keep `NEXT_PUBLIC_SUPABASE_ANON_KEY` only if you are migrating an older codebase gradually.

Deploy migrations:

```bash
npm run db:migrate:deploy
# Equivalent to: npx prisma migrate deploy
```

Apply auth trigger in Supabase Dashboard → SQL Editor:

```sql
-- Copy contents of prisma/sql/auth_profile_trigger.sql and run
```

---

### Supabase Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `supabase start` fails | Docker not running | Start Docker Desktop |
| `prisma migrate deploy` connection error | Wrong `DIRECT_URL` or pooler URL used for migrations | Use the direct `db.<project-ref>.supabase.co:5432` URL in `DIRECT_URL` |
| Profile not created on signup | Auth trigger not applied | Run `auth_profile_trigger.sql` in SQL Editor |
| `Can't reach database server` (local) | Supabase not started | Run `npm run supabase:start` |
| `Error: SSL SYSCALL error` | Missing SSL config | Add `?sslmode=require` to cloud DATABASE_URL |
| Free project paused | Inactive > 1 week | Restore in Supabase Dashboard → Settings |

### Next.js 16 Session Refresh (`proxy.ts`)

In Next.js 16, `middleware.ts` was renamed to `proxy.ts`. Keep the session-refresh entrypoint in `proxy.ts`, then call a helper from `src/lib/supabase/proxy.ts`.

```typescript
// proxy.ts
import { type NextRequest } from 'next/server'
import { updateSession } from '@/lib/supabase/proxy'

export async function proxy(request: NextRequest) {
  const { supabaseResponse } = await updateSession(request)
  return supabaseResponse
}
```

---

## Upstash Redis

### Setup

1. Create account at [console.upstash.com](https://console.upstash.com)
2. Create a new Redis database
   - Select region closest to your deployment (e.g., `ap-northeast-1` for Vercel Tokyo)
   - Enable **Global Replication** if deploying to multiple regions (costs more)
   - Choose **TLS** (enabled by default)
3. Go to database details → copy **REST URL** and **REST Token**

Add to `.env.local`:

```bash
UPSTASH_REDIS_REST_URL=https://your-db.upstash.io
UPSTASH_REDIS_REST_TOKEN=AXxx...
```

Verify connection:

```typescript
// Quick test (run in a Server Action or API route)
import { Redis } from '@upstash/redis'
const redis = Redis.fromEnv()
const pong = await redis.ping()
console.log(pong) // 'PONG'
```

### Rate Limit Presets Reference

| Preset | Limit | Window | Use Case |
|--------|-------|--------|----------|
| `auth` | 10 req | 1 min | `signIn`, `signUp` actions |
| `default` | 60 req | 1 min | General Server Actions |
| `api` | 30 req | 1 min | `/api/*` routes |
| `subscription` | 3 req | 1 min | `createCheckoutSession`, `cancelSubscription` |
| `webhook` | 60 req | 1 min | `/api/webhooks/*` |

### Local Development Without Upstash

When `UPSTASH_REDIS_REST_URL` is not set, `src/lib/rate-limit.ts` automatically falls back to an in-memory limiter. No configuration needed for local development.

### Upstash Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `401 Unauthorized` | Wrong token | Copy REST Token (not password) from Upstash console |
| `DNS resolution failed` | Wrong URL format | URL must start with `https://`, not `redis://` |
| In-memory fallback after deploy | Env vars not set in deployment | Add `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` to Vercel env |
| `ERR max request limit reached` | Free tier or plan quota exceeded | Upgrade to PAYG / fixed plan or wait for quota reset |
| Rate limit not resetting | Wrong window unit | Ensure window string format: `'1 m'` not `'1m'` |

---

## Cloudflare R2

### Setup

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Go to **R2 Object Storage** → **Create bucket**
   - Bucket name: e.g., `my-saas-files`
   - Location: Auto (recommended) or choose a specific region
3. Go to **R2 → Manage R2 API Tokens** → **Create API Token**
   - Permissions: **Object Read & Write** for your specific bucket
   - Copy **Access Key ID** and **Secret Access Key**
4. Copy your **Account ID** from the right sidebar of Cloudflare dashboard

Add to `.env.local` and `.env.sample`:

```bash
R2_ACCOUNT_ID=your_cloudflare_account_id
R2_ACCESS_KEY_ID=your_r2_access_key_id
R2_SECRET_ACCESS_KEY=your_r2_secret_access_key
R2_BUCKET_NAME=my-saas-files
R2_PUBLIC_URL=https://pub-xxx.r2.dev  # or custom domain
```

### Configure R2 Public Access

**Option A: r2.dev subdomain (testing only)**
- R2 bucket → Settings → Public Access → Allow Access
- Use the provided `https://pub-xxx.r2.dev` URL

**Option B: Custom domain (production)**
- R2 bucket → Settings → Custom Domain → Connect Domain
- Requires domain managed in Cloudflare DNS
- Set `R2_PUBLIC_URL=https://files.yourdomain.com`

### Configure CORS for Browser Uploads

In Cloudflare Dashboard → R2 → your bucket → Settings → CORS Policy:

```json
[
  {
    "AllowedOrigins": ["https://yourdomain.com", "http://localhost:3000"],
    "AllowedMethods": ["GET", "PUT", "POST", "DELETE", "HEAD"],
    "AllowedHeaders": ["Content-Type", "Authorization", "x-amz-*"],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3600
  }
]
```

Or via Wrangler CLI:

```bash
npx wrangler r2 bucket cors put my-saas-files --file cors.json
```

### Install Required Package

```bash
npm install @aws-sdk/client-s3 @aws-sdk/s3-request-presigner
```

### R2 Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `SignatureDoesNotMatch` | Wrong Access Key/Secret | Regenerate R2 API token in Cloudflare dashboard |
| `NoSuchBucket` | Wrong bucket name or account | Verify `R2_BUCKET_NAME` and `R2_ACCOUNT_ID` |
| CORS error on PUT from browser | CORS not configured | Add CORS rules in R2 bucket settings |
| `403 Forbidden` on public URL | Public access not enabled | Enable public access or configure custom domain |
| `ERR_SSL_PROTOCOL_ERROR` | Using HTTP for endpoint | Endpoint must be `https://` |
| Presigned URL expired | Client took too long | Increase `expiresInSeconds` or retry |

---

## Neon (Alternative to Supabase DB)

### Setup

1. Create account at [neon.com](https://neon.com)
2. Create a new project and choose region + Postgres version
3. Copy the Prisma / pooled connection string from **Dashboard → Connection Details**

```bash
# .env.local
DATABASE_URL="postgresql://username:password@ep-xxx.us-east-2.aws.neon.tech/neondb?sslmode=require"
DIRECT_URL="postgresql://username:password@ep-xxx.us-east-2.aws.neon.tech/neondb?sslmode=require"
```

For Prisma 6 in the Node.js runtime, the standard client works well.

For Edge Runtime, use Neon with Prisma's driver adapter:

```bash
npm install @neondatabase/serverless @prisma/adapter-neon ws
```

```typescript
import { PrismaClient } from '@prisma/client'
import { PrismaNeon } from '@prisma/adapter-neon'
import { Pool } from '@neondatabase/serverless'

const pool = new Pool({ connectionString: process.env.DATABASE_URL })
const adapter = new PrismaNeon(pool)
export const prisma = new PrismaClient({ adapter })
```

Neon also provides branch-scoped Neon Auth and Neon Data API endpoints if you want HTTP-native auth/data access without a direct SQL connection.

---

## Vercel Blob (Alternative to R2)

### Setup

1. In Vercel Dashboard → your project → **Storage** → **Add** → **Blob**
2. Vercel automatically adds `BLOB_READ_WRITE_TOKEN` to your environment

```bash
npm install @vercel/blob
```

```typescript
import { put } from '@vercel/blob'

const { url } = await put('filename.png', fileBuffer, { access: 'public' })
```

For browser uploads, prefer Vercel Blob Client Uploads so the file does not stream through your server. Keep `BLOB_READ_WRITE_TOKEN` server-only.

---

## Official Setup References

- Supabase local/cloud setup: https://supabase.com/docs/guides/local-development
- Neon + Prisma: https://neon.com/docs/guides/prisma
- Prisma driver adapters for Neon: https://www.prisma.io/docs/orm/overview/databases/neon
- Upstash Redis docs: https://upstash.com/docs/redis
- Cloudflare R2 docs: https://developers.cloudflare.com/r2/
- Vercel Blob docs: https://vercel.com/docs/vercel-blob
