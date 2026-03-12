---
description: "Add push and in-app notifications to this SaaS boilerplate. Compare platforms (Novu, OneSignal, FCM, Knock, Engagespot), then configure notification channels, preferences, and delivery."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[novu|onesignal|fcm|knock|engagespot]"
depends-on: []
modifies: [".env", "src/app/layout.tsx"]
---

# /saas-notification

This skill helps you set up and configure notifications for the SaaS boilerplate (Next.js 16 + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Verify `src/app/layout.tsx` exists; note any existing provider wrappers to avoid conflicts.
2. Create a safety branch: `git checkout -b saas-notification-setup`

## Workflow

1. **Read overview** — Read ${CLAUDE_SKILL_DIR}/overview.md for decision flowchart and recommendations
2. **Compare options** — Read ${CLAUDE_SKILL_DIR}/comparison.md for detailed feature/pricing comparison
3. **User selects provider** — Ask which service to use (or use $ARGUMENTS if provided)
4. **Check pricing** — Read ${CLAUDE_SKILL_DIR}/pricing.md for cost analysis at the user's expected scale
5. **Follow setup guide** — Read ${CLAUDE_SKILL_DIR}/setup-guide.md for step-by-step implementation
6. **Reference examples** — Read ${CLAUDE_SKILL_DIR}/examples.md for real code snippets
7. **Review FAQ** — Read ${CLAUDE_SKILL_DIR}/faq.md for common pitfalls

## Migration

If the user is switching from an existing provider, read ${CLAUDE_SKILL_DIR}/migration.md for migration paths.

## Verification

- `npm run type-check` passes with zero errors
- Triggering a test notification via the provider dashboard or SDK reaches the target device/inbox

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed notification packages
- Remove provider env vars from `.env`

## Rules

- All changes are **additive-only** — never delete existing working code
- Verify each step with `npm run type-check` before proceeding
- Use environment variables for all secrets and API keys
- Follow existing project patterns (Server Actions, `requireAuth()`, `checkRateLimit()`)
- Re-check official pricing/docs before committing vendor-specific recommendations because notification pricing changes frequently
