# Admin Panel - Code Examples

Last verified: March 12, 2026.

## Custom Admin with shadcn/ui

### 1. Admin Utility (`src/lib/admin.ts`)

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
  if (!(await isAdmin())) {
    redirect("/dashboard");
  }
}

export async function getAdminUser() {
  const user = await getCurrentUser();
  if (!user) redirect("/sign-in");
  await requireAdmin();
  return user;
}
```

### 2. Admin Server Actions (`src/actions/admin.ts`)

```typescript
"use server";

import { prisma } from "@/lib/prisma";
import { requireAdmin, getAdminUser } from "@/lib/admin";
import { auditLog } from "@/lib/audit";
import { checkRateLimit } from "@/lib/rate-limit";
import { revalidatePath } from "next/cache";
import { z } from "zod";

const ListUsersSchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  pageSize: z.coerce.number().int().min(1).max(100).default(20),
  query: z.string().trim().max(100).optional(),
});

export async function getUsers(input: unknown) {
  await requireAdmin();

  const { page, pageSize, query } = ListUsersSchema.parse(input);

  const [users, total] = await Promise.all([
    prisma.profile.findMany({
      where: query
        ? {
            OR: [
              { email: { contains: query, mode: "insensitive" } },
              { name: { contains: query, mode: "insensitive" } },
            ],
          }
        : undefined,
      skip: (page - 1) * pageSize,
      take: pageSize,
      orderBy: { createdAt: "desc" },
      include: {
        subscription: {
          select: { planId: true, status: true, currentPeriodEnd: true },
        },
      },
    }),
    prisma.profile.count(),
  ]);

  return { users, total, page, pageSize, totalPages: Math.ceil(total / pageSize) };
}

export async function getUserDetails(userId: string) {
  await requireAdmin();

  return prisma.profile.findUniqueOrThrow({
    where: { id: userId },
    include: {
      subscription: true,
    },
  });
}

export async function getSystemStats() {
  await requireAdmin();

  const [totalUsers, activeSubscriptions, mrr] = await Promise.all([
    prisma.profile.count(),
    prisma.subscription.count({ where: { status: "active" } }),
    prisma.subscription.aggregate({
      _sum: { amount: true },
      where: { status: "active" },
    }),
  ]);

  return {
    totalUsers,
    activeSubscriptions,
    mrr: mrr._sum.amount ?? 0,
    churnRate: 0, // calculate based on your data
  };
}

const UpdateSubscriptionSchema = z.object({
  userId: z.string().uuid(),
  planId: z.string().min(1),
  status: z.enum(["active", "trialing", "canceled", "past_due", "paused"]),
});

export async function updateUserSubscription(
  formData: FormData
): Promise<{ success: boolean } | { error: string }> {
  const admin = await getAdminUser();
  await checkRateLimit(admin.id, "default");

  const parsed = UpdateSubscriptionSchema.safeParse({
    userId: formData.get("userId"),
    planId: formData.get("planId"),
    status: formData.get("status"),
  });

  if (!parsed.success) {
    return { error: "Invalid input: " + parsed.error.flatten().formErrors.join(", ") };
  }

  await prisma.subscription.update({
    where: { userId: parsed.data.userId },
    data: {
      planId: parsed.data.planId,
      status: parsed.data.status,
    },
  });

  await auditLog("subscription.updated", admin.id, {
    targetUserId: parsed.data.userId,
    planId: parsed.data.planId,
    status: parsed.data.status,
  });

  revalidatePath("/admin/users");
  return { success: true };
}

export async function deleteUser(
  userId: string
): Promise<{ success: boolean } | { error: string }> {
  const admin = await getAdminUser();
  await checkRateLimit(admin.id, "default");

  if (admin.id === userId) {
    return { error: "Cannot delete your own admin account" };
  }

  await prisma.profile.delete({ where: { id: userId } });

  await auditLog("user.deleted", admin.id, { targetUserId: userId });

  revalidatePath("/admin/users");
  return { success: true };
}
```

### 3. Audit Log Pattern (`src/lib/audit.ts`)

```typescript
import { prisma } from "@/lib/prisma";

// Add to prisma/schema.prisma:
// model AuditLog {
//   id        String   @id @default(cuid())
//   action    String
//   userId    String
//   details   Json?
//   ipAddress String?
//   createdAt DateTime @default(now())
// }

export async function auditLog(
  action: string,
  userId: string,
  details?: Record<string, unknown>,
  ipAddress?: string
): Promise<void> {
  try {
    await prisma.auditLog.create({
      data: {
        action,
        userId,
        details: details ?? null,
        ipAddress: ipAddress ?? null,
      },
    });
  } catch (err) {
    // Audit log failures should not break the main operation
    console.error("[audit] Failed to write audit log:", err);
  }
}

