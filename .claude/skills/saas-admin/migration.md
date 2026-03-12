# Admin Panel - Migration Guide

Last verified: March 12, 2026.

## Overview

This guide covers migration paths between admin approaches: upgrading from a simpler solution to a more capable one, or migrating away from a vendor-dependent tool to a custom solution.

---

## Migration 1: Custom (ADMIN_EMAILS) → Custom (Role Column)

The most common upgrade path — moving from env-based admin access to database-driven roles.

### Why Migrate

- Need to add/remove admins without redeploying
- Need tiered access (ADMIN vs SUPER_ADMIN)
- Need to programmatically grant/revoke access

### Step 1: Add Role Enum and Field to Schema

```prisma
// prisma/schema.prisma

enum Role {
  USER
  ADMIN
  SUPER_ADMIN
}

model Profile {
  // existing fields...
  role Role @default(USER)  // ADD THIS
}
```

### Step 2: Run Migration

```bash
npm run db:migrate
# Migration name: add_profile_role
```

### Step 3: Seed Admin Roles from ADMIN_EMAILS

Create a one-time seed script:

```typescript
// scripts/seed-admin-roles.ts
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

async function main() {
  const adminEmails = process.env.ADMIN_EMAILS
    ?.split(",")
    .map((e) => e.trim().toLowerCase()) ?? [];

  if (adminEmails.length === 0) {
    console.log("No ADMIN_EMAILS configured. Nothing to seed.");
    return;
  }

  for (const email of adminEmails) {
    const updated = await prisma.profile.updateMany({
      where: { email: { equals: email, mode: "insensitive" } },
      data: { role: "ADMIN" },
    });
    console.log(`${email}: updated ${updated.count} profile(s)`);
  }
}

main()
  .catch(console.error)
  .finally(() => prisma.$disconnect());
```

```bash
npx tsx scripts/seed-admin-roles.ts
```

### Step 4: Update `src/lib/admin.ts`

```typescript
import { prisma } from "@/lib/prisma";
import { getCurrentUser } from "@/lib/supabase/server";
import { cache } from "react";
import { redirect } from "next/navigation";

export const isAdmin = cache(async (): Promise<boolean> => {
  const user = await getCurrentUser();
  if (!user) return false;

  const profile = await prisma.profile.findUnique({
    where: { id: user.id },
    select: { role: true },
  });

  return profile?.role === "ADMIN" || profile?.role === "SUPER_ADMIN";
});

export async function requireAdmin(): Promise<void> {
  const admin = await isAdmin();
  if (!admin) redirect("/dashboard");
}
```

### Step 5: Remove ADMIN_EMAILS from .env.local (optional)

Once all admin roles are seeded and verified, you may remove `ADMIN_EMAILS` from `.env.local`. Keep it in `.env.sample` with a deprecation note for reference.

### Verification

```bash
npm run type-check
npm run dev
# Log in as admin user — confirm /admin access works
# Log in as regular user — confirm /admin redirects to /dashboard
```

---

## Migration 2: Custom Admin → React Admin

When your team grows and needs mature CRUD screens, a data-provider architecture, or enterprise admin modules that are cheaper to license than rebuild.

### What Gets Preserved

- Database schema (Prisma) — no changes
- Authentication (Supabase Auth) — wrapped in React Admin Auth Provider
- Existing business rules - moved behind Route Handlers or shared server-side functions
- Route protection (`/admin` still protected by `requireAdmin()`)

### What Changes

- Admin UI replaced by React Admin resources and views
- Route Handlers become the compatibility layer between React Admin and Prisma
- Custom tables replaced by React Admin's `<Datagrid>` and `<List>`

### Step 1: Create API Routes for React Admin

React Admin needs REST endpoints. Create route handlers:

```typescript
// src/app/api/admin/users/route.ts
import { NextRequest, NextResponse } from "next/server";
import { requireAdmin } from "@/lib/admin";
import { prisma } from "@/lib/prisma";

export async function GET(req: NextRequest) {
  await requireAdmin();

  const { searchParams } = new URL(req.url);
  const page = Number(searchParams.get("_start") ?? 0);
  const end = Number(searchParams.get("_end") ?? 20);
  const pageSize = end - page;

  const [users, total] = await Promise.all([
    prisma.profile.findMany({ skip: page, take: pageSize, include: { subscription: true } }),
    prisma.profile.count(),
  ]);

  return NextResponse.json(users, {
    headers: { "X-Total-Count": String(total) },
  });
}
```

### Step 2: Install React Admin

```bash
npm install react-admin ra-data-simple-rest
```

### Step 3: Create React Admin App Component

```typescript
// src/components/admin/AdminApp.tsx
"use client";

import { Admin, Resource, ListGuesser } from "react-admin";
import simpleRestProvider from "ra-data-simple-rest";

const dataProvider = simpleRestProvider("/api/admin");

export function AdminApp() {
  return (
    <Admin dataProvider={dataProvider} basename="/admin">
      <Resource name="users" list={ListGuesser} />
    </Admin>
  );
}
```

If visual consistency matters, evaluate the React Admin shadcn admin kit before you theme Material UI yourself.

### Step 4: Mount in Admin Page

