---
description: "TODO: One sentence describing what this skill does. Include the primary service comparison (e.g., 'Compare X, Y, Z using current 2025-2026 pricing') and the target stack (Next.js 16 App Router + Prisma 6 + Supabase)."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[TODO: list accepted argument values, e.g. provider1|provider2|provider3]"
depends-on: ["TODO: list hard dependency skill names, e.g. saas-infra — or leave empty []"]
modifies: ["TODO: list files/directories this skill may modify, e.g. prisma/schema.prisma, src/lib/, .env"]
---

<!--
  FRONTMATTER NOTES:
  - description, allowed-tools, argument-hint: functional — read by Claude Code skill loader
  - depends-on, modifies: informational only — NOT enforced by Claude Code; used for documentation
  - conflicts-with: optional, not in initial schema, reserved for future use
  - depends-on supports "recommended: [skill-name]" notation for soft dependencies
-->

# /saas-[TODO: skill-name]

TODO: 1-2 sentence description of what this skill configures or adds to the boilerplate. State the stack context: Next.js 16 App Router + Prisma 6 + Supabase + shadcn/ui.

## Pre-flight

1. TODO: List prerequisite checks. Example: "Confirm `saas-infra` is applied: check `DATABASE_URL` in `.env.local`."
2. TODO: Add any other setup checks (running services, env vars, existing files to verify).
3. Create a safety branch: `git checkout -b saas-[skill-name]-setup`

## Workflow

1. **Read overview** — Read `${CLAUDE_SKILL_DIR}/overview.md` for the decision tree and recommended defaults.
2. **Compare options** — Read `${CLAUDE_SKILL_DIR}/comparison.md` for up-to-date feature, pricing, and risk tradeoffs.
3. **Select an option** — Ask which provider/approach to use, or infer from `$ARGUMENTS` if the caller already chose.
4. TODO: Add skill-specific workflow steps here. Each step should: read a companion doc, take a concrete action, or ask the user a question.
5. **Apply setup steps** — Read `${CLAUDE_SKILL_DIR}/setup-guide.md` for environment, package, and configuration steps.
6. **Use repo-aligned examples** — Read `${CLAUDE_SKILL_DIR}/examples.md` for Next.js 16 + Prisma 6 + Supabase patterns.
7. **Check migration path if needed** — Read `${CLAUDE_SKILL_DIR}/migration.md` when replacing an existing implementation.
8. **Review FAQ** — Read `${CLAUDE_SKILL_DIR}/faq.md` for edge cases and known gotchas.

## Migration

TODO: Describe when to read migration.md. Example: "If the user is replacing an existing [concern] implementation, read `${CLAUDE_SKILL_DIR}/migration.md` before modifying any production files."

## Verification

TODO: List concrete verification commands and expected outputs. Examples:
- `npm run type-check` passes with zero errors
- `curl localhost:3000/api/[route]` returns expected status code
- TODO: Add skill-specific checks

## Rollback

- `git stash` or `git checkout main` to discard all changes
- `npm uninstall [package-name]` to remove any newly installed packages
- TODO: Add skill-specific rollback steps (e.g., revert schema changes, remove env vars)

## Rules

- All changes are additive-only. Do not remove existing functionality until the new implementation is verified.
- Use environment variables for all secrets, API keys, and configuration values.
- Follow the repo's existing patterns: Server Actions, `requireAuth()`, `checkRateLimit()`, Prisma writes, and route handlers under `src/app/api`.
- Run `npm run type-check` after any implementation changes.
- TODO: Add skill-specific rules and constraints.
