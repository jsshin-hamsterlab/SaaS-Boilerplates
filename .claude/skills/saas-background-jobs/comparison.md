# Background Jobs Provider Comparison

Evaluated against 5 criteria: **Developer Experience**, **Serverless Fit**, **Reliability & Retries**, **Observability**, and **Cost Efficiency**. Each criterion is scored 1–5.

---

## Provider Profiles

### Inngest

Inngest is a cloud-hosted workflow orchestration platform built specifically for serverless environments. Functions are defined in your codebase; Inngest's cloud handles scheduling, retries, and state between steps.

**How it works:**
1. You define functions with `inngest.createFunction()`
2. Your app sends events with `inngest.send()`
3. Inngest calls your API endpoint (`/api/inngest`) to execute each step
4. Steps can sleep, wait for events, or fan out to parallel branches

**Strengths:**
- Zero infrastructure — no Redis, no worker process
- Step functions survive function timeouts (each step is a fresh invocation)
- Local dev with `npx inngest-cli dev` — full UI at `localhost:8288`
- TypeScript-first: full type inference on event payloads
- Built-in cron scheduling with `{ cron: "0 9 * * *" }` syntax
- Fan-out with `step.run()` parallelism
- Event fan-in with `step.waitForEvent()`

**Weaknesses:**
- Requires public endpoint (use ngrok or Inngest's dev tunnel locally)
- Cold start latency per step (each step is a new serverless invocation)
- Vendor lock-in on workflow orchestration model

**Verdict:** Best all-around choice for this boilerplate. Handles everything from simple fire-and-forget to complex multi-step workflows.

---

### Trigger.dev v3

Trigger.dev v3 introduced a significant architecture change: jobs now run on Trigger.dev's managed infrastructure (not as callbacks to your app). Workers are containerized and long-running, eliminating serverless timeout concerns entirely.

**How it works:**
1. You define tasks with `task()` from `@trigger.dev/sdk`
2. Tasks are deployed to Trigger.dev's infrastructure (`npx trigger.dev deploy`)
3. Your app triggers tasks with `myTask.trigger(payload)`
4. Tasks run in managed containers with configurable CPU/memory

**Strengths:**
- Tasks run in Trigger.dev's cloud — no serverless timeout at all
- No need for a public HTTP endpoint on your app
- Excellent dashboard with real-time logs and replays
- v3 pricing based on compute time, not invocations — predictable for heavy workloads
- `wait.for()` can sleep for days without cost
- Bun runtime support

**Weaknesses:**
- Deployment step required (`trigger.dev deploy`) — separate from your Next.js deploy
- Local dev requires `trigger.dev dev` running alongside Next.js
- Slightly higher learning curve than Inngest for simple tasks
- Task code must be in `src/trigger/` directory

**Verdict:** Best choice if you have long-running tasks (>5 minutes) or want guaranteed execution without HTTP callback concerns.

---

### BullMQ

BullMQ is the leading Redis-backed job queue for Node.js. It is open source, battle-tested, and highly configurable. Requires a persistent Node.js process to run workers.

**How it works:**
1. You create a `Queue` and add jobs with `queue.add()`
2. A `Worker` process pulls jobs from Redis and executes handlers
3. The worker must run continuously (not a serverless function)
4. Upstash Redis is compatible with BullMQ and is already in this boilerplate

**Strengths:**
- OSS, no vendor lock-in beyond Redis
- Extremely configurable: priority queues, rate limiting, concurrency control
- Repeatable jobs and cron scheduling built in
- Job dependencies (job A must complete before job B)
- Excellent observability with Bull Board UI
- If Upstash Redis is already configured, zero additional infrastructure cost

**Weaknesses:**
- Requires a persistent worker process — does not work in pure serverless
- On Vercel, you must run workers on a separate service (Railway, Fly.io, Render)
- Upstash Redis charges per command — BullMQ's polling pattern can be expensive on pay-as-you-go; use Fixed plan
- More setup boilerplate than Inngest/Trigger.dev

**Verdict:** Best choice if you're hosting on a platform with persistent processes (Railway, Fly.io, self-hosted), or if you already have Upstash Redis and want zero additional SaaS cost.

---

### QStash (Upstash Workflow)

QStash is Upstash's HTTP-based message queue. You push messages via HTTP; QStash delivers them to your endpoint with automatic retries. Upstash Workflow extends this with multi-step durable execution similar to Inngest.

**How it works:**
1. Your app sends a message: `POST https://qstash.upstash.io/v2/publish/https://yourapp.com/api/jobs`
2. QStash delivers the message to your endpoint (with retries if it fails)
3. For Workflows: `serve()` handler manages step state via QStash callbacks

**Strengths:**
- Pay-per-message pricing is very cheap for low-volume workloads
- Integrates naturally with existing Upstash account (same dashboard)
- HTTP-native — works with any language or framework
- Upstash Workflow adds durable multi-step execution
- Built-in dead letter queue
- No persistent worker required

**Weaknesses:**
- Local development requires a public URL (ngrok or similar)
- Message size limit (10MB per message on Pro plan)
- Workflow SDK is newer and less mature than Inngest
- Retry logic is delivery-level, not step-level (for basic QStash without Workflow)

**Verdict:** Best choice if you want to leverage your existing Upstash account and primarily need simple task queuing, not complex workflows.

---

### Quirrel

Quirrel is an open-source job scheduler for Next.js. It originated as a hosted service but the cloud offering has been deprecated; the recommended path is now self-hosting or using its underlying concepts.

**How it works:**
1. You enqueue jobs with `useQueue()` or `Queue()` helpers
2. The Quirrel server handles scheduling and calls back to your Next.js API routes
3. Self-hosted via Docker or used as a library

**Strengths:**
- Fully open source (MIT)
- Minimal API surface — easy to learn
- Designed specifically for Next.js API routes
- Self-hosted = zero ongoing SaaS cost

**Weaknesses:**
- **Hosted service is deprecated** — you must self-host
- Smaller community and ecosystem than BullMQ or Inngest
- No built-in step functions or multi-step workflows
- Less actively maintained compared to Inngest and Trigger.dev
- Self-hosting adds infrastructure complexity

**Verdict:** Only recommended if you have strong open-source/self-hosted requirements and a simple job scheduling use case. For most teams, Inngest or BullMQ is a better choice.

---

## Scoring Matrix

| Criterion | Inngest | Trigger.dev | BullMQ | QStash | Quirrel |
|-----------|---------|-------------|--------|--------|---------|
| Developer Experience | 5 | 4 | 3 | 3 | 3 |
| Serverless Fit | 5 | 5 | 2 | 4 | 3 |
| Reliability & Retries | 5 | 5 | 5 | 4 | 3 |
| Observability | 5 | 5 | 4 | 3 | 2 |
| Cost Efficiency (at scale) | 3 | 4 | 5 | 4 | 5 |
| **Total** | **23** | **23** | **19** | **18** | **16** |

### Criterion Definitions

**Developer Experience**: Local dev workflow, TypeScript support, documentation quality, time to first working job.

**Serverless Fit**: Works without persistent processes, survives function timeouts, no Redis dependency.

**Reliability & Retries**: Step-level retries, dead letter queues, idempotency support, exactly-once semantics.

**Observability**: Dashboard quality, log access, replay capability, alerting.

**Cost Efficiency at Scale**: Cost per 100K job runs at production scale (see `pricing.md` for exact numbers).

---

## Feature Comparison Table

| Feature | Inngest | Trigger.dev | BullMQ | QStash | Quirrel |
|---------|---------|-------------|--------|--------|---------|
| Cron scheduling | Yes | Yes | Yes | Yes | Yes |
| Multi-step workflows | Yes | Yes | Partial | Yes (Workflow) | No |
| Sleep / delay | Yes (days) | Yes (days) | Yes | Yes | Yes |
| Event fan-out | Yes | Yes | Yes | No | No |
| Wait for event | Yes | Yes | No | No | No |
| Dead letter queue | Yes | Yes | Yes | Yes | Manual |
| Idempotency keys | Yes | Yes | Yes | Yes | No |
| Priority queues | No | No | Yes | No | No |
| Job dependencies | No | No | Yes | No | No |
| Local dev without cloud | Yes (CLI) | Yes (CLI) | Yes (local Redis) | No | Yes (self-host) |
| Self-hostable | Yes (OSS) | Yes (OSS) | Yes | No | Yes |
| TypeScript SDK | Yes | Yes | Yes | Yes | Yes |
| Dashboard / UI | Yes | Yes | Bull Board | Limited | No |

---

## Selection Guide by Scenario

**You're building a new SaaS, deploying to Vercel, want simplest setup:**
→ **Inngest**

**You have jobs that run longer than 5 minutes:**
→ **Trigger.dev** (managed workers, no timeout)

**You're on Railway/Fly.io/VPS, already have Redis:**
→ **BullMQ**

**You're already paying for Upstash, jobs are simple fire-and-forget:**
→ **QStash**

**You have strong open-source/self-hosted requirements:**
→ **BullMQ** (with self-hosted Redis) or **Quirrel** (simple cron only)

**You need job dependencies (job B runs after job A):**
→ **BullMQ**

**You need to fan out to 100 parallel sub-tasks:**
→ **Inngest** (`step.run()` parallelism) or **Trigger.dev** (`subtasks`)
