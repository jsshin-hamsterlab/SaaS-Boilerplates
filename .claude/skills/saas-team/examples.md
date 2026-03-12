# Team RBAC — Code Examples

These examples assume **Next.js 16 App Router + Prisma 6 + Supabase Auth**. On Next.js 16, place route-gating logic in `src/proxy.ts`; if your repo has not migrated yet, the same logic can live in `src/middleware.ts` temporarily.

## Prisma Schema

Add to `prisma/schema.prisma` after the existing `Subscription` model:

```prisma
// ─── Team RBAC ────────────────────────────────────────────────

enum TeamRole {
  OWNER
  ADMIN
  MEMBER

  @@map("team_role")
}

model Team {
  id          String       @id @default(cuid())
  name        String
  slug        String       @unique
  ownerId     String       @map("owner_id") @db.Uuid
  createdAt   DateTime     @default(now()) @map("created_at")
  updatedAt   DateTime     @updatedAt @map("updated_at")

  owner       Profile      @relation("OwnedTeams", fields: [ownerId], references: [id], onDelete: Cascade)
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

  @@map("team_invitations")
}
```

Add to the existing `Profile` model:

```prisma
model Profile {
  // ... existing fields ...

  // Team relations (additive)
  ownedTeams        Team[]           @relation("OwnedTeams")
  teamMemberships   TeamMember[]
  sentInvitations   TeamInvitation[] @relation("SentInvitations")
}
```

---

## Team Utility Functions (`src/lib/team.ts`)

```typescript
import { prisma } from '@/lib/prisma';
import { TeamRole } from '@prisma/client';
import { cache } from 'react';

// Role hierarchy: OWNER > ADMIN > MEMBER
const ROLE_HIERARCHY: Record<TeamRole, number> = {
  OWNER: 3,
  ADMIN: 2,
  MEMBER: 1,
};

/**
 * Returns true if `userRole` meets the minimum required role.
 */
export function hasRequiredRole(userRole: TeamRole, minRole: TeamRole): boolean {
  return ROLE_HIERARCHY[userRole] >= ROLE_HIERARCHY[minRole];
}

/**
 * Gets all teams the user belongs to (as member or owner).
 * Cached per request via React cache().
 */
export const getUserTeams = cache(async (userId: string) => {
  return prisma.teamMember.findMany({
    where: { userId },
    include: {
      team: {
        include: {
          _count: { select: { members: true } },
        },
      },
    },
    orderBy: { createdAt: 'asc' },
  });
});

/**
 * Gets the current user's membership record for a specific team.
 */
export const getTeamMembership = cache(async (teamId: string, userId: string) => {
  return prisma.teamMember.findUnique({
    where: { teamId_userId: { teamId, userId } },
    include: { team: true },
  });
});

/**
 * Returns the user's role in a team, or null if not a member.
 */
export async function getUserTeamRole(
  teamId: string,
  userId: string
): Promise<TeamRole | null> {
  const membership = await getTeamMembership(teamId, userId);
  return membership?.role ?? null;
}

/**
 * Checks if user has at least the specified role in the team.
 * Returns true/false — use in conditional logic.
 */
export async function checkTeamPermission(
  teamId: string,
  userId: string,
  minRole: TeamRole
): Promise<boolean> {
  const role = await getUserTeamRole(teamId, userId);
  if (!role) return false;
  return hasRequiredRole(role, minRole);
}

/**
 * Requires user to have at least the specified role.
 * Throws an error if the check fails — use in server actions.
 */
export async function requireTeamAccess(
  teamId: string,
  userId: string,
  minRole: TeamRole = 'MEMBER'
): Promise<TeamRole> {
  const role = await getUserTeamRole(teamId, userId);
  if (!role) {
    throw new Error('You are not a member of this team');
  }
  if (!hasRequiredRole(role, minRole)) {
    throw new Error(`This action requires ${minRole} role or higher`);
  }
  return role;
}

/**
 * Generates a team slug from a name (URL-safe, unique).
 */
export function generateSlug(name: string): string {
  return name
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-|-$/g, '')
    .slice(0, 50);
}

/**
 * Ensures a slug is unique by appending a suffix if needed.
 */
export async function ensureUniqueSlug(baseSlug: string): Promise<string> {
  let slug = baseSlug;
  let counter = 1;
  while (await prisma.team.findUnique({ where: { slug } })) {
    slug = `${baseSlug}-${counter++}`;
  }
  return slug;
}
```

