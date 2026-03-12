# Background Jobs Code Examples

All examples use Inngest (recommended). BullMQ equivalents are shown where the pattern differs significantly. All use `@/` imports and follow the Server Action pattern from this boilerplate.

---

## Setup: Inngest Client

```typescript
// src/lib/jobs/client.ts
import { Inngest } from 'inngest'

export const inngest = new Inngest({
  id: 'saas-boilerplate',
  // eventKey is only needed for production; dev server uses a local key
})
```

```typescript
// src/app/api/inngest/route.ts
import { serve } from 'inngest/next'
import { inngest } from '@/lib/jobs/client'
import { subscriptionExpiryJob } from '@/lib/jobs/handlers/subscription'
import { emailDigestJob } from '@/lib/jobs/handlers/email'
import { webhookProcessorJob } from '@/lib/jobs/handlers/webhook'
import { dailyCleanupJob, dailyMetricsJob } from '@/lib/jobs/handlers/cleanup'

export const { GET, POST, PUT } = serve({
  client: inngest,
  functions: [
    subscriptionExpiryJob,
    emailDigestJob,
    webhookProcessorJob,
    dailyCleanupJob,
    dailyMetricsJob,
  ],
})
```

---

## 1. Subscription Lifecycle Jobs

```typescript
// src/lib/jobs/handlers/subscription.ts
import { inngest } from '@/lib/jobs/client'
import { prisma } from '@/lib/prisma'

// Event types for type safety
type TrialExpiryEvent = {
  name: 'subscription/trial.expiring'
  data: {
    userId: string
    subscriptionId: string
    trialEndsAt: string
    daysRemaining: number
  }
}

type SubscriptionCancelledEvent = {
  name: 'subscription/cancelled'
  data: {
    userId: string
    subscriptionId: string
    cancelledAt: string
    reason?: string
  }
}

// Job: Handle trial expiry warnings and downgrade
export const subscriptionExpiryJob = inngest.createFunction(
  {
    id: 'subscription-trial-expiry',
    name: 'Subscription: Handle Trial Expiry',
    retries: 3,
  },
  { event: 'subscription/trial.expiring' },
  async ({ event, step }) => {
    const { userId, subscriptionId, daysRemaining } = event.data

    // Step 1: Send warning email at 3 days remaining
    if (daysRemaining === 3) {
      await step.run('send-3-day-warning', async () => {
        // Integrate with your email provider (saas-email skill)
        await fetch('/api/email/send', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            to: userId,
            template: 'trial-expiring-3-days',
            data: { subscriptionId, daysRemaining },
          }),
        })
        return { sent: true }
      })
    }

    // Step 2: Handle expiry (daysRemaining === 0)
    if (daysRemaining === 0) {
      await step.run('send-expiry-email', async () => {
        await fetch('/api/email/send', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            to: userId,
            template: 'trial-expired',
            data: { subscriptionId },
          }),
        })
      })

      await step.run('downgrade-subscription', async () => {
        await prisma.subscription.update({
          where: { id: subscriptionId },
          data: {
            status: 'EXPIRED',
            planId: null,
            updatedAt: new Date(),
          },
        })
        return { downgraded: true }
      })

      await step.run('update-profile-limits', async () => {
        await prisma.profile.update({
          where: { id: userId },
          data: { updatedAt: new Date() },
        })
      })
    }

    return { processed: true, daysRemaining }
  }
)

// Job: Post-cancellation cleanup
export const subscriptionCancelledJob = inngest.createFunction(
  {
    id: 'subscription-cancelled-cleanup',
    name: 'Subscription: Post-Cancellation Cleanup',
    retries: 2,
  },
  { event: 'subscription/cancelled' },
  async ({ event, step }) => {
    const { userId, subscriptionId } = event.data

    // Wait 24 hours before cleanup (gives user time to reconsider)
    await step.sleep('wait-before-cleanup', '24h')

    // Check if user resubscribed during the wait
    const subscription = await step.run('check-resubscription', async () => {
      return prisma.subscription.findUnique({
        where: { id: subscriptionId },
        select: { status: true },
      })
    })

    if (subscription?.status === 'ACTIVE') {
      return { skipped: true, reason: 'user_resubscribed' }
    }

    // Send win-back email
    await step.run('send-winback-email', async () => {
      await fetch('/api/email/send', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          to: userId,
          template: 'win-back',
          data: { subscriptionId },
        }),
      })
    })

    return { processed: true }
  }
)

// Server Action: trigger subscription expiry check
export async function triggerSubscriptionExpiry(
  userId: string,
  subscriptionId: string,
  daysRemaining: number
): Promise<{ error: string } | { success: true }> {
  try {
    await inngest.send({
      name: 'subscription/trial.expiring',
      data: {
        userId,
        subscriptionId,
        trialEndsAt: new Date().toISOString(),
        daysRemaining,
      },
    })
    return { success: true }
  } catch (err) {
    return { error: err instanceof Error ? err.message : 'Failed to trigger job' }
  }
}
```

