# API Approach Comparison

Detailed comparison of five API design approaches for the Next.js 16 SaaS boilerplate. Each criterion is scored 1–5 and accompanied by evidence specific to this stack.

---

## Approaches Compared

| # | Approach | Package | Version |
|---|----------|---------|---------|
| A | REST Route Handlers | Next.js built-in | 16.1.6 |
| B | tRPC | `@trpc/server` | 11.x |
| C | GraphQL Yoga | `graphql-yoga` | 5.x |
| D | Apollo Server | `@apollo/server` | 4.x |
| E | OpenAPI Generation | `@asteasolutions/zod-to-openapi` | 7.x |

---

## Criterion 1: Developer Experience (DX)

How fast can a developer add a new endpoint and trust it works end-to-end?

| Approach | Score | Evidence |
|----------|-------|---------|
| REST | 4/5 | Familiar pattern. Copy `health/route.ts`, add zod schema, done. No new concepts. |
| tRPC | 5/5 | Type inference flows from Prisma → router → client. Autocomplete on the call site. No manual type sync. |
| GraphQL Yoga | 3/5 | Schema-first requires writing SDL and resolvers. More files, more boilerplate per feature. |
| Apollo | 2/5 | Apollo DevTools + Studio integration help production debugging but add setup overhead upfront. |
| OpenAPI | 3/5 | DX improves over time as the spec powers Swagger UI and client SDK generation, but initial setup is verbose. |

**Winner: tRPC** for teams staying in TypeScript. **REST** for simplicity or mixed-language clients.

---

## Criterion 2: Type Safety

How much of the request/response contract is enforced at compile time?

| Approach | Score | Evidence |
|----------|-------|---------|
| REST | 3/5 | Zod validates at runtime. TypeScript types on `NextRequest`/`NextResponse` require manual annotation. No automatic end-to-end inference. |
| tRPC | 5/5 | Input and output types are inferred from the router definition. Client calls are statically typed — type errors surface at compile time, not runtime. |
| GraphQL Yoga | 4/5 | With `graphql-code-generator`, schema types propagate to resolvers and clients. Without codegen, resolver types are manual. |
| Apollo | 4/5 | Same as Yoga with codegen. Apollo Studio adds schema change detection. |
| OpenAPI | 3/5 | `zod-to-openapi` derives spec from zod schemas, so runtime validation is typed. Client types require running a codegen step (e.g., `openapi-typescript`). |

**Winner: tRPC** — zero-config end-to-end type safety. GraphQL with codegen is close.

---

## Criterion 3: Performance

Request throughput, cold start impact, and bundle size considerations.

| Approach | Score | Evidence |
|----------|-------|---------|
| REST | 5/5 | Zero runtime overhead beyond Next.js. No serialization layer. Route handlers compile to lean edge-compatible functions. |
| tRPC | 4/5 | Adds a thin JSON serialization layer (`superjson`). Negligible overhead in practice. `superjson` is ~3 kB gzipped. |
| GraphQL Yoga | 3/5 | Query parsing and validation add ~1–3 ms per request. `graphql` package is ~80 kB gzipped. Not suitable for edge runtime without careful tree-shaking. |
| Apollo | 2/5 | Apollo Server 4 is not edge-compatible. Must run in Node.js runtime (`export const runtime = 'nodejs'`). Larger cold start than Yoga. |
| OpenAPI | 5/5 | Spec generation runs at build time or on first request. No per-request overhead at runtime. |

**Note:** Next.js 16 route handlers run in the Edge Runtime by default unless `export const runtime = 'nodejs'` is set. GraphQL Yoga 5.x supports the Edge Runtime; Apollo Server 4 does not.

**Winner: REST** for maximum performance. tRPC is a close second with negligible overhead.

---

## Criterion 4: Ecosystem & Tooling

Third-party integrations, documentation tooling, client generation, and community support.

| Approach | Score | Evidence |
|----------|-------|---------|
| REST | 4/5 | Universal. Every HTTP client, testing tool, and monitoring service speaks REST. OpenAPI tooling adds documentation. |
| tRPC | 4/5 | Growing fast. Works with TanStack Query, Zustand, React Native. Limited to TypeScript clients. No REST interoperability without an adapter. |
| GraphQL Yoga | 4/5 | GraphQL ecosystem: `graphql-code-generator`, Altair, Insomnia, DataLoader for N+1 prevention. Works with any GraphQL client. |
| Apollo | 5/5 | Largest GraphQL ecosystem. Apollo Studio, Apollo Client DevTools, Federation, Apollo Router, schema registry. |
| OpenAPI | 5/5 | Generates Swagger UI, Redoc, client SDKs in any language via `openapi-generator`, contract testing via Dredd. Industry standard for B2B APIs. |

**Winner: OpenAPI** for B2B external APIs. **Apollo** for GraphQL enterprise scale. **REST** for universal compatibility.

