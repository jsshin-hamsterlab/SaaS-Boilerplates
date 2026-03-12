# Team RBAC Approach Comparison

## Quick Comparison Table

| Approach | Type | Pricing (2025-2026) | Prisma Compatibility | Multi-tenancy | UI Components | Permission Model |
|----------|------|---------------------|----------------------|---------------|---------------|-----------------|
| **Custom Prisma** | DB schema | Free | Native | Manual | None (shadcn/ui) | RBAC |
| **CASL** | Library (MIT) | Free (open source) | `@casl/prisma` package | Manual | None | RBAC + ABAC |
| **Permit.io** | SaaS service | Community: Free; Startup: from $5/mo; Pro: from $25/mo | API-based + Prisma filtering patterns | tenants/groups built-in | Permit Elements (embeddable) | RBAC + ABAC + ReBAC + PBAC |
| **WorkOS** | SaaS service | AuthKit: Free up to 1M users; SSO: $125/connection; DirSync: $125/connection | API-based (no native ORM) | Organizations API | AuthKit, Admin Portal, Widgets | RBAC + FGA |
| **Clerk** | SaaS service | Free: 100 MROs, 20 members/org; Pro: $25/mo; B2B add-on: $1/MAO after 100 (unlimited members) — updated Feb 2026 | API-based (no native ORM) | Organizations API (100 MROs included) | Prebuilt (OrganizationSwitcher, OrganizationList, etc.) | RBAC |
| **Supabase RLS** | DB-level policy | Included with Supabase | Separate auth path from Prisma | RLS policies per table | None | Row-level policy |

---

## Detailed Analysis

### 1. Custom Prisma RBAC

**Type:** Schema + application-level enforcement

**How it works:** Define `Team`, `TeamMember`, and `TeamRole` enum directly in `prisma/schema.prisma`. All permission checks are TypeScript functions querying your own database. Invitation tokens are stored in a dedicated table.

**Pros:**
- Complete control over schema, queries, and business logic
- Zero latency for permission checks (local DB query)
- No external API calls in the hot path
- Vendor-free — no lock-in, no service outages
- Follows the exact patterns already in this boilerplate
- Free forever regardless of user/team count
- Audit log is just another Prisma model
- Works seamlessly with existing Supabase Auth UUIDs

**Cons:**
- Invitation flow must be built manually (email sending, token expiry, accept/decline UI)
- Fine-grained ABAC (attribute conditions) requires more code
- Audit log must be designed and maintained by you
- No admin UI for non-developer role management
- Scaling to millions of teams requires explicit query optimization (indexes, pagination)

**Best for:** This boilerplate. Any project already using Prisma + Supabase Auth that wants maximum control and zero cost.

---

### 2. CASL

**Type:** Isomorphic authorization library (MIT, npm)

**How it works:** Define "abilities" (what subjects can do to objects) in TypeScript. `@casl/prisma` converts ability rules into Prisma `WhereInput` via `accessibleBy()`, so you can query only records a user can access.

```typescript
// Define abilities
const ability = defineAbilityFor(user);
ability.can('read', 'Post', { authorId: user.id }); // conditional

// Query with Prisma
const posts = await prisma.post.findMany({
  where: accessibleBy(ability).Post,
});
```

**Pros:**
- Same ability definitions work server-side and client-side
- Conditional permissions (`can('edit', 'Post', { authorId: user.id })`)
- `@casl/prisma` translates rules to Prisma WHERE clauses automatically
- Lightweight core (~6KB min+gzip)
- Active maintenance; `@casl/prisma` continues to support conditional Prisma filtering with `accessibleBy()`
- MIT license — no cost

**Cons:**
- Team/organization model still must be built with Prisma manually
- No UI components for role/member management
- No invitation flow — must implement separately
- Ability definitions can grow complex for large permission matrices
- No native Next.js App Router / RSC guide — must adapt general patterns

**Best for:** Projects needing fine-grained field/attribute-level permissions on top of a custom team model.

---

### 3. Permit.io

