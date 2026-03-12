# saas-init — Skill Catalog and SaaS Type Presets

Reference document for `/saas-init`. Contains the full 20-skill catalog, per-type recommended sequences, and dependency reasoning.

---

## Full Skill Catalog

### Infrastructure & Core

| Skill | Purpose | Key Choices |
|-------|---------|-------------|
| `saas-infra` | BaaS, database, rate limiting, object storage | Supabase / Firebase / Neon, Upstash / Momento, S3 / R2 |
| `saas-billing` | Subscription payments, webhooks, checkout | Polar, Stripe, Creem, Paddle, Lemon Squeezy, Chargebee |

### Features

| Skill | Purpose | Key Choices |
|-------|---------|-------------|
| `saas-email` | Transactional email (welcome, receipts, alerts) | Resend, SES, SendGrid, Postmark, Mailgun, Plunk |
| `saas-team` | Multi-tenant orgs, RBAC, member invites | Custom Prisma, CASL, Permit.io, WorkOS, Clerk, Supabase RLS |
| `saas-admin` | Internal admin panel for data management | Custom shadcn/ui, next-admin, AdminJS, React Admin, Refine |
| `saas-i18n` | Multi-language support, locale routing | next-intl, Paraglide, Lingui, react-intl, Tolgee |
| `saas-notification` | Push and in-app notifications | Novu, OneSignal, FCM, Knock, Engagespot |
| `saas-search` | Full-text search with faceting/filtering | Algolia, Meilisearch, Typesense, Orama, PostgreSQL FTS |

### Optimization

| Skill | Purpose | Key Choices |
|-------|---------|-------------|
| `saas-analytics` | Product analytics, funnels, session replay | PostHog, Mixpanel, Amplitude, GA4, Plausible, Umami |
| `saas-monitoring` | Error tracking, APM, logging, uptime | Sentry, Datadog, Axiom, BetterStack, LaunchDarkly Observability |
| `saas-seo` | Metadata, sitemaps, OG images, Core Web Vitals | next-sitemap, native Next.js metadata API |
| `saas-caching` | Response and data caching layer | Upstash Redis, Vercel KV, custom in-memory |
| `saas-api-design` | API structure, versioning, type safety | REST route handlers, tRPC, GraphQL Yoga, OpenAPI |
| `saas-background-jobs` | Async job queues, scheduled tasks, retries | Inngest, Trigger.dev, BullMQ, QStash, Quirrel |
| `saas-feature-flags` | Progressive rollout, A/B testing, kill switches | LaunchDarkly, Flagsmith, PostHog, Statsig, Unleash |

### Development Lifecycle

| Skill | Purpose | Key Choices |
|-------|---------|-------------|
| `saas-testing` | Unit, integration, and E2E test infrastructure | Vitest, Jest, Playwright, Cypress, MSW, Testing Library |
| `saas-security` | CSP, CORS, OWASP hardening, Supabase RLS | Helmet, Arcjet, manual middleware, Supabase RLS policies |
| `saas-ci-cd` | Automated test, build, and deploy pipelines | Vercel, GitHub Actions, Docker, Coolify, Railway |

### Meta (this skill set)

| Skill | Purpose |
|-------|---------|
| `saas-init` | Advisor: plan skill application order for your SaaS type |
| `saas-status` | Diagnostic: detect which skills are already applied |

---

## Dependency Reasoning

Some skills have hard or soft dependencies:

| Skill | Requires | Reason |
|-------|----------|--------|
| `saas-billing` | `saas-infra` | Needs database (Prisma + Supabase) for Subscription model |
| `saas-team` | `saas-infra` | Needs database for Team/Membership models |
| `saas-admin` | `saas-infra` | Needs database access; often needs auth |
| `saas-notification` | `saas-email` (soft) | Email channel often used alongside push |
| `saas-analytics` | none | Can be added at any point |
| `saas-monitoring` | none | Can be added at any point; earlier is better |
| `saas-caching` | `saas-infra` (soft) | Often uses the same Upstash Redis instance |
| `saas-background-jobs` | `saas-infra` | Needs a queue backend, often shares Redis |
| `saas-ci-cd` | `saas-testing` (soft) | CI pipelines are most useful once tests exist |
| `saas-security` | `saas-infra` | RLS policies require database; CSP requires running app |
| `saas-testing` | none | Can be added at any stage |
| `saas-search` | `saas-infra` | Needs data to index, typically after models exist |

All other skills (`saas-email`, `saas-i18n`, `saas-seo`, `saas-feature-flags`, `saas-api-design`) have no hard dependencies and can be applied independently after `saas-infra`.

---

## Per-Type Recommended Sequences

> These sequences are advisory. Apply skills in any order that suits your project. The sequences reflect what is typically most impactful earliest for each SaaS shape.

