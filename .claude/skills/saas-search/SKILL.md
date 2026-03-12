---
description: "Add full-text search to this SaaS boilerplate. Compare search engines (Algolia, Meilisearch, Typesense, Orama, PostgreSQL FTS), then configure search indexing, queries, and UI."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[algolia|meilisearch|typesense|orama|postgres-fts]"
depends-on: ["saas-infra"]
modifies: ["prisma/schema.prisma", ".env"]
---

# /saas-search

This skill helps you set up and configure search for the SaaS boilerplate (Next.js 16 + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Confirm `saas-infra` is applied: check `DATABASE_URL` is set and Prisma schema is accessible.
2. Create a safety branch: `git checkout -b saas-search-setup`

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
- A search query against indexed data returns expected results without errors

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed search packages
- Revert `prisma/schema.prisma` and re-run `npm run db:migrate` if schema was modified

## Rules

- All changes are **additive-only** — never delete existing working code
- Verify each step with `npm run type-check` before proceeding
- Use environment variables for all secrets and API keys
- Follow existing project patterns (Server Actions, `requireAuth()`, `checkRateLimit()`)
