# SaaS Boilerplate — Claude Code Skills

## Quick Start

Run `/saas-init` to get a personalized setup order based on your SaaS type.
Run `/saas-status` to see which skills are already applied to your codebase.

---

## Skill Catalog

### Infrastructure & Core

| Skill | Description | Depends On |
|-------|-------------|------------|
| `/saas-infra` | Configure BaaS (Supabase/Firebase/Neon), rate limiting (Upstash), and object storage (R2/S3) | — |
| `/saas-billing` | Set up subscription billing and payment webhooks | `saas-infra` |

### Features

| Skill | Description | Depends On |
|-------|-------------|------------|
| `/saas-email` | Add transactional email with provider comparison | — |
| `/saas-team` | Add teams, organizations, and role-based access control | `saas-billing` |
| `/saas-admin` | Scaffold an admin panel with user and subscription management | recommended: `saas-team` |
| `/saas-i18n` | Add internationalization and locale-aware routing | — |
| `/saas-notification` | Add push and in-app notification infrastructure | — |
| `/saas-search` | Add full-text search with provider comparison | `saas-infra` |

### Optimization & Operations

| Skill | Description | Depends On |
|-------|-------------|------------|
| `/saas-analytics` | Add product analytics event tracking | — |
| `/saas-monitoring` | Add error tracking and observability | — |
| `/saas-seo` | Configure metadata, sitemaps, OG images, and structured data | — |
| `/saas-caching` | Add caching strategies for API routes, Server Components, and data | recommended: `saas-infra` |
| `/saas-api-design` | Add typed API patterns: REST route handlers, tRPC, or GraphQL | — |
| `/saas-background-jobs` | Add background job processing and scheduled tasks | recommended: `saas-infra` |
| `/saas-feature-flags` | Add feature flag management for gradual rollouts and A/B testing | — |

### Development Lifecycle

| Skill | Description | Depends On |
|-------|-------------|------------|
| `/saas-testing` | Add unit, integration, and E2E testing infrastructure | — |
| `/saas-security` | Harden CSP, CORS, auth, and OWASP protections | — |
| `/saas-ci-cd` | Configure CI/CD pipelines and deployment automation | — |

### Meta

| Skill | Description | Depends On |
|-------|-------------|------------|
| `/saas-initialize` | Interactive stack selector: asks about BaaS, payments, rate limiting, updates CLAUDE.md + .env.local | — |
| `/saas-init` | Personalized setup advisor: scans codebase and recommends next steps | — |
| `/saas-status` | Scan codebase to detect which skills are already applied | — |

---

## Suggested Order by SaaS Type

### B2B SaaS
Prioritizes teams, RBAC, and enterprise-grade reliability.

```
1. /saas-infra       — database, rate limiting, storage
2. /saas-billing     — subscription management
3. /saas-team        — multi-tenant orgs + RBAC
4. /saas-email       — transactional notifications
5. /saas-admin       — internal team tooling
6. /saas-security    — enterprise compliance baseline
7. /saas-monitoring  — production observability
8. /saas-testing     — regression coverage
9. /saas-ci-cd       — deployment automation
10. /saas-analytics  — product metrics
11. /saas-notification — in-app alerts
12. /saas-caching    — performance
13. /saas-feature-flags — gradual rollouts
14. /saas-api-design — partner integrations
15. /saas-background-jobs — async workflows
16. /saas-search     — content discovery
17. /saas-seo        — (optional for B2B)
18. /saas-i18n       — if international
```

### B2C SaaS
Prioritizes growth, SEO, and user experience.

```
1. /saas-infra
2. /saas-billing
3. /saas-email
4. /saas-seo
5. /saas-analytics
6. /saas-notification
7. /saas-monitoring
8. /saas-testing
9. /saas-ci-cd
10. /saas-i18n       — if international
11. /saas-search
12. /saas-caching
13. /saas-feature-flags
14. /saas-security
15. /saas-team       — if collaboration features needed
16. /saas-admin
17. /saas-background-jobs
18. /saas-api-design
```

### Developer Tool
Prioritizes API design, documentation, and DX.

```
1. /saas-infra
2. /saas-billing
3. /saas-api-design  — API-first from day one
4. /saas-testing     — test coverage before launch
5. /saas-security
6. /saas-ci-cd
7. /saas-monitoring
8. /saas-email
9. /saas-analytics
10. /saas-background-jobs
11. /saas-feature-flags
12. /saas-team
13. /saas-admin
14. /saas-caching
15. /saas-search
16. /saas-notification
17. /saas-seo
18. /saas-i18n
```

### Marketplace
Prioritizes search, notifications, and multi-party transactions.

```
1. /saas-infra
2. /saas-billing
3. /saas-search      — core discovery
4. /saas-notification — buyer/seller comms
5. /saas-email
6. /saas-analytics
7. /saas-seo
8. /saas-monitoring
9. /saas-testing
10. /saas-ci-cd
11. /saas-team
12. /saas-admin
13. /saas-caching
14. /saas-security
15. /saas-background-jobs
16. /saas-feature-flags
17. /saas-api-design
18. /saas-i18n
```

### Internal Tool
Prioritizes admin, RBAC, and reliability over marketing concerns.

```
1. /saas-infra
2. /saas-admin       — core use case
3. /saas-team        — RBAC
4. /saas-security
5. /saas-monitoring
6. /saas-testing
7. /saas-ci-cd
8. /saas-background-jobs
9. /saas-api-design
10. /saas-caching
11. /saas-notification
12. /saas-email
13. /saas-feature-flags
14. /saas-analytics
15. /saas-search
16. /saas-billing    — if chargeback needed
17. /saas-seo        — rarely needed
18. /saas-i18n       — if international
```

---

## Dependency Graph

```
saas-infra ─────────────────────────────────────────────────────────────┐
    │                                                                    │
    ├──► saas-billing ──────────► saas-team ──────► saas-admin          │
    │                                                                    │
    ├──(recommended)──────────────────────────────► saas-caching        │
    │                                                                    │
    └──(recommended)──────────────────────────────► saas-background-jobs│
                                                                         │
                                                (recommended)────────────┘
                                                     saas-search

Independent skills (no hard dependencies):
    saas-email
    saas-i18n
    saas-notification
    saas-analytics
    saas-monitoring
    saas-seo
    saas-api-design
    saas-feature-flags
    saas-testing
    saas-security
    saas-ci-cd

Meta skills (read-only or config-only, no dependencies):
    saas-initialize
    saas-init
    saas-status
```

**Legend**:
- `──►` Hard dependency (must be applied first)
- `(recommended)──►` Soft dependency (works without it, but better with it)
- No arrow = fully independent

---

## Companion Documents

Each skill folder (except meta skills) contains 8 files:

| File | Purpose |
|------|---------|
| `SKILL.md` | Canonical skill definition with frontmatter and workflow |
| `overview.md` | Decision tree, architecture overview, and tradeoffs |
| `comparison.md` | Side-by-side service/library comparison with current pricing |
| `examples.md` | Code examples targeting Next.js 16 + Prisma 6 + Supabase |
| `setup-guide.md` | Step-by-step setup instructions |
| `migration.md` | Migration path from other providers or existing implementations |
| `pricing.md` | Pricing analysis and cost modeling (or `tooling-costs.md` for non-service skills) |
| `faq.md` | Common questions and edge cases |

Meta skills (`saas-init`, `saas-status`) use a reduced file pattern — see `CONTRIBUTING.md`.

---

## Adding New Skills

See `.claude/skills/CONTRIBUTING.md` for the full authoring guide, naming conventions, file structure requirements, and PR checklist.
