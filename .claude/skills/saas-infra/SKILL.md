---
description: "Configure infrastructure for this SaaS boilerplate. Compare and set up BaaS (Supabase/Firebase/Neon), rate limiting (Upstash/Momento), and object storage (R2/S3/Vercel Blob)."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[supabase|upstash|r2|all]"
depends-on: []
modifies: [".env", "prisma/schema.prisma"]
---

# /saas-infra

This skill helps you set up and configure infra for the SaaS boilerplate (Next.js 16 App Router + TypeScript + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Verify required env vars (`DATABASE_URL`, `NEXT_PUBLIC_SUPABASE_URL`) are present or will be set.
2. Create a safety branch: `git checkout -b saas-infra-setup`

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
- `supabase status` shows all services running and `DATABASE_URL` connects successfully

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed packages
- Revert `prisma/schema.prisma` and re-run `npm run db:migrate` if schema was modified

## Rules

- All changes are **additive-only** — never delete existing working code
- Verify each step with the project's type-check command before proceeding
- Use environment variables for all secrets and API keys
- Follow existing project patterns (Server Actions, `requireAuth()`, `checkRateLimit()`)
- Prefer official vendor pricing/docs for any 2025-2026 infra decision
