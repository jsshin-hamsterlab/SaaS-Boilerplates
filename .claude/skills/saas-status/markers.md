# saas-status — Detection Markers

Reference document for `/saas-status`. Defines the heuristic markers used to detect whether each of the 18 `saas-*` skills has been applied to the codebase.

> **Heuristic limitation**: Markers are based on observable artifacts (env var keys, package names, file paths, Prisma model names). They cannot confirm that a skill is fully configured, correctly wired, or functioning at runtime. A package may be installed without being used (false positive). A custom implementation may not use the expected markers (false negative). Always treat detection results as a diagnostic starting point, not a definitive audit.

---

## Detection Marker Table

| Skill | Env Var Markers | Prisma Model Markers | Route / File Markers | Package Markers |
|-------|----------------|---------------------|---------------------|----------------|
| `saas-billing` | `POLAR_*`, `STRIPE_*`, `CREEM_*`, `PADDLE_*`, `LEMONSQUEEZY_*`, `CHARGEBEE_*` | `Subscription` | `src/app/api/webhooks/` | `@polar-sh/sdk`, `stripe`, `@lemonsqueezy/lemonsqueezy-js`, `@paddle/paddle-node-sdk`, `chargebee` |
| `saas-email` | `RESEND_API_KEY`, `SENDGRID_*`, `POSTMARK_*`, `MAILGUN_*`, `SES_*`, `PLUNK_*` | — | `src/lib/email/` | `resend`, `@sendgrid/mail`, `@postmark/postmark`, `nodemailer`, `plunk` |
| `saas-team` | — | `Team`, `Membership` | `src/app/(dashboard)/team/` | `@casl/ability`, `permify`, `@workos-inc/node` |
| `saas-admin` | — | — | `src/app/(dashboard)/admin/`, `src/app/admin/` | `adminjs`, `@adminjs/nextjs`, `next-admin`, `@react-admin/ra-core`, `@refinedev/core` |
| `saas-i18n` | `NEXT_PUBLIC_DEFAULT_LOCALE`, `NEXT_PUBLIC_LOCALES` | — | `src/middleware.ts` (i18n pattern), `src/i18n/`, `messages/` | `next-intl`, `@inlang/paraglide-next`, `@lingui/core`, `react-intl`, `next-international`, `tolgee` |
| `saas-analytics` | `NEXT_PUBLIC_POSTHOG_KEY`, `NEXT_PUBLIC_POSTHOG_HOST`, `NEXT_PUBLIC_MIXPANEL_TOKEN`, `NEXT_PUBLIC_AMPLITUDE_*`, `NEXT_PUBLIC_GA_MEASUREMENT_ID`, `NEXT_PUBLIC_PLAUSIBLE_*` | — | `src/lib/analytics/` | `posthog-js`, `mixpanel-browser`, `@amplitude/analytics-browser`, `@next/third-parties` |
| `saas-monitoring` | `SENTRY_DSN`, `NEXT_PUBLIC_SENTRY_DSN`, `SENTRY_AUTH_TOKEN`, `DATADOG_*`, `AXIOM_TOKEN`, `BETTERSTACK_*` | — | `sentry.client.config.ts`, `sentry.server.config.ts`, `sentry.edge.config.ts`, `src/instrumentation.ts` | `@sentry/nextjs`, `@datadog/datadog-api-client`, `@axiomhq/nextjs`, `@logtail/next` |
| `saas-search` | `ALGOLIA_APP_ID`, `ALGOLIA_API_KEY`, `NEXT_PUBLIC_ALGOLIA_*`, `MEILISEARCH_HOST`, `MEILISEARCH_API_KEY`, `TYPESENSE_*` | — | `src/lib/search/` | `algoliasearch`, `instantsearch.js`, `meilisearch`, `typesense`, `@orama/orama` |
| `saas-seo` | — | — | `src/app/sitemap.ts`, `src/app/sitemap.xml/`, `src/app/robots.ts`, `public/robots.txt` | `next-sitemap` |
| `saas-notification` | `ONESIGNAL_APP_ID`, `ONESIGNAL_API_KEY`, `NOVU_API_KEY`, `KNOCK_API_KEY`, `ENGAGESPOT_*` | `Notification` | `src/lib/notifications/` | `@novu/node`, `@novu/nextjs`, `onesignal-node-api`, `@knocklabs/node`, `@engagespot/react-component` |
| `saas-infra` | `SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`, `DATABASE_URL` | — | `src/lib/supabase/`, `src/lib/prisma.ts`, `src/lib/rate-limit.ts` | `@supabase/ssr`, `@supabase/supabase-js`, `@upstash/redis`, `@upstash/ratelimit`, `@prisma/client` |
| `saas-ci-cd` | — | — | `.github/workflows/`, `.gitlab-ci.yml`, `Dockerfile`, `docker-compose.yml`, `.coolify/`, `vercel.json` | — |
| `saas-testing` | — | — | `vitest.config.ts`, `vitest.config.mts`, `jest.config.ts`, `jest.config.mjs`, `playwright.config.ts`, `cypress.config.ts` | `vitest`, `jest`, `@playwright/test`, `cypress`, `msw`, `@testing-library/react` |
| `saas-security` | `ARCJET_KEY`, `ALLOWED_ORIGINS`, `NEXTAUTH_SECRET` | — | `src/middleware.ts` (security headers pattern), `src/lib/security/` | `helmet`, `@arcjet/next`, `@arcjet/node` |
| `saas-background-jobs` | `INNGEST_EVENT_KEY`, `INNGEST_SIGNING_KEY`, `TRIGGER_SECRET_KEY`, `QSTASH_TOKEN`, `UPSTASH_QSTASH_*` | — | `src/app/api/inngest/`, `src/trigger/`, `src/jobs/`, `src/inngest/` | `inngest`, `@trigger.dev/sdk`, `@trigger.dev/nextjs`, `bullmq`, `@upstash/qstash` |
| `saas-feature-flags` | `LAUNCHDARKLY_SDK_KEY`, `NEXT_PUBLIC_LAUNCHDARKLY_*`, `FLAGSMITH_ENVIRONMENT_KEY`, `STATSIG_SERVER_SECRET_KEY`, `UNLEASH_*` | — | `src/lib/flags/`, `src/lib/feature-flags/` | `launchdarkly-node-server-sdk`, `launchdarkly-js-client-sdk`, `flagsmith`, `statsig-node`, `@unleash/nextjs` |
| `saas-caching` | — | — | `src/lib/cache/` | `@upstash/redis` (only when `src/lib/cache/` also exists) |
| `saas-api-design` | — | — | `src/app/api/v1/`, `src/app/api/v2/`, `src/server/trpc/`, `src/trpc/`, `src/graphql/` | `@trpc/server`, `@trpc/next`, `graphql-yoga`, `@apollo/server`, `zod-openapi`, `swagger-ui-react` |

