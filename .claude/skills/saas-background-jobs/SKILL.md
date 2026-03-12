---
description: "Add background job processing to this SaaS boilerplate. Compare Inngest, Trigger.dev, BullMQ, QStash, and Quirrel, then configure job queues, scheduled tasks, and retry logic for Next.js 16 App Router + Prisma 6 + Supabase."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[inngest|trigger.dev|bullmq|qstash|quirrel]"
depends-on: recommended: ["saas-infra"]
modifies: ["prisma/schema.prisma", ".env", "src/lib/jobs/"]
---

# saas-background-jobs

Add background job processing to this SaaS boilerplate.

## What This Skill Does

1. Compares Inngest, Trigger.dev, BullMQ, QStash, and Quirrel for your use case
2. Scaffolds `src/lib/jobs/` with provider-specific client, queue definitions, and job handlers
3. Adds job state tracking to Prisma schema (optional)
4. Configures scheduled cron jobs, retry logic, and dead letter queues
5. Provides working examples for subscription lifecycle, email digest, webhook processing, and long-running tasks

## Pre-flight

Before starting, note these infrastructure dependencies:

- **Inngest**: No Redis required. Works with any hosting. Needs `INNGEST_EVENT_KEY` + `INNGEST_SIGNING_KEY`.
- **Trigger.dev**: No Redis required. Cloud-managed workers. Needs `TRIGGER_SECRET_KEY`.
- **BullMQ**: Requires Redis. Use `UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN` (already in boilerplate if saas-infra was run) or self-hosted Redis.
- **QStash**: Requires HTTP-accessible endpoints (Vercel/Railway/etc). Needs `QSTASH_TOKEN` + `QSTASH_CURRENT_SIGNING_KEY` + `QSTASH_NEXT_SIGNING_KEY`.
- **Quirrel**: Needs `QUIRREL_TOKEN` for hosted, or self-host the Quirrel server.

Create a safety branch before modifying schema:

```bash
git checkout -b feat/background-jobs
```

## Usage

```
/saas-background-jobs inngest
/saas-background-jobs bullmq
/saas-background-jobs qstash
```

Omitting the argument triggers the comparison guide and decision flowchart.

## Files This Skill Creates

```
src/lib/jobs/
  client.ts          # Provider client singleton
  queues.ts          # Queue/function definitions
  handlers/
    subscription.ts  # Subscription lifecycle jobs
    email.ts         # Email digest/batch jobs
    webhook.ts       # Webhook processing with idempotency
    cleanup.ts       # Scheduled cleanup and metrics
src/app/api/
  jobs/route.ts      # Job handler endpoint (Inngest/QStash)
  webhooks/jobs/     # Alternative webhook path
```

## Prisma Schema Changes (Optional)

If you want DB-level job state tracking, this skill adds:

```prisma
model JobRun {
  id          String   @id @default(cuid())
  jobName     String
  status      JobStatus
  payload     Json?
  result      Json?
  error       String?
  attempts    Int      @default(0)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  userId      String?
  user        Profile? @relation(fields: [userId], references: [id])
}

enum JobStatus {
  PENDING
  RUNNING
  COMPLETED
  FAILED
  DEAD
}
```

## Environment Variables Added

```bash
# Inngest
INNGEST_EVENT_KEY=
INNGEST_SIGNING_KEY=

# Trigger.dev
TRIGGER_SECRET_KEY=

# QStash / BullMQ
QSTASH_TOKEN=
QSTASH_CURRENT_SIGNING_KEY=
QSTASH_NEXT_SIGNING_KEY=

# BullMQ uses existing Upstash Redis vars:
# UPSTASH_REDIS_REST_URL (already in boilerplate)
# UPSTASH_REDIS_REST_TOKEN (already in boilerplate)
```

## Verification

After setup, verify with:

```bash
# Type check
npm run type-check

# Test job execution (Inngest dev server)
npx inngest-cli@latest dev

# Test job execution (Trigger.dev)
npx trigger.dev@latest dev

# Test BullMQ connection
node -e "require('./src/lib/jobs/client').testConnection()"
```

## Rollback

If something goes wrong:

```bash
git stash
npm uninstall inngest          # or trigger.dev / bullmq / @upstash/qstash
# Revert prisma/schema.prisma if schema was modified
git checkout prisma/schema.prisma
```

## Workflow

1. **Read overview** — Read `${CLAUDE_SKILL_DIR}/overview.md` for the background job landscape and decision flowchart
2. **Compare options** — Read `${CLAUDE_SKILL_DIR}/comparison.md` for detailed provider comparison across Inngest, Trigger.dev, BullMQ, QStash, and Quirrel
3. **Select provider** — Choose from `$ARGUMENTS`: `inngest`, `trigger.dev`, `bullmq`, `qstash`, or `quirrel`; omit to run comparison guide
4. **Review pricing** — Read `${CLAUDE_SKILL_DIR}/pricing.md` for cost analysis at your expected job volume
5. **Follow setup guide** — Read `${CLAUDE_SKILL_DIR}/setup-guide.md` for step-by-step installation and configuration
6. **Reference examples** — Read `${CLAUDE_SKILL_DIR}/examples.md` for copy-paste job handler patterns
7. **Review FAQ** — Read `${CLAUDE_SKILL_DIR}/faq.md` for common pitfalls and retry/idempotency gotchas
8. **Migration** — If switching providers, read `${CLAUDE_SKILL_DIR}/migration.md`

## Reading Order

1. `overview.md` — landscape and decision flowchart
2. `comparison.md` — detailed provider comparison
3. `setup-guide.md` — step-by-step setup for your chosen provider
4. `examples.md` — copy-paste job patterns
5. `pricing.md` — cost breakdown
6. `migration.md` — switching providers later
7. `faq.md` — common questions