```typescript
// src/app/(dashboard)/admin/page.tsx
import { requireAdmin } from "@/lib/admin";
import dynamic from "next/dynamic";

const AdminApp = dynamic(
  () => import("@/components/admin/AdminApp").then((m) => m.AdminApp),
  { ssr: false }
);

export default async function AdminPage() {
  await requireAdmin();
  return <AdminApp />;
}
```

### Step 5: Remove Old Admin Pages

Once React Admin is working, archive old pages before deleting them:

```bash
rm src/app/(dashboard)/admin/users/page.tsx
rm src/app/(dashboard)/admin/settings/page.tsx
# Keep src/app/(dashboard)/admin/page.tsx (now mounts AdminApp)
```

### Rollback Plan

Old admin pages are removed last. Keep them under `_archive/admin/` for 2 sprints:

```bash
mkdir -p src/_archive/admin
cp -r src/app/(dashboard)/admin/users src/_archive/admin/
```

---

## Migration 3: Retool → Custom Admin

When Retool costs exceed budget, vendor lock-in is a concern, or you want the admin to share the same auth, deploy, and audit boundary as the main app.

### Audit Existing Retool Apps

Before migrating, document what each Retool app does:

```
[ ] User list with search and filter
[ ] Subscription management (change plan, cancel)
[ ] Manual refund trigger
[ ] System health metrics
[ ] Audit log viewer
[ ] CSV export of users
```

### Step 1: Export Data Schemas

In Retool, inspect each query to understand what data it fetches. Document:
- Table names
- Filters applied
- Actions triggered (UPDATE, INSERT, DELETE)

### Step 2: Build Equivalent Server Actions

For each Retool query, create a corresponding Server Action in `src/actions/admin.ts`.

Example — Retool query: `SELECT * FROM profiles WHERE created_at > :startDate`:

```typescript
export async function getUsersCreatedAfter(startDate: Date) {
  await requireAdmin();
  return prisma.profile.findMany({
    where: { createdAt: { gte: startDate } },
    include: { subscription: true },
  });
}
```

### Step 3: Build UI Pages

Create shadcn/ui pages for each Retool app screen. Reference `examples.md` for data table and dashboard patterns.

### Step 4: Migrate in Phases

```
Week 1: Read-only views (user list, metrics dashboard)
Week 2: Write operations (subscription management, plan changes)
Week 3: Advanced features (bulk operations, CSV export)
Week 4: Decommission Retool
```

### Step 5: Decommission Retool

```
1. Verify all functionality works in custom admin
2. Run both in parallel for 1 week
3. Revoke Retool database access credentials
4. Cancel Retool subscription
5. Archive Retool app definitions as JSON for reference
```

---

## Migration 4: AdminJS → Refine

When you want App Router-native admin with full Tailwind/shadcn/ui styling, and AdminJS's separate Node server is adding complexity.

### What Gets Preserved

- Prisma schema (both AdminJS and Refine use Prisma)
- Business logic (move from AdminJS actions to Server Actions or API routes)
- Authentication (add Refine Auth Provider wrapping existing Supabase Auth)

### Step 1: Install Refine

```bash
npm install @refinedev/core @refinedev/nextjs-router @refinedev/supabase
```

### Step 2: Map AdminJS Resources to Refine Resources

AdminJS:
```javascript
const adminJs = new AdminJS({
  resources: [
    { resource: prisma.profile, options: { ... } },
    { resource: prisma.subscription, options: { ... } },
  ],
});
```

Refine equivalent:
```typescript
<Refine
  resources={[
    { name: "users", list: "/admin/users", show: "/admin/users/:id" },
    { name: "subscriptions", list: "/admin/subscriptions" },
  ]}
/>
```

### Step 3: Replace AdminJS Custom Actions with Server Actions

AdminJS custom action:
```javascript
// AdminJS action handler
handler: async (request, response, context) => {
  await adminContext.record.update({ status: "suspended" });
}
```

Refine + Server Action:
```typescript
// src/actions/admin.ts
export async function suspendUser(userId: string) {
  await requireAdmin();
  await prisma.profile.update({ where: { id: userId }, data: { status: "suspended" } });
  revalidatePath("/admin/users");
}
```

### Step 4: Shut Down AdminJS Server

Once Refine admin is fully functional:

```bash
# Remove AdminJS packages
npm uninstall adminjs @adminjs/prisma @adminjs/express

# Remove AdminJS server file
rm src/server.js  # or wherever AdminJS was mounted

# Update package.json scripts
# Remove: "admin": "node src/server.js"
```

---

## General Migration Principles

### Always migrate in phases

```
Phase 1: Build new admin alongside old (read-only views)
Phase 2: Build write operations in new admin
Phase 3: Run parallel for 1 week — verify parity
Phase 4: Redirect traffic to new admin
Phase 5: Remove old admin code
```

### Preserve audit trail continuity

If migrating audit log storage, run a one-time migration to move old audit records into the new schema:

```typescript
// scripts/migrate-audit-logs.ts
// Fetch from old source → insert into new AuditLog table
```

### Test access control after every migration

```bash
# Automated check script
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/admin \
  -H "Cookie: <non-admin-session>"
# Expected: 307 (redirect to /dashboard)
```
