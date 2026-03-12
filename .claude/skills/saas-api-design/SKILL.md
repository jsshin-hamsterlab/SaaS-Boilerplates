---
description: "Add API design patterns to this SaaS boilerplate. Compare REST route handlers, tRPC, GraphQL Yoga, Apollo Server, and OpenAPI generation, then configure type-safe APIs for Next.js 16 App Router + Prisma 6 + Supabase."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[rest|trpc|graphql-yoga|apollo|openapi]"
depends-on: []
modifies: ["src/app/api/", "next.config.ts"]
---

# saas-api-design Skill

Add production-ready API design patterns to the SaaS boilerplate. Choose from REST route handlers, tRPC, GraphQL Yoga, Apollo Server, or OpenAPI generation.

## Pre-flight

Before making any changes:

1. Verify existing API routes are intact and must not be modified:
   - `src/app/api/health/route.ts` — GET /api/health
   - `src/app/api/webhooks/polar/route.ts` — POST /api/webhooks/polar

2. Check current `next.config.ts` for `serverExternalPackages` before adding new entries.

3. Create a safety branch:
   ```bash
   git checkout -b feat/api-design-$(date +%Y%m%d)
   ```

4. Confirm the chosen approach by running:
   ```bash
   npm run type-check
   ```
   Zero errors required before proceeding.

## Usage

```
/saas-api-design [rest|trpc|graphql-yoga|apollo|openapi]
```

### Argument Meanings

| Argument | What It Does |
|----------|-------------|
| `rest` | Adds typed REST route handlers under `/api/v1/` with zod validation and standardized error responses |
| `trpc` | Installs tRPC 11.x, creates router with Prisma context and Supabase auth |
| `graphql-yoga` | Installs GraphQL Yoga 5.x, creates schema-first API with Prisma resolvers |
| `apollo` | Installs Apollo Server 4, creates code-first GraphQL API |
| `openapi` | Adds OpenAPI 3.1 spec generation from existing route handlers |

## Workflow

1. **Read overview** — Read `${CLAUDE_SKILL_DIR}/overview.md` for the API design landscape and decision flowchart
2. **Compare options** — Read `${CLAUDE_SKILL_DIR}/comparison.md` for detailed feature comparison across REST, tRPC, GraphQL Yoga, Apollo, and OpenAPI
3. **Select approach** — Choose from `$ARGUMENTS`: `rest`, `trpc`, `graphql-yoga`, `apollo`, or `openapi`
4. **Review tooling costs** — Read `${CLAUDE_SKILL_DIR}/tooling-costs.md` for cost analysis at your expected scale
5. **Follow setup guide** — Read `${CLAUDE_SKILL_DIR}/setup-guide.md` for step-by-step installation and configuration
6. **Reference examples** — Read `${CLAUDE_SKILL_DIR}/examples.md` for copy-paste route handler patterns
7. **Review FAQ** — Read `${CLAUDE_SKILL_DIR}/faq.md` for common pitfalls and App Router-specific gotchas
8. **Migration** — If switching API patterns, read `${CLAUDE_SKILL_DIR}/migration.md`

## Execution Steps

### Step 1 — Read existing code
```bash
# Understand current API surface
cat src/app/api/health/route.ts
cat src/app/api/webhooks/polar/route.ts
cat src/lib/rate-limit.ts
cat src/lib/supabase/server.ts
```

### Step 2 — Install dependencies (approach-specific)

**REST** — no new dependencies (uses Next.js built-ins + existing zod)

**tRPC**:
```bash
npm install @trpc/server@^11 @trpc/client@^11 @trpc/react-query@^11 @tanstack/react-query@^5 superjson
```

**GraphQL Yoga**:
```bash
npm install graphql-yoga graphql
```

**Apollo**:
```bash
npm install @apollo/server @apollo/server/standalone graphql
```

**OpenAPI**:
```bash
npm install zod-to-openapi @asteasolutions/zod-to-openapi
```

### Step 3 — Create parallel route files under `/api/v1/`

All new routes go under `src/app/api/v1/`. Do not create files in `src/app/api/health/` or `src/app/api/webhooks/`.

### Step 4 — Run type-check and verify endpoints

```bash
npm run type-check
npm run dev &
curl http://localhost:3000/api/v1/ping
```

## Verification

After implementation, confirm:

```bash
# Type safety
npm run type-check
# Expected: 0 errors

# Endpoint responds
curl -s http://localhost:3000/api/v1/ping | jq .
# Expected: {"status":"ok","version":"1"}

# Existing routes unchanged
curl -s http://localhost:3000/api/health | jq .status
# Expected: "ok"
```

## Rollback

If something goes wrong:
```bash
# Revert all changes
git checkout main
git branch -D feat/api-design-$(date +%Y%m%d)
```

To revert only `next.config.ts`:
```bash
git checkout main -- next.config.ts
```

## Migration Notes

- When moving from REST to tRPC: keep REST endpoints alive during transition; tRPC is additive
- When adding GraphQL: `serverExternalPackages` in `next.config.ts` must include `graphql`
- When adding OpenAPI: generated spec lives at `/api/v1/openapi.json` — add this path to `CORS_ALLOWED_ORIGINS` if exposing publicly

## Rules

1. Never modify `src/app/api/health/route.ts` or `src/app/api/webhooks/polar/route.ts`
2. All new API routes live under `src/app/api/v1/`
3. Every route handler must call `checkRateLimit()` with an appropriate preset
4. Use `@/` import alias throughout — no relative `../` imports that cross directory boundaries
5. Auth-protected endpoints must call `requireAuth()` before any business logic
6. Error responses follow the shape `{ error: string }` with correct HTTP status codes
7. All request bodies validated with zod before use
8. Add new packages to `serverExternalPackages` in `next.config.ts` if they use Node.js-only APIs