export async function getAuditLogs(
  page = 1,
  pageSize = 50,
  userId?: string
) {
  const where = userId ? { userId } : {};

  const [logs, total] = await Promise.all([
    prisma.auditLog.findMany({
      where,
      skip: (page - 1) * pageSize,
      take: pageSize,
      orderBy: { createdAt: "desc" },
    }),
    prisma.auditLog.count({ where }),
  ]);

  return { logs, total, page, pageSize };
}
```

### 4. Admin Dashboard Page (`src/app/(dashboard)/admin/page.tsx`)

```typescript
import type { ReactNode } from "react";
import { getSystemStats } from "@/actions/admin";
import { requireAdmin } from "@/lib/admin";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Users, CreditCard, TrendingUp, Activity } from "lucide-react";

export default async function AdminDashboardPage() {
  await requireAdmin();

  const stats = await getSystemStats();

  return (
    <div className="space-y-6">
      <div>
        <h1 className="text-2xl font-bold tracking-tight">Admin dashboard</h1>
        <p className="text-muted-foreground">Review account growth, subscriptions, and operational health.</p>
      </div>

      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
        <StatCard
          title="Total users"
          value={stats.totalUsers.toLocaleString()}
          icon={<Users className="h-4 w-4 text-muted-foreground" />}
        />
        <StatCard
          title="Active subscriptions"
          value={stats.activeSubscriptions.toLocaleString()}
          icon={<CreditCard className="h-4 w-4 text-muted-foreground" />}
        />
        <StatCard
          title="Monthly recurring revenue"
          value={`$${(stats.mrr / 100).toFixed(2)}`}
          icon={<TrendingUp className="h-4 w-4 text-muted-foreground" />}
        />
        <StatCard
          title="Churn rate"
          value={`${stats.churnRate}%`}
          icon={<Activity className="h-4 w-4 text-muted-foreground" />}
        />
      </div>
    </div>
  );
}

function StatCard({
  title,
  value,
  icon,
}: {
  title: string;
  value: string;
  icon: ReactNode;
}) {
  return (
    <Card>
      <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
        <CardTitle className="text-sm font-medium">{title}</CardTitle>
        {icon}
      </CardHeader>
      <CardContent>
        <div className="text-2xl font-bold">{value}</div>
      </CardContent>
    </Card>
  );
}
```

### 5. User Management Table (`src/app/(dashboard)/admin/users/page.tsx`)

```typescript
import Link from "next/link";
import { getUsers } from "@/actions/admin";
import { requireAdmin } from "@/lib/admin";
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table";
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";

interface PageProps {
  searchParams: Promise<{ page?: string; query?: string }>;
}

export default async function AdminUsersPage({ searchParams }: PageProps) {
  await requireAdmin();

  const params = await searchParams;
  const page = Number(params.page ?? "1");
  const query = params.query ?? "";
  const { users, total, totalPages } = await getUsers({ page, query });

  return (
    <div className="space-y-6">
      <div>
        <h1 className="text-2xl font-bold tracking-tight">Users</h1>
        <p className="text-muted-foreground">{total.toLocaleString()} matching accounts</p>
      </div>

      <div className="rounded-md border">
        <Table>
          <TableHeader>
            <TableRow>
              <TableHead>Name</TableHead>
              <TableHead>Email</TableHead>
              <TableHead>Plan</TableHead>
              <TableHead>Status</TableHead>
              <TableHead>Created</TableHead>
              <TableHead className="text-right">Actions</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            {users.map((user) => (
              <TableRow key={user.id}>
                <TableCell className="font-medium">{user.name ?? "—"}</TableCell>
                <TableCell>{user.email}</TableCell>
                <TableCell>
                  {user.subscription?.planId ? (
                    <Badge variant="outline">{user.subscription.planId}</Badge>
                  ) : (
                    <span className="text-muted-foreground text-sm">Free</span>
                  )}
                </TableCell>
                <TableCell>
                  <SubscriptionStatusBadge status={user.subscription?.status} />
                </TableCell>
                <TableCell>
                  {new Date(user.createdAt).toLocaleDateString()}
                </TableCell>
                <TableCell className="text-right">
                  <Button variant="ghost" size="sm" asChild>
                    <Link href={`/admin/users/${user.id}`}>Open</Link>
                  </Button>
                </TableCell>
              </TableRow>
            ))}
          </TableBody>
        </Table>
      </div>

      {/* Pagination */}
      <div className="flex items-center justify-between">
        <p className="text-sm text-muted-foreground">
          Page {page} of {totalPages}
        </p>
        <div className="flex gap-2">
          {page > 1 && (
            <Button variant="outline" size="sm" asChild>
              <Link href={`/admin/users?page=${page - 1}&query=${encodeURIComponent(query)}`}>Previous</Link>
            </Button>
          )}
          {page < totalPages && (
            <Button variant="outline" size="sm" asChild>
              <Link href={`/admin/users?page=${page + 1}&query=${encodeURIComponent(query)}`}>Next</Link>
            </Button>
          )}
        </div>
      </div>
    </div>
  );
}

function SubscriptionStatusBadge({ status }: { status?: string }) {
  if (!status) return <span className="text-muted-foreground text-sm">None</span>;

  const variants: Record<string, "default" | "secondary" | "destructive" | "outline"> = {
    active: "default",
    canceled: "secondary",
    past_due: "destructive",
  };

  return (
    <Badge variant={variants[status] ?? "outline"}>
      {status}
    </Badge>
  );
}
```

### 6. Data Table with @tanstack/react-table

```typescript
"use client";

