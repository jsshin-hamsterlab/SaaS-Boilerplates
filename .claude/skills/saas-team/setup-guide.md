# Team RBAC Setup Guide (Custom Prisma)

This guide walks through the complete implementation of Custom Prisma RBAC for this boilerplate, step by step.

## Prerequisites

Before starting, verify:

```bash
# Check required files exist
ls prisma/schema.prisma src/lib/prisma.ts
test -f src/proxy.ts || test -f src/middleware.ts

# Check DB connection is configured
grep -q "DATABASE_URL" .env.local && echo "OK" || echo "Missing DATABASE_URL"

# Check Supabase is running
npm run supabase:start 2>/dev/null || echo "Supabase may not be running locally"
```

## Step 1 — Create a Safety Branch

```bash
git checkout -b skill/team-$(date +%Y%m%d-%H%M%S)
cp prisma/schema.prisma prisma/schema.prisma.backup
```

## Step 2 — Extend Prisma Schema

Open `prisma/schema.prisma` and append the following **after** the last existing model:

```prisma
// ─── Team RBAC ────────────────────────────────────────────────

enum TeamRole {
  OWNER
  ADMIN
  MEMBER

  @@map("team_role")
}

model Team {
  id          String           @id @default(cuid())
  name        String
  slug        String           @unique
  ownerId     String           @map("owner_id") @db.Uuid
  createdAt   DateTime         @default(now()) @map("created_at")
  updatedAt   DateTime         @updatedAt @map("updated_at")

  owner       Profile          @relation("OwnedTeams", fields: [ownerId], references: [id], onDelete: Cascade)
  members     TeamMember[]
  invitations TeamInvitation[]

  @@map("teams")
}

model TeamMember {
  id        String    @id @default(cuid())
  teamId    String    @map("team_id")
  userId    String    @map("user_id") @db.Uuid
  role      TeamRole  @default(MEMBER)
  createdAt DateTime  @default(now()) @map("created_at")
  updatedAt DateTime  @updatedAt @map("updated_at")

  team      Team      @relation(fields: [teamId], references: [id], onDelete: Cascade)
  user      Profile   @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([teamId, userId])
  @@index([teamId])
  @@index([userId])
  @@map("team_members")
}

model TeamInvitation {
  id          String    @id @default(cuid())
  teamId      String    @map("team_id")
  email       String
  role        TeamRole  @default(MEMBER)
  token       String    @unique @default(cuid())
  invitedById String    @map("invited_by_id") @db.Uuid
  expiresAt   DateTime  @map("expires_at")
  acceptedAt  DateTime? @map("accepted_at")
  createdAt   DateTime  @default(now()) @map("created_at")

  team        Team      @relation(fields: [teamId], references: [id], onDelete: Cascade)
  invitedBy   Profile   @relation("SentInvitations", fields: [invitedById], references: [id], onDelete: Cascade)

  @@index([token])
  @@index([email])
  @@map("team_invitations")
}
```

Also add the following relation fields to the existing `Profile` model. Locate `model Profile` and add these lines before the closing `}`:

```prisma
  // Team relations (appended by /team skill)
  ownedTeams        Team[]           @relation("OwnedTeams")
  teamMemberships   TeamMember[]
  sentInvitations   TeamInvitation[] @relation("SentInvitations")
```

## Step 3 — Validate and Migrate

```bash
# Format schema
npx prisma format

# Validate schema
npx prisma validate

# Create migration (review the SQL before applying)
npx prisma migrate dev --create-only --name add_team_rbac

# Review generated SQL
cat prisma/migrations/$(ls -t prisma/migrations | head -1)/migration.sql

# Apply migration
npx prisma migrate dev

# Regenerate Prisma client
npx prisma generate
```

## Step 4 — Create Team Utilities

Create `src/lib/team.ts`:

```typescript
import { prisma } from '@/lib/prisma';
import { TeamRole } from '@prisma/client';
import { cache } from 'react';

const ROLE_HIERARCHY: Record<TeamRole, number> = {
  OWNER: 3,
  ADMIN: 2,
  MEMBER: 1,
};

export function hasRequiredRole(userRole: TeamRole, minRole: TeamRole): boolean {
  return ROLE_HIERARCHY[userRole] >= ROLE_HIERARCHY[minRole];
}

export const getUserTeams = cache(async (userId: string) => {
  return prisma.teamMember.findMany({
    where: { userId },
    include: {
      team: { include: { _count: { select: { members: true } } } },
    },
    orderBy: { createdAt: 'asc' },
  });
});

export const getTeamMembership = cache(async (teamId: string, userId: string) => {
  return prisma.teamMember.findUnique({
    where: { teamId_userId: { teamId, userId } },
    include: { team: true },
  });
});

export async function getUserTeamRole(teamId: string, userId: string): Promise<TeamRole | null> {
  const membership = await getTeamMembership(teamId, userId);
  return membership?.role ?? null;
}

export async function checkTeamPermission(
  teamId: string,
  userId: string,
  minRole: TeamRole
): Promise<boolean> {
  const role = await getUserTeamRole(teamId, userId);
  if (!role) return false;
  return hasRequiredRole(role, minRole);
}

export async function requireTeamAccess(
  teamId: string,
  userId: string,
  minRole: TeamRole = 'MEMBER'
): Promise<TeamRole> {
  const role = await getUserTeamRole(teamId, userId);
  if (!role) throw new Error('You are not a member of this team');
  if (!hasRequiredRole(role, minRole)) throw new Error(`Requires ${minRole} role or higher`);
  return role;
}

export function generateSlug(name: string): string {
  return name.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '').slice(0, 50);
}

export async function ensureUniqueSlug(baseSlug: string): Promise<string> {
  let slug = baseSlug;
  let counter = 1;
  while (await prisma.team.findUnique({ where: { slug } })) {
    slug = `${baseSlug}-${counter++}`;
  }
  return slug;
}
```

