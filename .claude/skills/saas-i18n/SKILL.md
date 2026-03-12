---
description: "Add internationalization (i18n) to this SaaS boilerplate. Compare next-intl, Paraglide, Lingui, react-intl, next-international, and Tolgee. Configure routing, messages, locale persistence, and Next.js 16 proxy chaining."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[next-intl|paraglide|lingui]"
depends-on: []
modifies: ["src/middleware.ts", "next.config.ts", "src/app/layout.tsx"]
---

# /saas-i18n

This skill helps you set up and configure i18n for the SaaS boilerplate (Next.js 16 + TypeScript + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Verify `next.config.ts` and `src/app/layout.tsx` exist and note their current structure.
2. Read current `src/middleware.ts` and identify existing middleware logic before adding yours. Compose your middleware as an additional layer — do not replace existing auth route protection.
3. Create a safety branch: `git checkout -b saas-i18n-setup`

## Workflow

1. **Read overview** — Read ${CLAUDE_SKILL_DIR}/overview.md for decision flowchart and recommendations
2. **Compare options** — Read ${CLAUDE_SKILL_DIR}/comparison.md for detailed feature/pricing comparison
3. **User selects provider** — Ask which service to use (or use $ARGUMENTS if provided)
4. **Check pricing** — Read ${CLAUDE_SKILL_DIR}/pricing.md for cost analysis at the user's expected scale
5. **Follow setup guide** — Read ${CLAUDE_SKILL_DIR}/setup-guide.md for step-by-step implementation, including `proxy.ts` chaining for Next.js 16
6. **Reference examples** — Read ${CLAUDE_SKILL_DIR}/examples.md for real code snippets
7. **Review FAQ** — Read ${CLAUDE_SKILL_DIR}/faq.md for common pitfalls

## Migration

If the user is switching from an existing provider, read ${CLAUDE_SKILL_DIR}/migration.md for migration paths.

## Verification

- `npm run type-check` passes with zero errors
- Switching locale in the UI renders correctly translated content without a full page reload error

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed i18n packages
- Revert `next.config.ts` and `src/middleware.ts` to restore original routing

## Rules

- All changes are **additive-only** — never delete existing working code
- Verify each step with `npm run type-check` before proceeding
- Prefer `src/proxy.ts` for new Next.js 16 setups. If the app is still on Next.js 15 or earlier, keep `src/middleware.ts` until the framework upgrade is complete.
- Use environment variables for all secrets and API keys
- Follow existing project patterns (Server Actions, `requireAuth()`, `checkRateLimit()`)
