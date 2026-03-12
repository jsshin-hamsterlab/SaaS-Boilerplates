---
description: "Harden security for this SaaS boilerplate. Configure CSP, CORS, OWASP protections, auth hardening, dependency auditing, and Supabase RLS — layered on top of the existing Upstash rate limiting baseline."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[csp|cors|owasp|rls|audit|arcjet]"
depends-on: []
modifies: ["src/middleware.ts", "next.config.ts", ".env"]
---

# /saas-security

This skill hardens security for the SaaS boilerplate (Next.js 16 + Prisma 6 + Supabase + Upstash Redis + Polar + shadcn/ui). It layers on top of the **existing Upstash rate limiting baseline** — it does not replace it.

## Pre-flight

1. **Check existing middleware** — Read `src/middleware.ts` and `next.config.ts` to understand current headers and session handling. Note: `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, and `Permissions-Policy` are already set.
2. **Check existing rate limiter** — Read `src/lib/rate-limit.ts`. The Upstash Sliding Window limiter with presets (`auth:10/min`, `default:60/min`, `api:30/min`, `subscription:3/min`, `webhook:60/min`) is the baseline. This skill adds Arcjet on top for bot detection and DDoS mitigation — do not replace `checkRateLimit()`.
3. **Compose, don't replace** — All changes must be additive. Never delete existing working code.
4. **Create a safety branch** — Run `git checkout -b saas-security-hardening` before making any changes.

## Workflow

1. **Read overview** — Read `${CLAUDE_SKILL_DIR}/overview.md` for the security landscape, decision flowchart, and what's already covered vs. what this skill adds.
2. **Compare tools** — Read `${CLAUDE_SKILL_DIR}/comparison.md` for detailed comparison of CSP tools, vulnerability scanners, and Arcjet vs. baseline rate limiting.
3. **User selects scope** — Ask which area(s) to harden (or use `$ARGUMENTS` if provided): `csp`, `cors`, `owasp`, `rls`, `audit`, `arcjet`. Multiple can be selected.
4. **Check costs** — Read `${CLAUDE_SKILL_DIR}/tooling-costs.md` for free-tier limits and pricing at expected scale before installing paid tools.
5. **Follow setup guide** — Read `${CLAUDE_SKILL_DIR}/setup-guide.md` for numbered, provider-specific implementation steps.
6. **Reference examples** — Read `${CLAUDE_SKILL_DIR}/examples.md` for real code snippets matching this project's patterns.
7. **Review FAQ** — Read `${CLAUDE_SKILL_DIR}/faq.md` for common pitfalls and gotchas specific to this stack.

## Migration

If moving between security tools or tightening an existing CSP/CORS configuration, read `${CLAUDE_SKILL_DIR}/migration.md` for incremental migration paths.

## Verification

After each hardening step, verify:

```bash
# Type-check — must pass with zero errors
npm run type-check

# Confirm security headers are present on responses
curl -I http://localhost:3000 | grep -E "(content-security-policy|x-frame-options|x-content-type-options|strict-transport-security)"

# Confirm CSP is active (should appear in the header output above)
curl -s -I http://localhost:3000 | grep -i "content-security-policy"

# Audit dependencies for known vulnerabilities
npm audit --audit-level=high
```

## Rollback

If middleware changes break auth or session handling:

```bash
git diff src/middleware.ts    # Review what changed
git checkout src/middleware.ts  # Revert middleware only
git checkout next.config.ts     # Revert headers only
```

## Migration from Other Setups

See `${CLAUDE_SKILL_DIR}/migration.md` for:
- Migrating from `helmet` (Express) to Next.js native headers
- Tightening an existing `report-only` CSP to enforcing mode
- Replacing manual CORS logic with structured middleware
- Adding Arcjet without removing Upstash

## Rules

- All changes are **additive-only** — never delete existing working code
- The Upstash rate limiter (`checkRateLimit()`) is the baseline — Arcjet layers on top, not as a replacement
- Verify each step with `npm run type-check` before proceeding
- Use environment variables for all API keys and secrets
- Follow existing project patterns: App Router, Server Actions, `requireAuth()`, `checkRateLimit()`, `@/` imports, `{ error: string }` returns
- Do not introduce new abstractions for single-use logic
- CSP changes must be tested with the actual dev server — nonces require dynamic header generation
- Supabase RLS policies must be tested with both authenticated and unauthenticated Supabase clients