import {
  useReactTable,
  getCoreRowModel,
  getSortedRowModel,
  getFilteredRowModel,
  flexRender,
  type ColumnDef,
  type SortingState,
} from "@tanstack/react-table";
import { useState } from "react";
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table";
import { Input } from "@/components/ui/input";

interface DataTableProps<TData> {
  columns: ColumnDef<TData>[];
  data: TData[];
  searchKey?: string;
  searchPlaceholder?: string;
}

export function DataTable<TData>({
  columns,
  data,
  searchKey,
  searchPlaceholder = "검색...",
}: DataTableProps<TData>) {
  const [sorting, setSorting] = useState<SortingState>([]);
  const [globalFilter, setGlobalFilter] = useState("");

  const table = useReactTable({
    data,
    columns,
    state: { sorting, globalFilter },
    onSortingChange: setSorting,
    onGlobalFilterChange: setGlobalFilter,
    getCoreRowModel: getCoreRowModel(),
    getSortedRowModel: getSortedRowModel(),
    getFilteredRowModel: getFilteredRowModel(),
  });

  return (
    <div className="space-y-4">
      {searchKey && (
        <Input
          placeholder={searchPlaceholder}
          value={globalFilter}
          onChange={(e) => setGlobalFilter(e.target.value)}
          className="max-w-sm"
        />
      )}
      <div className="rounded-md border">
        <Table>
          <TableHeader>
            {table.getHeaderGroups().map((headerGroup) => (
              <TableRow key={headerGroup.id}>
                {headerGroup.headers.map((header) => (
                  <TableHead
                    key={header.id}
                    className={header.column.getCanSort() ? "cursor-pointer select-none" : ""}
                    onClick={header.column.getToggleSortingHandler()}
                  >
                    {flexRender(header.column.columnDef.header, header.getContext())}
                    {{ asc: " ↑", desc: " ↓" }[header.column.getIsSorted() as string] ?? null}
                  </TableHead>
                ))}
              </TableRow>
            ))}
          </TableHeader>
          <TableBody>
            {table.getRowModel().rows.length ? (
              table.getRowModel().rows.map((row) => (
                <TableRow key={row.id}>
                  {row.getVisibleCells().map((cell) => (
                    <TableCell key={cell.id}>
                      {flexRender(cell.column.columnDef.cell, cell.getContext())}
                    </TableCell>
                  ))}
                </TableRow>
              ))
            ) : (
              <TableRow>
                <TableCell colSpan={columns.length} className="h-24 text-center">
                  결과가 없습니다.
                </TableCell>
              </TableRow>
            )}
          </TableBody>
        </Table>
      </div>
      <p className="text-sm text-muted-foreground">
        총 {table.getFilteredRowModel().rows.length}개
      </p>
    </div>
  );
}
```

## Refine + Next.js App Router Setup

```typescript
// src/components/admin/admin-providers.tsx
"use client";

import { Refine } from "@refinedev/core";
import routerProvider from "@refinedev/nextjs-router";
import { dataProvider } from "@refinedev/supabase";
import type { ReactNode } from "react";

import { browserClient } from "@/lib/supabase/client";

export function AdminProviders({ children }: { children: ReactNode }) {
  return (
    <Refine
      routerProvider={routerProvider}
      dataProvider={dataProvider(browserClient)}
      resources={[
        { name: "profiles", list: "/admin/users" },
        { name: "subscriptions", list: "/admin/subscriptions" },
      ]}
      options={{ syncWithLocation: true }}
    >
      {children}
    </Refine>
  );
}
```

## Admin Security Best Practices

### 1. Never trust client-side admin checks
```typescript
// BAD: easily bypassed
if (typeof window !== "undefined" && localStorage.getItem("isAdmin")) { ... }

// GOOD: always server-side
export async function requireAdmin() {
  const admin = await isAdmin(); // runs on server
  if (!admin) redirect("/dashboard");
}
```

### 2. Rate-limit all admin mutations
```typescript
export async function bulkDeleteUsers(userIds: string[]) {
  const admin = await getAdminUser();
  await checkRateLimit(admin.id, "default"); // always rate-limit
  // ...
}
```

### 3. Validate all inputs with Zod
```typescript
const BulkUpdateSchema = z.object({
  userIds: z.array(z.string().uuid()).min(1).max(100),
  action: z.enum(["suspend", "activate", "delete"]),
});
```

### 4. Audit all mutations
```typescript
// Every admin mutation should call auditLog()
await auditLog("user.suspended", admin.id, { targetUserIds: userIds });
```

### 5. Protect the route boundary in middleware, not the role check
```typescript
// src/middleware.ts
const PROTECTED_ROUTES = ["/dashboard", "/settings", "/billing", "/admin"];
// Keep admin role checks in requireAdmin() inside Server Components,
// Server Actions, or Route Handlers.
```
