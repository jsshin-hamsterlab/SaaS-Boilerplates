# Frequently Asked Questions

## Q1: Can I use Inngest with Vercel's free tier?

Yes. Inngest works on Vercel's free tier with the standard 10-second function timeout. Each Inngest step is a separate function invocation, so a 10-step workflow is 10 separate 10-second invocations — it never exceeds the timeout. For Vercel Pro/Enterprise (300-second timeout), even complex steps complete without issue. The `step.sleep()` feature pauses between invocations with zero serverless compute cost.

---

## Q2: Does Inngest add latency to my job execution?

Each step incurs one HTTP round-trip: Inngest calls your endpoint, your function runs the step, returns, and Inngest calls again for the next step. This adds ~100–300ms per step transition. For jobs that run sequentially with many steps, this accumulates. For most SaaS background jobs (subscription events, emails, webhooks), this latency is irrelevant. If you need tight step-to-step latency (sub-100ms), use BullMQ with a local worker instead.

---

## Q3: How do I test background jobs locally without a cloud account?

- **Inngest**: Run `npx inngest-cli@latest dev` in a second terminal. No account needed. Opens a local UI at `http://localhost:8288` showing all functions and events.
- **Trigger.dev**: Run `npx trigger.dev@latest dev`. Requires a free Trigger.dev account for the local dev tunnel.
- **BullMQ**: Run Redis locally (`docker run -p 6379:6379 redis`) or use an Upstash dev database. Run your worker process with `npx ts-node src/workers/index.ts`.
- **QStash**: Requires a public URL for delivery. Use ngrok (`ngrok http 3000`) or the Upstash QStash simulator for local testing.

---

## Q4: What happens if my app is down when a job is scheduled to run?

- **Inngest**: Retries the HTTP callback with exponential backoff. If your app is down for the entire retry window, the job moves to the dead letter queue and you can replay it from the dashboard.
- **Trigger.dev**: Jobs run on Trigger.dev's infrastructure, not your app — app downtime does not affect execution. Results are stored and can be replayed.
- **BullMQ**: Jobs stay in Redis. When your worker comes back online, it picks up queued jobs automatically. No jobs are lost.
- **QStash**: Retries delivery with configurable backoff (up to 3 retries on free, more on paid). Failed deliveries go to the DLQ.

---

## Q5: How do I handle duplicate job execution (idempotency)?

Every provider has a different mechanism:

**Inngest**: Pass `idempotency` option or use event deduplication:
```typescript
await inngest.send({
  name: 'subscription/expiry',
  data: { subscriptionId },
  id: `expiry-${subscriptionId}`,  // Deduplicated by this ID
})
```

**Trigger.dev**: Use `idempotencyKey` in trigger options:
```typescript
await expiryTask.trigger(payload, { idempotencyKey: `expiry-${subscriptionId}` })
```

**BullMQ**: Use `jobId` to deduplicate:
```typescript
await queue.add('expiry', payload, { jobId: `expiry-${subscriptionId}` })
// Duplicate jobId is silently ignored
```

**QStash**: Include `Upstash-Deduplication-Id` header:
```typescript
await qstash.publishJSON({
  url: endpoint,
  body: payload,
  headers: { 'Upstash-Deduplication-Id': `expiry-${subscriptionId}` },
})
```

---

## Q6: Can background jobs call `revalidatePath()` to refresh Next.js cache?

Yes, but only if the job runs inside the Next.js process (Inngest, QStash handler routes). Call `revalidatePath()` in your step handler as normal:

```typescript
import { revalidatePath } from 'next/cache'

await step.run('update-and-revalidate', async () => {
  await prisma.subscription.update({ ... })
  revalidatePath('/dashboard/billing')
})
```

For Trigger.dev (runs outside your app) and BullMQ workers (separate process), `revalidatePath()` cannot be called directly. Instead, emit an event or set a flag in the database, and have the Next.js app revalidate on next request, or call your app's revalidation endpoint:

```typescript
// From Trigger.dev task or BullMQ worker:
await fetch(`${process.env.NEXT_PUBLIC_APP_URL}/api/revalidate`, {
  method: 'POST',
  headers: { 'x-revalidate-secret': process.env.REVALIDATE_SECRET! },
  body: JSON.stringify({ path: '/dashboard/billing' }),
})
```

