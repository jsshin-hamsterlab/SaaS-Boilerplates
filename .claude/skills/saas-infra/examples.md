# Infrastructure Code Examples

Production-ready code patterns for a Next.js 16 App Router + TypeScript + Prisma 6 + Supabase boilerplate.

---

## Supabase

### Browser Client (`src/lib/supabase/client.ts`)

```typescript
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!
  )
}
```

### Server Client (`src/lib/supabase/server.ts`)

```typescript
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies()

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll()
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {
            // Called from a Server Component — cookies are read-only
            // proxy.ts handles session refresh
          }
        },
      },
    }
  )
}
```

### Proxy Client (`src/lib/supabase/proxy.ts`)

```typescript
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

export async function updateSession(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll()
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) =>
            request.cookies.set(name, value)
          )
          supabaseResponse = NextResponse.next({ request })
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          )
        },
      },
    }
  )

  // Refresh session — required for Server Components to read auth state
  const { data: { user } } = await supabase.auth.getUser()

  return { supabaseResponse, user }
}
```

```typescript
// proxy.ts
import { type NextRequest } from 'next/server'
import { updateSession } from '@/lib/supabase/proxy'

export async function proxy(request: NextRequest) {
  const { supabaseResponse } = await updateSession(request)
  return supabaseResponse
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)'],
}
```

### Get Current User (Server Component / Server Action)

```typescript
import { cache } from 'react'
import { createClient } from '@/lib/supabase/server'

// Cached per-request — called freely in multiple Server Components
export const getCurrentUser = cache(async () => {
  const supabase = await createClient()
  const { data: { user }, error } = await supabase.auth.getUser()
  if (error || !user) return null
  return user
})

// Throws if unauthenticated — use in Server Actions
export async function requireAuth() {
  const user = await getCurrentUser()
  if (!user) throw new Error('Unauthorized')
  return user
}
```

### Prisma with Supabase Connection (`prisma/schema.prisma`)

```prisma
datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")      // Supabase Pooler (PgBouncer) - for queries
  directUrl = env("DIRECT_URL")        // Direct connection - for migrations
}

generator client {
  provider = "prisma-client-js"
}

model Profile {
  id        String   @id @default(uuid())
  userId    String   @unique @map("user_id")
  name      String?
  avatarUrl String?  @map("avatar_url")
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  subscription Subscription?

  @@map("profiles")
}
```

**Environment variables:**
```bash
# .env.local
DATABASE_URL="postgresql://postgres.[project-ref]:[password]@aws-0-ap-northeast-2.pooler.supabase.com:6543/postgres?pgbouncer=true&connection_limit=1"
DIRECT_URL="postgresql://postgres.[project-ref]:[password]@db.[project-ref].supabase.co:5432/postgres"
```

> Use `pgbouncer=true` and `connection_limit=1` on `DATABASE_URL` for serverless compatibility.
> Use `DIRECT_URL` (without pgbouncer) for `prisma migrate` commands.

### Prisma 6 + Neon Adapter (`src/lib/db.ts`)

```typescript
import 'server-only'
import { PrismaClient } from '@prisma/client'
import { PrismaNeon } from '@prisma/adapter-neon'
import { Pool } from '@neondatabase/serverless'

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

function createPrismaClient() {
  if (!process.env.DATABASE_URL) {
    throw new Error('DATABASE_URL is required')
  }

  const pool = new Pool({ connectionString: process.env.DATABASE_URL })
  const adapter = new PrismaNeon(pool)

  return new PrismaClient({ adapter })
}

export const prisma = globalForPrisma.prisma ?? createPrismaClient()

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma
}
```

---

## Upstash Redis — Rate Limiting

### Rate Limiter Setup (`src/lib/rate-limit.ts`)