---

## 2. Email Digest with Retry

```typescript
// src/lib/jobs/handlers/email.ts
import { inngest } from '@/lib/jobs/client'
import { prisma } from '@/lib/prisma'

type EmailDigestEvent = {
  name: 'email/digest.requested'
  data: {
    userId: string
    digestType: 'weekly' | 'monthly'
    periodStart: string
    periodEnd: string
  }
}

export const emailDigestJob = inngest.createFunction(
  {
    id: 'email-digest-sender',
    name: 'Email: Send Activity Digest',
    retries: 5,
    // Retry with exponential backoff
    rateLimit: {
      limit: 100,
      period: '1m',
      key: 'event.data.userId',
    },
  },
  { event: 'email/digest.requested' },
  async ({ event, step }) => {
    const { userId, digestType, periodStart, periodEnd } = event.data

    // Step 1: Gather user activity data
    const activityData = await step.run('gather-activity', async () => {
      const profile = await prisma.profile.findUnique({
        where: { id: userId },
        include: {
          subscription: true,
        },
      })

      if (!profile) throw new Error(`Profile not found: ${userId}`)

      // Gather relevant metrics for the period
      return {
        profileName: profile.name,
        email: profile.email,
        subscriptionPlan: profile.subscription?.planId ?? 'free',
        periodStart,
        periodEnd,
        digestType,
      }
    })

    // Step 2: Build digest content
    const digestContent = await step.run('build-digest', async () => {
      // Build digest payload — customize for your app's metrics
      return {
        to: activityData.email,
        subject: `Your ${digestType} summary`,
        template: `digest-${digestType}`,
        data: activityData,
      }
    })

    // Step 3: Send email (retried independently if email provider fails)
    await step.run('send-email', async () => {
      const response = await fetch(process.env.EMAIL_API_URL ?? '/api/email/send', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(digestContent),
      })

      if (!response.ok) {
        const error = await response.text()
        throw new Error(`Email send failed: ${error}`)
      }

      return { sent: true, to: digestContent.to }
    })

    return { success: true, userId, digestType }
  }
)

// Batch trigger digest for all active subscribers
export async function triggerWeeklyDigests(): Promise<{ error: string } | { success: true; count: number }> {
  try {
    const activeUsers = await prisma.profile.findMany({
      where: {
        subscription: { status: 'ACTIVE' },
      },
      select: { id: true },
    })

    const now = new Date()
    const weekAgo = new Date(now.getTime() - 7 * 24 * 60 * 60 * 1000)

    // Inngest supports batch sends — up to 512 events per call
    const events = activeUsers.map((user) => ({
      name: 'email/digest.requested' as const,
      data: {
        userId: user.id,
        digestType: 'weekly' as const,
        periodStart: weekAgo.toISOString(),
        periodEnd: now.toISOString(),
      },
    }))

    // Send in batches of 500
    for (let i = 0; i < events.length; i += 500) {
      await inngest.send(events.slice(i, i + 500))
    }

    return { success: true, count: events.length }
  } catch (err) {
    return { error: err instanceof Error ? err.message : 'Failed to trigger digests' }
  }
}
```

