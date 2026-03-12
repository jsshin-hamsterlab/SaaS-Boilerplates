# Monitoring Migration Paths

This document covers how to migrate between monitoring providers with minimal downtime and data loss.

---

## General Migration Principles

1. **Run both providers in parallel for at least 1–2 weeks** before fully removing the old one. This validates the new provider is capturing all error types.

2. **Migrate alerts last** — alerting configuration is the highest-risk step; alert failures mean missed incidents.

3. **Keep error IDs cross-referenced** — if you have Sentry issue IDs in GitHub issues or Jira tickets, document the migration so old IDs remain searchable.

4. **Source maps** — re-upload source maps for all active releases to the new provider. Errors on old code versions may be missing stack traces otherwise.

---

## Migration 1: Sentry → LaunchDarkly Observability (formerly Highlight.io)

> ⚠️ **Highlight.io was deprecated on February 28, 2026** (acquired by LaunchDarkly in April 2025). Do **not** migrate to `@highlight-run/next` — migrate to `@launchdarkly/observability` instead.

**When:** You want session replay alongside error tracking in one SDK, or you want observability integrated with LaunchDarkly feature flags.

### Phase 1 — Install LaunchDarkly Observability Alongside Sentry

```bash
npm install @launchdarkly/observability @launchdarkly/session-replay
```

Run both SDKs simultaneously. Add LaunchDarkly Observability to `src/instrumentation.ts`:

```typescript
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    await import('../sentry.server.config'); // keep existing
    const { registerObservability } = await import('@launchdarkly/observability/server');
    registerObservability({
      sdkKey: process.env.LD_SDK_KEY!,
      serviceName: 'saas-boilerplate-server',
    });
  }
}
```

Add `<LaunchDarklyObservability>` to `src/app/layout.tsx` alongside any existing Sentry browser init.

### Phase 2 — Validate Coverage (1–2 weeks)

Compare error counts between Sentry and LaunchDarkly Observability dashboards:
- Same error types should appear in both
- Volume should be similar (within 5–10%)
- Session replay should be recording correctly in LaunchDarkly > Observability > Sessions

### Phase 3 — Migrate Alerts

Recreate Sentry alert rules in LaunchDarkly:
1. Export Sentry alert list: Settings > Alerts > export or manually document
2. Recreate equivalent rules in LaunchDarkly > Observability > Alerts

### Phase 4 — Migrate Source Maps

```bash
# LaunchDarkly Observability handles source maps via SDK configuration
# Check LaunchDarkly docs for current source map upload approach
```

### Phase 5 — Remove Sentry

```bash
# Remove SDK
npm uninstall @sentry/nextjs

# Remove config files
rm sentry.client.config.ts sentry.server.config.ts sentry.edge.config.ts

# Revert next.config.ts — remove withSentryConfig wrapper
```

Update `src/instrumentation.ts` to remove the Sentry import.

Remove from `.env.local` and CI:
```bash
NEXT_PUBLIC_SENTRY_DSN
SENTRY_AUTH_TOKEN
SENTRY_ORG
SENTRY_PROJECT
```

---

## Migration 2: Sentry → Datadog

**When:** Your team already uses Datadog for infrastructure and you want unified dashboards.

### Phase 1 — Install Datadog dd-trace

```bash
npm install dd-trace
```

Configure in `src/instrumentation.ts`:

```typescript
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    // Keep Sentry during transition
    await import('../sentry.server.config');

    // Add Datadog APM
    const tracer = (await import('dd-trace')).default;
    tracer.init({
      service: 'saas-boilerplate',
      env: process.env.NODE_ENV,
      logInjection: true, // inject trace IDs into logs
    });
  }
}
```

### Phase 2 — Configure Log Forwarding

For Vercel deployments:
1. Install the Datadog Vercel integration from the Vercel Marketplace
2. This auto-forwards all Vercel runtime logs to Datadog Log Management

For self-hosted:
```bash
# Configure Datadog agent as log forwarder
# /etc/datadog-agent/conf.d/next.yaml
logs:
  - type: file
    path: /var/log/nextjs/*.log
    service: saas-boilerplate
    source: nodejs
```

### Phase 3 — Validate APM Traces

In Datadog APM > Services, verify `saas-boilerplate` appears with traces. Confirm error rates match Sentry.

### Phase 4 — Migrate Dashboards and Alerts

This is the most time-consuming step. Datadog dashboards must be recreated manually or via Terraform:

```hcl
# terraform/datadog-dashboard.tf
resource "datadog_dashboard" "saas_overview" {
  title = "SaaS Boilerplate Overview"
  layout_type = "ordered"
  # ... widget definitions
}
```

