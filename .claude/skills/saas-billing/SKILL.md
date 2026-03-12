---
description: "Set up billing for this SaaS boilerplate. Compare Stripe, Polar, Creem, Paddle, Lemon Squeezy, and Chargebee using current 2025-2026 pricing and API guidance, then wire the chosen provider with Next.js 16 App Router, Prisma 6, and Supabase."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[stripe|polar|lemonsqueezy|paddle|creem|chargebee]"
depends-on: ["saas-infra"]
modifies: ["prisma/schema.prisma", "src/app/api/webhooks/", ".env"]
---

# /saas-billing

This skill helps you set up and configure billing for the SaaS boilerplate (Next.js 16 App Router + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Confirm `saas-infra` is applied: check `DATABASE_URL` and Supabase env vars are set and Prisma `Profile` model exists.
2. Create a safety branch: `git checkout -b saas-billing-setup`

## Workflow

1. **Read overview** — Read `${CLAUDE_SKILL_DIR}/overview.md` for the current decision tree and recommended default paths.
2. **Compare providers** — Read `${CLAUDE_SKILL_DIR}/comparison.md` for up-to-date feature, pricing, and risk trade-offs.
3. **Select a provider** — Ask which provider to use, or infer it from `$ARGUMENTS` if the caller already chose.
4. **Validate economics** — Read `${CLAUDE_SKILL_DIR}/pricing.md` and model expected GMV, subscription mix, and tax overhead.
5. **Apply setup steps** — Read `${CLAUDE_SKILL_DIR}/setup-guide.md` for provider-specific dashboard, env, webhook, and local-testing steps.
6. **Use repo-aligned examples** — Read `${CLAUDE_SKILL_DIR}/examples.md` for Next.js 16 + Supabase + Prisma patterns that match this boilerplate.
7. **Check migration path if needed** — Read `${CLAUDE_SKILL_DIR}/migration.md` when switching away from an existing provider.
8. **Review FAQ** — Read `${CLAUDE_SKILL_DIR}/faq.md` for tax, webhook, trial, and migration edge cases.

## Migration

If the user is switching from an existing provider, read `${CLAUDE_SKILL_DIR}/migration.md` before touching production settings.

## Verification

- `npm run type-check` passes with zero errors
- `curl localhost:3000/api/webhooks/polar` returns 405 (Method Not Allowed), confirming route exists

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed provider packages
- Revert `prisma/schema.prisma` and re-run `npm run db:migrate` to remove billing models

## Rules

- All changes are additive-only. Keep the mock gateway available until the new provider is verified.
- Prefer hosted checkout and verified webhooks over hand-rolled card flows.
- Use environment variables for all secrets, API keys, price IDs, and webhook secrets.
- Follow the repo's existing patterns: Server Actions, `requireAuth()`, `checkRateLimit()`, Prisma writes, and route handlers under `src/app/api`.
- Run `npm run type-check` after any implementation changes and confirm billing pages plus webhook routes still resolve.