---

## Server Actions (`src/actions/team.ts`)

```typescript
'use server';

import { revalidatePath } from 'next/cache';
import { z } from 'zod';
import { prisma } from '@/lib/prisma';
import { requireAuth } from '@/lib/supabase/server';
import { checkRateLimit } from '@/lib/rate-limit';
import {
  requireTeamAccess,
  generateSlug,
  ensureUniqueSlug,
} from '@/lib/team';

// ─── Create Team ──────────────────────────────────────────────

const createTeamSchema = z.object({
  name: z.string().min(2).max(50),
});

export async function createTeam(formData: FormData) {
  const user = await requireAuth();

  const { success } = await checkRateLimit(user.id, 'default');
  if (!success) {
    return { error: 'Too many requests. Please try again in a moment.' };
  }

  const parsed = createTeamSchema.safeParse({ name: formData.get('name') });
  if (!parsed.success) {
    return { error: parsed.error.errors[0].message };
  }

  const slug = await ensureUniqueSlug(generateSlug(parsed.data.name));

  const team = await prisma.team.create({
    data: {
      name: parsed.data.name,
      slug,
      ownerId: user.id,
      members: {
        create: { userId: user.id, role: 'OWNER' },
      },
    },
  });

  revalidatePath('/team');
  return { success: true, teamId: team.id, slug: team.slug };
}

// ─── Add Member by Email ──────────────────────────────────────

const addMemberSchema = z.object({
  teamId: z.string().cuid(),
  email: z.string().email(),
  role: z.enum(['ADMIN', 'MEMBER']).default('MEMBER'),
});

export async function addMemberByEmail(formData: FormData) {
  const user = await requireAuth();

  const { success } = await checkRateLimit(user.id, 'default');
  if (!success) {
    return { error: 'Too many requests. Please try again in a moment.' };
  }

  const parsed = addMemberSchema.safeParse({
    teamId: formData.get('teamId'),
    email: formData.get('email'),
    role: formData.get('role') ?? 'MEMBER',
  });
  if (!parsed.success) {
    return { error: parsed.error.errors[0].message };
  }

  await requireTeamAccess(parsed.data.teamId, user.id, 'ADMIN');

  const profile = await prisma.profile.findUnique({
    where: { email: parsed.data.email },
  });
  if (!profile) {
    return { error: 'No user found with that email address' };
  }

  const existing = await prisma.teamMember.findUnique({
    where: { teamId_userId: { teamId: parsed.data.teamId, userId: profile.id } },
  });
  if (existing) {
    return { error: 'This user is already a member of the team' };
  }

  await prisma.teamMember.create({
    data: {
      teamId: parsed.data.teamId,
      userId: profile.id,
      role: parsed.data.role,
    },
  });

  revalidatePath('/team/members');
  return { success: true };
}

// ─── Update Member Role ───────────────────────────────────────

const updateRoleSchema = z.object({
  teamId: z.string().cuid(),
  memberId: z.string().uuid(),
  role: z.enum(['ADMIN', 'MEMBER']),
});

export async function updateMemberRole(formData: FormData) {
  const user = await requireAuth();

  const { success } = await checkRateLimit(user.id, 'default');
  if (!success) {
    return { error: 'Too many requests. Please try again in a moment.' };
  }

  const parsed = updateRoleSchema.safeParse({
    teamId: formData.get('teamId'),
    memberId: formData.get('memberId'),
    role: formData.get('role'),
  });
  if (!parsed.success) {
    return { error: parsed.error.errors[0].message };
  }

  await requireTeamAccess(parsed.data.teamId, user.id, 'ADMIN');

  // Prevent demoting the owner
  const targetMember = await prisma.teamMember.findUnique({
    where: { teamId_userId: { teamId: parsed.data.teamId, userId: parsed.data.memberId } },
  });
  if (targetMember?.role === 'OWNER') {
    return { error: 'Cannot change the role of the team owner' };
  }

  await prisma.teamMember.update({
    where: { teamId_userId: { teamId: parsed.data.teamId, userId: parsed.data.memberId } },
    data: { role: parsed.data.role },
  });

  revalidatePath('/team/members');
  return { success: true };
}

// ─── Remove Member ────────────────────────────────────────────

const removeMemberSchema = z.object({
  teamId: z.string().cuid(),
  memberId: z.string().uuid(),
});

export async function removeMember(formData: FormData) {
  const user = await requireAuth();

  const { success } = await checkRateLimit(user.id, 'default');
  if (!success) {
    return { error: 'Too many requests. Please try again in a moment.' };
  }

  const parsed = removeMemberSchema.safeParse({
    teamId: formData.get('teamId'),
    memberId: formData.get('memberId'),
  });
  if (!parsed.success) {
    return { error: parsed.error.errors[0].message };
  }

  // Allow self-removal (leave team) or admin/owner removal
  const isSelf = parsed.data.memberId === user.id;
  if (!isSelf) {
    await requireTeamAccess(parsed.data.teamId, user.id, 'ADMIN');
  }

  const targetMember = await prisma.teamMember.findUnique({
    where: { teamId_userId: { teamId: parsed.data.teamId, userId: parsed.data.memberId } },
  });
  if (targetMember?.role === 'OWNER') {
    return { error: 'The team owner cannot be removed. Transfer ownership first.' };
  }

  await prisma.teamMember.delete({
    where: { teamId_userId: { teamId: parsed.data.teamId, userId: parsed.data.memberId } },
  });

  revalidatePath('/team/members');
  return { success: true };
}
```