---

## Scanning Instructions

### 1. Env Var Scan

Check these files in order (first found wins; also merge if multiple exist):
- `.env.local`
- `.env`
- `.env.sample`
- `.env.sample.en`

For each skill, search for the env var prefix patterns. A wildcard `*` means any suffix (e.g., `POLAR_*` matches `POLAR_ACCESS_TOKEN`, `POLAR_WEBHOOK_SECRET`).

```bash
# Example: check for billing env vars
grep -E "POLAR_|STRIPE_|CREEM_|PADDLE_|LEMONSQUEEZY_|CHARGEBEE_" .env.sample
```

### 2. Package Scan

Read `package.json` and check both `dependencies` and `devDependencies` fields.

```bash
# Example: check for monitoring packages
cat package.json | grep -E "@sentry/nextjs|@datadog|@axiomhq|@logtail"
```

### 3. Prisma Model Scan

Read `prisma/schema.prisma` and check for `model <Name>` declarations.

```bash
# Example: check for team models
grep -E "^model (Team|Membership)" prisma/schema.prisma
```

### 4. File / Route Path Scan

Use Glob or filesystem checks for the route and file path markers.

```bash
# Example: check for CI/CD config
ls .github/workflows/ 2>/dev/null
ls -la sentry.client.config.ts sentry.server.config.ts 2>/dev/null
ls src/app/api/webhooks/ 2>/dev/null
```