---

## 3. Webhook Processing with Idempotency

```typescript
// src/lib/jobs/handlers/webhook.ts
import { inngest } from '@/lib/jobs/client'
import { prisma } from '@/lib/prisma'

type WebhookEvent = {
  name: 'webhook/received'
  data: {
    provider: string
    eventType: string
    payload: Record<string, unknown>
    webhookId: string  // Provider's event ID — used for idempotency
    receivedAt: string
  }
}

export const webhookProcessorJob = inngest.createFunction(
  {
    id: 'webhook-processor',
    name: 'Webhook: Process Incoming Event',
    retries: 3,
    // Deduplicate using provider's event ID
    idempotency: 'event.data.webhookId',
  },
  { event: 'webhook/received' },
  async ({ event, step }) => {
    const { provider, eventType, payload, webhookId } = event.data

    // Step 1: Check idempotency — skip if already processed
    const alreadyProcessed = await step.run('check-idempotency', async () => {
      // Use Prisma to track processed webhooks
      const existing = await prisma.$queryRaw<{ id: string }[]>`
        SELECT id FROM "ProcessedWebhook"
        WHERE "webhookId" = ${webhookId}
        LIMIT 1
      `.catch(() => [])
      return existing.length > 0
    })

    if (alreadyProcessed) {
      return { skipped: true, reason: 'already_processed', webhookId }
    }

    // Step 2: Mark as processing (optimistic lock)
    await step.run('mark-processing', async () => {
      // Store in a simple JSON field on profile or use a dedicated table
      await prisma.$executeRaw`
        INSERT INTO "ProcessedWebhook" ("webhookId", "provider", "eventType", "processedAt")
        VALUES (${webhookId}, ${provider}, ${eventType}, NOW())
        ON CONFLICT ("webhookId") DO NOTHING
      `.catch(() => {
        // Table may not exist — handle gracefully or add to schema
      })
    })

    // Step 3: Route to provider-specific handler
    const result = await step.run('process-event', async () => {
      switch (`${provider}:${eventType}`) {
        case 'polar:subscription.created':
          return handlePolarSubscriptionCreated(payload)
        case 'polar:subscription.updated':
          return handlePolarSubscriptionUpdated(payload)
        case 'polar:subscription.cancelled':
          return handlePolarSubscriptionCancelled(payload)
        default:
          return { unhandled: true, eventType }
      }
    })

    return { processed: true, webhookId, provider, eventType, result }
  }
)

async function handlePolarSubscriptionCreated(payload: Record<string, unknown>) {
  const subscription = payload as {
    id: string
    user_id: string
    plan_id: string
    status: string
  }

  await prisma.subscription.upsert({
    where: { polarSubscriptionId: subscription.id },
    create: {
      polarSubscriptionId: subscription.id,
      userId: subscription.user_id,
      planId: subscription.plan_id as 'STARTER' | 'PRO',
      status: 'ACTIVE',
    },
    update: {
      status: 'ACTIVE',
      planId: subscription.plan_id as 'STARTER' | 'PRO',
      updatedAt: new Date(),
    },
  })

  return { action: 'subscription_created', id: subscription.id }
}

async function handlePolarSubscriptionUpdated(payload: Record<string, unknown>) {
  const subscription = payload as { id: string; status: string; plan_id: string }

  await prisma.subscription.update({
    where: { polarSubscriptionId: subscription.id },
    data: {
      status: subscription.status.toUpperCase() as 'ACTIVE' | 'CANCELLED' | 'EXPIRED',
      planId: subscription.plan_id as 'STARTER' | 'PRO',
      updatedAt: new Date(),
    },
  })

  return { action: 'subscription_updated', id: subscription.id }
}

async function handlePolarSubscriptionCancelled(payload: Record<string, unknown>) {
  const subscription = payload as { id: string; cancelled_at: string }

  await prisma.subscription.update({
    where: { polarSubscriptionId: subscription.id },
    data: {
      status: 'CANCELLED',
      updatedAt: new Date(),
    },
  })

  return { action: 'subscription_cancelled', id: subscription.id }
}

// Call this from your existing webhook API route to offload processing
export async function processWebhookJob(
  provider: string,
  eventType: string,
  payload: Record<string, unknown>,
  webhookId: string
): Promise<{ error: string } | { success: true }> {
  try {
    await inngest.send({
      name: 'webhook/received',
      data: { provider, eventType, payload, webhookId, receivedAt: new Date().toISOString() },
    })
    return { success: true }
  } catch (err) {
    return { error: err instanceof Error ? err.message : 'Failed to queue webhook' }
  }
}
```

