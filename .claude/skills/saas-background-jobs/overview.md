# Background Jobs Overview

## The Problem with Serverless and Background Work

Next.js App Router functions are stateless and short-lived. Vercel serverless functions timeout after 10–300 seconds (depending on plan). This makes several common SaaS tasks difficult or impossible to handle inline:

- Sending a welcome email sequence over 7 days after signup
- Processing a Stripe webhook that triggers downstream Prisma writes
- Running a daily job to expire trials and downgrade subscriptions
- Generating a PDF report that takes 45 seconds
- Retrying a failed third-party API call with exponential backoff

Background jobs solve these by moving work outside the HTTP request/response cycle.

## Architecture Categories

There are four architectural approaches for background jobs in serverless Next.js apps:

### 1. HTTP-Push Queues (QStash pattern)

Your app pushes job payloads to an external queue via HTTP. The queue service calls back to your API endpoint when it's time to execute. No persistent process required.

```
App → POST /queue → QStash → POST /api/jobs/handler → Your code
```

**Best for**: Simple task queuing, scheduled jobs, retry-on-failure. Works on any HTTP host.

### 2. Event-Driven Step Functions (Inngest / Trigger.dev pattern)

Your app emits events. A cloud platform receives events, matches them to registered handlers, and orchestrates multi-step workflows. Each step is retried independently.

```
App → inngest.send(event) → Inngest Cloud → POST /api/inngest → Your step functions
```

**Best for**: Multi-step workflows, long-running tasks, fan-out patterns, durable execution.

### 3. Redis-Backed Worker Queues (BullMQ pattern)

Jobs are pushed into Redis lists. A persistent Node.js worker process polls Redis and executes jobs. Requires a long-running server (not pure serverless).

```
App → BullMQ → Redis → Worker process → Job handler
```

**Best for**: High-throughput, complex scheduling, priority queues, self-hosted setups.

### 4. HTTP Callback Scheduling (Quirrel pattern)

Similar to QStash but OSS. The Quirrel server handles scheduling and calls back to your Next.js API routes.

```
App → Quirrel.enqueue() → Quirrel server → GET/POST /api/queues/[name] → Your handler
```

**Best for**: Simple cron scheduling, self-hosted preference, existing Next.js API routes.

## Decision Flowchart

Use this to pick the right tool:

```
START
  |
  ├─ Do you want zero infrastructure to manage?
  │     YES → Do you need multi-step workflows or durable execution?
  │               YES → Inngest (recommended) or Trigger.dev
  │               NO  → QStash (simple tasks) or Inngest (still fine)
  │
  └─ Are you OK managing Redis or a worker process?
        YES → Do you have existing Redis (Upstash already configured)?
                    YES → BullMQ (leverages existing infra)
                    NO  → Add Upstash Redis ($10/mo fixed plan recommended)
              Do you prefer fully self-hosted OSS?
                    YES → Quirrel (self-host) + Redis
```

## Recommendation for This Boilerplate

**Inngest** is the recommended default for this stack because:

1. No Redis required — works alongside existing Upstash Redis for rate-limiting without conflict
2. Native Next.js App Router support with `serve()` handler
3. Local dev server (`npx inngest-cli dev`) — no cloud account needed during development
4. Free tier covers most early-stage SaaS workloads (50,000 runs/month)
5. Step functions survive serverless cold starts and function timeouts
6. Built-in retries, dead letter queues, event fan-out, and cron scheduling
7. TypeScript-first SDK with full type inference

If you already have Upstash Redis configured via `saas-infra`, **BullMQ** is a strong second choice with zero additional infrastructure cost.

## What Gets Created

Regardless of provider, this skill creates a consistent interface under `src/lib/jobs/`:

```typescript
// src/lib/jobs/index.ts — unified interface
export { triggerSubscriptionExpiry } from './handlers/subscription'
export { triggerEmailDigest } from './handlers/email'
export { processWebhookJob } from './handlers/webhook'
export { scheduleCleanup } from './handlers/cleanup'
```

This means you can swap providers later with minimal changes to call sites.

## Common SaaS Job Patterns

| Pattern | Frequency | Typical Trigger |
|---------|-----------|-----------------|
| Trial expiry check | Daily cron | Scheduled |
| Subscription renewal notification | Event-driven | `subscription.renewing` |
| Welcome email sequence | Multi-step delay | `user.created` |
| Webhook processing | On-demand | Incoming webhook |
| Daily metrics aggregation | Daily cron | Scheduled |
| Stale data cleanup | Weekly cron | Scheduled |
| Report generation | On-demand | User action |
| Invoice PDF generation | Event-driven | `invoice.created` |

## Infrastructure Requirements by Provider

| Provider | Redis | Persistent Worker | External Endpoint | Dev Experience |
|----------|-------|-------------------|-------------------|----------------|
| Inngest | No | No | Yes (tunneled locally) | Excellent (local UI) |
| Trigger.dev | No | No | Yes (tunneled locally) | Excellent (dashboard) |
| BullMQ | Yes | Yes | No | Good (requires Redis) |
| QStash | No | No | Yes (public URL needed) | Limited (no local tunnel) |
| Quirrel | Optional | Self-host | Yes | Good (local server) |

## Integration with This Boilerplate's Patterns

Background jobs follow the same conventions as Server Actions:

- Auth context is threaded in via `userId` in the job payload
- Prisma client from `@/lib/prisma` is used for all DB operations
- Rate limiting via `@/lib/rate-limit` applies where relevant (e.g., external API calls)
- Job results can `revalidatePath()` to invalidate Next.js cache on completion
- Error handling returns structured results matching `{ error: string } | { success: true }`
