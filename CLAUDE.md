# CLAUDE.md — SaaS Workflow Boilerplate

Context document for Claude Code. This project is a **skill reference library**, not application code.

## Project Overview

A collection of 21 Claude Code skills (slash commands) that guide users through building SaaS applications. Each skill provides service comparisons, setup guides, code examples, migration paths, and pricing analysis targeting the Next.js + TypeScript + Prisma ecosystem.

## Tech Stack (Default — configurable via `/saas-initialize`)

| Area | Technology | Version |
|------|-----------|---------|
| Framework | Next.js (App Router) | 16.1.6 |
| Runtime | React | 19.x |
| Language | TypeScript (strict) | 5.7+ |
| Auth + DB | Supabase Auth (`@supabase/ssr`) | — |
| ORM | Prisma | 6.x |
| Payments | Polar (`@polar-sh/sdk`) | 0.43+ |
| Rate Limiting | Upstash Redis (`@upstash/ratelimit`) | — |
| UI | Tailwind CSS v3 + shadcn/ui (new-york) | — |
| Package Manager | npm (local scope) | — |

Run `/saas-initialize` to select different services (e.g., Stripe instead of Polar). The table above updates to reflect your choices.

## Project Structure

```
├── .claude/
│   ├── skills/
│   │   ├── README.md                 # Skill catalog, dependency graph, suggested order
│   │   ├── CONTRIBUTING.md           # Authoring guide for new skills
│   │   ├── _template/                # Skeleton files for new skills (8 files)
│   │   ├── saas-infra/               # BaaS, rate limiting, object storage
│   │   ├── saas-billing/             # Subscription billing
│   │   ├── saas-email/               # Transactional email
│   │   ├── saas-team/                # Teams + RBAC
│   │   ├── saas-admin/               # Admin panel
│   │   ├── saas-i18n/                # Internationalization
│   │   ├── saas-notification/        # Push & in-app notifications
│   │   ├── saas-search/              # Full-text search
│   │   ├── saas-analytics/           # Product analytics
│   │   ├── saas-monitoring/          # Error tracking & observability
│   │   ├── saas-seo/                 # SEO optimization
│   │   ├── saas-caching/             # Caching strategies
│   │   ├── saas-api-design/          # API patterns (REST, tRPC, GraphQL)
│   │   ├── saas-background-jobs/     # Background job processing
│   │   ├── saas-feature-flags/       # Feature flag management
│   │   ├── saas-testing/             # Unit, integration, E2E testing
│   │   ├── saas-security/            # Security hardening
│   │   ├── saas-ci-cd/               # CI/CD pipelines
│   │   ├── saas-initialize/          # Interactive stack selector (meta)
│   │   ├── saas-init/                # Setup advisor (meta, read-only)
│   │   └── saas-status/              # Applied skill scanner (meta, read-only)
│   └── commands/
│       └── commit.md                 # Git commit workflow
├── CLAUDE.md                         # This file — project context for Claude Code
├── README.md                         # Documentation (English)
└── README-ko.md                      # Documentation (Korean)
```

## How to Use

1. Copy `.claude/skills/` into your own Next.js project, or clone this repo and start building on top of it
2. Run `/saas-initialize` to select your core stack (BaaS, payments, rate limiting)
3. Run `/saas-init` to get a personalized skill execution order for your SaaS type
4. Execute skills one at a time: `/saas-billing`, `/saas-email`, `/saas-analytics`, etc.
5. Each skill walks you through: service comparison → setup → code examples → verification

## Claude Code Skills (21)

| Skill | Description |
|-------|-------------|
| `/saas-initialize` | Interactive stack selector: asks about BaaS, payments, rate limiting → updates CLAUDE.md + .env.local |
| `/saas-infra` | Configure BaaS (Supabase/Firebase/Neon), rate limiting (Upstash), and object storage |
| `/saas-billing` | Set up subscription billing with Stripe, Polar, Creem, Paddle, or Lemon Squeezy |
| `/saas-email` | Add transactional email with Resend, SES, SendGrid, Postmark, Mailgun, or Plunk |
| `/saas-team` | Add teams, organizations, and role-based access control |
| `/saas-admin` | Scaffold an admin panel for user and subscription management |
| `/saas-i18n` | Add internationalization and locale-aware routing |
| `/saas-notification` | Add push and in-app notification infrastructure |
| `/saas-search` | Add full-text search with Algolia, Meilisearch, Typesense, Orama, or PostgreSQL FTS |
| `/saas-analytics` | Add product analytics with PostHog, Mixpanel, Amplitude, GA4, Plausible, or Umami |
| `/saas-monitoring` | Add error tracking and observability with Sentry, Datadog, Axiom, or BetterStack |
| `/saas-seo` | Configure metadata, sitemaps, OG images, and structured data |
| `/saas-caching` | Add caching strategies for API routes, Server Components, and data layers |
| `/saas-api-design` | Add typed API patterns: REST route handlers, tRPC, or GraphQL |
| `/saas-background-jobs` | Add background job processing with Inngest, Trigger.dev, or BullMQ |
| `/saas-feature-flags` | Add feature flag management with LaunchDarkly, Flagsmith, PostHog, or Statsig |
| `/saas-testing` | Add unit, integration, and E2E testing with Vitest, Playwright, and Testing Library |
| `/saas-security` | Harden CSP, CORS, OWASP protections, auth, and Supabase RLS |
| `/saas-ci-cd` | Configure CI/CD pipelines with Vercel, GitHub Actions, or Railway |
| `/saas-init` | Personalized setup advisor: recommends skill order by SaaS type |
| `/saas-status` | Scan codebase to detect which skills are already applied |

See `.claude/skills/README.md` for the full dependency graph and SaaS type-specific orders.

## Skill File Structure

Each standard skill folder contains 8 documents:

| File | Purpose |
|------|---------|
| `SKILL.md` | Skill definition — pre-flight, workflow, verification, rollback |
| `overview.md` | Architecture overview, decision trees, tradeoffs |
| `comparison.md` | Side-by-side service comparison with 2025-2026 pricing |
| `examples.md` | Production-ready code examples for Next.js 16 + Prisma 6 + Supabase |
| `setup-guide.md` | Step-by-step integration guide |
| `migration.md` | Migration paths from other providers |
| `pricing.md` | Cost modeling and pricing tier analysis |
| `faq.md` | Common questions and edge cases |

Meta skills (`saas-initialize`, `saas-init`, `saas-status`) use a reduced pattern.

## Reference Patterns

Skills generate code following these conventions:

- **Server Components first**: `'use client'` only when interaction is needed
- **Server Actions**: `'use server'` + `requireAuth()` + `checkRateLimit()` + zod + Prisma + `revalidatePath()`
- **Auth helpers**: `getCurrentUser()` (cached), `requireAuth()` (throws)
- **Payment abstraction**: `PaymentGateway` interface with mock fallback
- **Rate limiting**: Upstash sliding window + in-memory fallback with presets
- **Import alias**: `@/` prefix (`@/lib/...`, `@/components/...`)
- **Error handling**: Server Actions return `{ error: string }` or `{ success: true }`
- **Environment variables**: Client-side uses `NEXT_PUBLIC_` prefix

## Adding New Skills

See `.claude/skills/CONTRIBUTING.md` for the authoring guide. A template is at `.claude/skills/_template/`.