---

## Q7: How do I handle a job that needs to run once per user per day (rate limiting)?

**Inngest**: Use the `rateLimit` option on the function:
```typescript
inngest.createFunction(
  {
    id: 'daily-digest',
    rateLimit: {
      limit: 1,
      period: '24h',
      key: 'event.data.userId',
    },
  },
  { event: 'email/digest.requested' },
  async ({ event }) => { /* ... */ }
)
```

**BullMQ**: Use `jobId` deduplication with a time-based key:
```typescript
const today = new Date().toISOString().split('T')[0]
await queue.add('digest', payload, {
  jobId: `digest-${userId}-${today}`,
})
```

**QStash**: Use deduplication ID with date:
```typescript
const today = new Date().toISOString().split('T')[0]
await qstash.publishJSON({
  url: endpoint,
  body: payload,
  headers: { 'Upstash-Deduplication-Id': `digest-${userId}-${today}` },
})
```

---

## Q8: Should I use background jobs for Polar webhook processing?

Yes. The existing `/api/webhooks/polar` route in this boilerplate handles Polar webhooks synchronously. For reliability, offload the actual processing to a background job:

```typescript
// src/app/api/webhooks/polar/route.ts — keep fast, just validate and enqueue
export async function POST(req: Request) {
  // 1. Validate Polar webhook signature (synchronous — keep this here)
  const body = await req.text()
  validatePolarSignature(body, req.headers.get('x-polar-signature')!)

  const event = JSON.parse(body)

  // 2. Enqueue for processing (fire and forget)
  await processWebhookJob('polar', event.type, event.data, event.id)

  // 3. Return 200 immediately — Polar marks webhook as delivered
  return Response.json({ received: true })
}
```

This pattern ensures Polar gets a fast 200 response and your subscription state update doesn't fail the webhook delivery.

---

## Q9: Do I need to change anything in `src/middleware.ts` for background jobs?

No. The middleware in this boilerplate protects routes under `(dashboard)/` and handles auth redirects. Background job API routes (`/api/inngest`, `/api/jobs/*`) are public endpoints that use their own signature verification (Inngest signing key, QStash signature, etc.) — not Supabase session auth. The middleware's `PROTECTED_ROUTES` pattern does not match `/api/` paths, so no changes are needed.

---

## Q10: My Inngest functions are not appearing in the dev UI. What's wrong?

Common causes:

1. **Dev server not connected**: Make sure both `npm run dev` (port 3000) and `npx inngest-cli dev` are running. The CLI auto-discovers at `http://localhost:3000/api/inngest`.

2. **Functions not registered**: Ensure all functions are listed in the `serve()` call in `src/app/api/inngest/route.ts`.

3. **Import errors**: If a function file has a TypeScript/import error, the route fails silently. Check `npm run type-check` for errors.

4. **Wrong port**: If Next.js is on a port other than 3000, pass it: `npx inngest-cli dev -u http://localhost:3001/api/inngest`.

---

## Q11: Can I run background jobs without any third-party service at all?

For simple cron jobs: yes. Next.js supports cron via Vercel's `vercel.json`:

```json
{
  "crons": [
    {
      "path": "/api/cron/daily-cleanup",
      "schedule": "0 2 * * *"
    }
  ]
}
```

This calls your route on a schedule. It does not support retries, step functions, or job state. Use it only for simple maintenance tasks where failures are acceptable.

For production reliability with retry logic, use a proper job provider.

---

## Q12: How do I monitor job failures in production?

**Inngest**: Dashboard at app.inngest.com shows failed runs with full stack traces. You can replay failed runs with one click.

**Trigger.dev**: Dashboard at cloud.trigger.dev shows all runs, logs, and errors. Replay is supported.

**BullMQ**: Use Bull Board UI (OSS). Add to your app:
```bash
npm install @bull-board/api @bull-board/hono
```
Mount at `/admin/queues` (protect with your admin auth).

**QStash**: Upstash console shows DLQ messages. Limited compared to Inngest/Trigger.dev.

For all providers, connect your monitoring service (Sentry, BetterStack — see `saas-monitoring` skill) to catch job errors in your alerting pipeline.
