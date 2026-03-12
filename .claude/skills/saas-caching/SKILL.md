---
description: "Add caching strategies to this SaaS boilerplate. Compare Upstash Redis, Vercel KV (deprecated → Upstash), Dragonfly, Next.js ISR/PPR, and CDN caching, then configure cache-aside, stale-while-revalidate, and invalidation patterns for Next.js 16 App Router + Prisma 6."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[redis|dragonfly|isr|ppr|cdn|all]"
depends-on: recommended: ["saas-infra"]
modifies: [".env", "next.config.ts", "src/lib/cache/"]
---

# /saas-caching

This skill adds production-grade caching to the Next.js 16 App Router + Prisma 6 + Supabase SaaS boilerplate. It covers Redis cache-aside, Next.js built-in Data Cache / Full Route Cache, ISR, PPR (Partial Prerendering), and CDN strategies.

> **Pre-flight note**: Only Redis-based paths (Upstash, Dragonfly) require external service credentials. ISR, PPR, and CDN caching are framework-native and work without any new service.

## Pre-flight

1. Verify `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` are set if you want Redis caching (the boilerplate already uses Upstash for rate limiting — the same instance can serve caching).
2. Check whether `src/lib/cache/` exists: its presence is the signal used by `saas-status` to distinguish "Redis for general caching" from "Redis for rate limiting only".
3. Create a safety branch: `git checkout -b saas-caching-setup`

## Workflow

1. **Read overview** — Read `${CLAUDE_SKILL_DIR}/overview.md` for the caching landscape and decision flowchart
2. **Compare options** — Read `${CLAUDE_SKILL_DIR}/comparison.md` for detailed feature/pricing comparison across 5+ criteria
3. **Select strategy** — Choose from `$ARGUMENTS` or ask: `redis`, `dragonfly`, `isr`, `ppr`, `cdn`, or `all`
4. **Check pricing** — Read `${CLAUDE_SKILL_DIR}/pricing.md` for cost analysis at your expected scale
5. **Follow setup guide** — Read `${CLAUDE_SKILL_DIR}/setup-guide.md` for step-by-step implementation
6. **Reference examples** — Read `${CLAUDE_SKILL_DIR}/examples.md` for copy-paste code patterns
7. **Review FAQ** — Read `${CLAUDE_SKILL_DIR}/faq.md` for common pitfalls
8. **Migration** — If switching from an existing cache layer, read `${CLAUDE_SKILL_DIR}/migration.md`

## Verification

- `npm run type-check` passes with zero errors
- Cache hit confirmed: add a `console.log('cache HIT')` inside a cached function, hit the route twice, and verify the log appears only once per revalidation window
- For Redis-backed caching: `redis-cli KEYS "cache:*"` (or Upstash dashboard) shows populated keys after first request

## Rollback

- `git stash` or `git checkout main` to discard all changes
- Remove any newly installed packages: `npm uninstall @upstash/redis` (only if rate-limit does not also use it)
- Delete `src/lib/cache/` if created
- Revert `next.config.ts` changes (remove `cacheComponents: true` if added)
- Remove `CACHE_*` env vars from `.env`

## Migration

If upgrading from `unstable_cache` (Next.js 14/15) to `use cache` (Next.js 16), read `${CLAUDE_SKILL_DIR}/migration.md` for a step-by-step guide.

## Rules

- All changes are **additive-only** — never delete existing working code
- Cache utilities MUST live in `src/lib/cache/` — this path is the detection marker used by `saas-status`
- Never cache sensitive user data (PII, payment details) in a shared Redis store without encryption
- Use `revalidateTag` / `revalidatePath` after every Prisma write that affects cached data
- Verify each step with `npm run type-check` before proceeding
- Use environment variables for all Redis credentials
- Follow existing project patterns: Server Actions, `requireAuth()`, `checkRateLimit()`, `@/` imports
- ISR and PPR paths do not require any new service — implement them first for zero-cost wins
- For Redis caching, the existing Upstash instance (used for rate limiting) can be reused — just add a `cache:` key prefix
