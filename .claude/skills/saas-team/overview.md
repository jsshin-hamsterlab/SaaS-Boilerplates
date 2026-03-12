
# /team — Team & RBAC Skill

This skill adds multi-tenant team/organization support with role-based access control (RBAC) to the SaaS boilerplate. It compares six implementation approaches, then scaffolds Prisma schema extensions, team utilities, server actions, and dashboard pages, all additive and compatible with the existing Supabase auth and billing flows.

## Decision Flowchart

```
Do you need SSO (SAML/OIDC) for enterprise customers?
├── YES → Are you replacing Supabase Auth entirely?
│         ├── YES → WorkOS (AuthKit + Organizations + FGA)
│         └── NO  → WorkOS (SSO add-on) + Custom Prisma for team model
└── NO  → Do you want prebuilt UI components (org switcher, invite modals)?
          ├── YES → Are you willing to replace Supabase Auth?
          │         ├── YES → Clerk Organizations
          │         └── NO  → Clerk is not suitable; use Custom Prisma + shadcn/ui
          └── NO  → Do you need fine-grained attribute-based permissions (ABAC/ReBAC)?
                    ├── YES → Is the permission logic managed by non-developers?
                    │         ├── YES → Permit.io (policy editor UI)
                    │         └── NO  → CASL (@casl/prisma)
                    └── NO  → Custom Prisma RBAC (RECOMMENDED for this boilerplate)
```

## Recommended Approach: Custom Prisma RBAC

For this boilerplate (Prisma + Supabase Auth + Next.js App Router), **Custom Prisma RBAC** is the default recommendation:

- Zero additional cost
- No vendor lock-in
- Native Prisma schema integration
- Works with existing Supabase Auth user IDs
- Full control over invitation flow, role logic, and UI
- Follows existing codebase patterns (`requireAuth()`, `checkRateLimit()`, server actions)

## 2026 Reality Check

- **Next.js 16 renamed `middleware.ts` to `proxy.ts`.** Use `src/proxy.ts` for new work. If the repo already has `src/middleware.ts`, either keep the existing file for a small additive change or run `npx @next/codemod@canary middleware-to-proxy .` before broader auth-routing edits.
- **Clerk repriced on Feb 5, 2026.** Free tier now includes 50K MAUs and 100 MROs (up to 20 members/org). Pro is $25/mo. The old "Enhanced B2B" add-on is replaced by a simpler $1/MAO (Monthly Active Organization) model — unlocking unlimited members, verified domains, Role Sets, and custom roles beyond the first 100 MROs.
- **WorkOS now spans both RBAC and FGA.** You no longer need to treat WorkOS as "SSO only"; it now covers Organizations, roles, permissions, Admin Portal onboarding, and fine-grained authorization. WorkOS FGA launched in 2025 and integrates natively alongside existing RBAC with no migrations required.

## Interactive Setup Flow

When this skill runs, it prompts:

**Step 1 — Choose approach:**
```
Which RBAC approach do you want?

1. Custom Prisma (recommended — uses your existing stack)
2. CASL (add fine-grained ABAC on top of Custom Prisma)
3. Permit.io (external policy service)
4. WorkOS (B2B SSO + Organizations)
5. Clerk (prebuilt UI, replaces Supabase Auth)

Enter choice [1]:
```

**Step 2 — Choose scope (Custom Prisma):**
```
Which features do you want to scaffold?

Basic:
  - Team creation and deletion
  - Add/remove members by email
  - Role assignment (OWNER, ADMIN, MEMBER)

Full (Basic +):
  - Email invitation tokens (secure, expiring)
  - Invitation accept/decline pages
  - Team settings page
  - Audit log (optional)

Enter scope [basic|full]:
```

**Step 3 — Navigation:**
```
Add team link to dashboard sidebar? [y/n]:
```

**Step 4 — Multi-team:**
```
Allow users to belong to multiple teams? (default: yes) [y/n]:
```