**Type:** External authorization service (cloud + self-hosted PDP)

**How it works:** Define policies (RBAC, ABAC, ReBAC, PBAC) in Permit.io's dashboard. Your app calls Permit.io's PDP (Policy Decision Point) for permit/deny decisions. Sync users and tenants via SDK or webhooks, then optionally embed Permit Elements for access requests or user management.

**Pricing (2026):**
- Community: Free — UI/API access for all authorization models, embeddable interfaces, unlimited PDP microservices, shared workspaces/environments
- Startup: From $5/mo — 25K MAU, 100 tenants, up to 5 environments, GitOps CI/CD, log forwarding
- Pro: From $25/mo — 50K MAU, 20K tenants, up to 50 environments, SoC2 Type II, 21-day audit retention, optional SSO add-on
- Enterprise: Custom — unlimited MAU/tenants, on-prem, HIPAA/GDPR

**Pros:**
- Policy editor UI — non-developers can manage permissions
- All four permission models in one service (RBAC, ABAC, ReBAC, PBAC)
- Local/Edge PDP deployment for low-latency decisions
- Audit and decision logs
- Permit Elements for embeddable user management UI
- Access requests and approvals can be embedded directly in your product
- Terraform/GitOps support

**Cons:**
- Network hop for permission checks (mitigated by Local PDP sidecar)
- Team/organization domain model still needs design; Permit.io tracks tenants
- Prisma-Permit Extension for filtering — not a native ORM replacement
- Requires syncing users/tenants between your DB and Permit.io

**Best for:** Complex permissions managed by non-developers. Products that need embedded approvals or self-serve access requests. Multi-regulation compliance (HIPAA, GDPR, SoC2).

---

### 4. WorkOS

**Type:** B2B identity platform (SaaS)

**How it works:** WorkOS provides Organizations, Memberships, Roles, and Permissions via API. AuthKit handles authentication. Admin Portal handles self-serve enterprise onboarding. FGA (Fine-Grained Authorization) now extends its RBAC model for resource-level access control.

**Pricing (2026):**
- AuthKit (User Management): Free up to 1M users; $2,500/mo per additional 1M
- SSO (SAML/OIDC): $125/connection (1–15); tiered discounts to $50/connection (101–200)
- Directory Sync (SCIM): Same tier pricing as SSO
- Radar (fraud): First 1,000 checks free; $100/mo per 50K checks
- Audit Logs: $5/org/mo (1-month retention); extended 12-month retention: +$50/org/mo; SIEM streaming: +$75/org/mo
- Custom Domain: $99/mo

**Pros:**
- Enterprise-grade SSO (SAML, OIDC) and SCIM Directory Sync
- AuthKit + Widgets provide polished auth UI
- Organizations, invitations, roles/permissions, and Admin Portal all fit the same B2B model
- WorkOS launched first-party FGA in February 2026, so RBAC and fine-grained auth can live under one vendor
- 1M users free on AuthKit
- Supabase can use WorkOS as a third-party auth provider without replacing your whole data layer

**Cons:**
- AuthKit adoption requires adjusting existing Supabase Auth flows
- Team data lives in WorkOS Organizations API, not your Prisma schema — requires sync strategy
- Vendor lock-in
- SSO/DirSync per-connection pricing can escalate quickly for enterprise customers

**Best for:** B2B SaaS where enterprise customers require SSO/SAML/SCIM. Consolidating auth + org + FGA in one vendor.

---

### 5. Clerk Organizations

**Type:** Authentication + organization SaaS

**How it works:** Clerk replaces Supabase Auth entirely. Organizations API provides multi-tenancy with prebuilt React components (`<OrganizationList>`, `<OrganizationProfile>`, `<CreateOrganization>`).