---

## 4. Scheduled Cron Jobs

```typescript
// src/lib/jobs/handlers/cleanup.ts
import { inngest } from '@/lib/jobs/client'
import { prisma } from '@/lib/prisma'

// Daily cleanup: remove stale data, expire old records
export const dailyCleanupJob = inngest.createFunction(
  {
    id: 'daily-cleanup',
    name: 'Cron: Daily Cleanup',
    retries: 2,
  },
  { cron: '0 2 * * *' },  // 2:00 AM UTC daily
  async ({ step }) => {
    // Step 1: Expire trials that ended > 0 days ago
    const expiredCount = await step.run('expire-trials', async () => {
      const result = await prisma.subscription.updateMany({
        where: {
          status: 'ACTIVE',
          trialEndsAt: { lt: new Date() },
        },
        data: { status: 'EXPIRED', updatedAt: new Date() },
      })
      return result.count
    })

    // Step 2: Clean up old processed webhook records (keep 30 days)
    const deletedWebhooks = await step.run('clean-webhook-log', async () => {
      const cutoff = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000)
      const result = await prisma.$executeRaw`
        DELETE FROM "ProcessedWebhook" WHERE "processedAt" < ${cutoff}
      `.catch(() => 0)
      return result
    })

    return {
      expiredSubscriptions: expiredCount,
      deletedWebhookRecords: deletedWebhooks,
      ranAt: new Date().toISOString(),
    }
  }
)

// Daily metrics aggregation
export const dailyMetricsJob = inngest.createFunction(
  {
    id: 'daily-metrics',
    name: 'Cron: Daily Metrics Aggregation',
    retries: 1,
  },
  { cron: '0 6 * * *' },  // 6:00 AM UTC daily
  async ({ step }) => {
    const metrics = await step.run('aggregate-metrics', async () => {
      const [totalUsers, activeSubscriptions, newUsersToday] = await Promise.all([
        prisma.profile.count(),
        prisma.subscription.count({ where: { status: 'ACTIVE' } }),
        prisma.profile.count({
          where: {
            createdAt: { gte: new Date(Date.now() - 24 * 60 * 60 * 1000) },
          },
        }),
      ])

      return { totalUsers, activeSubscriptions, newUsersToday }
    })

    // Step 2: Store or send metrics (e.g., to analytics, Slack, etc.)
    await step.run('store-metrics', async () => {
      // Example: log to console or send to monitoring service
      console.log('[daily-metrics]', {
        date: new Date().toISOString().split('T')[0],
        ...metrics,
      })
    })

    return { success: true, metrics }
  }
)
```

---

## 5. Long-Running Task with Progress Tracking

