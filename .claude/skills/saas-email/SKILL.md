---
description: "Add transactional email to this SaaS boilerplate. Compare providers (Resend, SES, SendGrid, Postmark, Mailgun, Plunk), verify current pricing/features, then scaffold provider abstraction, templates, webhooks, and server actions."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[resend|ses|sendgrid|postmark|mailgun|plunk]"
depends-on: []
modifies: [".env", "src/lib/email/"]
---

# /saas-email

This skill helps you set up and configure email for the SaaS boilerplate (Next.js 16 + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Verify no existing email provider is already configured in `.env` to avoid double-setup.
2. Create a safety branch: `git checkout -b saas-email-setup`

## Workflow

1. **Read overview** — Read ${CLAUDE_SKILL_DIR}/overview.md for decision flowchart and recommendations
2. **Compare options** — Read ${CLAUDE_SKILL_DIR}/comparison.md for detailed feature/pricing comparison
3. **User selects provider** — Ask which service to use (or use $ARGUMENTS if provided)
4. **Check pricing** — Read ${CLAUDE_SKILL_DIR}/pricing.md for cost analysis at the user's expected scale
5. **Follow setup guide** — Read ${CLAUDE_SKILL_DIR}/setup-guide.md for step-by-step implementation
6. **Reference examples** — Read ${CLAUDE_SKILL_DIR}/examples.md for Next.js 16 + Prisma 6 + Supabase-aligned snippets
7. **Review FAQ** — Read ${CLAUDE_SKILL_DIR}/faq.md for SMTP, webhook, queue, and deliverability pitfalls

## Migration

If the user is switching from an existing provider, read ${CLAUDE_SKILL_DIR}/migration.md for migration paths.

## Verification

- `npm run type-check` passes with zero errors
- Confirm the chosen provider's API key env var (e.g. `RESEND_API_KEY`) is set and a test send succeeds

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed email packages
- Remove provider env vars from `.env`

## Rules

- All changes are **additive-only** — never delete existing working code
- Verify each step with `npm run type-check` before proceeding
- Use environment variables for all secrets and API keys
- Follow existing project patterns (Server Actions, `requireAuth()`, `checkRateLimit()`, Prisma suppression checks, Supabase custom SMTP for Auth)
