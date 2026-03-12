# Admin Panel - Step-by-Step Setup Guide (Custom Approach)

Last verified: March 12, 2026.

## Prerequisites

- Boilerplate running locally (`npm run dev`)
- `.env.local` exists with Supabase and DB credentials
- Prisma client is generated (`npx prisma generate`)
- `npm run type-check` passes before you start

---

## Step 1: Safety Branch

```bash
# Skip this if the project is not in git
git checkout -b skill/admin-$(date +%Y%m%d-%H%M%S)
```

---

## Step 2: Configure Admin Access

### Option A: ADMIN_EMAILS (Fastest)

Add to `.env.local`:

```bash
# Admin access — comma-separated list of admin emails
ADMIN_EMAILS=alice@example.com,bob@example.com
```

Add to `.env.sample`:

```bash
# =============================================================================
# ADMIN
# =============================================================================
# Comma-separated list of admin email addresses
# Example: admin@company.com,ops@company.com
ADMIN_EMAILS=
```

### Option B: Role Column (Recommended for production)

Add the `role` field to your Prisma schema:

```prisma
// prisma/schema.prisma

enum Role {
  USER
  ADMIN
  SUPER_ADMIN
}

model Profile {
  id        String   @id
  email     String   @unique
  name      String?
  role      Role     @default(USER)   // ADD THIS LINE
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  // ...existing fields
  subscription Subscription?
}
```

Run migration:

```bash
npm run db:migrate
# Enter migration name: add_profile_role
```

---

## Step 3: Create Admin Utilities

Create `src/lib/admin.ts`:

```typescript
import { cache } from "react";
import { prisma } from "@/lib/prisma";
import { getCurrentUser } from "@/lib/supabase/server";
import { redirect } from "next/navigation";

const parseAdminEmails = () =>
  (process.env.ADMIN_EMAILS ?? "")
    .split(",")
    .map((value) => value.trim().toLowerCase())
    .filter(Boolean);

export const isAdmin = cache(async () => {
  const user = await getCurrentUser();
  if (!user?.email) return false;

  if (parseAdminEmails().includes(user.email.toLowerCase())) {
    return true;
  }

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

export async function getAdminUser() {
  const user = await getCurrentUser();
  if (!user) redirect("/sign-in");
  await requireAdmin();
  return user;
}
```

---

## Step 4: Update Middleware

Open `src/middleware.ts` and add `/admin` to PROTECTED_ROUTES:

```typescript
// BEFORE
const PROTECTED_ROUTES = ["/dashboard", "/settings", "/billing"];

// AFTER
const PROTECTED_ROUTES = ["/dashboard", "/settings", "/billing", "/admin"];
```

Verify the change is minimal:

```bash
git diff -- src/middleware.ts
# Should only show the PROTECTED_ROUTES change
```

---

## Step 5: Create Admin Server Actions

Create `src/actions/admin.ts`:

```typescript
"use server";

import { prisma } from "@/lib/prisma";
import { auditLog } from "@/lib/audit";
import { getAdminUser, requireAdmin } from "@/lib/admin";
import { checkRateLimit } from "@/lib/rate-limit";
import { revalidatePath } from "next/cache";
import { z } from "zod";

const ListUsersSchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  pageSize: z.coerce.number().int().min(1).max(100).default(20),
});

export async function getUsers(input: unknown) {
  await requireAdmin();
  const { page, pageSize } = ListUsersSchema.parse(input);

  const [users, total] = await Promise.all([
    prisma.profile.findMany({
      skip: (page - 1) * pageSize,
      take: pageSize,
      orderBy: { createdAt: "desc" },
      include: { subscription: true },
    }),
    prisma.profile.count(),
  ]);

  return {
    users,
    total,
    page,
    pageSize,
    totalPages: Math.ceil(total / pageSize),
  };
}

export async function getSystemStats() {
  await requireAdmin();

  const [totalUsers, activeSubscriptions] = await Promise.all([
    prisma.profile.count(),
    prisma.subscription.count({ where: { status: "active" } }),
  ]);

  return { totalUsers, activeSubscriptions };
}

const SuspendUserSchema = z.object({
  userId: z.string().uuid(),
});

export async function suspendUser(input: unknown) {
  const admin = await getAdminUser();
  await checkRateLimit(admin.id, "admin-mutations");

  const { userId } = SuspendUserSchema.parse(input);

  await prisma.profile.update({
    where: { id: userId },
    data: { status: "suspended" },
  });

  await auditLog("user.suspended", admin.id, { targetUserId: userId });
  revalidatePath("/admin/users");
}
```

---

## Step 6: Create Admin Pages

### Admin Layout (optional — for admin-specific sidebar)

Create `src/app/(dashboard)/admin/layout.tsx`:

```typescript
import { requireAdmin } from "@/lib/admin";
import Link from "next/link";

export default async function AdminLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  await requireAdmin();

  return (
    <div className="flex min-h-screen">
      <aside className="w-56 border-r px-4 py-6 space-y-1">
        <p className="text-xs font-semibold text-muted-foreground uppercase tracking-wider mb-4">
          관리자
        </p>
        <nav className="space-y-1">
          <AdminNavLink href="/admin">대시보드</AdminNavLink>
          <AdminNavLink href="/admin/users">사용자</AdminNavLink>
          <AdminNavLink href="/admin/settings">설정</AdminNavLink>
        </nav>
      </aside>
      <main className="flex-1 p-6">{children}</main>
    </div>
  );
}

function AdminNavLink({
  href,
  children,
}: {
  href: string;
  children: React.ReactNode;
}) {
  return (
    <Link
      href={href}
      className="block rounded-md px-3 py-2 text-sm font-medium hover:bg-accent hover:text-accent-foreground transition-colors"
    >
      {children}
    </Link>
  );
}
```