```typescript
import { Ratelimit } from '@upstash/ratelimit'
import { Redis } from '@upstash/redis'

// Presets — matches usage patterns in this boilerplate
const PRESETS = {
  auth: { requests: 10, window: '1 m' },         // Sign-in, sign-up
  default: { requests: 60, window: '1 m' },      // General API
  api: { requests: 30, window: '1 m' },          // API routes
  subscription: { requests: 3, window: '1 m' },  // Checkout, cancel
  webhook: { requests: 60, window: '1 m' },      // Webhooks
} as const

type Preset = keyof typeof PRESETS

// In-memory fallback when Upstash is not configured
class InMemoryRateLimiter {
  private counts = new Map<string, { count: number; reset: number }>()

  check(identifier: string, preset: Preset): { success: boolean; remaining: number } {
    const { requests, window } = PRESETS[preset]
    const windowMs = parseInt(window) * 60 * 1000
    const now = Date.now()
    const key = `${preset}:${identifier}`
    const entry = this.counts.get(key)

    if (!entry || now > entry.reset) {
      this.counts.set(key, { count: 1, reset: now + windowMs })
      return { success: true, remaining: requests - 1 }
    }

    entry.count++
    const remaining = Math.max(0, requests - entry.count)
    return { success: entry.count <= requests, remaining }
  }
}

const inMemoryLimiter = new InMemoryRateLimiter()

function createRatelimiter(preset: Preset) {
  if (!process.env.UPSTASH_REDIS_REST_URL || !process.env.UPSTASH_REDIS_REST_TOKEN) {
    return null
  }

  const { requests, window } = PRESETS[preset]
  return new Ratelimit({
    redis: Redis.fromEnv(),
    limiter: Ratelimit.slidingWindow(requests, window as `${number} ${'ms' | 's' | 'm' | 'h' | 'd'}`),
    analytics: true,
    prefix: `ratelimit:${preset}`,
  })
}

const limiters = new Map<Preset, Ratelimit | null>()

export async function checkRateLimit(
  identifier: string,
  preset: Preset = 'default'
): Promise<void> {
  // Lazily create limiters
  if (!limiters.has(preset)) {
    limiters.set(preset, createRatelimiter(preset))
  }

  const limiter = limiters.get(preset)

  if (!limiter) {
    // Fallback to in-memory
    const { success } = inMemoryLimiter.check(identifier, preset)
    if (!success) throw new Error('Rate limit exceeded')
    return
  }

  const { success, remaining, reset } = await limiter.limit(identifier)

  if (!success) {
    const retryAfter = Math.ceil((reset - Date.now()) / 1000)
    throw new Error(`Rate limit exceeded. Try again in ${retryAfter}s`)
  }
}
```

### Using Rate Limiting in Server Actions

```typescript
'use server'

import { requireAuth } from '@/lib/supabase/server'
import { checkRateLimit } from '@/lib/rate-limit'

export async function createCheckoutSession(planId: string) {
  const user = await requireAuth()

  // Rate limit by user ID — 3 checkout attempts per minute
  await checkRateLimit(user.id, 'subscription')

  // ... checkout logic
}
```

### Using Rate Limiting in a Route Handler

```typescript
// app/api/uploads/route.ts
import { NextRequest } from 'next/server'
import { checkRateLimit } from '@/lib/rate-limit'

export async function POST(request: NextRequest) {
  const ip =
    request.headers.get('x-forwarded-for')?.split(',')[0]?.trim() ??
    'unknown'

  await checkRateLimit(ip, 'api')

  return Response.json({ ok: true })
}
```

---

## Cloudflare R2 — Object Storage

### R2 Client (`src/lib/r2.ts`)

```typescript
import 'server-only'
import { S3Client, PutObjectCommand, DeleteObjectCommand, GetObjectCommand } from '@aws-sdk/client-s3'
import { getSignedUrl } from '@aws-sdk/s3-request-presigner'

const R2_ACCOUNT_ID = process.env.R2_ACCOUNT_ID!
const R2_ACCESS_KEY_ID = process.env.R2_ACCESS_KEY_ID!
const R2_SECRET_ACCESS_KEY = process.env.R2_SECRET_ACCESS_KEY!
const R2_BUCKET_NAME = process.env.R2_BUCKET_NAME!
export const R2_PUBLIC_URL = process.env.R2_PUBLIC_URL! // e.g. https://files.yourdomain.com

export const r2 = new S3Client({
  region: 'auto',
  endpoint: `https://${R2_ACCOUNT_ID}.r2.cloudflarestorage.com`,
  credentials: {
    accessKeyId: R2_ACCESS_KEY_ID,
    secretAccessKey: R2_SECRET_ACCESS_KEY,
  },
})

