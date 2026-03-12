---
description: "Add error tracking and observability to this SaaS boilerplate. Compare platforms (Sentry, Datadog, Axiom, BetterStack, Highlight, plus 2026 contenders), then configure error tracking, performance monitoring, and log aggregation."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[sentry|datadog|axiom|betterstack|highlight]"
depends-on: []
modifies: ["next.config.ts", "src/app/layout.tsx", ".env"]
---

# /saas-monitoring

This skill helps you set up and configure monitoring for the SaaS boilerplate (Next.js 16 + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Verify `next.config.ts` and `src/app/layout.tsx` exist; note existing error boundaries before adding SDK wrappers.
2. Create a safety branch: `git checkout -b saas-monitoring-setup`

## Workflow

1. **Read overview** — Read ${CLAUDE_SKILL_DIR}/overview.md for decision flowchart and recommendations
2. **Compare options** — Read ${CLAUDE_SKILL_DIR}/comparison.md for detailed feature/pricing comparison
3. **User selects provider** — Ask which service to use (or use $ARGUMENTS if provided); call out PostHog / Honeycomb / Grafana Cloud when they are a better fit than the default five
4. **Check pricing** — Read ${CLAUDE_SKILL_DIR}/pricing.md for cost analysis at the user's expected scale
5. **Follow setup guide** — Read ${CLAUDE_SKILL_DIR}/setup-guide.md for step-by-step implementation
6. **Reference examples** — Read ${CLAUDE_SKILL_DIR}/examples.md for real code snippets
7. **Review FAQ** — Read ${CLAUDE_SKILL_DIR}/faq.md for common pitfalls

## Migration

If the user is switching from an existing provider, read ${CLAUDE_SKILL_DIR}/migration.md for migration paths.

## Verification

- `npm run type-check` passes with zero errors
- A triggered test error (e.g. Sentry `captureException`) appears in the provider dashboard within 60 seconds

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed monitoring packages
- Revert `next.config.ts` and remove provider env vars from `.env`

## Rules

- All changes are **additive-only** — never delete existing working code
- Verify each step with `npm run type-check` before proceeding
- Use environment variables for all secrets and API keys
- Follow existing project patterns (App Router, Server Actions, Prisma 6, Supabase auth, `checkRateLimit()`)
