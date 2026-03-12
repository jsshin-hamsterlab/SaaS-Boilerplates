# Infrastructure Migration Guides

Step-by-step migration paths between infrastructure services.

---

## Firebase → Supabase

### Overview

Firebase (Firestore/NoSQL) → Supabase (PostgreSQL/Relational) is a structural migration, not a
lift-and-shift. Firestore documents become relational rows. Auth users migrate 1:1.

### Step 1: Export Firebase Data

```bash
# Install Firebase CLI
npm install -g firebase-tools
firebase login

# Export Firestore data
firebase firestore:export gs://your-bucket/export
gsutil -m cp -r gs://your-bucket/export ./firebase-export
```

Or use the Admin SDK for programmatic export:

```typescript
// scripts/export-firebase.ts
import * as admin from 'firebase-admin'
import * as fs from 'fs'

admin.initializeApp({ credential: admin.credential.applicationDefault() })
const db = admin.firestore()

async function exportCollection(collectionName: string) {
  const snapshot = await db.collection(collectionName).get()
  const data = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }))
  fs.writeFileSync(`./exports/${collectionName}.json`, JSON.stringify(data, null, 2))
  console.log(`Exported ${data.length} docs from ${collectionName}`)
}

await exportCollection('users')
await exportCollection('posts')
// ... other collections
```

### Step 2: Design Supabase Schema

Map Firestore document structure to relational tables:

```prisma
// Firestore: users/{userId} → { name, email, createdAt, plan }
model Profile {
  id        String   @id
  name      String?
  email     String   @unique
  plan      String   @default("free")
  createdAt DateTime @map("created_at")
  @@map("profiles")
}

// Firestore: posts/{postId} → { title, content, authorId, tags[] }
model Post {
  id        String   @id @default(cuid())
  title     String
  content   String
  authorId  String   @map("author_id")
  tags      String[] // PostgreSQL array
  createdAt DateTime @default(now()) @map("created_at")

  author Profile @relation(fields: [authorId], references: [id])
  @@map("posts")
}
```

### Step 3: Migrate Auth Users

Export Firebase Auth users:

```bash
firebase auth:export firebase-users.json --format=json
```

Import to Supabase (via Admin API or SQL):

```typescript
// scripts/migrate-firebase-auth.ts
import * as admin from 'firebase-admin'
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY! // Service role for admin operations
)

const firebaseUsers = JSON.parse(fs.readFileSync('./firebase-users.json', 'utf-8'))

for (const fbUser of firebaseUsers.users) {
  const { data, error } = await supabase.auth.admin.createUser({
    email: fbUser.email,
    email_confirm: true,
    // Firebase passwords are hashed — users will need to reset passwords
    // Or use inviteUserByEmail() to send magic links
  })

  if (error) console.error(`Failed to migrate ${fbUser.email}:`, error)
  else console.log(`Migrated: ${fbUser.email} → ${data.user.id}`)
}
```

**Note**: Firebase password hashes are not portable into Supabase Auth. Plan a forced password reset, magic-link rollout, or a staged sign-in migration window.

### Step 4: Migrate Data

```typescript
// scripts/migrate-firebase-data.ts
import { PrismaClient } from '@prisma/client'
const prisma = new PrismaClient()

const posts = JSON.parse(fs.readFileSync('./exports/posts.json', 'utf-8'))

// Batch insert with Prisma
for (const batch of chunk(posts, 100)) {
  await prisma.post.createMany({
    data: batch.map(doc => ({
      id: doc.id,
      title: doc.title,
      content: doc.content,
      authorId: doc.authorId,
      tags: doc.tags ?? [],
      createdAt: new Date(doc.createdAt._seconds * 1000),
    })),
    skipDuplicates: true,
  })
  console.log(`Inserted batch of ${batch.length}`)
}

function chunk<T>(arr: T[], size: number): T[][] {
  return Array.from({ length: Math.ceil(arr.length / size) }, (_, i) =>
    arr.slice(i * size, i * size + size)
  )
}
```

### Step 5: Update Application Code

Replace Firebase SDK calls with Supabase/Prisma equivalents:

| Firebase | Supabase/Prisma |
|----------|-----------------|
| `firebase.auth().signInWithEmailAndPassword()` | `supabase.auth.signInWithPassword()` |
| `firebase.auth().createUserWithEmailAndPassword()` | `supabase.auth.signUp()` |
| `firebase.auth().currentUser` | `supabase.auth.getUser()` |
| `db.collection('posts').get()` | `prisma.post.findMany()` |
| `db.doc('posts/id').set(data)` | `prisma.post.create({ data })` |
| `db.collection('posts').where('userId', '==', id).get()` | `prisma.post.findMany({ where: { authorId: id } })` |
| Firestore real-time `onSnapshot()` | Supabase Realtime `supabase.channel()` |

**2026 Firebase note**: If the Firebase app still depends on the default `*.appspot.com` bucket, move Storage usage to Blaze before cutover or you can be blocked during the migration window.

---

## Supabase → Neon

### When to migrate

- You need Vercel/Edge deployment with scale-to-zero
- You want database branching for preview environments
- You want Neon Auth and/or the branch-scoped Neon Data API instead of Supabase Auth
- You don't need Supabase Storage (or are replacing it)

### Step 1: Export Supabase Data

```bash
# Export schema
pg_dump "$SUPABASE_DIRECT_URL" --schema-only -f schema.sql

# Export data
pg_dump "$SUPABASE_DIRECT_URL" --data-only -f data.sql

# Or full dump
pg_dump "$SUPABASE_DIRECT_URL" -f full-dump.sql
```

### Step 2: Create Neon Project

1. Go to [neon.com](https://neon.com) → Create project
2. Copy connection string

### Step 3: Import Data

```bash
psql "$NEON_DATABASE_URL" < schema.sql
psql "$NEON_DATABASE_URL" < data.sql
```

### Step 4: Update Environment Variables

```bash
# Replace in .env.local
DATABASE_URL="postgresql://user:pass@ep-xxx.us-east-2.aws.neon.tech/neondb?sslmode=require"
DIRECT_URL="postgresql://user:pass@ep-xxx.us-east-2.aws.neon.tech/neondb?sslmode=require"
```

### Step 5: Handle Supabase-specific Features

- **Auth**: Replace with Neon Auth or a separate Auth provider (Clerk, Auth.js, Better Auth, Lucia)
- **Storage**: Replace with Cloudflare R2 or AWS S3 (see R2 setup in setup-guide.md)
- **Realtime**: Replace with a WebSocket service if needed
- **RLS Policies**: Move access control to application layer (Server Actions + `requireAuth()`)
- **Data API**: If you depended on Supabase REST endpoints, map them to the Neon Data API before cutover

---

## AWS S3 → Cloudflare R2

### Why migrate

- R2 has zero egress fees vs. S3's $0.09/GB egress
- Same S3-compatible API — minimal code changes needed

### Step 1: Create R2 Bucket

Follow R2 setup instructions in [setup-guide.md](./setup-guide.md).

### Step 2: Migrate Existing Objects

Use `rclone` (recommended for large buckets):

```bash
# Install rclone
brew install rclone

# Configure AWS S3 remote
rclone config create s3-source s3 \
  access_key_id "$AWS_ACCESS_KEY_ID" \
  secret_access_key "$AWS_SECRET_ACCESS_KEY" \
  region "us-east-1"

# Configure R2 remote
rclone config create r2-dest s3 \
  provider "Cloudflare" \
  access_key_id "$R2_ACCESS_KEY_ID" \
  secret_access_key "$R2_SECRET_ACCESS_KEY" \
  endpoint "https://$R2_ACCOUNT_ID.r2.cloudflarestorage.com"

# Sync (dry run first)
rclone sync s3-source:your-s3-bucket r2-dest:your-r2-bucket --dry-run

# Actual sync
rclone sync s3-source:your-s3-bucket r2-dest:your-r2-bucket --progress
```

### Step 3: Update Environment Variables

```bash
# Remove AWS S3 vars, add R2 vars
R2_ACCOUNT_ID=your_cloudflare_account_id
R2_ACCESS_KEY_ID=your_r2_access_key
R2_SECRET_ACCESS_KEY=your_r2_secret
R2_BUCKET_NAME=your-r2-bucket
R2_PUBLIC_URL=https://your-custom-domain.com
```

### Step 4: Update S3Client Endpoint

The only code change needed is the endpoint:

```typescript
// Before (AWS S3)
const s3 = new S3Client({ region: 'us-east-1' })

// After (Cloudflare R2)
const s3 = new S3Client({
  region: 'auto',
  endpoint: `https://${process.env.R2_ACCOUNT_ID}.r2.cloudflarestorage.com`,
  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID!,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY!,
  },
})
```

All other `PutObjectCommand`, `GetObjectCommand`, `DeleteObjectCommand` and presigned URL calls remain identical.

### Step 5: Update Public URLs

Update any stored S3 URLs in your database to point to R2:

```sql
-- Update stored file URLs in database
UPDATE "files"
SET url = REPLACE(url, 'https://your-bucket.s3.amazonaws.com', 'https://your-r2-domain.com')
WHERE url LIKE 'https://your-bucket.s3.amazonaws.com%';
```

---

## Redis Cloud → Upstash

### Why migrate

- Upstash uses HTTP/REST — works in Edge Runtime and Serverless without persistent connections
- No connection pool management needed

### Step 1: Export Redis Data (Optional)

```bash
# Connect to Redis Cloud instance
redis-cli -h your-redis-cloud-host -p 12345 -a your-password

