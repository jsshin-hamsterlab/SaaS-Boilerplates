# Background Jobs Pricing Comparison

<!-- Pricing as of March 2026 -->
<!-- NEEDS_MANUAL_REVIEW: Verify current pricing at provider websites before committing to a plan -->

All figures sourced from provider websites and web search as of March 2026. Prices change — always verify at the provider's official pricing page before making a decision.

---

## Inngest

**Official page:** https://www.inngest.com/pricing

| Plan | Monthly Cost | Included Runs | Overage |
|------|-------------|---------------|---------|
| Free | $0 | 50,000 runs/mo | — |
| Pro | $25/mo base | — | $0.40 per 1,000 runs |
| Vercel Integration Free Tier | $0 | 100,000 runs/mo | — |
| Enterprise | Custom | Custom | Custom |

**Run definition:** One step execution = one run. A 5-step workflow counts as 5 runs.

**Cost examples:**
- 100K runs/mo: Free (with Vercel integration) or $25 + $20 overage = $45/mo on Pro
- 500K runs/mo: $25 + $180 overage = $205/mo
- 1M runs/mo: $25 + $380 overage = $405/mo

**What counts as a run:**
- Each `step.run()` call
- Each `step.sleep()` period
- Each `step.waitForEvent()` resolution
- Function invocations with no steps count as 1 run

**Notes:**
- Free tier is generous for early-stage SaaS
- Step-heavy workflows can accumulate runs quickly — audit step counts before going to production
- No data egress fees
- 7-day log retention on Free, 90 days on Pro

---

## Trigger.dev v3

**Official page:** https://trigger.dev/pricing

| Plan | Monthly Cost | Included Usage | Overage |
|------|-------------|----------------|---------|
| Free | $0 | $5 free usage credit | — |
| Hobby | ~$5-10/mo | Included usage | Per-second compute |
| Pro | Custom/usage-based | Included usage | Per-second compute |
| Enterprise | Custom | Custom | Custom |

<!-- NEEDS_MANUAL_REVIEW: Trigger.dev v3 switched to compute-time billing. Verify exact per-second rates at trigger.dev/pricing -->

**Pricing model:** Trigger.dev v3 bills primarily on **compute time** (CPU seconds × machine type) plus a small per-run invocation fee. This differs from Inngest's per-step model.

**Machine pricing (approximate):**
- Smallest machine (0.25 vCPU, 256MB): ~$0.0002/second
- Medium machine (1 vCPU, 1GB): ~$0.0008/second
- Large machine (4 vCPU, 8GB): ~$0.003/second

**Cost examples (1 vCPU, 1GB machine):**
- 10,000 runs × 1 second each: ~$0.80/mo
- 10,000 runs × 30 seconds each: ~$24/mo
- 1,000 runs × 5 minutes each: ~$24/mo

**Key advantage:** Long-running jobs (10+ minutes) are significantly cheaper on Trigger.dev than Inngest because you pay for actual compute time, not per-step invocations.

**Notes:**
- No timeout on job execution (unlike serverless)
- Free plan includes $5 monthly credit — enough for development
- No double-billing for your hosting provider and Trigger.dev

---

## QStash (Upstash)

**Official page:** https://upstash.com/pricing/qstash

| Plan | Monthly Cost | Included Messages | Overage |
|------|-------------|-------------------|---------|
| Free | $0 | 500 messages/day (~15K/mo) | — |
| Pay-as-you-go | $0 base | — | $1 per 100,000 messages |
| Pro | $40/mo | Higher limits | Better per-message rate |

**Upstash Workflow pricing:** Same as QStash messages — each step delivery counts as a message.

**Cost examples:**
- 50K messages/mo: ~$0.50 (pay-as-you-go)
- 500K messages/mo: ~$5
- 1M messages/mo: ~$10
- 5M messages/mo: ~$50

**Key advantage:** Very cheap for low-to-medium volume. If your existing Upstash account already covers Redis for rate limiting, QStash adds minimal cost.

**Combined Upstash costs (if using saas-infra Upstash setup):**
- Redis (rate limiting): $10/mo fixed
- QStash (jobs): $0–$5/mo for typical SaaS
- **Total Upstash spend: ~$10–15/mo**

**Notes:**
- Message size limit: 1MB (free), 10MB (paid)
- Max retries: 3 (free), configurable (paid)
- DLQ retention: 3 days (free), 7 days (paid)
- Schedules (cron): up to 5 (free), unlimited (paid)

---

## BullMQ

BullMQ itself is **free and open source** (MIT license). The cost is your Redis hosting.