```typescript
// src/lib/jobs/handlers/report.ts
import { inngest } from '@/lib/jobs/client'
import { prisma } from '@/lib/prisma'

type ReportRequestEvent = {
  name: 'report/generate.requested'
  data: {
    userId: string
    reportType: 'usage' | 'billing' | 'export'
    startDate: string
    endDate: string
    reportId: string  // Pre-created DB record
  }
}

export const reportGeneratorJob = inngest.createFunction(
  {
    id: 'report-generator',
    name: 'Report: Generate User Report',
    retries: 2,
    timeouts: {
      finish: '30m',  // Overall function timeout
    },
  },
  { event: 'report/generate.requested' },
  async ({ event, step }) => {
    const { userId, reportType, startDate, endDate, reportId } = event.data

    // Step 1: Mark report as processing
    await step.run('mark-processing', async () => {
      await prisma.$executeRaw`
        UPDATE "Report" SET status = 'PROCESSING', "startedAt" = NOW()
        WHERE id = ${reportId} AND "userId" = ${userId}
      `.catch(() => null)
    })

    // Step 2: Gather data (potentially slow)
    const reportData = await step.run('gather-data', async () => {
      const start = new Date(startDate)
      const end = new Date(endDate)

      const [profile, subscription] = await Promise.all([
        prisma.profile.findUnique({ where: { id: userId } }),
        prisma.subscription.findFirst({
          where: { userId },
          orderBy: { createdAt: 'desc' },
        }),
      ])

      return {
        profile,
        subscription,
        reportType,
        dateRange: { start: start.toISOString(), end: end.toISOString() },
        generatedAt: new Date().toISOString(),
      }
    })

    // Step 3: Build report (CPU-intensive, retried independently)
    const reportUrl = await step.run('build-report', async () => {
      // Simulate report generation — replace with actual PDF/CSV logic
      const content = JSON.stringify(reportData, null, 2)
      const filename = `report-${reportId}-${reportType}.json`

      // Upload to storage (integrate with saas-infra R2/S3)
      // const url = await uploadToStorage(filename, content)
      const url = `/api/reports/${reportId}/download`

      return url
    })

    // Step 4: Mark complete and notify user
    await step.run('mark-complete', async () => {
      await prisma.$executeRaw`
        UPDATE "Report"
        SET status = 'COMPLETE', url = ${reportUrl}, "completedAt" = NOW()
        WHERE id = ${reportId}
      `.catch(() => null)
    })

    await step.run('notify-user', async () => {
      await inngest.send({
        name: 'email/transactional',
        data: {
          to: reportData.profile?.email,
          template: 'report-ready',
          data: { reportUrl, reportType },
        },
      })
    })

    return { success: true, reportId, reportUrl }
  }
)
```

---

## 6. Dead Letter Queue Pattern

```typescript
// src/lib/jobs/handlers/dlq.ts
import { inngest } from '@/lib/jobs/client'
import { prisma } from '@/lib/prisma'

// Catch-all function for failed events — triggered after all retries exhausted
export const deadLetterQueueHandler = inngest.createFunction(
  {
    id: 'dead-letter-queue',
    name: 'DLQ: Handle Failed Jobs',
    retries: 0,  // No retries on the DLQ handler itself
  },
  { event: 'inngest/function.failed' },
  async ({ event, step }) => {
    const {
      function_id: functionId,
      run_id: runId,
      error,
      event: originalEvent,
    } = event.data

    // Log failure to DB for manual review
    await step.run('log-failure', async () => {
      // Store in a simple way — extend schema if needed
      console.error('[DLQ]', {
        functionId,
        runId,
        error: error?.message,
        originalEventName: originalEvent?.name,
        originalEventData: originalEvent?.data,
        failedAt: new Date().toISOString(),
      })

      // Optionally write to DB:
      // await prisma.jobFailure.create({ data: { ... } })
    })

    // Alert on critical job failures
    const criticalFunctions = [
      'subscription-trial-expiry',
      'webhook-processor',
    ]

    if (criticalFunctions.includes(functionId)) {
      await step.run('send-alert', async () => {
        // Send to your monitoring service or Slack
        // await sendSlackAlert(`Job failed: ${functionId} (run: ${runId})`)
        console.error('[CRITICAL DLQ ALERT]', functionId, runId)
      })
    }

    return { logged: true, functionId, runId }
  }
)
```

