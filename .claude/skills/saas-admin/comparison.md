# Admin Panel Approaches - Detailed Comparison

Last verified: March 12, 2026.

## Quick Reference

| Approach | Best for | 2026 notes | Pricing signal | App Router fit | Prisma fit |
|----------|----------|------------|----------------|----------------|------------|
| **Custom (shadcn/ui)** | Teams that want full control and stack consistency | Best default for this boilerplate | Free, dev time only | Native | Native |
| **next-admin 8.4.2** | Fast Prisma CRUD with minimum scaffolding | Now framework-agnostic: Next.js, Remix, TanStack Start; Tailwind v4 support added | Free, MIT | Strong | Strong |
| **React Admin 5.14.4** | API-first admin with mature list/show/edit patterns | `shadcn-admin-kit` released as separate OSS library; `<DataTable>` in 5.8; B&W theme in 5.6; February 2026 update | OSS free, EE paid | Medium | Via API |
| **Refine 5.0.10** | Headless App Router admin with providers | Strong Next.js and Supabase story | Framework free, AI builder separate | Strong | Via provider/API |
| **AdminJS 7.8.17** | Separate Node-based back office | Still best when a dedicated admin service is acceptable | Core free, addons/services paid | Weak | Strong with adapter |
| **Retool** | Non-engineers building internal tools | Free tier (5 users, 500 workflow runs/mo, 20 agent hours); Team $12/$7; Business $65/$18 | Paid as team grows | Separate product | Direct DB or API |
| **Tremor 3.18.7** | Charts on top of custom admin | Acquired by Vercel in January 2025; `@tremor/react` npm package now largely archived; migrate to shadcn/ui charts or Recharts | Free, MIT (archived) | Native | N/A |

## 1. Custom Admin (shadcn/ui + Server Components + Server Actions)

**Verdict**: Recommended for this boilerplate.

### Why it wins here

- Reuses your existing auth, Prisma, Supabase, and design system.
- Keeps business logic in the same codebase and type system.
- Works naturally with App Router, route groups, and Server Actions.
- Avoids introducing REST endpoints unless you actually need them.

### Strengths

- Maximum control over UX, RBAC, audit logging, and data fetches.
- Best fit for Prisma 6 and Supabase SSR helpers.
- Zero framework lock-in.
- Easy to layer in `@tanstack/react-table`, Recharts, or Tremor.

### Weaknesses

- More initial build time than schema-driven tools.
- Bulk tools, exports, impersonation, and audit UIs are all yours to design.

### Best choice when

- Your engineering team owns the admin.
- You want the admin to feel like the rest of the product.
- You are already comfortable with Server Components and Prisma queries.

## 2. next-admin (`@premieroctet/next-admin@8.4.2`)

**Verdict**: Best fast path to CRUD when Prisma is the source of truth.

### Why people pick it

- Reads Prisma models and generates an admin quickly.
- Official `appRouter` support makes it much easier to fit into modern Next.js than older Next-only admin tools.
- Supports auth wrappers, custom pages, field config, and translations.
- Now **framework-agnostic**: adapters for Next.js (App Router + Pages Router), Remix, and TanStack Start.
- **Tailwind v4** support added (uses CSS variables instead of preset config).
- CLI scaffold: `npx @premieroctet/next-admin-cli@latest init`

### Tradeoffs

- Prisma-centric by design. If your admin data comes from multiple services, it gets awkward fast.
- RBAC, audit logging, and advanced workflow UI still need custom work.
- UI quality is serviceable, not standout.
- Tailwind v4 dark mode must be configured as a variant named `dark` (not the v3 class strategy).

### Best choice when

- You need admin CRUD today.
- Your admin maps closely to Prisma tables.
- You are okay customizing around a generated core.

## 3. React Admin (`react-admin@5.14.4`)

**Verdict**: Best mature framework when you already have, or are willing to build, admin APIs.

### What changed recently

