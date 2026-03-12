# Setup Guide

## Recommended: Inngest

Inngest is the recommended choice for this boilerplate. No Redis required. Works on Vercel, Railway, Fly.io, or any Next.js hosting.

### Step 1: Create a Safety Branch

```bash
git checkout -b feat/background-jobs
```

### Step 2: Install Inngest

```bash
npm install inngest
```

### Step 3: Create the Inngest Client

```typescript
// src/lib/jobs/client.ts
import { Inngest } from 'inngest'

export const inngest = new Inngest({ id: 'saas-boilerplate' })
```

### Step 4: Create the API Route Handler

```typescript
// src/app/api/inngest/route.ts
import { serve } from 'inngest/next'
import { inngest } from '@/lib/jobs/client'

// Import your job functions here as you create them
// import { subscriptionExpiryJob } from '@/lib/jobs/handlers/subscription'

export const { GET, POST, PUT } = serve({
  client: inngest,
  functions: [
    // Add job functions here
  ],
})
```

### Step 5: Create Your First Job

```typescript
// src/lib/jobs/handlers/hello.ts
import { inngest } from '@/lib/jobs/client'

export const helloJob = inngest.createFunction(
  { id: 'hello-world', name: 'Hello World Job' },
  { event: 'test/hello' },
  async ({ event, step }) => {
    const result = await step.run('greet', async () => {
      return { message: `Hello, ${event.data.name}!` }
    })
    return result
  }
)
```

Register it in the API route:

```typescript
// src/app/api/inngest/route.ts
import { helloJob } from '@/lib/jobs/handlers/hello'

export const { GET, POST, PUT } = serve({
  client: inngest,
  functions: [helloJob],
})
```

### Step 6: Start the Inngest Dev Server

In a second terminal alongside `npm run dev`:

```bash
npx inngest-cli@latest dev
```

This opens the Inngest dev UI at `http://localhost:8288`. It automatically connects to your Next.js app.

### Step 7: Trigger a Test Event

```typescript
// In a Server Action or API route test:
import { inngest } from '@/lib/jobs/client'

await inngest.send({ name: 'test/hello', data: { name: 'World' } })
```

Watch the job execute in the Inngest dev UI at `http://localhost:8288`.

### Step 8: Add Environment Variables

```bash
# .env.local (development — not needed with local dev server)
# INNGEST_DEV=1  # Uncomment only if bypassing inngest-cli

# .env (production)
INNGEST_EVENT_KEY=your-event-key-from-inngest-dashboard
INNGEST_SIGNING_KEY=your-signing-key-from-inngest-dashboard
```

Get your keys from https://app.inngest.com after creating an account and app.

### Step 9: Deploy to Production

No additional deployment steps. Inngest automatically discovers your `/api/inngest` endpoint after you add your app URL in the Inngest dashboard.

1. Go to https://app.inngest.com
2. Create an app
3. Add your production URL: `https://yourapp.com/api/inngest`
4. Copy `INNGEST_EVENT_KEY` and `INNGEST_SIGNING_KEY` to your host's environment variables
5. Deploy your Next.js app normally

---

## Alternative: Trigger.dev v3

Use Trigger.dev if you need jobs longer than 5 minutes or prefer managed worker infrastructure.

### Install

```bash
npm install @trigger.dev/sdk@latest
npx trigger.dev@latest init
```

The `init` command creates `src/trigger/` directory and updates `package.json` with deploy scripts.

### Create a Task

```typescript
// src/trigger/subscription.ts
import { task } from '@trigger.dev/sdk/v3'
import { prisma } from '@/lib/prisma'

export const expiryTask = task({
  id: 'subscription-expiry',
  maxDuration: 300,  // 5 minutes max
  run: async (payload: { userId: string; subscriptionId: string }) => {
    await prisma.subscription.update({
      where: { id: payload.subscriptionId },
      data: { status: 'EXPIRED', updatedAt: new Date() },
    })
    return { success: true }
  },
})
```

### Trigger from a Server Action

```typescript
import { expiryTask } from '@/trigger/subscription'

// In a Server Action:
await expiryTask.trigger({ userId, subscriptionId })
```

### Local Development

```bash
# Terminal 1
npm run dev

# Terminal 2
npx trigger.dev@latest dev
```

### Deploy

```bash
npx trigger.dev@latest deploy
```

### Environment Variables

```bash
TRIGGER_SECRET_KEY=your-secret-key-from-trigger-dashboard
```

