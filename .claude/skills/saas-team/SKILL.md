---
description: "Add team/organization features with RBAC to this SaaS boilerplate. Compare approaches (custom Prisma, CASL, Permit.io, WorkOS, Clerk, Supabase RLS), then scaffold team models, actions, and pages."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[custom|casl|permit|workos|clerk]"
depends-on: ["saas-billing"]
modifies: ["prisma/schema.prisma", "src/middleware.ts", ".env"]
---

# /saas-team

This skill helps you set up and configure team for the SaaS boilerplate (Next.js 16 + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Confirm `saas-billing` is applied: check `Subscription` Prisma model exists and billing env vars are set.
2. Read current `src/middleware.ts` and identify existing middleware logic before adding yours. Compose your middleware as an additional layer — do not replace existing auth route protection.
3. Create a safety branch: `git checkout -b saas-team-setup`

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
- `npx prisma studio` shows Team and Membership tables with correct columns

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed RBAC packages
- Revert `prisma/schema.prisma` and re-run `npm run db:migrate` to remove team models

## Rules

- All changes are **additive-only** — never delete existing working code
- Verify each step with `npm run type-check` before proceeding
- Use environment variables for all secrets and API keys
- Follow existing project patterns (Server Actions, `requireAuth()`, `checkRateLimit()`)
- On Next.js 16, prefer `src/proxy.ts`; if the repo still uses `src/middleware.ts`, keep changes minimal or migrate with `npx @next/codemod@canary middleware-to-proxy .`