### B2B SaaS

Focus: org management, billing, internal tooling, reliability.

```
1.  saas-infra           — database, auth, rate limiting foundation
2.  saas-billing         — revenue from day one
3.  saas-team            — multi-tenant orgs and RBAC
4.  saas-admin           — internal ops panel for managing customers
5.  saas-email           — onboarding, billing receipts, alerts
6.  saas-security        — harden for enterprise buyers
7.  saas-monitoring      — catch production errors early
8.  saas-analytics       — measure activation and retention
9.  saas-testing         — prevent regressions as team grows
10. saas-ci-cd           — automate deployment pipeline
```

Optional additions (order flexible): `saas-api-design`, `saas-background-jobs`, `saas-feature-flags`, `saas-caching`, `saas-i18n`, `saas-notification`

### B2C SaaS

Focus: growth, retention, discoverability, user engagement.

```
1.  saas-infra           — database, auth, rate limiting foundation
2.  saas-billing         — monetize users early
3.  saas-email           — user lifecycle emails (welcome, churn prevention)
4.  saas-analytics       — understand user behavior and funnels
5.  saas-seo             — organic growth channel
6.  saas-notification    — re-engagement and push alerts
7.  saas-security        — protect user data
8.  saas-monitoring      — catch errors before users report them
9.  saas-testing         — prevent regressions
10. saas-ci-cd           — ship faster and safer
```

Optional additions (order flexible): `saas-i18n`, `saas-search`, `saas-feature-flags`, `saas-background-jobs`, `saas-caching`

### Developer Tool

Focus: API quality, reliability, documentation, developer trust.

```
1.  saas-infra           — database, auth, rate limiting foundation
2.  saas-billing         — usage-based or seat billing
3.  saas-api-design      — versioned, typed, documented API surface
4.  saas-email           — API key alerts, usage notifications
5.  saas-monitoring      — trace API errors and latency
6.  saas-security        — API key scoping, rate limits, CSP
7.  saas-testing         — test all API contracts
8.  saas-ci-cd           — continuous delivery with zero downtime
```

Optional additions (order flexible): `saas-background-jobs`, `saas-analytics`, `saas-feature-flags`, `saas-caching`, `saas-admin`

### Marketplace

Focus: dual-sided users, content discovery, transactions, trust.

```
1.  saas-infra           — database, auth, rate limiting foundation
2.  saas-billing         — platform payments and payout splits
3.  saas-team            — seller orgs and buyer accounts
4.  saas-search          — product/service discovery is core UX
5.  saas-email           — order confirmations, seller notifications
6.  saas-notification    — bid alerts, message notifications
7.  saas-security        — fraud prevention, RLS for multi-tenant data
8.  saas-monitoring      — catch transaction errors early
9.  saas-testing         — test checkout and search flows
10. saas-ci-cd           — deploy frequently with confidence
```

Optional additions (order flexible): `saas-analytics`, `saas-seo`, `saas-i18n`, `saas-admin`, `saas-background-jobs`, `saas-caching`

### Internal Tool

Focus: team productivity, access control, operational visibility.

```
1.  saas-infra           — database, auth foundation
2.  saas-admin           — data management UI for internal users
3.  saas-team            — role-based access for different departments
4.  saas-email           — system alerts and digest reports
5.  saas-monitoring      — operational visibility
6.  saas-security        — internal access hardening, audit logging
7.  saas-testing         — regression safety for ops workflows
8.  saas-ci-cd           — consistent deploys for internal teams
```

Optional additions (order flexible): `saas-background-jobs`, `saas-analytics`, `saas-notification`, `saas-api-design`

---

## Checklist Output Format

When `/saas-init` runs, it produces a checklist in the recommended sequence order for the chosen SaaS type:

```
SaaS Type: B2B SaaS
Detected skills are marked [x]. Undetected skills are marked [ ].

 #  Skill                 Status      Evidence
 1  saas-infra            [x]         SUPABASE_URL in .env.sample, @supabase/ssr in package.json
 2  saas-billing          [x]         @polar-sh/sdk in package.json, Subscription model in schema.prisma
 3  saas-team             [ ]         No markers detected
 4  saas-admin            [ ]         No markers detected
 5  saas-email            [ ]         No markers detected
 6  saas-security         [ ]         No markers detected
 7  saas-monitoring       [ ]         No markers detected
 8  saas-analytics        [ ]         No markers detected
 9  saas-testing          [ ]         No markers detected
10  saas-ci-cd            [ ]         No markers detected

Recommended next skill: saas-team
Reason: saas-infra is satisfied; saas-team is the next unapplied skill in the B2B sequence.

Run `/saas-team` to add multi-tenant orgs and RBAC.

Note: This checklist is based on heuristic marker detection. Verified status may differ.
```