// Generate a presigned upload URL — browser uploads directly to R2
export async function getPresignedUploadUrl(
  key: string,
  contentType: string,
  expiresInSeconds = 300
): Promise<string> {
  const command = new PutObjectCommand({
    Bucket: R2_BUCKET_NAME,
    Key: key,
    ContentType: contentType,
  })
  return getSignedUrl(r2, command, { expiresIn: expiresInSeconds })
}

// Generate a presigned download URL for private files
export async function getPresignedDownloadUrl(
  key: string,
  expiresInSeconds = 3600
): Promise<string> {
  const command = new GetObjectCommand({
    Bucket: R2_BUCKET_NAME,
    Key: key,
  })
  return getSignedUrl(r2, command, { expiresIn: expiresInSeconds })
}

// Server-side upload (for small files or webhook-received content)
export async function uploadToR2(
  key: string,
  body: Buffer | Uint8Array | string,
  contentType: string
): Promise<string> {
  await r2.send(
    new PutObjectCommand({
      Bucket: R2_BUCKET_NAME,
      Key: key,
      Body: body,
      ContentType: contentType,
    })
  )
  return `${R2_PUBLIC_URL}/${key}`
}

// Delete a file
export async function deleteFromR2(key: string): Promise<void> {
  await r2.send(
    new DeleteObjectCommand({
      Bucket: R2_BUCKET_NAME,
      Key: key,
    })
  )
}
```

### Server Action — Get Presigned Upload URL

```typescript
// src/actions/upload.ts
'use server'

import { requireAuth } from '@/lib/supabase/server'
import { checkRateLimit } from '@/lib/rate-limit'
import { getPresignedUploadUrl } from '@/lib/r2'
import { z } from 'zod'
import { nanoid } from 'nanoid'

const schema = z.object({
  filename: z.string().min(1).max(255),
  contentType: z.string().regex(/^[\w-]+\/[\w.+-]+$/),
  size: z.number().max(10 * 1024 * 1024), // 10MB max
})

export async function getUploadUrl(input: z.infer<typeof schema>) {
  const user = await requireAuth()
  await checkRateLimit(user.id, 'api')

  const { filename, contentType, size } = schema.parse(input)

  const ext = filename.split('.').pop()
  const key = `uploads/${user.id}/${nanoid()}.${ext}`
  const uploadUrl = await getPresignedUploadUrl(key, contentType)

  return { uploadUrl, key }
}
```

### Client Component — Direct Upload to R2

```typescript
// Client component
'use client'

import { getUploadUrl } from '@/actions/upload'

export function FileUpload() {
  async function handleFileChange(e: React.ChangeEvent<HTMLInputElement>) {
    const file = e.target.files?.[0]
    if (!file) return

    // Get presigned URL from server
    const { uploadUrl, key } = await getUploadUrl({
      filename: file.name,
      contentType: file.type,
      size: file.size,
    })

    // Upload directly to R2 from browser
    const res = await fetch(uploadUrl, {
      method: 'PUT',
      body: file,
      headers: { 'Content-Type': file.type },
    })

    if (!res.ok) throw new Error('Upload failed')

    console.log('Uploaded:', key)
  }

  return <input type="file" onChange={handleFileChange} />
}
```

---

## Vercel Blob — Upload Example

```typescript
import { handleUpload, type HandleUploadBody } from '@vercel/blob/client'

export async function POST(request: Request): Promise<Response> {
  const body = (await request.json()) as HandleUploadBody

  const jsonResponse = await handleUpload({
    body,
    request,
    onBeforeGenerateToken: async () => ({
      allowedContentTypes: ['image/png', 'image/jpeg', 'image/webp'],
      maximumSizeInBytes: 10 * 1024 * 1024,
      addRandomSuffix: true,
    }),
    onUploadCompleted: async ({ blob }) => {
      console.log('upload completed', blob.pathname)
    },
  })

  return Response.json(jsonResponse)
}
```

```typescript
'use client'

