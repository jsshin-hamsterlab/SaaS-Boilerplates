# Team RBAC Migration Paths

This document covers how to migrate between team/RBAC implementations: from Custom Prisma to a managed service, or back to Custom Prisma from a managed service.

---

## Migration 1: Custom Prisma → WorkOS

**When:** Your customers start requesting SSO (SAML/OIDC), SCIM directory sync, or fine-grained authorization features you do not want to maintain yourself.

### Phase 1 — Parallel Setup (Zero Downtime)

1. **Create WorkOS account** and set up your Organization in the dashboard.

2. **Install WorkOS SDK:**
   ```bash
   npm install @workos-inc/node
   ```

3. **Add environment variables** to `.env.local`:
   ```bash
   WORKOS_API_KEY=sk_live_xxxx
   WORKOS_CLIENT_ID=client_xxxx
   ```

4. **Create a sync layer** — keep your Prisma `Team` model as the source of truth initially, and mirror teams to WorkOS Organizations. This works well even if Supabase Auth continues to handle sessions, because Supabase supports WorkOS as a third-party auth provider:

   ```typescript
   // src/lib/workos-sync.ts
   import WorkOS from '@workos-inc/node';
   const workos = new WorkOS(process.env.WORKOS_API_KEY!);

   export async function syncTeamToWorkOS(team: { id: string; name: string }) {
     const org = await workos.organizations.createOrganization({ name: team.name });
     // Store WorkOS org ID on your Team model
     await prisma.team.update({
       where: { id: team.id },
       data: { workosOrgId: org.id }, // add this field to schema first
     });
   }
   ```

5. **Add `workosOrgId` to Prisma schema:**
   ```prisma
   model Team {
     // ... existing fields ...
     workosOrgId String? @map("workos_org_id") // nullable during migration
   }
   ```

### Phase 2 — Migrate Existing Teams

```typescript
// scripts/migrate-teams-to-workos.ts
import { prisma } from '@/lib/prisma';
import WorkOS from '@workos-inc/node';

const workos = new WorkOS(process.env.WORKOS_API_KEY!);

async function migrateTeams() {
  const teams = await prisma.team.findMany({ where: { workosOrgId: null } });

  for (const team of teams) {
    try {
      const org = await workos.organizations.createOrganization({ name: team.name });
      await prisma.team.update({ where: { id: team.id }, data: { workosOrgId: org.id } });

      // Migrate members
      const members = await prisma.teamMember.findMany({
        where: { teamId: team.id },
        include: { user: true },
      });

      for (const member of members) {
        await workos.userManagement.createOrganizationMembership({
          organizationId: org.id,
          userId: member.user.workosUserId!, // assumes users already in WorkOS
          roleSlug: member.role === 'OWNER' ? 'admin' : member.role.toLowerCase(),
        });
      }

      console.log(`Migrated team: ${team.name}`);
    } catch (err) {
      console.error(`Failed to migrate team ${team.id}:`, err);
    }
  }
}

migrateTeams();
```

### Phase 3 — Cutover

Once all teams have a `workosOrgId`, switch permission checks to use WorkOS API or WorkOS-issued session claims:

```typescript
// Replace requireTeamAccess() with WorkOS membership check
export async function requireTeamAccessWorkOS(orgId: string, userId: string) {
  const membership = await workos.userManagement.listOrganizationMemberships({
    organizationId: orgId,
    userId,
  });
  if (!membership.data.length) throw new Error('Not a member of this organization');
}
```

If you need resource-level authorization, add WorkOS FGA after the org migration instead of replacing everything in one cutover.

### Phase 4 — Clean Up

After cutover is verified stable (1–2 weeks):
1. Remove Prisma `Team`, `TeamMember`, `TeamInvitation` models
2. Create migration: `npx prisma migrate dev --name remove_custom_team_models`
3. Remove `src/lib/team.ts` and team-related server actions
4. Keep the `workosOrgId` reference in your data layer

---

## Migration 2: Custom Prisma → Clerk Organizations

**When:** You want prebuilt organization UI and are willing to replace Supabase Auth.

> **Warning:** This is a significant auth migration, not just a team model change. Plan for a multi-week transition.

### Phase 1 — Add Clerk Alongside Supabase Auth

1. **Install Clerk:**
   ```bash
   npm install @clerk/nextjs
   ```

