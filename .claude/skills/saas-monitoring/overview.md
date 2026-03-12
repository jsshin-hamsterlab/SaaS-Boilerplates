
# /monitoring — Observability Skill

This skill adds production observability to the SaaS boilerplate. It compares five primary platforms across error tracking, APM, logging, and session replay, then calls out newer 2026 contenders where they make more sense for the product shape.

## Decision Flowchart

```
What is your primary need?
├── Error tracking only (crashes, exceptions, alerts)
│   ├── Budget: free tier sufficient → Better Stack (100K exceptions) or Sentry (5K errors)
│   ├── Budget: modest ($25-100/mo) → Sentry Team, Axiom Cloud, or Highlight.io
│   └── Want session replay alongside errors → Highlight.io or BetterStack
│
├── Full observability (errors + APM + logs + traces)
│   ├── Already using AWS/GCP/Azure ecosystem → Datadog
│   ├── Want unified logs + traces at low cost → Axiom
│   └── Want all-in-one (errors + logs + uptime + incident response) → BetterStack
│
└── Budget-friendly / indie hacker
    ├── Free tier only → Better Stack free, Sentry Developer, or Axiom Personal
    ├── $25-50/mo budget → Sentry Team, Axiom Cloud, or Better Stack Nano
    └── Open source / self-hostable → Sentry or Highlight.io
```

## Platform Summary

| Platform | Strengths | Free Tier | Starting Price | Self-Host |
|----------|-----------|-----------|----------------|-----------|
| **Sentry** | Errors, logs, traces, session replay, cron/uptime | 5K errors, 5GB logs, 5M spans, 50 replays | $26/mo (Team) | Yes |
| **Datadog** | Full-stack APM, RUM, infra, enterprise workflows | Infra free trial / limited host tier | $31/host/mo (APM) | No |
| **Axiom** | OTEL-native logs + traces, very strong value | Personal: 500GB load, 10 GB-hrs query, 25GB storage | $25/mo platform fee (Cloud) | No |
| **BetterStack** | Errors + logs + traces + uptime + incident response | 100K exceptions, 5K replays, 3GB logs, 30GB metrics | $38/mo (Nano) + $29/responder | No |
| **Highlight.io** | ⚠️ Acquired by LaunchDarkly (Apr 2025) — deprecated Feb 28, 2026. Migrate to **LaunchDarkly Observability** | 500 sessions, 1K errors, 1M logs, 25M traces (legacy) | Early access via LaunchDarkly | Yes (OSS) |

## New 2026 Contenders

| Platform | Why it matters now | Best fit |
|----------|--------------------|----------|
| **LaunchDarkly Observability** | Former Highlight.io (acquired Apr 2025) — now integrated with feature flags. Session replay, error monitoring, logging, and tracing available in early access | Teams already using LaunchDarkly feature flags who want observability in the same platform |
| **PostHog** | Combines session replay, error tracking, product analytics, and logs in one usage-based platform | Product-led SaaS teams that want analytics and debugging in the same stack |
| **Honeycomb** | Excellent OpenTelemetry-native distributed tracing with strong querying and sampling workflows | Backend-heavy SaaS teams optimizing complex traces and high-cardinality events |
| **Grafana Cloud** | Mature logs + traces + metrics platform with generous free ingest and strong OSS alignment | Teams already comfortable with Loki, Tempo, Prometheus, and Grafana dashboards |

## Interactive Setup Flow

**Step 1 — Choose platform:**
```
Which monitoring platform?

1. Sentry      (error tracking + tracing — most popular for Next.js)
2. Datadog     (full observability — enterprise/team scale)
3. Axiom       (log analytics + traces — cost-effective)
4. BetterStack (logs + uptime + on-call — all-in-one)
5. LaunchDarkly Observability  (former Highlight — session replay + errors, early access)

Enter choice [1]:
```

**Step 2 — Choose features:**
```
Which features to configure?

[ ] Error tracking (client + server)
[ ] Performance monitoring / tracing
[ ] Structured logging
[ ] Session replay (if supported)
[ ] Uptime monitoring (if supported)
[ ] Source map upload (recommended for production)

Toggle features [all]:
```

**Step 3 — Environment:**
```
Configure for which environments?
[x] Production
[x] Staging
[ ] Development (errors only, no performance)
```

**Step 4 — Confirm:**
```
Files to create/modify:
  CREATE  sentry.client.config.ts          (Sentry)
  CREATE  sentry.server.config.ts          (Sentry)
  CREATE  sentry.edge.config.ts            (Sentry)
  MODIFY  next.config.ts                   (withSentryConfig wrapper)
  CREATE  src/lib/logger.ts                (structured logger)
  CREATE  src/components/error-boundary.tsx
  MODIFY  src/app/global-error.tsx         (error page integration)
  MODIFY  .env.sample                      (add DSN/API key vars)

Proceed? [y/n]:
```

## Project State Scan

Before configuring, check:
1. `next.config.ts` — detect existing monitoring wrappers
2. `src/app/global-error.tsx` — exists or needs creation
3. `package.json` — check for existing monitoring SDKs
4. `.env.local` — confirm no conflicting DSN/key variables
5. `tsconfig.json` — confirm source maps and instrumentation files are included

## Files Modified vs Created

**Modified (additive/wrapper):**
- `next.config.ts` — wrap with `withSentryConfig()` or equivalent
- `src/app/global-error.tsx` — add error reporting in catch boundary
- `.env.sample` — document new required environment variables
- `.env.local` — add actual DSN/keys (never committed)

**Created:**
- `sentry.client.config.ts` — browser SDK initialization
- `sentry.server.config.ts` — Node.js SDK initialization
- `sentry.edge.config.ts` — Edge runtime SDK initialization
- `src/instrumentation.ts` — Next.js instrumentation hook
- `src/lib/logger.ts` — structured logging abstraction
- `src/components/error-boundary.tsx` — React error boundary with reporting

## Regression Verification

```bash
# 1. Build succeeds with monitoring wrapper
npm run build

# 2. Type check passes
npm run type-check

# 3. No DSN keys committed
git diff -- .env.local  # should not be staged

# 4. Source maps generated
ls .next/static/chunks/*.map

# 5. Instrumentation hook loads
grep -n "register\|onRequestError" src/instrumentation.ts
```

## Quick Start (Most Common: Sentry)

```bash
# Install SDK (v10.x as of 2026 — OpenTelemetry-native server-side)
npm install @sentry/nextjs

# Run wizard (auto-creates config files)
npx @sentry/wizard@latest -i nextjs

# Add DSN to .env.local
echo "NEXT_PUBLIC_SENTRY_DSN=https://xxx@oXXX.ingest.sentry.io/XXX" >> .env.local
echo "SENTRY_AUTH_TOKEN=your_auth_token" >> .env.local
```

See `setup-guide.md` for provider-specific instructions and `examples.md` for all code samples.