import { upload } from '@vercel/blob/client'

export async function uploadAvatar(file: File) {
  const blob = await upload(file.name, file, {
    access: 'public',
    handleUploadUrl: '/api/blob/upload',
  })

  return blob.url
}
```

### Neon Data API Example

```typescript
type NeonRows<T> = {
  data: T[]
}

export async function listProfiles() {
  const response = await fetch(process.env.NEON_DATA_API_URL!, {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${process.env.NEON_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      query: 'select id, name from profiles order by created_at desc limit 20',
    }),
    cache: 'no-store',
  })

  if (!response.ok) {
    throw new Error('Failed to query Neon Data API')
  }

  const json = (await response.json()) as NeonRows<{ id: string; name: string | null }>
  return json.data
}
```

> Prefer Prisma for relational app logic. Use the Neon Data API when you explicitly want branch-scoped HTTP access, and treat `NEON_DATA_API_URL` as an environment variable returned by your Neon branch or deployment tooling.

---

## Supabase Storage — With RLS

### Storage bucket setup (Supabase Dashboard or SQL)

```sql
-- Create a private bucket (RLS enforced)
INSERT INTO storage.buckets (id, name, public)
VALUES ('avatars', 'avatars', false);

-- Policy: users can only access their own files
CREATE POLICY "Users can manage own files"
ON storage.objects
FOR ALL
USING (
  bucket_id = 'avatars'
  AND (storage.foldername(name))[1] = auth.uid()::text
);
```

### Upload to Supabase Storage (Server Action)

```typescript
'use server'

import { createClient } from '@/lib/supabase/server'
import { requireAuth } from '@/lib/supabase/server'

export async function uploadAvatar(formData: FormData) {
  const user = await requireAuth()
  const supabase = await createClient()

  const file = formData.get('avatar') as File
  const ext = file.name.split('.').pop()
  const path = `${user.id}/avatar.${ext}`

  const { error } = await supabase.storage
    .from('avatars')
    .upload(path, file, { upsert: true })

  if (error) return { error: error.message }

  const { data: { publicUrl } } = supabase.storage
    .from('avatars')
    .getPublicUrl(path)

  return { url: publicUrl }
}
```

---

## Best Practices

### Next.js 16 + Prisma 6
- Keep Prisma in the Node.js runtime unless you intentionally opt into Neon/Turso edge adapters
- Use Route Handlers or Server Actions for privileged storage and rate-limit operations
- Mark DB and storage modules with `server-only`
- Return `Response.json(...)` from Route Handlers for predictable App Router behavior

### Supabase
- Always use `@supabase/ssr` (not `@supabase/auth-helpers-nextjs` which is deprecated)
- Use `cache()` from React on `getCurrentUser()` to avoid duplicate auth calls per request
- Use `DIRECT_URL` for migrations and `DATABASE_URL` with pgbouncer for runtime queries
- Enable RLS on all tables — add a default deny policy first, then grant selectively

### Upstash Rate Limiting
- Use `user.id` as the rate limit identifier (not IP) for authenticated routes
- For unauthenticated routes, use request IP from headers
- The in-memory fallback handles local development without Upstash credentials
- Use the `subscription` preset (3/min) for payment-related actions to prevent abuse

### Cloudflare R2
- Always generate presigned URLs server-side — never expose R2 credentials to the client
- Use `nanoid()` for file keys to prevent collisions and enumeration attacks
- Store the file `key` in your database, not the full URL (R2_PUBLIC_URL can change)
- Set appropriate CORS rules on the R2 bucket to allow browser PUT requests
- Consider a `/{userId}/{randomId}.{ext}` key structure for tenant isolation

### Official References
- Supabase SSR: https://supabase.com/docs/guides/auth/server-side/nextjs
- Prisma + Neon adapter: https://www.prisma.io/docs/orm/overview/databases/neon
- Vercel Blob client uploads: https://vercel.com/docs/vercel-blob/client-upload
- Cloudflare R2 presigned URLs: https://developers.cloudflare.com/r2/examples/aws/aws-sdk-js-v3/
