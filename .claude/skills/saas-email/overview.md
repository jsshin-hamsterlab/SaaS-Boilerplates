# /email

## Overview

This skill adds a complete transactional email layer to the boilerplate using Next.js 16 App Router, Prisma 6, Supabase SSR helpers, and provider-specific SDKs.

The recommended architecture is:

- a small `EmailProvider` interface
- one provider factory
- React Email templates
- Server Actions for app-triggered sends
- a Route Handler for bounces / complaints / suppressions
- optional Supabase custom SMTP for Auth emails

All changes should stay additive-only.

## Recommended Default

**Resend** remains the best default for this boilerplate.

Why:

- native fit for React Email and Next.js
- immediate production access
- modern API + SMTP support
- signed webhooks and idempotency support
- low setup friction compared with SES

## Decision Flowchart

```text
Start
  |
  v
Are you already deep on AWS and sending high volume?
  YES --> AWS SES
  NO  --> Continue
  |
  v
Is top-tier transactional deliverability the main priority?
  YES --> Postmark
  NO  --> Continue
  |
  v
Do you need inbound routing and/or EU region support?
  YES --> Mailgun
  NO  --> Continue
  |
  v
Do you want open source or self-hosting?
  YES --> Plunk
  NO  --> Continue
  |
  v
Do you already have Twilio / SendGrid procurement or contracts?
  YES --> SendGrid
  NO  --> Resend
```

## 2026 Notes That Affect Decisions

- Resend now supports pay-as-you-go overages on paid transactional plans. Resend also launched Broadcasts in 2025: a marketing email product with a WYSIWYG editor, contact segmentation, Topics, custom contact properties, and a full Broadcast API.
- SendGrid permanently retired its free Email API plan on July 26, 2025. Only a 60-day trial capped at 100 emails/day is available for new accounts. There is no permanent free tier.
- Postmark's current paid lineup is tighter than older docs often imply: Basic, Pro, and Platform all start at 10k/month, with different retention and inbound capabilities.
- Mailgun's current pricing and feature matrix is stronger than many stale blog posts show, especially for inbound routes and region choice. Mailgun raised the Flex plan overage rate to $2.00 per 1,000 messages effective December 1, 2025.
- Plunk was fully open-sourced under AGPL-3.0 in December 2025. Hosted API, SMTP, workflows, campaigns, and self-hosting are all first-class paths now.
- Supabase's custom SMTP docs now explicitly call out Resend, SES, Postmark, SendGrid, ZeptoMail, and Brevo as supported SMTP options.
- AWS SES changed its free tier structure on July 15, 2025: accounts created after that date receive up to $200 in AWS Free Tier credits rather than the previous 3,000 message charges/month for 12 months.

## Interactive Setup Flow

Ask the user one question at a time:

1. Which provider should we use?
2. Is Supabase Auth also moving to this provider via custom SMTP?
3. Which templates are required right now?
4. Do we need bounce / complaint webhook handling from day one?
5. Should local development default to `EMAIL_PROVIDER=mock`?

## Pre-flight Scan

Before changing code:

1. Verify the project has `package.json`, `src/actions`, `src/lib`, and `prisma`.
2. Check whether `src/lib/email` already exists.
3. Check whether the project already has a webhook route for email events.
4. Read `src/lib/supabase/server.ts`, `src/lib/prisma.ts`, and `src/lib/rate-limit.ts`.
5. If the project is inside a git worktree, record `git status --short`.
6. If email code already exists, summarize it before overwriting anything.

## Files Usually Added

```text
src/lib/email/
  types.ts
  provider.ts
  render.ts
  providers/
    mock.ts
    resend.ts
    ses.ts
    sendgrid.ts
    postmark.ts
    mailgun.ts
    plunk.ts
  templates/
    welcome.tsx
    reset-password.tsx
    notification.tsx

src/actions/email.ts
src/app/api/webhooks/email/route.ts
```

## Files Usually Modified

- `.env.local`
- `.env.sample`
- `package.json`
- `prisma/schema.prisma` when adding suppression storage
- `supabase/config.toml` if local Auth SMTP is configured

## Existing Pattern Reference

Use the local project patterns, not generic blog-post patterns:

- `src/lib/supabase/server.ts` for Supabase server helpers
- `src/lib/prisma.ts` for Prisma singleton usage
- `src/lib/rate-limit.ts` for rate-limit behavior
- `src/actions/auth.ts` for current Server Action style

## Regression Verification

After scaffolding:

```bash
npm run type-check
npm run lint
```

Verify:

- `EMAIL_PROVIDER=mock` works locally
- Server Actions guard with `requireAuth()` and `checkRateLimit()`
- webhook handlers update suppression state safely
- Supabase Auth mail uses a separate sender domain from marketing mail
