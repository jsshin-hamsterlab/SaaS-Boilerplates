---
description: Interactive stack selector for new projects. Asks about BaaS, payments, and rate limiting, then updates CLAUDE.md and generates .env.local template.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion
argument-hint: "[reset]"
depends-on: []
modifies: ["CLAUDE.md", ".env.local"]
---

# saas-initialize

Interactive project initializer that selects your core infrastructure stack through guided questions, then writes the choices to `CLAUDE.md` and generates a matching `.env.local` template.

**This skill runs BEFORE any other skill.** Individual skills (`/saas-billing`, `/saas-infra`, etc.) will reference CLAUDE.md to know which service you chose.

## Pre-flight

1. Read current `CLAUDE.md` — confirm it exists and has a `## Tech Stack` section
2. Check if `.env.local` already exists — if yes, warn the user and ask whether to overwrite or skip
3. If argument is `reset`, skip questions and restore defaults (Supabase + Polar + Upstash)

## Workflow

### Step 1: Ask BaaS (Auth + Database)

Use `AskUserQuestion` to ask:

```
question: "Which BaaS platform do you want for authentication and database?"
header: "BaaS"
options:
  - label: "Supabase (Recommended)"
    description: "Auth + PostgreSQL + Realtime + Storage. Generous free tier. Best ecosystem fit for this boilerplate."
  - label: "Firebase"
    description: "Auth + Firestore/RTDB + Storage. Google ecosystem. NoSQL-first."
  - label: "Neon"
    description: "Serverless PostgreSQL. Pair with a separate auth provider (Clerk, Auth.js, etc.)."
```

Store the answer as `{baas_choice}`.

### Step 2: Ask Payments

Use `AskUserQuestion` to ask:

```
question: "Which payment provider do you want for subscription billing?"
header: "Payments"
options:
  - label: "Stripe (Recommended)"
    description: "Industry standard. Largest ecosystem, most payment methods. 2.9% + 30¢ per transaction."
  - label: "Polar"
    description: "Developer-focused. Built for open source and digital products. 5% platform fee."
  - label: "Paddle"
    description: "Merchant of Record. Handles tax/compliance globally. Higher fees, less ops."
  - label: "Lemon Squeezy"
    description: "Merchant of Record. Simple API, good DX. 5% + 50¢ per transaction."
```

Store the answer as `{payments_choice}`.

### Step 3: Ask Rate Limiting

Use `AskUserQuestion` to ask:

```
question: "Which rate limiting service do you want?"
header: "Rate Limit"
options:
  - label: "Upstash Redis (Recommended)"
    description: "Serverless Redis with HTTP API. Built-in rate limiting SDK. Free tier: 10K commands/day."
  - label: "In-memory only"
    description: "No external service. Uses the built-in InMemoryRateLimiter. Fine for dev, not for production multi-instance."
  - label: "Arcjet"
    description: "Security-focused rate limiting + bot detection + email validation. Free tier: 10K requests/month."
```

Store the answer as `{ratelimit_choice}`.

### Step 4: Update CLAUDE.md

Read `CLAUDE.md` and replace the `## Tech Stack` table with the selected values.

**Mapping table for Tech Stack rows:**

| Category | Choice | Technology Value | Version |
|----------|--------|-----------------|---------|
| Auth + DB | Supabase | Supabase Auth (`@supabase/ssr`) + PostgreSQL | — |
| Auth + DB | Firebase | Firebase Auth + Firestore (`firebase-admin`) | — |
| Auth + DB | Neon | Neon Serverless PostgreSQL (`@neondatabase/serverless`) | — |
| Payments | Stripe | Stripe (`@stripe/stripe-node`) | — |
| Payments | Polar | Polar (`@polar-sh/sdk`) | 0.43+ |
| Payments | Paddle | Paddle (`@paddle/paddle-node-sdk`) | — |
| Payments | Lemon Squeezy | Lemon Squeezy (`@lemonsqueezy/lemonsqueezy.js`) | — |
| Rate Limiting | Upstash Redis | Upstash Redis (`@upstash/ratelimit`) | — |
| Rate Limiting | In-memory only | Built-in InMemoryRateLimiter | — |
| Rate Limiting | Arcjet | Arcjet (`@arcjet/next`) | — |

The table format to write:

```markdown
## Tech Stack

| Area | Technology | Version |
|------|-----------|---------|
| Framework | Next.js (App Router) | 16.1.6 |
| Runtime | React | 19.x |
| Language | TypeScript (strict) | 5.7+ |
| Auth + DB | {mapped value from choice} | {version} |
| ORM | Prisma | 6.x |
| Payments | {mapped value from choice} | {version} |
| Rate Limiting | {mapped value from choice} | {version} |
| UI | Tailwind CSS v3 + shadcn/ui (new-york) | — |
| Package Manager | npm (local scope) | — |
```

Also update any sections in CLAUDE.md that reference the old services:
- If BaaS changed from Supabase: update Authentication Flow, Database sections
- If Payments changed from Polar: update Payment Flow section
- If Rate Limiting changed from Upstash: update Rate Limiting section

### Step 5: Generate .env.local template

Generate `.env.local` with placeholder variables matching the selected stack.

**BaaS environment variables:**

Supabase:
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
DATABASE_URL=
```

Firebase:
```
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
FIREBASE_ADMIN_SERVICE_ACCOUNT=
DATABASE_URL=
```

Neon:
```
DATABASE_URL=
NEON_API_KEY=
# Note: Add a separate auth provider (Clerk, Auth.js, etc.)
```

**Payments environment variables:**

Stripe:
```
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_STARTER_PRICE_ID=
STRIPE_PRO_PRICE_ID=
PAYMENT_GATEWAY=stripe
```

Polar:
```
POLAR_ACCESS_TOKEN=
POLAR_ORGANIZATION_ID=
POLAR_WEBHOOK_SECRET=
POLAR_STARTER_PRODUCT_ID=
POLAR_PRO_PRODUCT_ID=
POLAR_ENVIRONMENT=sandbox
PAYMENT_GATEWAY=polar
```

Paddle:
```
PADDLE_API_KEY=
PADDLE_WEBHOOK_SECRET=
PADDLE_STARTER_PRICE_ID=
PADDLE_PRO_PRICE_ID=
NEXT_PUBLIC_PADDLE_CLIENT_TOKEN=
PADDLE_ENVIRONMENT=sandbox
PAYMENT_GATEWAY=paddle
```

Lemon Squeezy:
```
LEMONSQUEEZY_API_KEY=
LEMONSQUEEZY_WEBHOOK_SECRET=
LEMONSQUEEZY_STORE_ID=
LEMONSQUEEZY_STARTER_VARIANT_ID=
LEMONSQUEEZY_PRO_VARIANT_ID=
PAYMENT_GATEWAY=lemonsqueezy
```

**Rate Limiting environment variables:**

Upstash:
```
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
```

In-memory:
```
# No external rate limiting service — using built-in InMemoryRateLimiter
# For production multi-instance deployments, switch to Upstash or Arcjet
```

Arcjet:
```
ARCJET_KEY=
```

**Template structure:**
```
# ===========================================
# Generated by /saas-initialize
# Stack: {baas_choice} + {payments_choice} + {ratelimit_choice}
# ===========================================

# --- Site ---
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# --- {BaaS} ---
{baas env vars}

# --- {Payments} ---
{payments env vars}

# --- {Rate Limiting} ---
{ratelimit env vars}

# --- Admin ---
ADMIN_EMAILS=admin@example.com
```

### Step 6: Summary

Print a summary of what was done:

```
✅ saas-initialize complete

Selected stack:
  - BaaS: {choice}
  - Payments: {choice}
  - Rate Limiting: {choice}

Updated files:
  - CLAUDE.md — Tech Stack table updated
  - .env.local — Template generated with placeholder variables

Next steps:
  1. Fill in the .env.local values for your selected services
  2. Run /saas-init to get a personalized skill execution order
  3. Run /saas-infra to set up your {baas_choice} infrastructure
  4. Run /saas-billing to configure {payments_choice} payments
```

## Verification

1. `CLAUDE.md` contains the selected services in the Tech Stack table
2. `.env.local` exists and contains the correct provider-specific variables
3. No syntax errors in CLAUDE.md (valid markdown)

## Rollback

```bash
git checkout -- CLAUDE.md
rm .env.local
```

## Rules

- Always present the current default as "(Recommended)" in the first option
- Never install packages or modify source code — this skill only documents choices
- If `.env.local` exists, ask before overwriting
- If `reset` argument is passed, restore defaults without asking questions
- Each AskUserQuestion call asks ONE category at a time