Export Sentry alert rules, recreate as Datadog monitors:

```bash
# Create a Datadog monitor for error rate
curl -X POST "https://api.datadoghq.com/api/v1/monitor" \
  -H "DD-API-KEY: ${DD_API_KEY}" \
  -d '{
    "type": "metric alert",
    "query": "sum(last_5m):sum:trace.express.request.errors{service:saas-boilerplate} > 10",
    "name": "High error rate on saas-boilerplate",
    "message": "@slack-alerts"
  }'
```

### Phase 5 — Remove Sentry

Same as Migration 1, Phase 5.

---

## Migration 3: Axiom → BetterStack (or vice versa)

**When:** Pricing, feature needs, or bundle preferences change.

### Axiom → BetterStack

1. **Configure BetterStack as a second log destination:**

```typescript
// src/lib/logger.ts — dual-write during transition
import { logEvent as axiomLog } from '@/lib/logger';
import { logtail } from '@/lib/logtail';

export const logger = {
  info: async (message: string, fields?: object) => {
    await axiomLog(message, fields ?? {});             // old
    await logtail.info(message, fields ?? {});         // new
  },
  // ...
};
```

2. **Run in parallel for 1 week**, verify BetterStack is receiving all log types.

3. **Recreate saved queries** — Axiom uses APL (Axiom Processing Language); BetterStack uses SQL-like query syntax. Major queries must be manually translated.

4. **Migrate alert conditions** — recreate BetterStack alerts to match Axiom alert thresholds.

5. **Remove Axiom:**

```bash
npm uninstall @axiomhq/js @axiomhq/nextjs
# Remove AXIOM_DATASET and AXIOM_TOKEN from env
```

### BetterStack → Axiom

1. Install `@axiomhq/js` and `@axiomhq/nextjs`:

```bash
npm install @axiomhq/js @axiomhq/nextjs
```

2. Dual-write for 1 week (same pattern as above, reversed).

3. Migrate uptime monitors manually — BetterStack's uptime monitoring has no equivalent in Axiom (Axiom is logs/traces only). Keep BetterStack for uptime or switch to an uptime-only service.

4. Remove BetterStack after validation.

---

## Migration 4: Self-Hosted Sentry → Sentry Cloud (or reverse)

**When:** You want to offload infrastructure maintenance, or need data residency.

### Self-Hosted → Cloud

The DSN format is the same; only the ingest URL changes:

```bash
# Self-hosted
NEXT_PUBLIC_SENTRY_DSN=https://xxx@your-sentry.company.com/1

# Cloud
NEXT_PUBLIC_SENTRY_DSN=https://xxx@oXXX.ingest.sentry.io/1
```

1. Create a new project in Sentry Cloud
2. Update the DSN in all environments
3. Re-upload source maps: `SENTRY_AUTH_TOKEN` now uses a Sentry Cloud token
4. Recreate alert rules in the Cloud project (they are not transferable)
5. Decommission the self-hosted Docker Compose stack

### Cloud → Self-Hosted

1. Deploy Sentry with Docker Compose (official `getsentry/self-hosted` repo):

```bash
git clone https://github.com/getsentry/self-hosted.git
cd self-hosted
./install.sh
docker compose up -d
```

2. Create a project, get the self-hosted DSN
3. Update `NEXT_PUBLIC_SENTRY_DSN` across all environments
4. Add `SENTRY_URL=https://your-sentry.company.com` to source map upload config

---

## Alert Migration Checklist

When migrating between any two providers, use this checklist:

- [ ] Export all existing alert rules from old provider
- [ ] Document alert thresholds (error count, rate, specific error types)
- [ ] Document notification channels (Slack webhooks, email, PagerDuty integrations)
- [ ] Recreate all alerts in new provider **before** removing old provider
- [ ] Test each alert by triggering a deliberate error in staging
- [ ] Run both alert systems in parallel for at least 48 hours
- [ ] Verify on-call rotations are connected to new alert channels
- [ ] Remove old provider alerts only after parallel validation

---

## Rollback Plan

If a new provider is missing errors after migration:

1. Immediately re-enable the old provider's SDK (keep config files on a branch, not deleted)
2. Set `enabled: false` on the new provider temporarily
3. Investigate: check for missing `instrumentation.ts` registration, incorrect DSN, or sampling rate set too low
4. Fix the issue in staging before re-enabling

Keep old provider environment variables in a `.env.monitoring-backup` file (not committed) for at least 30 days post-migration.
