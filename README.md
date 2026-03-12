# SaaS Workflow Boilerplate for Claude Code

[Korean / 한국어](./README-ko.md)

A collection of **21 Claude Code skills** (slash commands) that guide you through building a production-ready SaaS application step by step. This is not a code generator — it's an interactive workflow system where Claude Code acts as your pair-programming partner, comparing services, writing setup code, and verifying each integration.

## What This Is

Traditional boilerplates give you a folder of starter code. This project gives you **structured workflows** instead:

- Each skill (`/saas-billing`, `/saas-email`, `/saas-analytics`, ...) is a Claude Code slash command
- Running a skill starts an interactive session: service comparison, setup guidance, code examples, migration paths
- Skills are **additive** — apply them one at a time on top of your existing codebase
- Every skill includes verification steps so you know the integration actually works

## Tech Stack

Skills target the **Next.js 16 + TypeScript** stack, but **each skill lets you compare and choose** from multiple service providers:

| Area | Default | Options via Skills |
|------|---------|-------------------|
| Framework | [Next.js 16](https://nextjs.org/) (App Router) | — |
| Auth + DB | [Supabase](https://supabase.com/) | Firebase, Neon (`/saas-infra`) |
| ORM | [Prisma 6](https://www.prisma.io/) | — |
| Payments | [Polar](https://polar.sh/) | Stripe, Paddle, Lemon Squeezy, Creem, Chargebee (`/saas-billing`) |
| Rate Limiting | [Upstash](https://upstash.com/) Redis | Momento, Arcjet (`/saas-infra`, `/saas-security`) |
| UI | [Tailwind CSS](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/) | — |

Run `/saas-initialize` to interactively select your core stack. Each skill then walks you through comparing alternatives and switching if needed.

---

## Quick Start

### Prerequisites

| Tool | Install |
|------|---------|
| Claude Code | `npm install -g @anthropic-ai/claude-code` |

### Usage

```bash
# 1. Clone this skill library
git clone <repository-url>
cd saas-boilerplate

# 2. Open in Claude Code
claude

# 3. Select your stack interactively
/saas-initialize

# 4. Get a personalized setup order
/saas-init
```

Alternatively, copy the `.claude/skills/` folder into your existing project to use the skills there.

---

## Claude Code Skills

Open this project in Claude Code and run any skill as a slash command.

### How It Works

1. Run `/saas-init` to get a personalized setup order based on your SaaS type
2. Execute skills one at a time: `/saas-billing`, `/saas-email`, `/saas-analytics`, etc.
3. Each skill walks you through: service comparison → setup → code examples → verification
4. Review diffs, run verification checks, then move on to the next skill

### Safety Principles

- Every skill scans project state before making changes
- Changes are **additive-only** — existing logic is never deleted
- Regression checks and rollback instructions are included for file modifications
- Skills operate independently, though some have soft dependencies

### Available Skills (21)

Each standard skill folder contains 8 documents: `SKILL.md`, `overview.md`, `comparison.md`, `examples.md`, `setup-guide.md`, `migration.md`, `pricing.md`, `faq.md`

Meta skills (`saas-init`, `saas-status`) are read-only advisors that never modify files.

#### Infrastructure & Core

| Command | Purpose | Services Compared |
|---------|---------|-------------------|
| `/saas-infra` | BaaS, rate limiting, object storage | Supabase, Firebase, Neon, Upstash, R2, S3 |
| `/saas-billing` | Subscription billing and payment webhooks | Stripe, Polar, Lemon Squeezy, Paddle, Creem, Chargebee |

#### Features

| Command | Purpose | Services Compared |
|---------|---------|-------------------|
| `/saas-email` | Transactional email | Resend, AWS SES, SendGrid, Postmark, Mailgun, Plunk |
| `/saas-team` | Teams/organizations + RBAC | Custom Prisma, CASL, Permit.io, WorkOS, Clerk |
| `/saas-admin` | Admin dashboard | Custom shadcn/ui, AdminJS, React Admin, Refine, Retool |
| `/saas-i18n` | Internationalization | next-intl, Paraglide, Lingui, react-intl, Tolgee |
| `/saas-notification` | Push and in-app notifications | Novu, OneSignal, FCM, Knock, Engagespot |
| `/saas-search` | Full-text search | Algolia, Meilisearch, Typesense, Orama, PostgreSQL FTS |

#### Optimization & Operations

| Command | Purpose | Services Compared |
|---------|---------|-------------------|
| `/saas-analytics` | Product analytics | Mixpanel, Amplitude, PostHog, GA4, Plausible, Umami |
| `/saas-monitoring` | Error tracking and observability | Sentry, Datadog, Axiom, BetterStack, Highlight |
| `/saas-seo` | SEO optimization | Metadata API, next-sitemap, OG images, schema.org |
| `/saas-caching` | Caching strategies | Upstash Redis, Dragonfly, Next.js ISR/PPR, CDN |
| `/saas-api-design` | API patterns | REST Route Handlers, tRPC, GraphQL Yoga, OpenAPI |
| `/saas-background-jobs` | Background job processing | Inngest, Trigger.dev, BullMQ, QStash, Quirrel |
| `/saas-feature-flags` | Feature flag management | LaunchDarkly, Flagsmith, PostHog, Statsig, Vercel Edge Config |

#### Development Lifecycle

| Command | Purpose | Tools Compared |
|---------|---------|----------------|
| `/saas-testing` | Testing infrastructure | Vitest, Jest, Playwright, Cypress, MSW, Testing Library |
| `/saas-security` | Security hardening | CSP, CORS, OWASP, Arcjet, Supabase RLS, dependency audit |
| `/saas-ci-cd` | CI/CD pipelines | Vercel, GitHub Actions, Docker, Coolify, Railway |

#### Meta

| Command | Purpose |
|---------|---------|
| `/saas-initialize` | Interactive stack selector — asks about BaaS, payments, rate limiting, updates CLAUDE.md and generates .env.local |
| `/saas-init` | Personalized setup order based on SaaS type (B2B, B2C, DevTool, Marketplace, Internal) |
| `/saas-status` | Scan codebase to detect which skills are already applied |

### Recommended Order

Run `/saas-initialize` first to select your core stack, then `/saas-init` to get a personalized skill execution order.

General recommendation:

0. `/saas-initialize` — select your core stack (BaaS, payments, rate limiting)
1. `/saas-infra` — database, caching, storage
2. `/saas-billing` — payment system
3. `/saas-email`, `/saas-team`, `/saas-admin` — core features
4. `/saas-i18n`, `/saas-notification`, `/saas-search` — additional features
5. `/saas-analytics`, `/saas-monitoring`, `/saas-seo` — operations
6. `/saas-caching`, `/saas-api-design`, `/saas-background-jobs`, `/saas-feature-flags` — optimization
7. `/saas-testing`, `/saas-security`, `/saas-ci-cd` — development lifecycle

Skills are mostly independent, but some share files (`middleware.ts`, `prisma/schema.prisma`, `layout.tsx`). Apply one skill at a time and verify with `npm run type-check` after each.

See `.claude/skills/README.md` for the full dependency graph and SaaS type-specific orders.

---

## What Each Skill Contains

Every skill is a self-contained knowledge pack with 8 documents:

| File | What It Provides |
|------|------------------|
| **SKILL.md** | Claude Code skill definition — pre-flight checks, step-by-step workflow, verification, rollback |
| **overview.md** | Architecture overview, decision trees, and tradeoff analysis |
| **comparison.md** | Side-by-side comparison of services/libraries with 2025-2026 pricing |
| **examples.md** | Production-ready code examples targeting this project's stack |
| **setup-guide.md** | Step-by-step integration guide |
| **migration.md** | Migration paths from other providers or existing implementations |
| **pricing.md** | Cost modeling and pricing tier analysis |
| **faq.md** | Common questions and edge cases |

---

## Project Structure

```
.claude/
└── skills/
    ├── README.md                  # Skill catalog + dependency graph
    ├── CONTRIBUTING.md            # Skill authoring guide
    ├── _template/                 # Template for creating new skills
    ├── saas-initialize/           # Meta: interactive stack selector
    ├── saas-init/                 # Meta: personalized setup advisor
    ├── saas-status/               # Meta: applied skill scanner
    ├── saas-infra/                # BaaS, rate limiting, storage
    ├── saas-billing/              # Subscription billing
    ├── saas-email/                # Transactional email
    ├── saas-team/                 # Teams/orgs + RBAC
    ├── saas-admin/                # Admin dashboard
    ├── saas-i18n/                 # Internationalization
    ├── saas-notification/         # Push/in-app notifications
    ├── saas-search/               # Full-text search
    ├── saas-analytics/            # Product analytics
    ├── saas-monitoring/           # Error tracking + observability
    ├── saas-seo/                  # SEO optimization
    ├── saas-caching/              # Caching strategies
    ├── saas-api-design/           # API patterns
    ├── saas-background-jobs/      # Background job processing
    ├── saas-feature-flags/        # Feature flag management
    ├── saas-testing/              # Testing infrastructure
    ├── saas-security/             # Security hardening
    └── saas-ci-cd/                # CI/CD pipelines
```

Each standard skill folder contains 8 files: `SKILL.md`, `overview.md`, `comparison.md`, `examples.md`, `setup-guide.md`, `migration.md`, `pricing.md`, `faq.md`.

---

## Contributing Skills

See `.claude/skills/CONTRIBUTING.md` for the skill authoring guide, naming conventions, and file structure requirements.

A skill template is available at `.claude/skills/_template/`.

---

## License

MIT