---

## Alternative: BullMQ with Upstash Redis

Use BullMQ if you have a persistent server (Railway, Fly.io) and want OSS-only dependencies.

### Prerequisites

- Upstash Redis instance (already set up if you ran `saas-infra`)
- A persistent server for the worker process

### Install

```bash
npm install bullmq ioredis
```

### Create Queue Client

```typescript
// src/lib/jobs/bullmq-client.ts
import { Queue } from 'bullmq'
import IORedis from 'ioredis'

const connection = new IORedis(process.env.REDIS_URL!, {
  maxRetriesPerRequest: null,
  enableReadyCheck: false,
})

export const subscriptionQueue = new Queue('subscription', {
  connection,
  defaultJobOptions: {
    attempts: 3,
    backoff: { type: 'exponential', delay: 1000 },
    removeOnComplete: { count: 100 },
    removeOnFail: { count: 50 },
  },
})
```

### Create Worker Entry Point

```typescript
// src/workers/index.ts  (NOT inside Next.js app router)
import { Worker } from 'bullmq'
import IORedis from 'ioredis'

const connection = new IORedis(process.env.REDIS_URL!, {
  maxRetriesPerRequest: null,
})

const worker = new Worker(
  'subscription',
  async (job) => {
    console.log('Processing job:', job.name, job.data)
    // Handle job...
  },
  { connection, concurrency: 5 }
)

worker.on('completed', (job) => console.log('Job completed:', job.id))
worker.on('failed', (job, err) => console.error('Job failed:', job?.id, err))
```

### Run the Worker

```bash
# Development
npx ts-node src/workers/index.ts

# Production (Railway/Fly.io — add as a separate service/process)
node dist/workers/index.js
```

### Environment Variables

```bash
REDIS_URL=rediss://username:password@your-upstash-redis-host:6380
# Or use existing Upstash vars:
# UPSTASH_REDIS_REST_URL and UPSTASH_REDIS_REST_TOKEN are for REST API
# BullMQ needs the Redis protocol URL — check Upstash dashboard for "Redis URL"
```

---

## Alternative: QStash

Use QStash if you have a simple fire-and-forget use case and already use Upstash.

### Install

```bash
npm install @upstash/qstash
```

### Send a Message

```typescript
// src/lib/jobs/qstash-client.ts
import { Client } from '@upstash/qstash'

const qstash = new Client({ token: process.env.QSTASH_TOKEN! })

export async function queueJob(endpoint: string, payload: unknown) {
  return qstash.publishJSON({
    url: `${process.env.NEXT_PUBLIC_APP_URL}/api/jobs/${endpoint}`,
    body: payload,
    retries: 3,
    delay: 0,
  })
}
```

### Create a Job Handler Route

```typescript
// src/app/api/jobs/subscription-expiry/route.ts
import { verifySignatureAppRouter } from '@upstash/qstash/nextjs'
import { prisma } from '@/lib/prisma'

export const POST = verifySignatureAppRouter(async (req) => {
  const { userId, subscriptionId } = await req.json()

  await prisma.subscription.update({
    where: { id: subscriptionId },
    data: { status: 'EXPIRED' },
  })

  return Response.json({ success: true })
})
```

### Cron Schedule

```typescript
// In your startup code or a one-time setup script:
const qstash = new Client({ token: process.env.QSTASH_TOKEN! })

await qstash.schedules.create({
  destination: `${process.env.NEXT_PUBLIC_APP_URL}/api/jobs/daily-cleanup`,
  cron: '0 2 * * *',
})
```

### Environment Variables

```bash
QSTASH_TOKEN=your-qstash-token
QSTASH_CURRENT_SIGNING_KEY=your-current-signing-key
QSTASH_NEXT_SIGNING_KEY=your-next-signing-key
```

---

## Adding Job State Tracking (Optional, Any Provider)

If you want to track job status in your database:

```prisma
// prisma/schema.prisma — add these models
model JobRun {
  id        String    @id @default(cuid())
  jobName   String
  status    JobStatus @default(PENDING)
  payload   Json?
  result    Json?
  error     String?
  attempts  Int       @default(0)
  userId    String?
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt

  user Profile? @relation(fields: [userId], references: [id])

  @@index([userId])
  @@index([status])
  @@index([createdAt])
}

enum JobStatus {
  PENDING
  RUNNING
  COMPLETED
  FAILED
  DEAD
}
```

Then run:

```bash
npm run db:migrate
```
