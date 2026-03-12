---
description: "Add analytics to this SaaS boilerplate. Compare PostHog, Mixpanel, Amplitude, GA4, Plausible, and Umami using current 2025-2026 pricing and SDK guidance, then implement typed event tracking, Supabase user identification, and dashboard verification."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[posthog|mixpanel|amplitude|ga4|plausible|umami]"
depends-on: []
modifies: ["src/app/layout.tsx", "next.config.ts", ".env"]
---

# /saas-analytics

This skill helps you choose and implement analytics for the SaaS boilerplate (Next.js 16 + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Verify `src/app/layout.tsx` and `next.config.ts` exist; note any existing analytics scripts to avoid duplicates.
2. Create a safety branch: `git checkout -b saas-analytics-setup`

## Workflow

1. **Read overview** — Read ${CLAUDE_SKILL_DIR}/overview.md for the decision tree and default recommendations
2. **Compare vendors** — Read ${CLAUDE_SKILL_DIR}/comparison.md for current features, pricing, and tradeoffs
3. **Confirm budget and privacy needs** — Read ${CLAUDE_SKILL_DIR}/pricing.md before selecting a provider at scale
4. **Select a provider** — Ask which service to use, or use $ARGUMENTS if the provider is already decided
5. **Implement the integration** — Read ${CLAUDE_SKILL_DIR}/setup-guide.md and follow the provider-specific steps
6. **Reuse the examples** — Read ${CLAUDE_SKILL_DIR}/examples.md for typed events, Next.js 16 wiring, and Server Action patterns
7. **Handle migrations or edge cases** — Read ${CLAUDE_SKILL_DIR}/migration.md and ${CLAUDE_SKILL_DIR}/faq.md as needed

## Migration

If the user is switching from an existing provider, read ${CLAUDE_SKILL_DIR}/migration.md for migration paths.

## Verification

- `npm run type-check` passes with zero errors
- Browser devtools Network tab shows the analytics tracking script loaded and an initial event fired

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed analytics packages
- Remove `NEXT_PUBLIC_*` analytics env vars from `.env`

## Rules

- All changes are **additive-only** — never delete existing working code
- Verify each step with `npm run type-check` before proceeding
- Use environment variables for all secrets and API keys
- Keep browser-safe keys in `NEXT_PUBLIC_*` env vars and server SDK keys in private env vars
- Follow existing project patterns (`requireAuth()`, `checkRateLimit()`, `revalidatePath()`, Prisma mutations in Server Actions)
- Prefer a typed event catalog so dashboards and migrations stay manageable
