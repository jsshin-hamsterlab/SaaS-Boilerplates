---
description: "Add an admin panel to this SaaS boilerplate. Compare custom shadcn/ui, next-admin, AdminJS, React Admin, Refine, and external builders, then scaffold routes, access control, and management pages."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[custom|adminjs|react-admin|refine]"
depends-on: ["saas-team"]
modifies: ["src/middleware.ts", "prisma/schema.prisma"]
---

# /saas-admin

This skill helps you add or migrate an admin surface for the SaaS boilerplate (Next.js 16 + App Router + TypeScript + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Recommended: confirm `saas-team` is applied so Team/role Prisma models are available for access control.
2. Read current `src/middleware.ts` and identify existing middleware logic before adding yours. Compose your middleware as an additional layer — do not replace existing auth route protection.
3. Create a safety branch: `git checkout -b saas-admin-setup`

## Workflow

1. Read `${CLAUDE_SKILL_DIR}/overview.md` for the decision flow and recommended default.
2. Read `${CLAUDE_SKILL_DIR}/comparison.md` for March 2026 feature, routing, and integration tradeoffs.
3. If the user did not already choose a provider, ask for one or default to `custom` for this stack.
4. Read `${CLAUDE_SKILL_DIR}/pricing.md` before quoting cost or ROI guidance.
5. Read `${CLAUDE_SKILL_DIR}/setup-guide.md` for the chosen implementation path.
6. Read `${CLAUDE_SKILL_DIR}/examples.md` for current code patterns.
7. Read `${CLAUDE_SKILL_DIR}/faq.md` for access-control, audit, export, and migration edge cases.

## Migration

If the user is switching from an existing provider, read `${CLAUDE_SKILL_DIR}/migration.md` before changing routes or deleting legacy admin code.

## Verification

- `npm run type-check` passes with zero errors
- `/admin` route is accessible and returns 200 for admin role, 403/redirect for non-admin users

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed admin framework packages
- Revert `prisma/schema.prisma` and re-run `npm run db:migrate` if schema was modified

## Rules

- Default to additive changes. Archive or deprecate old admin paths before removing them.
- Prefer custom shadcn/ui or `next-admin` when the project is Prisma-first and App Router-native.
- Use official pricing/docs when the user asks for "current" costs or latest feature support.
- Keep custom admin mutations in Server Actions; use Route Handlers only when a framework needs REST endpoints.
- Use environment variables for secrets and API keys.
- Follow existing project patterns such as `requireAuth()`, `checkRateLimit()`, Supabase SSR helpers, and Prisma 6 server-side access.