---

## Next.js 16 Route Protection (`src/proxy.ts`)

```typescript
import { type NextRequest, NextResponse } from 'next/server';
import { updateSession } from '@/lib/supabase/middleware';

const PROTECTED_ROUTES = ['/dashboard', '/settings', '/billing', '/team'];
const AUTH_ROUTES = ['/sign-in', '/sign-up'];

export async function proxy(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const { user, supabaseResponse } = await updateSession(request);

  const isProtectedRoute = PROTECTED_ROUTES.some((route) =>
    pathname.startsWith(route)
  );

  if (isProtectedRoute && !user) {
    const redirectUrl = new URL('/sign-in', request.url);
    redirectUrl.searchParams.set('redirectTo', pathname);
    return NextResponse.redirect(redirectUrl);
  }

  const isAuthRoute = AUTH_ROUTES.some((route) => pathname.startsWith(route));

  if (isAuthRoute && user) {
    return NextResponse.redirect(new URL('/dashboard', request.url));
  }

  return supabaseResponse;
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico|api|auth/callback|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
};
```

If the project still has `src/middleware.ts`, keep the same body but export `middleware()` until you run the official Next.js codemod.

---

## Team Dashboard Page (`src/app/(dashboard)/team/page.tsx`)

```tsx
import { redirect } from 'next/navigation';
import { getCurrentUser } from '@/lib/supabase/server';
import { getUserTeams } from '@/lib/team';
import { Button } from '@/components/ui/button';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';
import Link from 'next/link';

export default async function TeamPage() {
  const user = await getCurrentUser();
  if (!user) redirect('/sign-in');

  const memberships = await getUserTeams(user.id);

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold tracking-tight">Teams</h1>
          <p className="text-muted-foreground">Manage your teams and organizations</p>
        </div>
        <Button asChild>
          <Link href="/team/new">Create Team</Link>
        </Button>
      </div>

      {memberships.length === 0 ? (
        <Card>
          <CardContent className="flex flex-col items-center justify-center py-12 text-center">
            <p className="text-muted-foreground mb-4">You are not a member of any team yet.</p>
            <Button asChild>
              <Link href="/team/new">Create your first team</Link>
            </Button>
          </CardContent>
        </Card>
      ) : (
        <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-3">
          {memberships.map(({ team, role }) => (
            <Card key={team.id} className="hover:shadow-md transition-shadow">
              <CardHeader>
                <div className="flex items-start justify-between">
                  <CardTitle className="text-lg">{team.name}</CardTitle>
                  <Badge variant={role === 'OWNER' ? 'default' : 'secondary'}>
                    {role}
                  </Badge>
                </div>
                <CardDescription>/{team.slug}</CardDescription>
              </CardHeader>
              <CardContent>
                <p className="text-sm text-muted-foreground mb-4">
                  {team._count.members} member{team._count.members !== 1 ? 's' : ''}
                </p>
                <Button variant="outline" size="sm" asChild className="w-full">
                  <Link href={`/team/${team.slug}/members`}>Manage</Link>
                </Button>
              </CardContent>
            </Card>
          ))}
        </div>
      )}
    </div>
  );
}
```

