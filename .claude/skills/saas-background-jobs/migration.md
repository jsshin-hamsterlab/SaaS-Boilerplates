# Migration Guide: Switching Background Job Providers

This guide covers migrating between providers without data loss or service interruption.

---

## General Migration Strategy

All migrations follow the same pattern:

1. **Add new provider** alongside existing one (dual-write phase)
2. **Drain existing jobs** — wait for in-flight jobs to complete
3. **Cut over** new jobs to new provider
4. **Monitor** for a period before removing old provider
5. **Remove old provider** packages and config

Never do a hard cutover without a drain phase — in-flight jobs will be lost.

---

## Inngest → Trigger.dev

**When to migrate:** Jobs routinely exceed 5 minutes, or you want managed worker infrastructure.

### Step 1: Install Trigger.dev

```bash
npm install @trigger.dev/sdk@latest
npx trigger.dev@latest init
```

### Step 2: Rewrite Jobs as Trigger.dev Tasks

Inngest function format:
```typescript
// BEFORE (Inngest)
export const myJob = inngest.createFunction(
  { id: 'my-job' },
  { event: 'app/something.happened' },
  async ({ event, step }) => {
    await step.run('step-1', async () => { /* ... */ })
    await step.sleep('wait', '1h')
    await step.run('step-2', async () => { /* ... */ })
  }
)
```

Trigger.dev task equivalent:
```typescript
// AFTER (Trigger.dev)
import { task, wait } from '@trigger.dev/sdk/v3'

export const myTask = task({
  id: 'my-job',
  run: async (payload: { userId: string }) => {
    // Step 1
    await doStep1(payload)

    // Sleep equivalent
    await wait.for({ hours: 1 })

    // Step 2
    await doStep2(payload)

    return { success: true }
  },
})
```

### Step 3: Dual-Write Phase

```typescript
// src/lib/jobs/trigger.ts — thin wrapper for gradual migration
import { inngest } from './client'
import { myTask } from '@/trigger/my-task'

const USE_TRIGGER_DEV = process.env.USE_TRIGGER_DEV === 'true'

export async function triggerMyJob(payload: { userId: string }) {
  if (USE_TRIGGER_DEV) {
    return myTask.trigger(payload)
  }
  return inngest.send({ name: 'app/something.happened', data: payload })
}
```

Set `USE_TRIGGER_DEV=true` in `.env` after testing, then remove the flag and clean up.

### Step 4: Remove Inngest

```bash
npm uninstall inngest
# Remove src/app/api/inngest/route.ts
# Remove src/lib/jobs/client.ts (Inngest client)
# Remove INNGEST_EVENT_KEY and INNGEST_SIGNING_KEY from .env
```

---

## Inngest → BullMQ

**When to migrate:** Moving from serverless to a persistent server (Railway, Fly.io), or cost optimization at scale.

### Step 1: Add Redis and BullMQ

```bash
npm install bullmq ioredis
```

Ensure `REDIS_URL` is set in your environment.

### Step 2: Create BullMQ Queues

Map each Inngest function to a BullMQ queue + worker handler:

```typescript
// src/lib/jobs/queues.ts
import { Queue } from 'bullmq'
import { connection } from './bullmq-client'

export const queues = {
  subscription: new Queue('subscription', { connection }),
  email: new Queue('email', { connection }),
  webhook: new Queue('webhook', { connection }),
}
```

### Step 3: Replicate Cron Jobs

Inngest cron:
```typescript
{ cron: '0 2 * * *' }
```

BullMQ repeatable job:
```typescript
await queues.cleanup.add(
  'daily-cleanup',
  {},
  { repeat: { cron: '0 2 * * *' } }
)
```

Add cron setup to your server startup code.

### Step 4: Create Worker Process

```typescript
// src/workers/index.ts
import { Worker } from 'bullmq'
import { connection } from '@/lib/jobs/bullmq-client'

const subscriptionWorker = new Worker('subscription', async (job) => {
  switch (job.name) {
    case 'trial-expiry':
      return handleTrialExpiry(job.data)
    case 'post-cancellation':
      return handlePostCancellation(job.data)
    default:
      throw new Error(`Unknown job: ${job.name}`)
  }
}, { connection })
```

