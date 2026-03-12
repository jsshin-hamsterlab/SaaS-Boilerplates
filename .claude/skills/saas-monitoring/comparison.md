# Monitoring Platform Comparison

## Quick Comparison Table

| Platform | Error Tracking | APM / Tracing | Log Management | Pricing Model | Next.js Integration | Self-Host | Free Tier |
|----------|---------------|---------------|----------------|---------------|---------------------|-----------|-----------|
| **Sentry** | Excellent — industry standard | Good (distributed tracing) | Good (app logs, breadcrumbs, cron/uptime) | Event + usage based | Official SDK + wizard | Yes (Docker) | 5K errors, 5GB logs, 5M spans |
| **Datadog** | Good (separate Error Tracking product) | Excellent (APM Pro/Enterprise) | Excellent (indexed + flex logs) | Per-host + per-GB + add-ons | Manual Next.js setup via `dd-trace` or OTEL | No | Limited infra free tier / trials |
| **Axiom** | No first-party issue grouping | Good (OpenTelemetry traces) | Excellent (log analytics) | Usage-based + $25 platform fee | `@axiomhq/nextjs` + OTEL | No | Personal: 500GB load, 10 GB-hrs query, 25GB storage |
| **BetterStack** | Good (exceptions + AI-native error tracking) | Good (eBPF/OTEL tracing) | Good | Bundle + per-GB + responder seats | `@logtail/next` / Better Stack telemetry | No | 100K exceptions, 5K replays, 3GB logs |
| **Highlight.io** | ⚠️ **Deprecated Feb 28, 2026** — Acquired by LaunchDarkly (Apr 2025). Migrate to **LaunchDarkly Observability** | — | — | Early access via LaunchDarkly | `@launchdarkly/observability` | Yes (OSS, archived) | — |

---

## Detailed Analysis

### 1. Sentry

**Category:** Error tracking + distributed tracing + session replay

**How it works:** SDK captures unhandled exceptions and Promise rejections on both client and server. Source maps are uploaded at build time so stack traces show original TypeScript. `withSentryConfig()` wraps `next.config.ts`.

**Pricing (2026):**
- Developer (Free): 5,000 errors/mo, 5GB logs/mo, 5M spans/mo, 50 session replays/mo, 1 uptime monitor, 1 cron monitor
- Team: $26/mo (annual) — 50K errors/mo, 20GB logs/mo, 10M spans/mo, 500 replays/mo
- Business: $80/mo (annual) — 200K errors/mo, 100GB logs/mo, 50M spans/mo, 5K replays/mo, 90-day retention
- Reserved capacity: ~20% discount vs on-demand at higher volumes
- Self-hosted: Free (open source, Docker Compose / Kubernetes)

**Error Volume:** 10K errors = ~$26/mo (Team); 100K = ~$26/mo base + PAYG overages; 1M = Business tier + overages

**Next.js Integration:**
- Official `@sentry/nextjs` SDK
- `npx @sentry/wizard -i nextjs` auto-generates all config files
- Manual setup explicitly supports App Router, Server Components, Route Handlers, Server Actions, nested RSC errors, and Edge Runtime
- Source map upload via `SENTRY_AUTH_TOKEN` at build time
- `instrumentation.ts` hook plus `onRequestError` support for Next.js 15+
- SDK v8+ is powered by OpenTelemetry under the hood — any OTEL spans automatically captured by Sentry
- Current SDK: v10.x (latest ~10.43.0 as of early 2026)

**Pros:**
- Best-in-class error grouping and deduplication
- Issue assignment, alert rules, integrations (Slack, GitHub, Jira)
- Distributed tracing across client/server/edge
- Session replay for visual debugging
- Largest community; most Next.js examples
- Self-hostable for data residency requirements

**Cons:**
- Free tier is limited (5K errors/mo fills quickly in production)
- App logs are improving, but it is still not a full infrastructure log pipeline like Datadog or Axiom
- Session replay has privacy implications (PII masking required)
- Build times increase with source map upload

---

### 2. Datadog

**Category:** Full-stack APM, infrastructure monitoring, log management, RUM

**How it works:** Agent-based for infrastructure; browser/Node.js SDK for RUM and APM tracing. Logs ingested via HTTP or log shipper.

**Pricing (2026):**
- APM: $31/host/mo (annual) — 15-min live trace, 15-day historical
- APM Pro: $36/host/mo — adds Data Streams Monitoring
- APM Enterprise: $42/host/mo — adds Continuous Profiler
- Error Tracking: $25 for first 50K browser or backend errors/month, then tiered overages
- Session Replay: $2.50 per 1,000 sessions (annual) as a RUM add-on
- Log Ingest: $0.10/GB/mo (annual)
- Indexed Logs: $1.06 per million events (7-day retention); Flex Logs from $0.05 per million events
- Infrastructure Free: limited 5-host / 1-day metric retention tier