- **React Admin 5.5**: React 19 compatibility, Material-UI v6, React Router v7 support.
- **React Admin 5.6**: B&W theme — a high-contrast black-and-white palette inspired by shadcn/ui.
- **React Admin 5.8**: `<DataTable>` component — a modern, drop-in replacement for `<Datagrid>` with column hiding, reordering, and row selection.
- **React Admin 5.13**: `<ArrayInput>` dramatically faster via fine-grained react-hook-form subscriptions; Node.js compatibility improvements.
- **React Admin 5.14**: TanStack Router support, but the common Next.js integration still mounts the admin as a client SPA.
- **shadcn-admin-kit**: A separate open-source library by Marmelab — components built with shadcn/ui on top of the react-admin headless core. Use this instead of theming Material UI if you want first-class shadcn styling. ([shadcn-admin-kit docs](https://marmelab.com/shadcn-admin-kit/))
- **February 2026 update**: AI-powered `<FormFillerButton>` in Enterprise Edition; continued shadcn/ui integration improvements.

### Strengths

- Deep ecosystem and battle-tested admin patterns.
- Excellent list, edit, relation, filter, and data-provider abstractions.
- Enterprise Edition covers RBAC, audit, realtime, search, and more.

### Weaknesses

- Still API-first. Server Actions are not the primary integration path.
- Client-heavy in App Router projects.
- Requires theme work if you want a fully native shadcn feel.

### Best choice when

- You already expose stable admin APIs.
- You want a polished framework and can accept the SPA boundary.
- Enterprise admin modules are cheaper than building them yourself.

## 4. Refine (`@refinedev/core@5.0.10`)

**Verdict**: Best framework option if App Router fit matters more than batteries-included UI.

### Why it stands out

- Good official Next.js routing guidance.
- Headless approach lets you keep shadcn/ui instead of adopting another visual system.
- Strong Supabase provider story for auth and data workflows.
- Resource and access-control abstractions are flexible without forcing a single UI kit.

### Tradeoffs

- More concepts to learn than a pure custom build.
- The refine.dev pricing page is now about the AI builder product; the framework itself remains free and MIT-licensed.
- You still need to think carefully about where Prisma, Supabase, and external APIs meet.

### Best choice when

- You want an admin framework, but not a fully opinionated UI.
- SSR/App Router fit matters.
- Your team is comfortable with provider-driven architecture.

## 5. AdminJS (`adminjs@7.8.17`)

**Verdict**: Best when you can run admin separately from the customer-facing Next.js app.

### 2025-2026 reality check

- AdminJS remains strong with the Prisma adapter.
- Official server integrations are still Node-focused: Express, Fastify, Nest, Koa, and Hapi.
- The AdminJS 7.x line remains ESM-only.
- Auth providers and theme customization improved, but it still is not a clean App Router-native embed.

### Strengths

- Excellent schema-driven CRUD from Prisma resources.
- Strong plugin and action model.
- Good fit for internal back offices that do not need to look like the product UI.

### Weaknesses

- Separate service or custom Node server is usually required.
- Styling diverges from shadcn/ui unless you do extra work.
- Manual work is still needed for fine-grained RBAC and product-specific workflows.

### Best choice when

- A separate admin deployment is acceptable.
- You want fast schema-driven CRUD over a dedicated internal service.

## 6. Retool

**Verdict**: Best for operations/support teams who value speed over stack purity.

### What changed recently

- Retool now has a **Free tier**: up to 5 users, unlimited apps, 500 workflow runs/month, 20 agent hours.
- **Team plan**: $12/month per standard user, $7/month per end user (standard users build/edit; end users only use apps).
- **Business plan**: $65/month per standard user, $18/month per end user. Adds audit logging, compliance features.
- **Enterprise**: custom pricing.
- Workflows are per-run (Free: 500/mo, Team: 5,000/mo). Agent hours are priced separately. Annual billing typically ~20% cheaper than monthly.

### Strengths

- Fastest path for non-engineers.
- Direct connectors to Postgres, Supabase, REST, GraphQL, and many SaaS tools.
- Built-in approvals, workflows, and access controls.

### Weaknesses

- Separate product, separate UX, and vendor lock-in.
- Seat costs compound as the audience grows.
- Deep product-specific workflows often drift back toward custom code anyway.

### Best choice when

- Your admin lives outside the main app.
- Ops/support owns most internal workflows.
- Speed to first tool matters more than long-term ownership.

## 7. Tremor (`@tremor/react@3.18.7`)

**Verdict**: Use shadcn/ui charts or Recharts directly — Tremor npm is now archived.

### 2025 status

- Tremor was **acquired by Vercel in January 2025**. The `@tremor/react` npm package (3.18.7) is now largely archived and no longer actively maintained.
- Vercel integrated the Tremor design philosophy into shadcn/ui's chart components (built on Recharts). Use those instead for new projects.
- Existing Tremor installs continue to work but should be migrated to shadcn/ui charts on the next upgrade.

### Replacement

```bash
# Instead of @tremor/react, use shadcn/ui chart components
npx shadcn@latest add chart
```

shadcn/ui chart components (powered by Recharts) cover the same KPI cards, bar charts, line charts, area charts, and trend views that Tremor provided.

### Still acceptable as a short-term add-on

- If you have an existing Tremor dependency and migration is low priority, it continues to work with Tailwind CSS v3.
- Do not add new Tremor dependencies to greenfield projects in 2026.

## New Competitors Worth Watching

### ToolJet

- Good option when you want a Retool-like internal tool with self-hosting and open-source positioning.
- Still better as a separate internal-tool surface than as an embedded part of the main Next.js app.

### Appsmith

- Another strong external builder for internal tooling.
- Similar tradeoff profile to Retool: fast to build, but separate from your product UI and code ownership model.

## Comparison Matrix

| Approach | Time to first admin page | Time to production-ready admin | Long-term flexibility |
|----------|--------------------------|--------------------------------|----------------------|
| Custom | 2-4h | 2-5 days | Highest |
| next-admin | 30-60m | 1-2 days | Medium |
| React Admin | 2-4h plus API work | 2-4 days | High |
| Refine | 3-6h | 2-4 days | High |
| AdminJS | 4-8h | 2-4 days | Medium |
| Retool | 1-2h | 1 day | Low to medium |

## Recommendation Summary

| Scenario | Recommended approach |
|----------|----------------------|
| Stay fully inside the existing stack | Custom admin |
| Need schema-driven Prisma CRUD now | next-admin |
| Already have admin APIs and want a mature framework | React Admin |
| Want a framework but still want shadcn/ui and App Router-friendly patterns | Refine |
| Comfortable with a separate Node admin service | AdminJS |
| Need a separate low-code ops tool | Retool / ToolJet / Appsmith |
