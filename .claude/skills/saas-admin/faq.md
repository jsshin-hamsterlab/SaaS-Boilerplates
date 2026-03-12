# Admin Panel - Frequently Asked Questions

Last verified: March 12, 2026.

## Access Control

### Q: What is the simplest way to restrict `/admin` to only specific users?

**A**: Use the `ADMIN_EMAILS` environment variable pattern. Add to `.env.local`:

```bash
ADMIN_EMAILS=alice@example.com,bob@example.com
```

Then in `src/lib/admin.ts`:

```typescript
export const isAdmin = cache(async (): Promise<boolean> => {
  const user = await getCurrentUser();
  if (!user?.email) return false;

  const adminEmails = process.env.ADMIN_EMAILS
    ?.split(",")
    .map((e) => e.trim().toLowerCase()) ?? [];

  return adminEmails.includes(user.email.toLowerCase());
});
```

This requires no schema changes. The downside is operational: every admin list change requires an environment update or redeploy.

---

### Q: How do I add admin access without redeploying every time?

**A**: Use a Role column in the Profile model:

```prisma
enum Role { USER ADMIN SUPER_ADMIN }

model Profile {
  role Role @default(USER)
}
```

Then update `isAdmin()` to query the role:

```typescript
const profile = await prisma.profile.findUnique({
  where: { id: user.id },
  select: { role: true },
});
return profile?.role === "ADMIN" || profile?.role === "SUPER_ADMIN";
```

To grant admin access without UI, use Prisma Studio:

```bash
npm run db:studio
# Open Profile table → set role to ADMIN for target user
```

Or via a one-time script:

```bash
npx tsx scripts/grant-admin.ts alice@example.com
```

---

### Q: Should I check admin access in middleware or in each page?

**A**: Check in each page/Server Action, not in middleware.

**Reason**: Middleware is the wrong place for database-backed role checks. Use middleware to verify that a request is authenticated and keep admin authorization inside Server Components, Server Actions, or Route Handlers where Prisma and Supabase helpers are already available.

The recommended pattern:

```typescript
// src/middleware.ts — only handles session refresh + route protection
// ✅ Checks: is the user authenticated at all?
// ❌ Does NOT check: is this user an admin?

// src/app/(dashboard)/admin/page.tsx — admin-specific check
export default async function AdminPage() {
  await requireAdmin(); // ← admin check here, at page level
  // ...
}
```

---

### Q: When should I choose `next-admin` instead of React Admin or Refine?

**A**: Choose `next-admin` when your admin is mostly CRUD over Prisma models and you want the fastest path to a working back office.

Use React Admin instead when:

- you already have REST or GraphQL admin APIs
- you want a mature data-provider ecosystem
- Enterprise modules such as RBAC or audit views matter

Use Refine instead when:

- you want App Router-friendly architecture
- you want to keep shadcn/ui
- you prefer headless building blocks over a full batteries-included framework

---

### Q: How do I create a SUPER_ADMIN role that can manage other admins?

**A**: Add the SUPER_ADMIN value to your Role enum and create a separate check:

```typescript
export const isSuperAdmin = cache(async (): Promise<boolean> => {
  const user = await getCurrentUser();
  if (!user) return false;

  const profile = await prisma.profile.findUnique({
    where: { id: user.id },
    select: { role: true },
  });

  return profile?.role === "SUPER_ADMIN";
});

export async function requireSuperAdmin(): Promise<void> {
  const superAdmin = await isSuperAdmin();
  if (!superAdmin) redirect("/admin"); // redirect to regular admin, not dashboard
}
```

Use `requireSuperAdmin()` on pages that manage admin users:

```typescript
// src/app/(dashboard)/admin/admins/page.tsx
export default async function ManageAdminsPage() {
  await requireSuperAdmin();
  // Only SUPER_ADMIN can reach this page
}
```

---

## Audit Logging

### Q: What should I log in the audit trail?

**A**: Log every admin mutation (write operation). Read operations are generally not worth logging unless you have compliance requirements.

Recommended events to log:

