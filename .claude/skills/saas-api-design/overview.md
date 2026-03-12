# API Design Overview — Next.js 16 SaaS Boilerplate

This document maps the API design landscape for the SaaS boilerplate and helps you pick the right approach before writing any code.

## CRITICAL BOUNDARY

**Do not modify existing routes.**

The following files must remain untouched at all times:

| File | Route | Purpose |
|------|-------|---------|
| `src/app/api/health/route.ts` | `GET /api/health` | Uptime monitoring, load balancer checks |
| `src/app/api/webhooks/polar/route.ts` | `POST /api/webhooks/polar` | Polar payment event processing |

All new API work goes under `src/app/api/v1/` or a dedicated path that does not overlap with the above.

---

## What the Boilerplate Already Has

Before adding anything, understand the existing surface:

```
src/app/api/
├── health/
│   └── route.ts          ← DO NOT TOUCH
└── webhooks/
    └── polar/
        └── route.ts       ← DO NOT TOUCH

src/actions/               ← Server Actions (the primary mutation layer)
├── auth.ts
├── subscription.ts
└── settings.ts
```

Server Actions (`src/actions/`) handle all mutations from the Next.js dashboard. They are not REST endpoints — they are called directly from React Server Components and Client Components via the `'use server'` directive. **This is the preferred pattern for internal UI mutations.**

Route handlers (`src/app/api/`) are for:
- External consumers (mobile apps, third-party services, CLI tools)
- Webhooks from external services (Polar, Stripe, etc.)
- Public APIs you want to document with OpenAPI
- tRPC or GraphQL endpoints

---

## Decision Flowchart

```
Start: Who calls this API?
│
├─ Only your own Next.js UI?
│   └─ Use Server Actions (already in src/actions/)
│       No new API route needed.
│
├─ External clients (mobile, CLI, third-party)?
│   │
│   ├─ Do you need type-safe end-to-end TypeScript?
│   │   ├─ Yes, and client is also TypeScript → tRPC
│   │   └─ No, or clients are non-TypeScript → REST
│   │
│   ├─ Do you need a flexible query language for complex data?
│   │   ├─ Yes, and you want simple setup → GraphQL Yoga
│   │   └─ Yes, and you need federation/enterprise features → Apollo
│   │
│   └─ Do you need published API documentation?
│       └─ REST + OpenAPI generation
│
└─ Webhooks from external services?
    └─ Route handler under /api/webhooks/[service]/
       (follow the pattern of the existing polar webhook)
```

---

## Approach Summary

### REST Route Handlers (Built-in)

Next.js 16 App Router route handlers are the lowest-friction option. They live in `route.ts` files and export named HTTP method functions.

**Best for:** Simple external APIs, gradual adoption, teams unfamiliar with tRPC/GraphQL.

**Fits this boilerplate:** Directly extends the existing `health` and `webhooks` patterns. Uses the same `NextResponse`, `checkRateLimit`, and `requireAuth` imports already present.

### tRPC 11.x

tRPC generates fully type-safe client/server RPCs from TypeScript types alone — no schema language, no code generation step.

**Best for:** Full-stack TypeScript teams where both the Next.js app and any clients are TypeScript. Eliminates the need to manually keep request/response types in sync.

**Fits this boilerplate:** Excellent match. Prisma generates TypeScript types; tRPC can expose them directly. Supabase auth integrates cleanly into the tRPC context.

### GraphQL Yoga 5.x

GraphQL Yoga is a lightweight, spec-compliant GraphQL server that runs as a Next.js route handler.

**Best for:** APIs that serve multiple client types with varying data needs (web, mobile, third-party). The GraphQL query language lets clients request exactly what they need.

**Fits this boilerplate:** Good match for data-intensive SaaS features. Adds complexity compared to REST/tRPC — only justified when client flexibility is a hard requirement.

### Apollo Server 4

Apollo is the most feature-rich GraphQL server with built-in support for federation, subscriptions, and enterprise caching.

**Best for:** Large teams building a GraphQL-first platform that may federate multiple services in the future.

**Fits this boilerplate:** Overkill for a single-service SaaS at the boilerplate stage. Consider Apollo only when you anticipate needing Apollo Federation.

### OpenAPI 3.1 Generation

OpenAPI tooling (e.g., `@asteasolutions/zod-to-openapi`) generates a machine-readable API spec from your existing zod schemas. The spec can power Swagger UI, client SDK generation, and contract testing.

**Best for:** APIs with external consumers who need documentation, or teams that want to generate client SDKs in non-TypeScript languages.

**Fits this boilerplate:** Additive — works on top of REST route handlers. Does not replace any existing pattern.

---

## Architecture Layers (After Adding an API)

```
Browser / Mobile / External Client
        │
        ▼
Next.js Route Handler  (src/app/api/v1/*)
        │
   ┌────┴────┐
   │ Auth    │  requireAuth() / API key check
   │ Rate    │  checkRateLimit()
   │ Validate│  zod.parse()
   └────┬────┘
        │
        ▼
  Business Logic  (src/actions/ or inline)
        │
        ▼
   Prisma ORM  →  PostgreSQL (Supabase)
```

---

## Versioning Strategy

All new public API routes are versioned from day one:

```
/api/v1/...   ← current stable
/api/v2/...   ← future breaking changes
```

Version in the URL path (`/v1/`) is the recommended strategy for this boilerplate because:
- Easy to route at the CDN/proxy level
- Clients can pin to a version
- Zero ambiguity — no header parsing required

See `examples.md` for versioning implementation details.

---

## Security Defaults

Every new route handler should apply these defaults in order:

1. **Rate limiting** — call `checkRateLimit(identifier, preset)` at the top
2. **Auth** — call `requireAuth()` for protected endpoints, or validate an API key
3. **Input validation** — parse the request body with a zod schema before use
4. **Error shape** — return `{ error: string }` with the correct HTTP status code

These defaults mirror the Server Action pattern already used in `src/actions/`.

---

## File Placement Guide

```
src/app/api/
├── health/route.ts            ← EXISTING — do not touch
├── webhooks/
│   └── polar/route.ts         ← EXISTING — do not touch
└── v1/
    ├── ping/route.ts           ← new: health check for v1 API
    ├── users/
    │   ├── route.ts            ← new: GET /api/v1/users
    │   └── [id]/route.ts       ← new: GET/PATCH/DELETE /api/v1/users/:id
    ├── subscriptions/
    │   └── route.ts            ← new: GET /api/v1/subscriptions
    └── openapi.json/
        └── route.ts            ← new: GET /api/v1/openapi.json (if using OpenAPI)
```

For tRPC:
```
src/
├── server/
│   ├── trpc.ts                 ← tRPC init + context
│   └── routers/
│       ├── index.ts            ← root router
│       ├── users.ts
│       └── subscriptions.ts
└── app/api/
    └── trpc/
        └── [trpc]/
            └── route.ts        ← tRPC HTTP adapter
```

For GraphQL:
```
src/
├── server/
│   └── graphql/
│       ├── schema.ts           ← type definitions
│       └── resolvers.ts        ← resolver map
└── app/api/
    └── graphql/
        └── route.ts            ← Yoga / Apollo handler
```