### Step 5: Drain and Cut Over

```bash
# Stop sending new events to Inngest (set feature flag or deploy with empty functions list)
# Wait for Inngest dashboard to show 0 running functions
# Enable BullMQ workers
# Remove Inngest
npm uninstall inngest
rm src/app/api/inngest/route.ts
```

---

## BullMQ → Inngest

**When to migrate:** Moving to Vercel/serverless, or simplifying infrastructure.

### Key Differences to Handle

| BullMQ Concept | Inngest Equivalent |
|---------------|-------------------|
| `queue.add()` | `inngest.send()` |
| `Worker` handler | `inngest.createFunction()` |
| `job.progress()` | Not direct — use DB state |
| Priority queues | Not supported in Inngest |
| `job.waitUntilFinished()` | `step.waitForEvent()` |
| Repeatable jobs | `{ cron: "..." }` trigger |
| `job.moveToFailed()` | Automatic after max retries |

### Priority Queue Workaround

BullMQ supports job priorities; Inngest does not. If you rely on priority queues, either:
- Implement priority logic in your application (check DB flag before processing)
- Keep BullMQ for the priority queue subset and use Inngest for everything else

### Migration Steps

```bash
npm install inngest
# Create src/app/api/inngest/route.ts
# Rewrite each Worker handler as an Inngest function
# Replace queue.add() calls with inngest.send() calls
# Deploy and test with Inngest dev server
# Stop BullMQ workers
# npm uninstall bullmq ioredis (if Redis no longer needed)
```

---

## QStash → Inngest

**When to migrate:** You need multi-step workflows or better local dev experience.

### Step 1: Map Endpoints to Functions

Each QStash endpoint becomes an Inngest function:

```typescript
// BEFORE: src/app/api/jobs/subscription-expiry/route.ts
export const POST = verifySignatureAppRouter(async (req) => {
  const data = await req.json()
  await handleExpiry(data)
  return Response.json({ success: true })
})

// AFTER: src/lib/jobs/handlers/subscription.ts
export const subscriptionExpiryJob = inngest.createFunction(
  { id: 'subscription-expiry' },
  { event: 'subscription/expiry.requested' },
  async ({ event }) => {
    await handleExpiry(event.data)
    return { success: true }
  }
)
```

### Step 2: Replace qstash.publishJSON with inngest.send

```typescript
// BEFORE
await qstash.publishJSON({ url: '...', body: payload })

// AFTER
await inngest.send({ name: 'subscription/expiry.requested', data: payload })
```

### Step 3: Replace QStash Cron with Inngest Cron

```typescript
// BEFORE: QStash schedule (created separately)
await qstash.schedules.create({ destination: '...', cron: '0 2 * * *' })

// AFTER: Inngest cron function (self-registering)
export const cleanupJob = inngest.createFunction(
  { id: 'daily-cleanup' },
  { cron: '0 2 * * *' },
  async () => { /* ... */ }
)
```

### Step 4: Clean Up

```bash
npm uninstall @upstash/qstash
# Remove QStash API route handlers
# Remove QSTASH_TOKEN, QSTASH_CURRENT_SIGNING_KEY, QSTASH_NEXT_SIGNING_KEY from .env
```

---

## Preserving Job State During Migration

If you track job state in the database (`JobRun` model), update the provider field during migration:

```typescript
// Mark which provider created each run
await prisma.jobRun.update({
  where: { id: runId },
  data: { jobName: `[inngest] ${jobName}` },
})
```

This makes it easy to filter and verify which provider processed which jobs during the transition window.

---

## Rollback Plan

If a migration goes wrong, rollback with:

```bash
git stash           # Revert code changes
npm install         # Restore previous dependencies from package-lock.json
# Re-add old env vars from .env.backup
```

Always keep `.env.backup` before removing old credentials.