---

## CASL Ability Definition Example

```typescript
// src/lib/casl-ability.ts
import { AbilityBuilder, createMongoAbility, MongoAbility } from '@casl/ability';
import type { TeamRole } from '@prisma/client';

type Actions = 'create' | 'read' | 'update' | 'delete' | 'manage';
type Subjects = 'Team' | 'TeamMember' | 'Subscription' | 'all';

export type AppAbility = MongoAbility<[Actions, Subjects]>;

export function defineAbilityFor(
  userId: string,
  teamRole: TeamRole | null
): AppAbility {
  const { can, cannot, build } = new AbilityBuilder<AppAbility>(createMongoAbility);

  if (teamRole === 'OWNER') {
    can('manage', 'all');
  } else if (teamRole === 'ADMIN') {
    can('read', 'Team');
    can('update', 'Team');
    can('create', 'TeamMember');
    can('delete', 'TeamMember');
    can('update', 'TeamMember');
    cannot('delete', 'Team'); // Only owners can delete teams
  } else if (teamRole === 'MEMBER') {
    can('read', 'Team');
    can('read', 'TeamMember');
    // Members can only remove themselves
    can('delete', 'TeamMember', { userId });
  }

  return build();
}

// Usage in server action:
// const ability = defineAbilityFor(userId, teamRole);
// if (ability.cannot('delete', 'Team')) throw new Error('Insufficient permissions');
```

---

## Multi-tenancy Best Practices

1. **Always scope queries by team**: Every Prisma query on team-owned data must include `teamId` in the `where` clause.

```typescript
// Always do this in server actions:
const posts = await prisma.post.findMany({
  where: { teamId: validatedTeamId }, // scope to team
});
```

2. **Validate team access before every mutation**: Use `requireTeamAccess()` at the top of every server action that touches team data.

3. **Use slugs for URLs**: Team slugs (`/team/acme-corp`) are more readable than IDs and prevent enumeration.

4. **Index team foreign keys**: Ensure `team_id` and `user_id` have database indexes for performance.

```prisma
@@index([teamId])
@@index([userId])
```

5. **Soft-delete teams**: Instead of hard-deleting teams, mark them as `deletedAt` to preserve audit trails and allow recovery.

6. **Rate limit team mutations**: Follow the boilerplate pattern exactly:

```typescript
const user = await requireAuth();
const { success } = await checkRateLimit(user.id, 'default');
if (!success) {
  return { error: 'Too many requests. Please try again in a moment.' };
}
```