---

## Status Determination

For each skill, determine one of three statuses:

| Status | Meaning |
|--------|---------|
| `DETECTED` | One or more markers found across any category |
| `PARTIAL` | Some expected markers found, others missing (e.g., env var present but no route or package) |
| `NOT DETECTED` | No markers found in any category |

Use `PARTIAL` when:
- A package is installed but no corresponding route or config file exists
- Env vars are set but no package is installed
- A Prisma model exists but no service code is found

---

## Output Format

Present results as a Markdown table followed by a summary:

```
## SaaS Skill Status Report

> Detection is heuristic. Results may have false positives or false negatives.
> Run /saas-init for a recommended skill application plan.

| Skill                  | Status       | Evidence                                                    |
|------------------------|--------------|-------------------------------------------------------------|
| saas-infra             | DETECTED     | SUPABASE_URL (.env.sample), @supabase/ssr (package.json)   |
| saas-billing           | DETECTED     | @polar-sh/sdk (package.json), Subscription (schema.prisma) |
| saas-email             | NOT DETECTED | No markers found                                            |
| saas-team              | NOT DETECTED | No markers found                                            |
| saas-admin             | NOT DETECTED | No markers found                                            |
| saas-i18n              | NOT DETECTED | No markers found                                            |
| saas-analytics         | NOT DETECTED | No markers found                                            |
| saas-monitoring        | NOT DETECTED | No markers found                                            |
| saas-search            | NOT DETECTED | No markers found                                            |
| saas-seo               | NOT DETECTED | No markers found                                            |
| saas-notification      | NOT DETECTED | No markers found                                            |
| saas-ci-cd             | NOT DETECTED | No markers found                                            |
| saas-testing           | NOT DETECTED | No markers found                                            |
| saas-security          | NOT DETECTED | No markers found                                            |
| saas-background-jobs   | NOT DETECTED | No markers found                                            |
| saas-feature-flags     | NOT DETECTED | No markers found                                            |
| saas-caching           | NOT DETECTED | No markers found                                            |
| saas-api-design        | NOT DETECTED | No markers found                                            |

### Summary
- Detected: 2 skills
- Partial: 0 skills
- Not detected: 16 skills

Run /saas-init [b2b|b2c|devtool|marketplace|internal] for a recommended application order.
```

---

## Notes on Specific Skills

### saas-caching
Requires both `@upstash/redis` in `package.json` AND `src/lib/cache/` directory to exist. The base boilerplate already uses `@upstash/redis` for rate limiting — the package alone is not sufficient evidence. Only mark as detected when `src/lib/cache/` exists alongside the package.

### saas-i18n
The base boilerplate's `src/middleware.ts` handles auth routes, not i18n. Only mark i18n as detected if the middleware contains i18n-specific patterns (locale matching, `next-intl` imports) or if `messages/` or `src/i18n/` directories exist.

### saas-security
The base boilerplate includes basic auth middleware. Only mark as detected if `@arcjet/next`, `helmet`, or a dedicated `src/lib/security/` directory is present — not just because `src/middleware.ts` exists.

### saas-infra
The base boilerplate ships with `saas-infra` already applied. Expect `DETECTED` on all new projects cloned from this template.

### saas-billing
The base boilerplate includes a Polar integration stub. The presence of `@polar-sh/sdk` and a `Subscription` model indicates billing is wired, but the mock gateway (`PAYMENT_GATEWAY=mock`) may be active. Note this distinction if relevant.