**Redis hosting options:**

### Upstash Redis (recommended if already using saas-infra)

**Official page:** https://upstash.com/pricing/redis

| Plan | Monthly Cost | Storage | Notes |
|------|-------------|---------|-------|
| Free | $0 | 256MB | 10K commands/day limit |
| Fixed 250MB | $10/mo | 250MB | Unlimited commands |
| Fixed 1GB | $20/mo | 1GB | Unlimited commands |
| Fixed 5GB | $100/mo | 5GB | Unlimited commands |
| Pay-as-you-go | $0 base | — | $0.20 per 100K commands |

**Important:** BullMQ polls Redis frequently. The pay-as-you-go plan can become expensive. **Use a Fixed plan** for BullMQ. Upstash detects BullMQ usage and charges per Lua script call instead of individual commands, but fixed plans eliminate this concern entirely.

**Recommended:** Fixed 250MB at $10/mo — sufficient for most SaaS job queues.

### Alternative Redis hosting

| Provider | Cost | Notes |
|----------|------|-------|
| Upstash Fixed 250MB | $10/mo | Serverless-compatible |
| Railway Redis | $5–15/mo | Persistent, self-managed |
| Render Redis | $7/mo (starter) | Persistent |
| Fly.io Redis (via Upstash) | $10/mo | Same as Upstash |
| Self-hosted (VPS) | $5–10/mo | Full control, ops overhead |

**Total BullMQ cost:** $0 (OSS) + $10/mo Redis = **$10/mo minimum**

**Notes:**
- Bull Board UI is free (OSS)
- Worker process needs hosting: include in your existing server or add $5–7/mo on Railway/Render
- No per-job fees — pure compute cost

---

## Quirrel

**Hosted service is deprecated.** Quirrel must be self-hosted.

| Deployment | Monthly Cost | Notes |
|-----------|-------------|-------|
| Self-hosted (Railway) | ~$5–10/mo | Docker image available |
| Self-hosted (Fly.io) | ~$3–7/mo | 256MB machine |
| Self-hosted (VPS) | $5/mo | On existing server |

**Note:** If Redis is required for the Quirrel server backend, add Redis cost ($10/mo Upstash or equivalent).

<!-- NEEDS_MANUAL_REVIEW: Verify Quirrel hosted service status at quirrel.dev — service has had changes in availability -->

---

## Total Cost of Ownership Comparison

Assuming a typical early-stage SaaS: 100K job executions/month, growing to 1M/month.

| Provider | Early Stage (100K/mo) | Growth Stage (1M/mo) | Notes |
|----------|----------------------|---------------------|-------|
| Inngest | $0 (Free tier) | ~$405/mo | Step-heavy workflows cost more |
| Trigger.dev | $0–$5/mo | ~$80–200/mo | Depends on job duration |
| BullMQ + Upstash | $10/mo (Redis only) | $10/mo (Redis only) | Pure compute cost |
| QStash | $0–$1/mo | ~$10/mo | Per-message billing |
| Quirrel (self-hosted) | $5–10/mo | $5–10/mo | Flat server cost |

**Key insight:** BullMQ is the cheapest at scale if you already have a server. Inngest has the best free tier but becomes expensive at high step counts. QStash is remarkably cheap per-message.

---

## Cost Optimization Tips

### Inngest
- Consolidate multiple `step.run()` calls into fewer steps where possible
- Use `step.run()` only for operations that benefit from retryability
- Monitor step count in the Inngest dashboard before production launch

### Trigger.dev
- Choose the smallest machine type that works for your job
- Use `wait.for()` instead of polling loops — sleeping is cheap, polling is not
- Batch operations within a single task invocation

### BullMQ
- Use Upstash Fixed plan, not pay-as-you-go
- Set reasonable `pollInterval` on workers (default 1000ms is fine; 5000ms reduces commands)
- Use `removeOnComplete` and `removeOnFail` to keep Redis memory usage low

### QStash
- Batch multiple operations into a single message where possible
- Use QStash Workflow for multi-step tasks instead of chaining separate messages
- Free tier (500 messages/day) covers many development and small production use cases

---

## Budget Recommendation by Stage

**Pre-launch / development:** Inngest Free or QStash Free — zero cost
**0–1K users:** Inngest Free (Vercel: 100K runs) or QStash (~$0–1/mo)
**1K–10K users:** Inngest Pro ($25–100/mo) or BullMQ + Upstash ($10/mo)
**10K+ users:** Evaluate Trigger.dev compute billing vs Inngest per-step at your actual workload
