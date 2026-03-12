# Team RBAC — Frequently Asked Questions

---

## Q1: What is the difference between RBAC and ABAC, and which should I use?

**RBAC (Role-Based Access Control)** grants permissions based on a user's assigned role. Example: an `ADMIN` can invite members; a `MEMBER` can only read.

**ABAC (Attribute-Based Access Control)** grants permissions based on arbitrary attributes of the subject, object, or environment. Example: a user can edit a document only if they are the author AND the document is in draft state AND the current time is within business hours.

| Aspect | RBAC | ABAC |
|--------|------|------|
| Complexity | Low | High |
| Flexibility | Medium | Very high |
| Auditability | Easy | Complex |
| Implementation | Prisma enum + queries | CASL or Permit.io |
| Best for | Most SaaS applications | Document editing, legal approval flows, healthcare |

**Recommendation for this boilerplate:** Start with RBAC (Custom Prisma). Add CASL for ABAC conditions only if you have a concrete requirement — for example, "users can only edit their own posts" is a common ABAC condition that `@casl/prisma` handles cleanly with `can('update', 'Post', { authorId: user.id })`.

You do not need ABAC for typical SaaS team management (create team, invite member, assign role, remove member).

---

## Q2: How do I handle multi-tenancy — should users belong to one team or many?

Both patterns are common; choose based on your product model.

**Single-team model (simpler):**
- Each user has one "active" team
- All resources are scoped to that team
- Suitable for Slack-like workspaces where users switch between orgs

**Multi-team model (this boilerplate default):**
- A user can belong to multiple teams simultaneously
- Resources are always explicitly scoped to a `teamId`
- More flexible; matches GitHub Organizations model

**Implementation for the multi-team model:**

Every Prisma query on team-owned resources must include a `teamId` scope:

```typescript
// BAD — fetches all projects for user regardless of team
const projects = await prisma.project.findMany({ where: { userId } });

// GOOD — scoped to a specific team the user has access to
await requireTeamAccess(teamId, userId, 'MEMBER'); // verify membership first
const projects = await prisma.project.findMany({ where: { teamId } });
```

**URL pattern for multi-team:** `/team/[slug]/projects` — the team slug in the URL determines which team's data is loaded.

**Tip:** Store the user's "last active team" in a cookie or in their `Profile` (`lastActiveTeamId`) for a better UX when they navigate to `/team` without a slug.

---

## Q3: How do I make invitation tokens secure?

Invitation tokens have four common attack vectors: token guessing, token reuse, token leak via logs/URLs, and CSRF. Here is how to address each:

**1. Token guessing** — Use a cryptographically random token, not a sequential ID:

```typescript
// Prisma schema: use cuid() (collision-resistant, URL-safe)
token String @unique @default(cuid())

// Or generate with crypto for higher entropy:
import { randomBytes } from 'crypto';
const token = randomBytes(32).toString('hex'); // 64-char hex = 256-bit entropy
```

**2. Token reuse** — Always invalidate after use:

```typescript
await prisma.teamInvitation.update({
  where: { token },
  data: { acceptedAt: new Date() }, // mark as used
});
// Never allow a token with acceptedAt !== null to be reused
```

**3. Token expiry** — Set a short-lived expiration (24–72 hours):

```typescript
expiresAt: new Date(Date.now() + 72 * 60 * 60 * 1000), // 72 hours
```

**4. Token in URL** — Accept this risk for invitation flows (standard practice) but do not log the full URL:

```typescript
// In server action — log the invite event, not the token
console.log(`Invitation created for ${email} to team ${teamId}`);
// NOT: console.log(`Token: ${token}`) — tokens must not appear in logs
```

**5. Email bound** — Verify the accepting user's email matches the invitation email:

```typescript
if (invitation.email !== user.email) {
  return { error: 'This invitation was sent to a different email address' };
}
```

---

## Q4: How do I handle team billing — bill the team or the individual?

Two common models:

**Per-seat billing (Stripe/Polar):**
- Team owner's subscription covers N seats
- When members exceed the seat limit, prompt upgrade
- Track `maxSeats` on the `Subscription` or `Team` model

```prisma
model Team {
  // ...
  maxSeats    Int @default(5) @map("max_seats")
}
```

```typescript
// In addMemberByEmail action:
const team = await prisma.team.findUnique({
  where: { id: teamId },
  include: { _count: { select: { members: true } } },
});
if (team._count.members >= team.maxSeats) {
  return { error: 'Seat limit reached. Upgrade your plan to add more members.' };
}
```

**Flat team plan:**
- One subscription per team, unlimited members
- Link `Subscription` to `Team` instead of `Profile`

```prisma
model Subscription {
  // Replace profileId with teamId:
  teamId String @unique @map("team_id")
  team   Team   @relation(fields: [teamId], references: [id])
}
```