**Next.js Integration:**
- No official Next.js-specific SDK; uses `dd-trace` (Node.js APM agent)
- Manual setup for App Router Server Components, Route Handlers, and serverless runtimes
- OTEL export is the cleanest route if you already emit traces/logs through OpenTelemetry

**Pros:**
- Best APM for large teams already on AWS/GCP/Azure
- Unified dashboards: infra + APM + logs + RUM in one place
- Powerful query language (Logs Search, Metrics Explorer)
- Enterprise SLO/SLA monitoring
- Custom metrics, anomaly detection, forecasting

**Cons:**
- Most expensive option for small teams
- Complex pricing — easy to get bill shock
- No meaningful free tier for production use
- Next.js App Router integration requires manual instrumentation
- Steep learning curve for dashboard setup
- No self-hosting option

**Best for:** Teams > 10 engineers, existing Datadog contracts, AWS/GCP monitoring already in Datadog.

---

### 3. Axiom

**Category:** Log analytics + traces + metrics (OpenTelemetry-native)

**How it works:** Ingest logs via HTTP API, OpenTelemetry exporter, or Vercel log drain. Query with APL (Axiom Processing Language) — a Kusto-inspired query language. All data stored in columnar format for fast analytics.

**Pricing (2026):**
- Personal (Free): 500GB/month data loading, 10 GB-hours/month query compute, 25GB storage
- Axiom Cloud: $25/month platform fee with always-free allowance of 1,000GB/month loading, 100 GB-hours/month query compute, and 100GB storage
- Usage above the allowance: data loading + query compute credits, storage billed by GB
- Enterprise add-ons: SSO, RBAC, audit log, and support sold separately

**Next.js Integration:**
- `@axiomhq/nextjs` for new integrations in App Router projects
- `next-axiom` still exists for older Vercel-focused examples, but prefer `@axiomhq/nextjs` in greenfield boilerplates
- Vercel Log Drain integration (one-click for Vercel deployments)
- OpenTelemetry exporter: `@opentelemetry/exporter-otlp-http`

**Pros:**
- Extremely cost-effective for log volume
- Cloud allowance includes 1TB/month of data loading before overages kick in
- Fast query engine for analytics (APL)
- OpenTelemetry-native — no vendor lock-in at the protocol level
- New `@axiomhq/nextjs` SDK is better aligned with modern App Router projects
- Vercel log drain is one click

**Cons:**
- No error tracking (use alongside Sentry)
- No session replay
- APL has a learning curve
- No self-hosting option
- Alerting is basic compared to Datadog/Sentry

**Best for:** Budget-conscious teams wanting powerful log analytics and traces without per-host pricing. Pairs well with Sentry for errors.

---

### 4. BetterStack (formerly Logtail + Better Uptime)

**Category:** Logs + uptime monitoring + on-call + error tracking + session replay

**How it works:** HTTP log ingestion or OpenTelemetry. Uptime checks via HTTP probes. On-call scheduling via Responder license. Exceptions, logs, traces, web analytics, and session replay can live under one telemetry bill.

**Pricing (2026):**
- Free: 100K exceptions/mo, 5K session replays, 3GB logs, 10 uptime monitors, status page
- Responder License: $29/user/mo (annual) — phone/SMS alerts, on-call scheduling
- Telemetry bundles (annual, entry-level restructured in 2025):
  - Starter (50GB): ~$25/mo — 50GB traces, 50GB logs, 2.5B metrics
  - Larger bundles: contact BetterStack for current Micro/Mega/Tera rates
- Pay-as-you-go ingest: $0.10/GB (annual)
- 30-day log retention included in all bundles
- Error tracking: $0.000075 per exception above 100K/mo
- Session replay: $0.00225 per replay above 5K/mo

**Next.js Integration:**
- `@logtail/next` with `withBetterStack()` in `next.config.ts`
- OpenTelemetry support via OTLP exporter
- Browser-side error + replay capture via Better Stack's JS snippet or Sentry-compatible SDK

**Pros:**
- All-in-one: logs + uptime + on-call in one platform
- Generous free tier (100K exceptions/mo is hard to beat)
- Stronger all-in-one story in 2026 thanks to built-in replay, metrics, browser telemetry, and AI-native error tracking
- Good UI/UX compared to Datadog
- Status page included in free tier

**Cons:**
- Error tracking is less powerful than Sentry (no source maps in free tier)
- APM/tracing is basic vs Datadog or Sentry
- Session replay quality lags behind Highlight.io or FullStory
- On-call features require paid Responder license per responder
- No self-hosting option

**Best for:** Solo founders and small teams wanting logs + uptime + on-call in one bill. Pairs with Sentry for deeper error analysis.

---

### 5. Highlight.io → LaunchDarkly Observability

