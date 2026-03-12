---
description: "Add testing infrastructure to this SaaS boilerplate. Compare Vitest, Jest, Playwright, Cypress, MSW, and Testing Library, then configure unit, integration, and E2E testing for Next.js 16 App Router + Prisma 6 + Supabase."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[vitest|jest|playwright|cypress]"
depends-on: []
modifies: ["package.json", "vitest.config.ts", "playwright.config.ts"]
---

# /saas-testing

This skill adds a complete testing infrastructure to the SaaS boilerplate (Next.js 16 App Router + Prisma 6 + Supabase + Polar + Upstash Redis + shadcn/ui).

## Pre-flight

1. Check for existing test configuration: `Glob("**/{vitest,jest,playwright,cypress}.config.*")` — stop if found, ask the user whether to extend or replace.
2. Check `package.json` for existing test packages (`vitest`, `jest`, `@playwright/test`, `cypress`) to avoid duplicate installs.
3. Confirm Node.js version: `node -v` — Vitest 3.x requires Node 18+, Playwright 1.50+ requires Node 18+.
4. Create a safety branch: `git checkout -b chore/add-testing` before making any changes.
5. Confirm the user's preferred runner from `$ARGUMENTS` or ask: `[vitest|jest]` for unit/integration, `[playwright|cypress]` for E2E.

## Workflow

1. **Read overview** — Read `${CLAUDE_SKILL_DIR}/overview.md` for the testing landscape, decision flowchart, and project state scan checklist.
2. **Compare options** — Read `${CLAUDE_SKILL_DIR}/comparison.md` for detailed tool comparison across 5+ criteria with evidence.
3. **User selects stack** — Confirm unit runner (default: Vitest) and E2E runner (default: Playwright) from `$ARGUMENTS` or prompt. Call out Jest/Cypress when they are a better fit.
4. **Review tooling costs** — Read `${CLAUDE_SKILL_DIR}/tooling-costs.md` for CI runner cost analysis before committing to a cloud test service.
5. **Follow setup guide** — Read `${CLAUDE_SKILL_DIR}/setup-guide.md` for step-by-step installation and configuration.
6. **Reference examples** — Read `${CLAUDE_SKILL_DIR}/examples.md` for production-ready test patterns targeting this boilerplate's Server Actions, Supabase auth, Polar webhooks, and rate limiting.
7. **Review FAQ** — Read `${CLAUDE_SKILL_DIR}/faq.md` for common pitfalls and App Router-specific gotchas.

## Migration

If the user is migrating from an existing test setup, read `${CLAUDE_SKILL_DIR}/migration.md` for Jest→Vitest, Cypress→Playwright, and CRA→App Router migration paths.

## Verification

- `npm run type-check` passes with zero errors after adding config files.
- Unit test runner executes successfully: `npm run test -- --run` (Vitest) or `npx jest --passWithNoTests` (Jest).
- At least one sample test passes (see `${CLAUDE_SKILL_DIR}/examples.md` for starter tests).
- E2E smoke test launches and exits cleanly: `npx playwright test --project=chromium` or `npx cypress run --spec "cypress/e2e/smoke.cy.ts"`.

## Rollback

1. Discard package changes: `git stash` (or `git checkout -- package.json package-lock.json`).
2. Uninstall test packages: `npm uninstall vitest @vitest/coverage-v8 @playwright/test @testing-library/react msw` (adjust for chosen stack).
3. Remove generated config files: `rm -f vitest.config.ts playwright.config.ts src/test/setup.ts`.
4. Delete the safety branch if rolling back entirely: `git checkout main && git branch -D chore/add-testing`.

## Rules

- All changes are **additive-only** — never delete existing working code.
- Verify each step with `npm run type-check` before proceeding to the next.
- Use environment variables for all secrets (`TEST_DATABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`).
- Follow existing project patterns: `@/` import alias, Server Actions with `requireAuth()`, Prisma 6 client singleton.
- Never commit real Supabase keys or Polar webhook secrets in test fixtures.
- Mock external services (Supabase Auth, Polar API, Upstash Redis) in unit and integration tests — only hit real services in E2E.