---

## 7. BullMQ Equivalent (for Redis-based setups)

```typescript
// src/lib/jobs/bullmq-client.ts
import { Queue, Worker, QueueEvents } from 'bullmq'
import IORedis from 'ioredis'

// Use Upstash Redis fixed plan (see pricing.md)
const connection = new IORedis(process.env.REDIS_URL ?? 'redis://localhost:6379', {
  maxRetriesPerRequest: null,  // Required for BullMQ
})

// Define queue names as constants
export const QUEUES = {
  SUBSCRIPTION: 'subscription',
  EMAIL: 'email',
  WEBHOOK: 'webhook',
  CLEANUP: 'cleanup',
} as const

// Create queues
export const subscriptionQueue = new Queue(QUEUES.SUBSCRIPTION, {
  connection,
  defaultJobOptions: {
    attempts: 3,
    backoff: { type: 'exponential', delay: 1000 },
    removeOnComplete: { count: 100 },
    removeOnFail: { count: 50 },
  },
})

export const emailQueue = new Queue(QUEUES.EMAIL, {
  connection,
  defaultJobOptions: {
    attempts: 5,
    backoff: { type: 'exponential', delay: 2000 },
    removeOnComplete: true,
  },
})

// Worker (runs in a separate persistent process — not in Next.js)
// src/workers/index.ts
export function startWorkers() {
  const subscriptionWorker = new Worker(
    QUEUES.SUBSCRIPTION,
    async (job) => {
      switch (job.name) {
        case 'trial-expiry':
          return handleTrialExpiry(job.data)
        case 'post-cancellation':
          return handlePostCancellation(job.data)
        default:
          throw new Error(`Unknown job: ${job.name}`)
      }
    },
    { connection, concurrency: 5 }
  )

  subscriptionWorker.on('failed', (job, err) => {
    console.error('[BullMQ] Job failed:', job?.name, err.message)
  })

  return { subscriptionWorker }
}

async function handleTrialExpiry(data: { userId: string; subscriptionId: string }) {
  await prisma.subscription.update({
    where: { id: data.subscriptionId },
    data: { status: 'EXPIRED', updatedAt: new Date() },
  })
}

async function handlePostCancellation(data: { userId: string }) {
  // ... implementation
}

// Server Action to add job to queue
export async function queueTrialExpiry(
  userId: string,
  subscriptionId: string
): Promise<{ error: string } | { success: true }> {
  try {
    await subscriptionQueue.add(
      'trial-expiry',
      { userId, subscriptionId },
      { jobId: `trial-expiry-${subscriptionId}`, delay: 0 }
    )
    return { success: true }
  } catch (err) {
    return { error: err instanceof Error ? err.message : 'Queue error' }
  }
}
```

---

## Usage in Server Actions

```typescript
// src/actions/subscription.ts
'use server'

import { requireAuth } from '@/lib/supabase/server'
import { checkRateLimit } from '@/lib/rate-limit'
import { triggerSubscriptionExpiry } from '@/lib/jobs/handlers/subscription'
import { revalidatePath } from 'next/cache'

export async function cancelSubscription(subscriptionId: string) {
  const user = await requireAuth()
  await checkRateLimit(user.id, 'subscription')

  // ... cancel in Polar ...

  // Trigger background job for post-cancellation work
  const result = await triggerSubscriptionExpiry(user.id, subscriptionId, 0)
  if ('error' in result) {
    console.error('Failed to trigger expiry job:', result.error)
    // Non-fatal — the cancellation itself succeeded
  }

  revalidatePath('/dashboard/billing')
  return { success: true }
}
```