# Export data (RDB snapshot)
BGSAVE
```

For rate limiting data, migration is usually not needed — counters reset naturally.

### Step 2: Create Upstash Database

Follow Upstash setup instructions in [setup-guide.md](./setup-guide.md).

### Step 3: Update Code

```typescript
// Before (ioredis / node-redis)
import Redis from 'ioredis'
const redis = new Redis(process.env.REDIS_URL!)
await redis.set('key', 'value', 'EX', 60)
const val = await redis.get('key')

// After (Upstash REST)
import { Redis } from '@upstash/redis'
const redis = Redis.fromEnv()
await redis.set('key', 'value', { ex: 60 })
const val = await redis.get('key')
```

### Step 4: Update `@upstash/ratelimit`

```bash
npm uninstall ioredis
npm install @upstash/redis @upstash/ratelimit
```

Replace custom rate limiting logic with `@upstash/ratelimit` — see [examples.md](./examples.md).

---

## Verification Checklist

After any migration:

1. Verify auth flows in both browser and server contexts
2. Run `prisma migrate deploy` or your schema sync step against the new primary database
3. Compare row/object counts before switching read traffic
4. Confirm background jobs, webhooks, and file uploads use the new endpoints/credentials
5. Remove old secrets only after a full rollback window has passed

## Official References

- Firebase Auth: https://firebase.google.com/docs/auth
- Firebase Storage changes: https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024
- Supabase docs: https://supabase.com/docs
- Neon docs: https://neon.com/docs
- Cloudflare R2 docs: https://developers.cloudflare.com/r2/
- Upstash Redis docs: https://upstash.com/docs/redis

---

## Data Migration Strategies

### Large Dataset Migration

For datasets > 100K rows:

1. **Dual-write period**: Write to both old and new service simultaneously
2. **Backfill**: Migrate historical data in batches (avoid locking)
3. **Verify**: Compare row counts and spot-check data
4. **Cutover**: Switch reads to new service when data is verified
5. **Cleanup**: Remove old service after monitoring period

### Zero-Downtime Migration Pattern

```typescript
// Dual-write example for storage migration (S3 → R2)
async function uploadFile(key: string, data: Buffer, contentType: string) {
  const MIGRATION_MODE = process.env.STORAGE_MIGRATION_MODE === 'true'

  if (MIGRATION_MODE) {
    // Write to both during migration
    await Promise.all([
      uploadToS3(key, data, contentType),
      uploadToR2(key, data, contentType),
    ])
  } else {
    await uploadToR2(key, data, contentType)
  }
}

async function getFileUrl(key: string) {
  const MIGRATION_MODE = process.env.STORAGE_MIGRATION_MODE === 'true'
  // During migration, serve from S3 until R2 is fully populated
  return MIGRATION_MODE
    ? `https://your-bucket.s3.amazonaws.com/${key}`
    : `${process.env.R2_PUBLIC_URL}/${key}`
}
```