### Admin Dashboard

Create `src/app/(dashboard)/admin/page.tsx`:

```typescript
import { requireAdmin } from "@/lib/admin";
import { getSystemStats } from "@/actions/admin";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export default async function AdminPage() {
  await requireAdmin();
  const stats = await getSystemStats();

  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-bold">Admin dashboard</h1>
      <div className="grid gap-4 md:grid-cols-2">
        <Card>
          <CardHeader>
            <CardTitle className="text-sm font-medium">Total users</CardTitle>
          </CardHeader>
          <CardContent>
            <p className="text-3xl font-bold">{stats.totalUsers}</p>
          </CardContent>
        </Card>
        <Card>
          <CardHeader>
            <CardTitle className="text-sm font-medium">Active subscriptions</CardTitle>
          </CardHeader>
          <CardContent>
            <p className="text-3xl font-bold">{stats.activeSubscriptions}</p>
          </CardContent>
        </Card>
      </div>
    </div>
  );
}
```

### User List Page

Create `src/app/(dashboard)/admin/users/page.tsx`:

```typescript
import { requireAdmin } from "@/lib/admin";
import { getUsers } from "@/actions/admin";
import Link from "next/link";
import {
  Table, TableBody, TableCell, TableHead, TableHeader, TableRow,
} from "@/components/ui/table";
import { Badge } from "@/components/ui/badge";

export default async function AdminUsersPage({
  searchParams,
}: {
  searchParams: Promise<{ page?: string }>;
}) {
  await requireAdmin();
  const { page = "1" } = await searchParams;
  const currentPage = Number(page);
  const { users, total, totalPages } = await getUsers({ page: currentPage });

  return (
    <div className="space-y-6">
      <div>
        <h1 className="text-2xl font-bold">Users</h1>
        <p className="text-muted-foreground">{total.toLocaleString()} accounts</p>
      </div>
      <div className="rounded-md border">
        <Table>
          <TableHeader>
            <TableRow>
              <TableHead>Email</TableHead>
              <TableHead>Name</TableHead>
              <TableHead>Plan</TableHead>
              <TableHead>Created</TableHead>
              <TableHead className="text-right">Open</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            {users.map((user) => (
              <TableRow key={user.id}>
                <TableCell>{user.email}</TableCell>
                <TableCell>{user.name ?? "—"}</TableCell>
                <TableCell>
                  {user.subscription ? (
                    <Badge>{user.subscription.planId}</Badge>
                  ) : (
                    <span className="text-muted-foreground">Free</span>
                  )}
                </TableCell>
                <TableCell>
                  {new Date(user.createdAt).toLocaleDateString()}
                </TableCell>
                <TableCell className="text-right">
                  <Link href={`/admin/users/${user.id}`} className="text-sm underline underline-offset-4">
                    View
                  </Link>
                </TableCell>
              </TableRow>
            ))}
          </TableBody>
        </Table>
      </div>
      <p className="text-sm text-muted-foreground">Page {currentPage}/{totalPages}</p>
    </div>
  );
}
```

---

## Step 7: Optional — Add Admin Link to Dashboard Navigation

If your `src/app/(dashboard)/layout.tsx` has a sidebar navigation, add a conditional admin link:

```typescript
import { isAdmin } from "@/lib/admin";

// Inside the layout component:
const adminAccess = await isAdmin();

// In JSX:
{adminAccess && (
  <Link href="/admin" className="...">
    관리자
  </Link>
)}
```

---

## Step 8: Verify

```bash
# 1. Type check
npm run type-check

# 2. Lint
npm run lint

# 3. Regenerate Prisma Client if you changed schema
npx prisma generate

# 4. Start dev server
npm run dev

# 5. Test access
# Visit http://localhost:3000/admin (as admin user) — should work
# Visit http://localhost:3000/admin (as regular user) — should redirect to /dashboard
```

---

## Troubleshooting

### Admin page shows blank / redirects to /dashboard

**Cause**: `ADMIN_EMAILS` value does not match your login email exactly.

```bash
# Check the value
echo $ADMIN_EMAILS

# Verify exact email in Supabase auth
```

**Fix**: Ensure email in `.env.local` matches the Supabase auth email (case-insensitive comparison is built into the utility).

---

### ADMIN_EMAILS environment variable not loaded

**Cause**: `.env.local` not restarted after editing.

**Fix**: Stop dev server, restart with `npm run dev`.

---

### TypeScript error: `Property 'subscription' does not exist`

**Cause**: Prisma client not regenerated after schema change.

**Fix**:
```bash
npx prisma generate
```

---

### Middleware regression: existing routes broken

**Cause**: Unintended changes to `src/middleware.ts` beyond authentication boundaries.

**Fix**:
Re-apply only the `/admin` protection change and keep role checks in server code.

---

### Role column migration fails

**Cause**: Existing data conflicts with `NOT NULL` constraint.

**Fix**: Use `@default(USER)` on the role field (already in the schema above) — this sets a default for existing rows.

---

### `requireAdmin()` called in middleware causes DB timeout

**Cause**: Edge runtime (middleware) has limited execution time and cannot run Prisma.

**Fix**: Never call `requireAdmin()` in `src/middleware.ts`. Call it only in Server Components, Server Actions, and Route Handlers.