2. **Add Clerk keys** to `.env.local`:
   ```bash
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_live_xxxx
   CLERK_SECRET_KEY=sk_live_xxxx
   ```

3. **Run both auth systems in parallel** using feature flags:
   ```typescript
   // src/proxy.ts (or src/middleware.ts before migration)
   const USE_CLERK = process.env.NEXT_PUBLIC_USE_CLERK === 'true';
   ```

### Phase 2 — Migrate User Accounts

Export Supabase Auth users and import to Clerk:

```typescript
// scripts/migrate-users-to-clerk.ts
// 1. Export users from Supabase Admin API
// 2. Create users in Clerk via createUser()
// 3. Map Supabase UUID → Clerk userId, store in Profile.clerkUserId
```

### Phase 3 — Migrate Teams to Clerk Organizations

```typescript
const teams = await prisma.team.findMany({ include: { members: { include: { user: true } } } });

for (const team of teams) {
  const org = await clerkClient.organizations.createOrganization({ name: team.name });

  for (const member of team.members) {
    await clerkClient.organizations.createOrganizationMembership({
      organizationId: org.id,
      userId: member.user.clerkUserId!,
      role: member.role === 'OWNER' ? 'org:admin' : 'org:member',
    });
  }
}
```

### Phase 4 — Switch Middleware

Replace Supabase route protection with Clerk's current Next.js helpers. If your repo is on Next.js 16, do this in `src/proxy.ts`, not `src/middleware.ts`.

---

## Migration 3: Clerk → Custom Prisma (Escape Hatch)

**When:** Clerk pricing or product coupling is too expensive for your needs, or you want to move organization state back into your own database.

### Step 1 — Export Clerk Data

```bash
# Use Clerk Backend API to export organizations and memberships
# GET /v1/organizations (paginate through all)
# GET /v1/organizations/{orgId}/memberships
```

### Step 2 — Import to Prisma

```typescript
// scripts/migrate-clerk-to-prisma.ts
for (const clerkOrg of clerkOrgs) {
  const slug = await ensureUniqueSlug(generateSlug(clerkOrg.name));
  const team = await prisma.team.create({
    data: {
      name: clerkOrg.name,
      slug,
      ownerId: ownerProfile.id,
    },
  });

  for (const membership of clerkOrg.memberships) {
    const profile = await prisma.profile.findUnique({
      where: { clerkUserId: membership.publicUserData.userId },
    });
    if (!profile) continue;

    await prisma.teamMember.create({
      data: {
        teamId: team.id,
        userId: profile.id,
        role: membership.role === 'org:admin' ? 'ADMIN' : 'MEMBER',
      },
    });
  }
}
```

### Step 3 — Reconnect Auth

Replace Clerk `auth()` calls with Supabase `getCurrentUser()` throughout. Remove `@clerk/nextjs` package after full verification.

---

## Alternative Migration Targets To Reconsider in 2026

- **Stytch B2B Auth** if you want org-first auth and enterprise SSO without adopting Clerk's UI model.
- **Logto Organizations** if you want an open-core identity stack with organizations and enterprise SSO linkage.

---

## Data Migration Strategies

### Strategy 1: Big Bang (Small Teams, Low Risk)

1. Put app in maintenance mode
2. Run migration script
3. Verify all team/member data migrated correctly
4. Switch over

**Suitable for:** < 1,000 teams, development/staging environment

### Strategy 2: Dual-Write (Zero Downtime)

1. Write to both systems (old + new) for all new mutations
2. Backfill old data in the background
3. Read from new system only once backfill is complete and verified
4. Remove old system writes

**Suitable for:** Production systems with active users

### Strategy 3: Shadow Mode (Risk Mitigation)

1. Write to new system in the background (async, no user impact)
2. Continue reading from old system
3. Compare results between old and new system
4. Flip read to new system once confidence is high
5. Remove old system

**Suitable for:** High-stakes migrations where data integrity is critical

---

## Rollback Plan

Always prepare a rollback plan before executing any migration:

```bash
# Before migration
pg_dump $DATABASE_URL -t teams -t team_members -t team_invitations > team_backup_$(date +%Y%m%d).sql

# After failed migration — restore
psql $DATABASE_URL < team_backup_YYYYMMDD.sql
```

For WorkOS/Clerk migrations, keep the old Prisma models in place (with `workosOrgId` / `clerkOrgId` nullable) until the migration is fully verified. Do not drop old columns until you are certain the new system is correct.
