# /admin

## Overview

This skill adds a production-ready admin surface to the SaaS boilerplate without breaking the existing auth, billing, or dashboard flows.

Last verified: March 12, 2026.

## 2026 Snapshot

- Custom admin is still the best default when the app already uses Next.js 16, App Router, Prisma 6, Supabase Auth, and shadcn/ui.
- `next-admin` is still the fastest Prisma-native route when you want schema-driven CRUD with minimal UI work.
- React Admin released `shadcn-admin-kit` as a separate open-source library (built on the react-admin headless core + shadcn/ui), added a B&W theme (5.6), `<DataTable>` component (5.8), and TanStack Router support (5.14). It is still an API-first SPA rather than a Server Actions-first fit.
- Refine 5 remains the cleanest framework option if you want App Router-friendly routing, headless UI freedom, and Supabase-backed resources.
- AdminJS is still strong for separate Node-based back-office services, especially when auto-generated CRUD matters more than visual consistency.
- External builders such as Retool, ToolJet, and Appsmith are worth comparing when the audience is non-engineers and the admin surface can live outside your main Next.js app.

## Decision Flowchart

```text
Start: What kind of admin surface do you need?
|
|-- Already committed to this stack (Next.js 16 + Prisma 6 + Supabase + shadcn/ui)?
|   `-- Yes -> Custom admin with Server Components + Server Actions
|
|-- Need CRUD generated directly from Prisma models with almost no UI work?
|   `-- Yes -> next-admin
|
|-- Need mature list/show/edit patterns, data providers, and enterprise modules?
|   `-- Yes -> React Admin
|
|-- Need App Router-native routing with headless UI freedom?
|   `-- Yes -> Refine
|
|-- Comfortable running a separate Node admin service?
|   `-- Yes -> AdminJS
|
|-- Need drag-and-drop internal tools for ops or support teams?
|   `-- Yes -> Retool / ToolJet / Appsmith
|
`-- Need analytics cards and charts on top of a custom admin?
    `-- Add shadcn/ui chart components (powered by Recharts) — Tremor npm is now archived (Vercel acquisition Jan 2025)
```

## Recommended Default

Choose custom shadcn/ui admin unless one of these is true:

- You want automatic CRUD from the Prisma schema right now and can accept generic UI.
- You already expose stable REST or GraphQL admin APIs and want a framework on top.
- Your admin users are mostly non-engineers and are happy with a separate internal-tool product.

## Access Control Patterns

### Pattern 1: `ADMIN_EMAILS`

```bash
ADMIN_EMAILS=alice@example.com,bob@example.com
```

- Fastest setup.
- No schema migration.
- Good for tiny teams and short-lived internal tooling.
- Weakest operationally because every admin list change requires an environment update.

### Pattern 2: Role Column in Prisma

```prisma
enum Role {
  USER
  ADMIN
  SUPER_ADMIN
}

model Profile {
  id    String @id
  email String @unique
  role  Role   @default(USER)
}
```

- Recommended production default.
- Works cleanly with Prisma 6, audit logging, and admin UI filters.
- Lets you keep authorization decisions close to the application data model.

### Pattern 3: Supabase Custom Claims

```sql
create or replace function set_admin_claim(user_id uuid)
returns void as $$
  update auth.users
  set raw_app_meta_data = raw_app_meta_data || '{"role": "admin"}'
  where id = user_id;
$$ language sql security definer;
```

- Best when admin status is provisioned outside the app.
- JWT-based checks can avoid an extra Prisma lookup for every request.
- Pair with a shadow role column if you need app-side filtering, reporting, or audit history.

## Project State Scan

Before scaffolding, inspect:

1. `package.json` for Next.js, Prisma, Supabase, and UI library versions.
2. `prisma/schema.prisma` for the current user/profile model and any existing role fields.
3. `src/middleware.ts` for route protection boundaries.
4. `src/lib/supabase/server.ts` or equivalent server-auth helpers.
5. Existing admin code under `src/lib/admin.ts`, `src/actions/admin.ts`, and `src/app/**/admin`.
6. `.env.local` and `.env.example` for admin-related env vars.
7. Git status, if the project is in a git worktree.

## Interactive Setup Flow

### Step 1: Choose the admin approach

```text
1. Custom shadcn/ui admin
2. next-admin
3. React Admin
4. Refine
5. AdminJS
6. External builder (Retool / ToolJet / Appsmith)
```

### Step 2: Choose access control

```text
1. ADMIN_EMAILS
2. Prisma role column
3. Supabase custom claims
```

### Step 3: Choose scope

```text
1. Basic: dashboard + users + subscriptions
2. Standard: basic + audit + settings + exports
3. Full: standard + impersonation, bulk ops, analytics
```

### Step 4: Confirm whether the admin lives inside the Next.js app

- `Yes`: custom, next-admin, React Admin, or Refine.
- `No`: Retool, ToolJet, Appsmith, or a separate AdminJS service.

## Files Typically Modified

### Always

| File | Why |
|------|-----|
| `src/middleware.ts` | Add authenticated protection for `/admin` |
| `.env.local` / `.env.example` | Add admin-related env vars |
| `src/app/(dashboard)/layout.tsx` | Optional conditional admin navigation |

### Custom / next-admin paths

| File | Why |
|------|-----|
| `src/lib/admin.ts` | `isAdmin()`, `requireAdmin()`, `requireSuperAdmin()` |
| `src/actions/admin.ts` | Mutations and server-side data loaders |
| `src/app/(dashboard)/admin/page.tsx` | Overview dashboard |
| `src/app/(dashboard)/admin/users/page.tsx` | User management |
| `src/app/(dashboard)/admin/audit/page.tsx` | Audit log viewer |

### React Admin / Refine paths

| File | Why |
|------|-----|
| `src/app/api/admin/**/route.ts` | Resource endpoints for the data provider |
| `src/components/admin/AdminApp.tsx` | Client-side admin shell |
| `src/components/providers/admin-providers.tsx` | Router, auth, and data-provider wiring |

## Safety Protocol

```bash
# If this project uses git, branch before large admin changes
git checkout -b skill/admin-$(date +%Y%m%d-%H%M%S)

# Verify after scaffolding
npm run type-check
npm run lint
```

## Regression Checklist

- [ ] Non-admin users cannot reach `/admin`.
- [ ] Admin users can reach the dashboard, list pages, and mutation flows.
- [ ] Existing `/dashboard`, `/settings`, and `/billing` routes still work.
- [ ] Audit logging runs on write actions.
- [ ] `npx prisma generate` has been run after any schema change.
- [ ] `npm run type-check` passes.

## Quick Troubleshooting

| Issue | Fix |
|-------|-----|
| Admin can sign in but gets redirected away from `/admin` | Verify the exact email or role being checked |
| Prisma type mismatch after adding roles or audit models | Run `npx prisma generate` and then type-check |
| Middleware blocks too much | Keep middleware for authentication, not database-backed authorization |
| React Admin or Refine pages fail in App Router | Check the client/server boundary and move provider setup into a client component |