**Recommendation:** For this boilerplate's Polar integration, create a team-level checkout session:

```typescript
// In createCheckoutSession — pass teamId as metadata
const session = await polar.checkouts.create({
  productId: PLANS[planId].polarProductId,
  metadata: { teamId, userId }, // userId = the payer
});
```

Then in the Polar webhook handler, associate the subscription with the team, not just the user.

---

## Q5: How do I implement audit logging for team actions?

Audit logs record who did what, to whom, and when. They are essential for compliance (SOC2, HIPAA) and debugging.

**Option A: Simple Prisma audit table**

```prisma
model AuditLog {
  id         String   @id @default(cuid())
  teamId     String   @map("team_id")
  actorId    String   @map("actor_id") @db.Uuid
  action     String   // e.g., "member.added", "role.updated", "team.created"
  targetId   String?  @map("target_id")
  targetType String?  @map("target_type")
  metadata   Json?    // additional context
  createdAt  DateTime @default(now()) @map("created_at")

  team       Team     @relation(fields: [teamId], references: [id], onDelete: Cascade)
  actor      Profile  @relation(fields: [actorId], references: [id])

  @@index([teamId, createdAt])
  @@map("audit_logs")
}
```

```typescript
// Utility — call after every team mutation
export async function createAuditLog(
  teamId: string,
  actorId: string,
  action: string,
  targetId?: string,
  metadata?: Record<string, unknown>
) {
  await prisma.auditLog.create({
    data: { teamId, actorId, action, targetId, metadata },
  });
}

// Usage in server actions:
await createAuditLog(teamId, userId, 'member.added', newMemberId, { role: 'MEMBER' });
```

**Option B: Use Permit.io built-in audit/decision logs** — available on managed tiers; if you also want self-serve approvals, pair this with Permit Elements for access requests and user management.

**Option C: Stream to Axiom/BetterStack** — use the structured logger from the monitoring skill to emit audit events as log lines, then query them in your log analytics platform.

---

## Q6: How should I handle team ownership transfer?

When the OWNER leaves or wants to pass the team to another member:

```typescript
export async function transferOwnership(
  teamId: string,
  currentOwnerId: string,
  newOwnerId: string
) {
  // Must be current owner
  await requireTeamAccess(teamId, currentOwnerId, 'OWNER');

  // New owner must already be a member
  const newOwnerMembership = await prisma.teamMember.findUnique({
    where: { teamId_userId: { teamId, userId: newOwnerId } },
  });
  if (!newOwnerMembership) throw new Error('New owner must be an existing team member');

  // Use a transaction to atomically swap roles and update team.ownerId
  await prisma.$transaction([
    prisma.teamMember.update({
      where: { teamId_userId: { teamId, userId: currentOwnerId } },
      data: { role: 'ADMIN' },
    }),
    prisma.teamMember.update({
      where: { teamId_userId: { teamId, userId: newOwnerId } },
      data: { role: 'OWNER' },
    }),
    prisma.team.update({
      where: { id: teamId },
      data: { ownerId: newOwnerId },
    }),
  ]);
}
```

---

## Q7: Does Supabase RLS conflict with Prisma team models?

Not directly. Supabase RLS is designed around user-scoped database access, while Prisma typically uses its own database connection pool and query path. This means:

- Prisma queries do not automatically inherit the same per-user auth context that Supabase client calls do
- Applying both Prisma and RLS usually creates two enforcement layers that can conflict and confuse
- RLS policies are reliably enforced when you use the Supabase JS client with user-scoped JWTs

**Recommendation:** For this boilerplate, enforce all multi-tenant access control in application-level TypeScript (via `requireTeamAccess()` in server actions) rather than RLS policies. This is simpler to test, debug, and reason about when Prisma is your ORM.

If you want database-level enforcement as a second layer of defense, use Prisma middleware or Prisma's row-level validation, not PostgreSQL RLS.

---

## Q8: Should I use `middleware.ts` or `proxy.ts` for team route protection?

If you are writing fresh code for **Next.js 16**, use `src/proxy.ts`. Next.js 16 renamed the file convention from `middleware` to `proxy`, and provides an official codemod:

```bash
npx @next/codemod@canary middleware-to-proxy .
```

**Important differences in Next.js 16 `proxy.ts`:**
- The exported function must be named `proxy` (not `middleware`)
- **Edge runtime is NOT supported** — proxy runs on the Node.js runtime only and this cannot be configured
- The `skipMiddlewareUrlNormalize` config flag is now `skipProxyUrlNormalize`

If the repo already has a working `src/middleware.ts`, you do not need to rename it immediately for a one-line route addition. Just keep the change additive and plan the rename with the next broader auth-routing refactor.
