# Migration Guide

How to migrate between API approaches and how to evolve your API over time without breaking existing consumers.

---

## General Migration Principles

1. **Additive first**: Add the new approach alongside the old one. Do not remove old routes until all consumers have migrated.
2. **Version in the URL**: New versions live at `/api/v2/` — the old `/api/v1/` stays alive during transition.
3. **Never break health or webhooks**: `GET /api/health` and `POST /api/webhooks/polar` must not be touched during any migration.

---

## Migrating from Server Actions to REST

Server Actions are the preferred pattern for internal UI mutations. Migrate to REST only when you need to serve external consumers.

### Step 1 — Identify which Server Action to expose

```bash
# Find all Server Actions
grep -r '"use server"' src/actions/ --include="*.ts" -l
```

### Step 2 — Create a parallel REST endpoint

Do not modify the Server Action. Create a new route handler that calls the same underlying Prisma queries.

```
src/actions/settings.ts   ← keep as-is for Next.js UI
src/app/api/v1/profiles/route.ts  ← new REST endpoint for external consumers
```

Both can coexist indefinitely.

### Step 3 — Share validation schemas

Move zod schemas to a shared location so both the Server Action and the route handler validate identically:

```
src/schemas/
└── profile.ts   ← shared zod schema
```

```typescript
// src/schemas/profile.ts
import { z } from "zod";

export const UpdateProfileSchema = z.object({
  name: z.string().min(1).max(100),
  bio: z.string().max(500).optional(),
});
```

Import in both `src/actions/settings.ts` and `src/app/api/v1/profiles/route.ts`.

---

## Migrating from REST to tRPC

Keep REST endpoints running. tRPC is additive — you expose it at `/api/trpc` without removing `/api/v1/`.

### Step 1 — Install tRPC (see setup-guide.md Option B)

### Step 2 — Create tRPC procedures that mirror existing REST routes

For each REST endpoint `GET /api/v1/profiles`, create a tRPC query `profiles.get`.

### Step 3 — Update internal Next.js clients first

Replace `fetch("/api/v1/profiles")` calls in your Next.js app with `trpc.profiles.get.useQuery()`.

### Step 4 — Deprecate REST endpoints after all internal callers migrated

Add deprecation headers (see `examples.md` section 4) and set a sunset date.

### Step 5 — Remove REST endpoints after the sunset date

```bash
rm -rf src/app/api/v1/profiles
```

---

## Migrating from REST to GraphQL

### Step 1 — Install GraphQL Yoga (see setup-guide.md Option C)

### Step 2 — Model REST resources as GraphQL types

| REST Resource | GraphQL Type |
|--------------|-------------|
| `GET /api/v1/profiles` | `Query.me: Profile` |
| `PATCH /api/v1/profiles` | `Mutation.updateProfile` |
| `GET /api/v1/subscriptions` | `Query.subscription: Subscription` |

### Step 3 — Run REST and GraphQL in parallel

Both `src/app/api/v1/` and `src/app/api/graphql/` can coexist.

### Step 4 — Migrate clients incrementally

GraphQL clients can call the same data with `{ me { name } }` while REST clients continue using `/api/v1/profiles`.

---

## API Version Migration (/v1 → /v2)

When you need to make a breaking change:

### Step 1 — Create the v2 directory

```bash
mkdir -p src/app/api/v2
```

Copy the v1 route and apply the breaking change:

```bash
cp -r src/app/api/v1/profiles src/app/api/v2/profiles
# Edit the v2 route with the new shape
```

### Step 2 — Add deprecation headers to v1

```typescript
// src/app/api/v1/profiles/route.ts
response.headers.set("Deprecation", 'version="v1"; sunset="2026-12-31"');
response.headers.set("Link", '</api/v2/profiles>; rel="successor-version"');
```

### Step 3 — Communicate the timeline

- Add a `CHANGELOG.md` entry describing what changed and why.
- Notify API consumers via email or status page.
- Set the sunset date at least 90 days out.

### Step 4 — Remove v1 after sunset

```bash
rm -rf src/app/api/v1/profiles
```

---

## Prisma Schema Changes and API Impact

When you add or rename a field in `prisma/schema.prisma`:

1. Run `npm run db:migrate` to apply the migration.
2. Run `npm run type-check` — TypeScript will surface all broken usages.
3. For REST: update route handlers that select or return the changed field.
4. For tRPC: type inference will catch breakage automatically at compile time.
5. For GraphQL: update SDL type definitions and resolver field mappings.
6. For OpenAPI: update the zod schema with `.openapi()` annotations and regenerate the spec.

---

## Rolling Back an API Change

If a new route or approach causes problems:

```bash
# Revert specific files
git checkout main -- src/app/api/v1/

# Revert next.config.ts if you added serverExternalPackages
git checkout main -- next.config.ts

# Revert package.json and lockfile if you added dependencies
git checkout main -- package.json package-lock.json
npm install
```

Verify rollback:

```bash
npm run type-check
npm run dev
curl http://localhost:3000/api/health   # must still be "ok"
```
