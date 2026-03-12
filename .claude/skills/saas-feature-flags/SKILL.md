---
description: "Add feature flag management to this SaaS boilerplate. Compare LaunchDarkly, Flagsmith, PostHog, Statsig, Vercel Edge Config, and Unleash, then configure feature gating for Next.js 16 App Router + Prisma 6 + Supabase."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[launchdarkly|flagsmith|posthog|statsig|edge-config|unleash]"
depends-on: []
modifies: [".env", "src/lib/flags/"]
---

# /saas-feature-flags

This skill helps you choose and integrate a feature flag system into the SaaS boilerplate (Next.js 16 App Router + Prisma 6 + Supabase + shadcn/ui). It covers provider selection, subscription-tier gating, A/B testing, gradual rollouts, and TypeScript-safe flag definitions.

## Pre-flight

1. Confirm `DATABASE_URL` and Supabase env vars are set (run `grep -E "DATABASE_URL|SUPABASE" .env.local` to verify).
2. Create a safety branch: `git checkout -b saas-feature-flags-setup`
3. Identify which provider to use from `$ARGUMENTS`, or defer to the comparison workflow.

## Workflow

1. **Read overview** — Read `${CLAUDE_SKILL_DIR}/overview.md` for the feature flags landscape, key decision dimensions, and the 2026 decision flowchart.
2. **Compare providers** — Read `${CLAUDE_SKILL_DIR}/comparison.md` for a detailed side-by-side of LaunchDarkly, Flagsmith, PostHog, Statsig, Vercel Edge Config, and Unleash across 5+ criteria.
3. **Select a provider** — Ask which provider to use, or infer it from `$ARGUMENTS` if the caller already chose.
4. **Validate economics** — Read `${CLAUDE_SKILL_DIR}/pricing.md` and confirm the provider's free tier and paid tier fit the project's expected flag request volume.
5. **Apply setup steps** — Read `${CLAUDE_SKILL_DIR}/setup-guide.md` for provider-specific SDK install, env vars, SDK initialization, and local-testing steps.
6. **Use repo-aligned examples** — Read `${CLAUDE_SKILL_DIR}/examples.md` for Next.js 16 App Router + Supabase + Prisma patterns: Server Components, Server Actions, subscription-tier gating, A/B testing, gradual rollouts, Edge Config, and middleware routing.
7. **Check migration path if needed** — Read `${CLAUDE_SKILL_DIR}/migration.md` when switching away from an existing provider or cleaning up stale flags.
8. **Review FAQ** — Read `${CLAUDE_SKILL_DIR}/faq.md` for edge cases around SSR hydration, cold starts, rate limits, and flag cleanup.

## Verification

- `npm run type-check` passes with zero errors
- `src/lib/flags/` exists and exports a typed flag client
- At least one Server Component uses a flag before rendering gated content
- No flag SDK imports appear in `'use client'` files unless explicitly required for client-side evaluation

## Rollback

- `git stash` or `git checkout main` to discard all changes
- `npm uninstall` any newly installed flag SDK packages
- Remove `src/lib/flags/` and any flag-related env vars from `.env.local`
- No Prisma schema changes are required unless you added a custom flags table

## Migration

If you are switching from an existing provider or removing a temporary flag, read `${CLAUDE_SKILL_DIR}/migration.md` before touching production flag keys. Stale flags are a real maintenance burden.

## Rules

- All flag SDK initialization belongs in `src/lib/flags/` — never inline SDK clients in route handlers or actions.
- Use environment variables for all SDK keys and flag keys. Never hard-code flag identifiers outside `src/lib/flags/`.
- Prefer server-side flag evaluation (Server Components, Server Actions, middleware) over client-side to avoid bundle bloat and flash-of-wrong-content.
- Follow the repo's existing patterns: `requireAuth()`, `checkRateLimit()`, Prisma writes, `revalidatePath()`.
- Run `npm run type-check` after any implementation changes and confirm affected pages still resolve.
- Add `<!-- NEEDS_MANUAL_REVIEW -->` comments in code where flag behavior depends on a provider dashboard setting that cannot be verified locally.