---

## Criterion 5: Integration with This Stack (Prisma + Supabase + Polar)

How cleanly does each approach integrate with the existing boilerplate dependencies?

| Approach | Score | Evidence |
|----------|-------|---------|
| REST | 5/5 | `requireAuth()`, `checkRateLimit()`, and `prisma` are already used in the existing route handlers. Pattern is established. |
| tRPC | 5/5 | tRPC context receives the Supabase server client. `requireAuth()` can be called inside procedures. Prisma types flow directly to the client. |
| GraphQL Yoga | 4/5 | Yoga context can include `prisma` and the Supabase client. Slightly more wiring needed. |
| Apollo | 3/5 | Same as Yoga but Apollo Server 4's `startServerAndCreateNextHandler` pattern is less idiomatic in App Router than Yoga's fetch-based handler. |
| OpenAPI | 4/5 | Works directly on top of REST handlers. Zod schemas (already used for validation) can be annotated with `z.openapi()` calls. |

**Winner: REST and tRPC** tie — both integrate cleanly with zero friction.

---

## Criterion 6: Learning Curve & Onboarding

How quickly can a new developer contribute without specialized knowledge?

| Approach | Score | Evidence |
|----------|-------|---------|
| REST | 5/5 | HTTP + JSON — every developer knows this. Zero onboarding required. |
| tRPC | 4/5 | Requires understanding tRPC's `router`, `procedure`, and `context` concepts. One afternoon to get productive. |
| GraphQL Yoga | 3/5 | Requires GraphQL SDL syntax, resolver pattern, and N+1 awareness. Steeper than REST/tRPC. |
| Apollo | 2/5 | All of the above plus Apollo-specific configuration, Studio setup, and federation concepts if applicable. |
| OpenAPI | 4/5 | Spec-writing has a learning curve, but `zod-to-openapi` hides most of it — you write zod (already familiar), it outputs spec. |

**Winner: REST** for teams with mixed experience. tRPC for TypeScript-native teams.

---

## Criterion 7: Maintenance Overhead

Ongoing cost to keep the API working as the data model evolves.

| Approach | Score | Evidence |
|----------|-------|---------|
| REST | 3/5 | Manual: when Prisma schema changes, route types must be updated manually. Zod schemas drift from DB schema without discipline. |
| tRPC | 5/5 | Prisma → TypeScript → tRPC types are inferred. Changing a Prisma model causes compile errors at affected tRPC procedures automatically. |
| GraphQL Yoga | 3/5 | SDL types and Prisma types are separate. Schema drift is caught only by codegen or tests. |
| Apollo | 3/5 | Apollo Studio schema checks add automated drift detection, but require a paid plan for full features. |
| OpenAPI | 4/5 | `zod-to-openapi` keeps spec in sync with zod schemas. Breaking spec changes can be caught with schema diffing tools. |

**Winner: tRPC** — type safety makes maintenance nearly automatic.

---

## Summary Matrix

| Criterion | REST | tRPC | Yoga | Apollo | OpenAPI |
|-----------|------|------|------|--------|---------|
| Developer Experience | 4 | **5** | 3 | 2 | 3 |
| Type Safety | 3 | **5** | 4 | 4 | 3 |
| Performance | **5** | 4 | 3 | 2 | **5** |
| Ecosystem & Tooling | 4 | 4 | 4 | **5** | **5** |
| Stack Integration | **5** | **5** | 4 | 3 | 4 |
| Learning Curve | **5** | 4 | 3 | 2 | 4 |
| Maintenance | 3 | **5** | 3 | 3 | 4 |
| **Total** | **29** | **32** | **24** | **21** | **28** |

---

## Recommended Decision Path

```
Is client TypeScript-only?
├─ Yes → tRPC (highest score, best DX)
└─ No
    ├─ Need published docs / B2B API? → REST + OpenAPI
    ├─ Need flexible queries from multiple client types? → GraphQL Yoga
    └─ Simple internal external API? → REST
```

Apollo Server is not recommended as the primary choice for new projects on this boilerplate. Choose Yoga if GraphQL is required; consider Apollo only if federation is a concrete near-term requirement.

---

## Version Compatibility Notes

- **tRPC 11.x** requires `@tanstack/react-query` v5. TanStack Query v4 is incompatible.
- **GraphQL Yoga 5.x** is compatible with Next.js 16 App Router and Edge Runtime. Yoga 4.x has breaking changes relative to 5.x.
- **Apollo Server 4** dropped the `apollo-server-micro` integration. Use `@as-integrations/next` or the fetch handler pattern for App Router.
- **OpenAPI 3.1** (vs 3.0) supports JSON Schema 2020-12 draft; `@asteasolutions/zod-to-openapi` 7.x targets 3.1 by default.
- **Next.js 16 Route Handlers**: `params` in dynamic routes are now async (`await params` required). Applies to all approaches.