**Step 5 — Confirm:**
```
Files to create/modify:
  MODIFY  prisma/schema.prisma
  MODIFY  src/proxy.ts (or src/middleware.ts if repo has not migrated)
  CREATE  src/lib/team.ts
  CREATE  src/actions/team.ts
  CREATE  src/app/(dashboard)/team/page.tsx
  CREATE  src/app/(dashboard)/team/members/page.tsx
  [Full]  CREATE  src/app/(dashboard)/team/invite/page.tsx
  [Full]  CREATE  src/app/(dashboard)/team/settings/page.tsx

Proceed? [y/n]:
```

## Project State Scan

Before scaffolding, scan for:
1. `package.json`, `prisma/schema.prisma`, and either `src/proxy.ts` or `src/middleware.ts` — must exist
2. `.env.local` — must contain `DATABASE_URL`, `DIRECT_URL`, `NEXT_PUBLIC_SUPABASE_URL`
3. Existing team artifacts: `src/lib/team.ts`, `src/actions/team.ts`, `src/app/(dashboard)/team/`
4. Existing Prisma models: `Team`, `TeamMember`, `TeamRole` enum
5. Git status — warn if uncommitted changes exist

## Safety Preparation

```bash
# Create a safety branch before any changes
git checkout -b skill/team-$(date +%Y%m%d-%H%M%S)

# Snapshot existing schema
cp prisma/schema.prisma prisma/schema.prisma.backup
```

## Files Modified vs Created

**Modified (additive only):**
- `prisma/schema.prisma` — Append Team, TeamMember, TeamRole; add relation fields to Profile
- `src/proxy.ts` — Add `/team` to protected routes on Next.js 16
- `src/middleware.ts` — Only if the repo has not yet migrated to `proxy.ts`

**Created (new files):**
- `src/lib/team.ts` — Team utility functions
- `src/actions/team.ts` — Team server actions
- `src/app/(dashboard)/team/page.tsx` — Team overview dashboard
- `src/app/(dashboard)/team/members/page.tsx` — Member management
- `[Full]` `src/app/(dashboard)/team/invite/page.tsx` — Invitation flow
- `[Full]` `src/app/(dashboard)/team/settings/page.tsx` — Team settings

## Execution Logic (Custom Prisma)

1. **Schema extension** — Append TeamRole enum, Team model, TeamMember model; add `ownedTeams` and `teamMemberships` to Profile
2. **Prisma validation** — `npx prisma format` → `npx prisma validate`
3. **Migration** — `npx prisma migrate dev --name add_team_rbac`
4. **Client regeneration** — `npx prisma generate`
5. **Utilities** — Write `src/lib/team.ts` with permission helpers
6. **Server actions** — Write `src/actions/team.ts` following existing action patterns
7. **UI pages** — Write dashboard pages following existing `(dashboard)` design patterns
8. **Proxy update** — Append `/team` to protected routes in `src/proxy.ts` (or `src/middleware.ts` in compatibility mode)

## Regression Verification

```bash
# 1. Schema integrity
npx prisma validate
git diff -- prisma/schema.prisma  # verify only additive changes

# 2. Proxy compatibility
git diff -- src/proxy.ts          # preferred on Next.js 16
git diff -- src/middleware.ts     # only if repo still uses middleware

# 3. Existing models preserved
grep -n "model Profile\|model Subscription" prisma/schema.prisma

# 4. Type check
npm run type-check

# 5. Lint
npm run lint
```

## Troubleshooting Quick Reference

| Error | Cause | Fix |
|-------|-------|-----|
| `Relation name conflict` | Duplicate `@relation` names | Add explicit `@relation("OwnedTeams")` |
| `DATABASE_URL not found` | Missing env vars | Set in `.env.local` before running |
| `Property 'TeamRole' does not exist` | Stale Prisma client | Run `npx prisma generate` |
| `requireAuth() mismatch` | Profile.id vs auth UUID | Ensure `Profile.id` stores Supabase auth UUID |
| `Route protection regression` | Over-edited `proxy.ts` / `middleware.ts` | Revert and re-apply PROTECTED_ROUTES only |

See `setup-guide.md` for complete step-by-step instructions and `examples.md` for all code samples.
