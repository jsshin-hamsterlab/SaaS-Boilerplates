---
description: "Configure CI/CD and deployment for this SaaS boilerplate. Compare platforms (Vercel, GitHub Actions, Docker, Coolify, Railway), then set up automated testing, building, and deployment pipelines."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[vercel|github-actions|docker|coolify|railway]"
depends-on: []
modifies: [".github/workflows/", "Dockerfile"]
---

# /saas-ci-cd

This skill helps you set up and configure CI/CD for the SaaS boilerplate (Next.js 16 App Router + TypeScript + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Verify `.github/workflows/` directory exists or will be created; check for existing workflow files to avoid conflicts.
2. Create a safety branch: `git checkout -b saas-ci-cd-setup`

## Workflow

1. **Read overview** — Read ${CLAUDE_SKILL_DIR}/overview.md for decision flowchart and recommendations
2. **Compare options** — Read ${CLAUDE_SKILL_DIR}/comparison.md for detailed feature/pricing comparison
3. **User selects provider** — Ask which service to use (or use $ARGUMENTS if provided)
4. **Check pricing** — Read ${CLAUDE_SKILL_DIR}/pricing.md for cost analysis at the user's expected scale
5. **Follow setup guide** — Read ${CLAUDE_SKILL_DIR}/setup-guide.md for step-by-step implementation
6. **Reference examples** — Read ${CLAUDE_SKILL_DIR}/examples.md for current GitHub Actions, Vercel CLI, Docker, Coolify, and Railway snippets
7. **Review FAQ** — Read ${CLAUDE_SKILL_DIR}/faq.md for common pitfalls

## Migration

If the user is switching from an existing provider, read ${CLAUDE_SKILL_DIR}/migration.md for migration paths.

## Verification

- `npm run type-check` passes with zero errors
- GitHub Actions workflow file exists under `.github/workflows/` and passes lint on push

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed CI tooling packages
- Remove `.github/workflows/` files and `Dockerfile` if created

## Rules

- All changes are **additive-only** — never delete existing working code
- Prefer official deployment CLIs and first-party integrations over stale third-party actions
- Verify each step with `npm run type-check` before proceeding
- Use environment variables for all secrets and API keys
- Follow existing project patterns (Server Actions, `requireAuth()`, `checkRateLimit()`)