| Event | Details to Capture |
|-------|------------------|
| `user.deleted` | targetUserId, reason |
| `user.suspended` | targetUserId, reason |
| `subscription.updated` | targetUserId, old plan, new plan |
| `subscription.canceled` | targetUserId, reason |
| `admin.granted` | targetUserId |
| `admin.revoked` | targetUserId |
| `settings.updated` | changed keys (not values for sensitive fields) |
| `refund.issued` | targetUserId, amount, orderId |

```typescript
await auditLog("subscription.updated", admin.id, {
  targetUserId: userId,
  fromPlan: oldPlan,
  toPlan: newPlan,
});
```

---

### Q: How do I view audit logs in the admin panel?

**A**: Create an audit log viewer page that queries the AuditLog table:

```typescript
// src/app/(dashboard)/admin/audit/page.tsx
import { requireAdmin } from "@/lib/admin";
import { getAuditLogs } from "@/lib/audit";
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from "@/components/ui/table";

export default async function AuditLogPage({
  searchParams,
}: {
  searchParams: Promise<{ page?: string }>;
}) {
  await requireAdmin();

  const { page: pageParam } = await searchParams;
  const page = Number(pageParam ?? 1);
  const { logs, total } = await getAuditLogs(page);

  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-bold">감사 로그</h1>
      <div className="rounded-md border">
        <Table>
          <TableHeader>
            <TableRow>
              <TableHead>시간</TableHead>
              <TableHead>액션</TableHead>
              <TableHead>관리자</TableHead>
              <TableHead>상세</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            {logs.map((log) => (
              <TableRow key={log.id}>
                <TableCell className="text-sm text-muted-foreground">
                  {new Date(log.createdAt).toLocaleString("ko-KR")}
                </TableCell>
                <TableCell>
                  <code className="text-sm">{log.action}</code>
                </TableCell>
                <TableCell className="text-sm">{log.userId}</TableCell>
                <TableCell className="text-sm text-muted-foreground">
                  {log.details ? JSON.stringify(log.details) : "—"}
                </TableCell>
              </TableRow>
            ))}
          </TableBody>
        </Table>
      </div>
    </div>
  );
}
```

---

## Bulk Operations

### Q: How do I implement bulk user operations (e.g., bulk suspend)?

**A**: Use a client component with checkboxes and a Server Action for the mutation:

```typescript
// Server Action
export async function bulkSuspendUsers(
  userIds: string[]
): Promise<{ success: boolean; count: number } | { error: string }> {
  const admin = await getAdminUser();
  await checkRateLimit(admin.id, "default");

  if (userIds.length > 100) {
    return { error: "Maximum 100 users per bulk operation" };
  }

  const result = await prisma.profile.updateMany({
    where: { id: { in: userIds } },
    data: { status: "suspended" },
  });

  await auditLog("users.bulk_suspended", admin.id, {
    targetUserIds: userIds,
    count: result.count,
  });

  revalidatePath("/admin/users");
  return { success: true, count: result.count };
}
```

```typescript
// Client component with checkboxes
"use client";

import { useState } from "react";
import { bulkSuspendUsers } from "@/actions/admin";
import { Checkbox } from "@/components/ui/checkbox";
import { Button } from "@/components/ui/button";

export function UserTableWithBulkActions({ users }: { users: User[] }) {
  const [selected, setSelected] = useState<string[]>([]);

  const toggleAll = (checked: boolean) => {
    setSelected(checked ? users.map((u) => u.id) : []);
  };

  const handleBulkSuspend = async () => {
    if (selected.length === 0) return;
    const confirmed = confirm(`${selected.length}명을 정지하시겠습니까?`);
    if (!confirmed) return;

    const result = await bulkSuspendUsers(selected);
    if ("error" in result) alert(result.error);
    else setSelected([]);
  };

  return (
    <div>
      {selected.length > 0 && (
        <div className="flex items-center gap-2 mb-4 p-2 bg-muted rounded">
          <span className="text-sm">{selected.length}명 선택됨</span>
          <Button variant="destructive" size="sm" onClick={handleBulkSuspend}>
            선택 정지
          </Button>
        </div>
      )}
      {/* Table with checkboxes */}
    </div>
  );
}
```

---

## Data Export

### Q: How do I add CSV export for user data?

**A**: Create a Route Handler that streams CSV data:

```typescript
// src/app/api/admin/export/users/route.ts
import { NextResponse } from "next/server";
import { requireAdmin } from "@/lib/admin";
import { prisma } from "@/lib/prisma";

export async function GET() {
  await requireAdmin();

  const users = await prisma.profile.findMany({
    include: { subscription: { select: { planId: true, status: true } } },
    orderBy: { createdAt: "desc" },
  });

  const headers = ["id", "email", "name", "plan", "subscription_status", "created_at"];

  const rows = users.map((user) => [
    user.id,
    user.email,
    user.name ?? "",
    user.subscription?.planId ?? "free",
    user.subscription?.status ?? "none",
    user.createdAt.toISOString(),
  ]);

  const csv = [
    headers.join(","),
    ...rows.map((row) =>
      row.map((cell) => `"${String(cell).replace(/"/g, '""')}"`).join(",")
    ),
  ].join("\n");

  return new NextResponse(csv, {
    headers: {
      "Content-Type": "text/csv; charset=utf-8",
      "Content-Disposition": `attachment; filename="users-${new Date().toISOString().split("T")[0]}.csv"`,
    },
  });
}
```

Add an export button in the admin UI:

```typescript
<Button variant="outline" asChild>
  <a href="/api/admin/export/users" download>
    CSV 내보내기
  </a>
</Button>
```

---

### Q: How do I export subscription revenue data for accounting?

**A**: Similar to user export but include subscription and payment fields:

```typescript
// src/app/api/admin/export/revenue/route.ts
export async function GET() {
  await requireAdmin();

  const subscriptions = await prisma.subscription.findMany({
    include: {
      user: { select: { email: true, name: true } },
    },
    orderBy: { createdAt: "desc" },
  });

  // Build CSV with: userId, email, planId, amount, status, startDate, endDate
  // ...
}
```

---

## Admin vs Super Admin Roles

### Q: When do I need a SUPER_ADMIN role vs just ADMIN?

**A**: Use SUPER_ADMIN when:

- You need to grant/revoke admin access via UI (not just via Prisma Studio)
- Different admins have different permission levels (e.g., support staff vs founders)
- You need someone who can delete admins or audit admin activity

A typical hierarchy for SaaS:

```
SUPER_ADMIN — founders/owners
  ├── Can do everything ADMIN can
  ├── Can grant/revoke ADMIN role to other users
  ├── Can view admin activity audit log
  └── Can delete or modify other admin accounts

ADMIN — support staff, operations
  ├── Can view all users
  ├── Can manage subscriptions
  ├── Can view system stats
  └── Cannot create other admins
```

Implement the permission check:

```typescript
export async function requireRole(minRole: "ADMIN" | "SUPER_ADMIN") {
  const user = await getCurrentUser();
  if (!user) redirect("/sign-in");

  const profile = await prisma.profile.findUnique({
    where: { id: user.id },
    select: { role: true },
  });

  const roleHierarchy = { USER: 0, ADMIN: 1, SUPER_ADMIN: 2 };
  const userLevel = roleHierarchy[profile?.role ?? "USER"];
  const requiredLevel = roleHierarchy[minRole];

  if (userLevel < requiredLevel) redirect("/admin");
}

// Usage
await requireRole("ADMIN");       // allows ADMIN and SUPER_ADMIN
await requireRole("SUPER_ADMIN"); // allows only SUPER_ADMIN
```

---

### Q: My admin panel is showing in the sidebar for all users. How do I hide it?

**A**: Use the `isAdmin()` helper to conditionally render the nav link in your dashboard layout:

```typescript
// src/app/(dashboard)/layout.tsx
import { isAdmin } from "@/lib/admin";

export default async function DashboardLayout({ children }: { children: React.ReactNode }) {
  const adminAccess = await isAdmin();

  return (
    <div className="flex">
      <nav>
        <NavLink href="/dashboard">대시보드</NavLink>
        <NavLink href="/settings">설정</NavLink>
        <NavLink href="/billing">결제</NavLink>
        {adminAccess && (
          <NavLink href="/admin">관리자</NavLink>
        )}
      </nav>
      <main>{children}</main>
    </div>
  );
}
```

Note: hiding the nav link is a UX convenience — the route is still protected by `requireAdmin()` in the page itself. Never rely on UI hiding alone for security.
