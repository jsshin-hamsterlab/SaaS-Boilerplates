# Feature Flags Overview

Feature flags (also called feature toggles or feature gates) let you decouple code deployment from feature release. You ship code to production in a disabled state, then enable it for users without a new deployment. This overview covers why they matter, the core patterns, and a 2026 decision flowchart for this boilerplate.

## Why Feature Flags Matter for SaaS

1. **Safe rollouts** — Enable a feature for 1% of users, watch error rates, then ramp to 100%.
2. **Subscription gating** — Gate features behind STARTER or PRO plans at the flag layer rather than scattering `if subscription.planId === 'PRO'` checks across the codebase.
3. **Kill switches** — Disable a broken feature instantly without a redeploy.
4. **A/B testing** — Serve different UI variants to different user segments and measure which converts better.
5. **Trunk-based development** — Ship unfinished features behind a flag so long-lived branches are not needed.

## Core Concepts

### Flag Types

| Type | Description | Example |
|---|---|---|
| **Boolean** | Simple on/off | `new-dashboard` enabled for beta users |
| **String / multivariate** | Return one of N string values | `pricing-page-variant`: `"control"`, `"v1"`, `"v2"` |
| **Number** | Return a numeric value | `max-upload-mb`: `10`, `50`, `100` |
| **JSON** | Return structured config | `feature-config`: `{ "limit": 5, "cta": "Upgrade" }` |

### Targeting Rules

- **User ID** — Stable hash-based targeting so the same user always gets the same variant.
- **Attribute-based** — Target by email domain, plan, country, or any custom property.
- **Percentage rollout** — Assign a flag to X% of users deterministically.
- **Environment** — Separate flag states for `development`, `staging`, `production`.

### Evaluation Locations

| Location | Latency | When to use |
|---|---|---|
| **Server Component** | SDK call on server, no client bundle impact | Most feature gating |
| **Server Action** | SDK call on server before mutation | Action-level feature gating |
| **Middleware** | Edge evaluation, sub-millisecond with Edge Config | Route-level gating, A/B redirect |
| **Client Component** | SDK call in browser | Real-time updates, interactive toggles |

## Feature Flag Architecture for This Boilerplate

```
src/lib/flags/
├── index.ts          # Re-exports flag client and typed flag keys
├── client.ts         # SDK initialization (server-only)
├── keys.ts           # TypeScript-safe flag key definitions
└── middleware.ts     # Edge-compatible flag evaluation (if using Edge Config)
```

The `src/lib/flags/client.ts` file must be `server-only` to prevent SDK credentials from leaking to the client bundle.

## 2026 Decision Flowchart

```text
START
|
|-- Already on Vercel and want zero-latency flags with no extra SaaS cost?
|   `-- Vercel Edge Config (+ Vercel Flags SDK)
|       Note: flags managed as JSON in Edge Config, not a flag-management UI
|
|-- Need a full flag management UI with targeting rules and audit logs?
|   |
|   |-- Also need analytics, session replay, and A/B testing in one platform?
|   |   |
|   |   |-- Generous free tier and open-source friendly?
|   |   |   `-- PostHog
|   |   |
|   |   `-- Need statistical rigor, Statsig's warehouse-native analytics?
|   |       `-- Statsig
|   |
|   |-- Need open-source self-hosted or a low-cost cloud option?
|   |   `-- Flagsmith
|   |       (50K req/mo free on cloud, unlimited self-hosted OSS)
|   |
|   |-- Enterprise needs: SAML, audit logs, approval workflows, SLAs?
|   |   |
|   |   |-- Willing to self-host for free or pay $75/seat cloud?
|   |   |   `-- Unleash
|   |   |
|   |   `-- Need managed SaaS with enterprise support contracts?
|   |       `-- LaunchDarkly
|   |
|   `-- Need the simplest managed SaaS for a solo developer?
|       `-- PostHog (free up to 1M flag requests/mo)
|
`-- Not sure yet?
    `-- Start with Vercel Edge Config (free, zero deps) or PostHog (free tier)
        and migrate when you have clearer requirements
```

## Subscription-Tier Gating Pattern

This boilerplate ships with `STARTER` ($9/mo) and `PRO` ($29/mo) Polar plans. The recommended pattern for subscription gating is:

1. Load the current user's subscription from Prisma in the Server Component or Server Action.
2. Pass the plan ID as a targeting attribute to the flag SDK.
3. Define targeting rules in the flag management UI that return `true` only for `PRO` users.

This keeps business logic in the flag dashboard rather than scattered across component files, making plan-tier changes a dashboard operation, not a code change.

## What This Skill Does Not Cover

- **Experimentation statistics** — Proper A/B test analysis requires a stats engine. Statsig and PostHog both ship one; for LaunchDarkly you need Experimentation add-on.
- **Mobile SDKs** — All examples here target Next.js server and browser environments.
- **Custom flag storage in Prisma** — If you want to self-host flag data in your own Postgres, see the Unleash section in `comparison.md`. Adding a custom `FeatureFlag` table to `prisma/schema.prisma` is outside this skill's scope but is straightforward.