## Step 5 — Create Server Actions

Create `src/actions/team.ts` — see `examples.md` for the complete implementation of:
- `createTeam(formData)`
- `addMemberByEmail(formData)`
- `updateMemberRole(formData)`
- `removeMember(formData)`

All actions should follow the existing pattern used in this boilerplate:

```typescript
const user = await requireAuth();
const { success } = await checkRateLimit(user.id, 'default');
if (!success) {
  return { error: 'Too many requests. Please try again in a moment.' };
}
```

Then continue with zod validation → Prisma → `revalidatePath()`.

## Step 6 — Create Dashboard Pages

### `src/app/(dashboard)/team/page.tsx`

Team overview listing all teams the current user belongs to. See `examples.md` for the complete component.

### `src/app/(dashboard)/team/members/page.tsx`

```bash
mkdir -p src/app/\(dashboard\)/team/members
```

Skeleton to expand:

```tsx
import { redirect } from 'next/navigation';
import { getCurrentUser } from '@/lib/supabase/server';

export default async function TeamMembersPage({
  searchParams,
}: {
  searchParams: { team?: string };
}) {
  const user = await getCurrentUser();
  if (!user) redirect('/sign-in');

  const teamId = searchParams.team;
  if (!teamId) redirect('/team');

  // Load members, check permission, render table
  return (
    <div>
      <h1 className="text-2xl font-bold">Team Members</h1>
      {/* Member table with role selector and remove button */}
    </div>
  );
}
```

### `[Full]` `src/app/(dashboard)/team/invite/page.tsx`

Invitation form page — renders a form with email input, role selector, and submit button that calls `addMemberByEmail()`.

## Step 7 — Update Route Protection

On Next.js 16, prefer `src/proxy.ts`. If this repo has not migrated yet, apply the same change to `src/middleware.ts`.

Add `/team` to the `PROTECTED_ROUTES` array:

```typescript
const PROTECTED_ROUTES = [
  '/dashboard',
  '/settings',
  '/billing',
  '/team',           // <-- add this line only
];
```

Do not modify any other part of the route protection file.

To migrate an existing repo from `middleware.ts` to `proxy.ts`, use:

```bash
npx @next/codemod@canary middleware-to-proxy .
```

## Step 8 — Run Verification

```bash
# 1. Prisma schema valid
npx prisma validate

# 2. Type check
npm run type-check

# 3. No regressions in route protection
git diff -- src/proxy.ts 2>/dev/null || git diff -- src/middleware.ts

# 4. No regressions in existing schema models
grep -n "model Profile\|model Subscription" prisma/schema.prisma

# 5. Lint
npm run lint

# 6. Dev server starts
npm run dev
```

## Troubleshooting

### `Relation name conflict` error during `prisma validate`

**Cause:** `Profile` has multiple relations to the same model without explicit `@relation` names.

**Fix:** Add explicit `@relation("OwnedTeams")` and `@relation("SentInvitations")` to both sides of each ambiguous relation.

### `Can't reach database server`

**Cause:** Local Supabase is not running or `DATABASE_URL` is wrong.

**Fix:**
```bash
npm run supabase:start
grep DATABASE_URL .env.local
```

### `Property 'TeamRole' does not exist on type typeof PrismaClient`

**Cause:** Prisma client was not regenerated after schema change.

**Fix:**
```bash
npx prisma generate
```

### `requireTeamAccess throws "not a member"` when user just created a team

**Cause:** `createTeam` action uses a transaction; the `TeamMember` row may not be visible if you query in the same request before the transaction commits.

**Fix:** Always use `revalidatePath()` after creation and redirect to the new team page. Avoid reading team membership in the same server action that creates it.

### `slug already exists` error

**Cause:** Two teams with similar names generate the same slug.

**Fix:** `ensureUniqueSlug()` handles this by appending `-1`, `-2`, etc. Ensure you call it before `prisma.team.create()`.

### Route protection regression — protected routes redirecting incorrectly

**Cause:** Over-edited `src/proxy.ts` or `src/middleware.ts`.

**Fix:**
```bash
git diff -- src/proxy.ts 2>/dev/null || git diff -- src/middleware.ts
# re-apply only the PROTECTED_ROUTES change
```