> ⚠️ **Deprecated as of February 28, 2026.** Highlight.io was acquired by LaunchDarkly in April 2025 and its standalone services were shut down on Feb 28, 2026. All features (session replay, error monitoring, logging, distributed tracing) are now available in **LaunchDarkly Observability** (early access). Existing Highlight.io self-hosted OSS remains available on GitHub but is no longer actively maintained.

**Category:** Session replay + error monitoring + full-stack tracing (now part of LaunchDarkly)

**How it works:** JavaScript SDK instruments the browser for session replay and error tracking. Backend SDK captures server errors. W3C trace context propagates for full-stack traces. Now integrated with LaunchDarkly feature flags for flag-level observability.

**Migration path:**
- Self-service users: migrate to LaunchDarkly Developer or Foundation tier
- Enterprise: contact observability@launchdarkly.com
- SDK: `@highlight-run/next` → `@launchdarkly/observability` + `@launchdarkly/session-replay`
- Migration guide: [nodejs.highlight.io/blog/launchdarkly-migration](https://nodejs.highlight.io/blog/launchdarkly-migration)

**Pricing (2026 — LaunchDarkly Observability):**
- Observability is an add-on to LaunchDarkly plans; early access pricing TBD
- Previous Highlight pricing no longer applies — contact LaunchDarkly for current rates

**Next.js Integration (LaunchDarkly Observability):**
- `@launchdarkly/observability` — new SDK replacing `@highlight-run/next`
- `@launchdarkly/session-replay` — session replay module
- Same App Router patterns as the former Highlight SDK
- Self-hosted OSS: original Highlight repo remains on GitHub (Apache 2.0)

**Pros:**
- Session replay + error tracking + feature flag integration in one platform
- Full-stack tracing: browser error linked to server trace
- Open source OSS remains available for self-hosting
- Flag-level observability: see errors correlated with feature flag states

**Cons:**
- ⚠️ Product in transition — early access, pricing not finalized
- Community and docs still migrating from highlight.io to LaunchDarkly
- LaunchDarkly adds cost if not already a customer
- No uptime monitoring

**Best for:** Teams already using LaunchDarkly feature flags who want session replay and error monitoring in the same platform. For greenfield projects in 2026, evaluate Sentry or BetterStack instead.

---

## Feature Matrix

| Feature | Sentry | Datadog | Axiom | BetterStack | LD Observability |
|---------|--------|---------|-------|-------------|-----------------|
| Error grouping | Excellent | Good | No | Good | Good (via LD) |
| Source maps | Yes | Partial | No | Partial | Yes |
| Session replay | Yes | Yes (RUM add-on) | No | Yes | Yes |
| APM / traces | Good | Excellent | Good (OTEL) | Basic | Good |
| Log management | Good | Excellent | Excellent | Good | Good |
| Uptime monitoring | No | Yes | No | Yes | No |
| On-call / alerting | Via integrations | Yes | Basic | Yes (paid) | Via integrations |
| OpenTelemetry | Yes | Yes | Native | Yes | Yes |
| Self-host | Yes | No | No | No | Yes (OSS) |
| Next.js wizard | Yes | No | Partial | No | Partial |

> **Note:** "LD Observability" = LaunchDarkly Observability (formerly Highlight.io, deprecated Feb 28, 2026). Currently in early access; feature parity with Highlight is still being validated.

## Recommended Combinations

| Team Type | Primary | Secondary | Notes |
|-----------|---------|-----------|-------|
| Solo founder | BetterStack (free) | Axiom Personal or PostHog free | Maximum free coverage for errors + replay + logs |
| Early startup | Sentry Team + Axiom | — | $26 + $25 = $51/mo for errors + logs |
| Growth stage | Sentry Business + Axiom | BetterStack | Full coverage starts around ~$130/mo plus usage |
| Enterprise | Datadog | Sentry (self-hosted) | Existing DD contract; Sentry for dev UX |
| Session-focused | Sentry (with replay) | Axiom | $26–80 + $25 = $51–105/mo; Highlight.io deprecated Feb 2026 |

## Additional 2026 Contenders

| Platform | What changed | Fit |
|----------|--------------|-----|
| **LaunchDarkly Observability** | Highlight.io acquired Apr 2025, deprecated Feb 28, 2026 → full session replay + error + trace + log stack now inside LaunchDarkly (early access) | Teams using LaunchDarkly feature flags who want observability in same platform |
| **PostHog** | Error tracking, logs, and session replay are now realistic substitutes for lighter Sentry + Logtail stacks | Product-led teams already using PostHog analytics |
| **Honeycomb** | Still one of the best OTEL-native trace exploration tools with generous free events | Systems with complex async backends or fan-out tracing |
| **Grafana Cloud** | Stronger hosted Loki/Tempo/Prometheus story with a large free tier and broad ecosystem support | Teams standardizing on OSS observability components |
