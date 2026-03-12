# Frequently Asked Questions

---

## Q: Should I use Server Actions or REST route handlers for my mutations?

**A: Server Actions for internal UI mutations; REST (or tRPC) for external consumers.**

Server Actions (`src/actions/`) are the preferred pattern when mutations are called only from your Next.js app. They are already wired up for auth (`requireAuth()`), rate limiting (`checkRateLimit()`), and cache invalidation (`revalidatePath()`).

Add a REST or tRPC endpoint only when an external client (mobile app, CLI tool, third-party service) needs to call the same mutation.

---

## Q: Will adding a new API route break the existing health check or Polar webhook?

**A: No, as long as you create files under `src/app/api/v1/` and do not touch the existing files.**

The boilerplate boundary is explicit:
- `src/app/api/health/route.ts` — do not modify
- `src/app/api/webhooks/polar/route.ts` — do not modify

New routes under `src/app/api/v1/` or `src/app/api/graphql/` or `src/app/api/trpc/` are fully independent.

---

## Q: Does tRPC replace Server Actions?

**A: No. They serve different purposes and can coexist.**

- Server Actions: React Server Component mutations, called from the Next.js app UI, benefit from streaming and `revalidatePath()`.
- tRPC: typed RPC for external TypeScript clients, or for Client Components that need full type safety without `fetch()`.

Many teams use both: Server Actions for dashboard mutations, tRPC for a public-facing API.

---

## Q: Can I use GraphQL Yoga with the Edge Runtime?

**A: Yes. GraphQL Yoga 5.x is fetch-API based and Edge Runtime compatible.**

Apollo Server 4 is not Edge Runtime compatible. Add `export const runtime = "nodejs"` to the Apollo route handler file, or use Yoga instead.

---

## Q: How do I add a new tRPC procedure for a new feature?

1. Add a new router file to `src/server/routers/` (e.g., `widgets.ts`).
2. Add `protectedProcedure` queries and mutations following the pattern in `examples.md`.
3. Register the new router in `src/server/routers/index.ts`.
4. Run `npm run type-check` — the new procedures will be automatically typed on the client.

---

## Q: My GraphQL or Apollo route is getting a "Module not found" error for `graphql`. How do I fix it?

**A: Add `"graphql"` to `serverExternalPackages` in `next.config.ts`.**

```typescript
const nextConfig: NextConfig = {
  serverExternalPackages: ["@polar-sh/sdk", "graphql"],
};
```

The `graphql` package uses Node.js APIs that Webpack cannot bundle. Marking it as an external package tells Next.js to load it from `node_modules` at runtime instead of bundling it.

---

## Q: How do I test route handlers locally without a browser?

Use `curl` with JSON:

```bash
# GET
curl -s http://localhost:3000/api/v1/ping | jq .

# POST with body
curl -s -X POST http://localhost:3000/api/v1/profiles \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User"}' | jq .

# With auth cookie (copy from browser DevTools)
curl -s http://localhost:3000/api/v1/profiles \
  -H "Cookie: sb-access-token=<token>" | jq .
```

Or use the REST Client VS Code extension with a `.http` file.

---

## Q: Should I version my API from the start?

**A: Yes. Use `/api/v1/` from day one.**

Versioning routes from the start costs almost nothing (one extra path segment) and saves significant migration effort when breaking changes are needed. Retrofitting versioning after your API is in production is painful.

---

## Q: How do I generate TypeScript client types from my OpenAPI spec?

```bash
npm install --save-dev openapi-typescript
npx openapi-typescript http://localhost:3000/api/v1/openapi.json -o src/types/api.d.ts
```

The generated `api.d.ts` file contains fully typed request/response types derived from your OpenAPI spec. Import them in your client code.

---

## Q: What is the right rate limit preset for a public API endpoint?

Use `"api"` (30 requests/minute) as the default for authenticated API endpoints. For public unauthenticated endpoints, use `"default"` (60 requests/minute) or create a custom preset in `src/lib/rate-limit.ts`.

Sensitive operations (password reset, OAuth initiation) should use `"auth"` (10 requests/minute) regardless of whether they are exposed via REST or Server Action.

---

## Q: Can I use tRPC and REST at the same time?

**A: Yes. They do not conflict.**

tRPC lives at `/api/trpc/[trpc]` and REST endpoints live at `/api/v1/`. Both can exist simultaneously. A common pattern: tRPC for your internal Next.js app, REST for external partners who cannot use tRPC.

---

## Q: Do I need to add CORS headers for my API routes?

Only if the API will be called from a different origin (e.g., a separate mobile web app or a third-party frontend).

```typescript
// At the top of your route handler
import { NextResponse } from "next/server";

export async function OPTIONS() {
  return new NextResponse(null, {
    status: 204,
    headers: {
      "Access-Control-Allow-Origin": process.env.ALLOWED_ORIGIN ?? "*",
      "Access-Control-Allow-Methods": "GET, POST, PATCH, DELETE, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type, Authorization",
    },
  });
}
```

If your API is only called from your own Next.js app (same origin), no CORS configuration is needed.