**Pricing (2026, updated Feb 5 2026):**
- Free: 100 MROs/app, up to 20 members/organization, admin/member roles, custom permissions, invitations; 50,000 MAUs free
- Pro: $25/mo — enterprise-grade auth (SAML, OIDC); $0.02/MAU after 10,000 MAUs
- B2B Authentication add-on: $1/MAO (Monthly Active Organization) after first 100 — unlocks unlimited organization members, verified domains, custom roles, Role Sets, auto-invitations
- Business: $250/mo (annual) — SOC2, priority support, 10 seats

**Pros:**
- Prebuilt components: org switcher, invite modal, member list, role picker
- Custom permissions included in free plan
- B2B add-on ($1/MAO) unlocks custom roles, Role Sets, verified domains, and auto-join/domain-restricted flows
- `auth().has({ permission: 'org:invoices:create' })` — clean permission API
- Native Next.js route protection integration
- Role Sets launched Jan 2026 — control available roles per organization

**Cons:**
- **Must replace Supabase Auth** — significant migration cost for existing projects
- No Prisma team models — all org data via Clerk API; need webhook sync to local DB
- Without the B2B add-on, orgs are capped at 20 members and only admin/member roles
- System permissions are not included in session claims; create custom permissions for server-side checks
- Prebuilt UI customization is limited

**Best for:** New projects or projects willing to migrate from Supabase Auth. Teams that want prebuilt organization UI without writing it themselves.

---

### 6. Supabase RLS (Row Level Security)

**Type:** PostgreSQL database-level policy enforcement

**How it works:** Enable RLS on tables; write PostgreSQL policies that reference `auth.uid()`. Supabase client SDK calls respect these policies automatically, but Prisma queries do not automatically participate in that same request-scoped auth model.

**Pricing:** Included with Supabase (free tier: 500MB DB, 2 projects; Pro: $25/mo)

**Pros:**
- Permission enforcement at the database layer — bypassing application code impossible via Supabase SDK
- Native integration with Supabase Auth JWT (`auth.uid()`, `auth.jwt()`)
- No extra cost
- Policies expressed as SQL — reviewable in Supabase dashboard

**Cons:**
- Prisma-based app code does not automatically inherit per-user Supabase RLS context
- Combining Prisma + RLS usually creates two separate enforcement paths to maintain
- Complex policy debugging is difficult
- Team/organization model still requires separate Prisma implementation
- Testing RLS policies requires a separate test framework

**Best for:** Projects using Supabase client SDK directly (without Prisma). Not recommended for this boilerplate.

---

## Invitation Flow Patterns Comparison

| Pattern | How it Works | Pros | Cons | Best For |
|---------|-------------|------|------|----------|
| **Email + Signed Token** | Generate UUID token, store in DB with expiry, send email with `/invite/accept?token=xxx` | Most common, trackable, revocable | Requires email service | Custom Prisma (recommended) |
| **Magic Link** | Short-lived JWT link sent to invitee email | Frictionless UX | Link theft risk; harder to revoke mid-flow | CASL, WorkOS |
| **Join Code** | Short alphanumeric code, optional expiry | No email needed; shareable | Code leak = unlimited joins without audit | Slack-style teams |
| **Domain Auto-Join** | Users with matching email domain auto-join org | Frictionless for B2B | Unrelated users with same domain gain access | Clerk Verified Domains, WorkOS |
| **Admin-Initiated** | Admin adds email; user gets notified but no token | Simplest implementation | User may not know they were added | Internal tools |

## Decision Summary

| Situation | Recommendation |
|-----------|---------------|
| New project, this exact boilerplate | Custom Prisma RBAC |
| Need ABAC (attribute conditions) on top of RBAC | CASL + Custom Prisma team model |
| Non-developers manage permissions | Permit.io |
| Enterprise customers require SSO/SAML | WorkOS |
| Want prebuilt org UI, willing to replace auth | Clerk |
| Using Supabase SDK directly (no Prisma) | Supabase RLS |

## Other 2026 Competitors to Watch

- **Stytch B2B Auth** — strong organization/member primitives with B2B-first APIs, org-specific login flows, and enterprise SSO.
- **Logto Organizations** — open-core identity stack with organizations, invitations, org roles, and enterprise SSO linkage.
