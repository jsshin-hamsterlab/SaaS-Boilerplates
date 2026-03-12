# Monitoring — Frequently Asked Questions

---

## Q1: How do I upload source maps to Sentry without exposing them publicly?

Source maps contain your original TypeScript source code. If published to `.next/static`, anyone can reverse-engineer your business logic. The correct approach:

**1. Generate source maps only in CI/CD, not in local dev builds:**

```typescript
// next.config.ts
const nextConfig: NextConfig = {
  // Only generate source maps when SENTRY_AUTH_TOKEN is present (CI)
  productionBrowserSourceMaps: false, // never serve to browser
};
```

**2. Upload source maps to Sentry and delete them after upload:**

```typescript
export default withSentryConfig(nextConfig, {
  authToken: process.env.SENTRY_AUTH_TOKEN,
  sourcemaps: {
    deleteSourcemapsAfterUpload: true, // critical — removes maps from .next/static
  },
});
```

**3. Keep `SENTRY_AUTH_TOKEN` out of client-side code:**
- `SENTRY_AUTH_TOKEN` has no `NEXT_PUBLIC_` prefix — it is server/CI only
- Add it to Vercel's "Production" environment variables, never to `.env.local` in CI artifacts

**4. Verify source maps are not public:**

```bash
# After build, confirm no .map files in the static output
find .next/static -name "*.map" 2>/dev/null | wc -l
# Should be 0 when deleteSourcemapsAfterUpload: true
```

**5. In Sentry, use "Artifact Bundles" (default in `@sentry/nextjs` v8+)** — maps are stored encrypted in Sentry and never served publicly.

---

## Q2: What is the performance overhead of adding Sentry/LaunchDarkly Observability to a Next.js app?

**Client-side overhead (browser):**

| SDK | Bundle size (min+gzip) | Initialization time | Per-error overhead |
|-----|----------------------|---------------------|--------------------|
| `@sentry/nextjs` (browser) | ~80–100KB | ~5–15ms | <1ms (async) |
| `@launchdarkly/observability` (client) | ~120–150KB | ~10–20ms | <2ms (async) |

For a typical Next.js app with 200–500KB JS bundles, Sentry adds ~15–20% to initial JS payload. This is acceptable for production error monitoring.

**Mitigation strategies:**
1. Lazy-load the session replay integration: `Sentry.lazyLoadIntegration('replayIntegration')` on user interaction, not on page load
2. Disable Sentry entirely in development: `enabled: process.env.NODE_ENV === 'production'`
3. Use `tracesSampleRate: 0.05–0.1` — trace only 5–10% of transactions to reduce overhead
4. For LaunchDarkly Observability, disable the SessionReplay plugin if not needed to reduce bundle size

**Server-side overhead (Node.js/Edge):**

Sentry's server SDK adds <1ms overhead per request when error-free. The `withSentryConfig()` wrapper adds a small compile-time overhead to Next.js builds (~10–30s extra for source map upload, depending on bundle size).

**Edge runtime:** Both Sentry and LaunchDarkly Observability support the Edge runtime, but with reduced feature sets. Sentry Edge SDK is smaller and has less overhead than the Node.js SDK.

---

## Q3: How do I prevent PII (personally identifiable information) from appearing in error reports?

Sending user emails, names, phone numbers, or payment details to third-party monitoring services can violate GDPR and CCPA. Follow these practices:

**1. Only attach user ID to Sentry events (not email or name):**

```typescript
// In sentry.server.config.ts or a server action:
Sentry.setUser({ id: userId }); // OK — pseudonymous identifier
// NOT: Sentry.setUser({ email, name }); — PII
```

**2. Use `beforeSend` to strip sensitive fields:**

```typescript
Sentry.init({
  beforeSend(event) {
    // Remove request body if it contains form data
    if (event.request?.data) {
      event.request.data = '[Filtered]';
    }
    // Strip user PII from extra context
    if (event.user) {
      delete event.user.email;
      delete event.user.username;
    }
    return event;
  },
});
```

**3. Mask session replay (Sentry/LaunchDarkly Observability):**

```typescript
// Sentry replay — mask all text and block media by default
Sentry.replayIntegration({
  maskAllText: true,
  blockAllMedia: true,
  // Unmask only specific safe elements:
  unmask: ['.sentry-unmask', '[data-sentry-unmask]'],
})

// LaunchDarkly Observability — use default privacy setting (formerly Highlight)
<LaunchDarklyObservability plugins={[new SessionReplay({ privacySetting: 'default' })]} />
```

**4. Avoid logging PII in structured logs (Axiom/BetterStack):**

```typescript
// BAD
logger.info('user signed in', { email: user.email, name: user.name });

// GOOD
logger.info('user signed in', { userId: user.id, plan: user.plan });
```

**5. For Sentry self-hosted**, you control data residency entirely — no third-party processors involved. This simplifies GDPR compliance.

---

## Q4: How should I structure alerting — what should I alert on vs. just log?

Over-alerting leads to alert fatigue; under-alerting means missed incidents. A practical framework:

**Alert immediately (page-worthy):**
- Error rate spikes > 1% of requests in a 5-minute window
- Any unhandled exception in a payment/subscription server action
- Health check (`/api/health`) returning non-200 for > 1 minute
- Database connection errors
- Auth callback failures (Supabase OAuth errors)

**Alert with delay (Slack notification, not page):**
- New issue type detected for the first time (Sentry's "first occurrence" alert)
- Error volume > 100 new errors in an hour
- Slow response times: p95 > 3 seconds on any page

**Log but do not alert:**
- Individual user errors (form validation failures, 404s)
- Rate limit hits (expected, not errors)
- Successful payment completions (log for audit, not alert)

**Sentry alert configuration example:**

```
Alert: Payment Action Errors
Conditions:
  - event.type = error
  - tags.action = createCheckoutSession OR cancelSubscription
  - count > 1 in 5 minutes
Actions:
  - Send Slack message to #alerts
  - Assign to on-call
```

**Uptime monitoring (BetterStack/WorkOS Radar):**
- Monitor `/api/health` every 60 seconds
- Alert after 2 consecutive failures (avoids flapping)
- Alert channels: email + SMS for production

---

## Q5: Can I run multiple monitoring tools at the same time? Will they conflict?

Yes, you can combine tools — and the combination is often better than any single tool. Common stacks:

**Sentry + Axiom (recommended for most SaaS):**
- Sentry handles errors, source maps, distributed traces per request
- Axiom handles structured logs, long-term log analytics, OpenTelemetry traces
- No conflict — they serve different data types (events vs. logs)
- Both initialize via `src/instrumentation.ts`; no ordering issues

**Sentry + BetterStack:**
- Sentry for errors; BetterStack for uptime + on-call
- BetterStack logs complement Sentry's lighter app-log model

**LaunchDarkly Observability + Axiom:**
- LaunchDarkly Observability (formerly Highlight) for session replay + errors; Axiom for logs
- W3C trace context can be correlated with Axiom trace IDs
- Note: Highlight.io was deprecated Feb 28, 2026

**Potential conflicts to watch for:**

1. **Multiple `instrumentation.ts` registrations** — only one `register()` export per file; combine multiple SDK inits inside it:

```typescript
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    await import('../sentry.server.config'); // Sentry
    const { logtail } = await import('@/lib/logtail'); // BetterStack
    // Both initialize fine in sequence
  }
}
```

2. **Multiple `next.config.ts` wrappers** — nest them explicitly:

```typescript
export default withSentryConfig(
  withAxiom(withBetterStack(nextConfig)),
  sentryOptions,
);
```

3. **Duplicate error captures** — if both Sentry and LaunchDarkly Observability are capturing the same unhandled exception, you'll see it in both dashboards. This is intentional (redundancy), not a bug.

4. **Performance impact** — running 3+ monitoring SDKs simultaneously adds to bundle size and initialization time. If you use LaunchDarkly Observability for session replay, you may not need Sentry's replay integration — disable it to save bundle size.

---

## Q6: How do I monitor Server Actions specifically?

Next.js Server Actions do not automatically create Sentry spans or traces. You must instrument them explicitly.

**Option A: Sentry `withServerActionInstrumentation`:**

```typescript
'use server';
import * as Sentry from '@sentry/nextjs';

export async function createTeam(formData: FormData) {
  return await Sentry.withServerActionInstrumentation(
    'createTeam',
    { formData, recordResponse: true },
    async () => {
      // your action logic
    }
  );
}
```

**Option B: Lightweight manual wrapper** (no Sentry dependency in action files):

```typescript
// src/lib/action-wrapper.ts
export async function withTracking<T>(
  name: string,
  userId: string,
  fn: () => Promise<T>
): Promise<T> {
  const start = Date.now();
  try {
    const result = await fn();
    logger.action(name, userId, Date.now() - start, true);
    return result;
  } catch (error) {
    logger.error(`Action failed: ${name}`, error, { userId });
    logger.action(name, userId, Date.now() - start, false);
    throw error;
  }
}

// Usage:
export async function createTeam(formData: FormData) {
  const userId = await requireAuth();
  return withTracking('createTeam', userId, async () => {
    // your action logic
  });
}
```

**Option C: OpenTelemetry manual spans** (for Axiom/Datadog):

```typescript
import { trace } from '@opentelemetry/api';

const tracer = trace.getTracer('saas-boilerplate');

export async function createTeam(formData: FormData) {
  return tracer.startActiveSpan('createTeam', async (span) => {
    try {
      // your action logic
      span.setStatus({ code: SpanStatusCode.OK });
    } catch (error) {
      span.recordException(error as Error);
      span.setStatus({ code: SpanStatusCode.ERROR });
      throw error;
    } finally {
      span.end();
    }
  });
}
```

---

## Q7: How do I handle monitoring in local development without sending data to production dashboards?

Keep development noise out of your production monitoring:

**1. Disable SDKs in development:**

```typescript
// All Sentry.init() calls:
enabled: process.env.NODE_ENV === 'production',
```

**2. Use a separate Sentry project for staging:**

```bash
# .env.local (dev/staging)
NEXT_PUBLIC_SENTRY_DSN=https://xxx@oXXX.ingest.sentry.io/STAGING_PROJECT

# .env.production
NEXT_PUBLIC_SENTRY_DSN=https://xxx@oXXX.ingest.sentry.io/PROD_PROJECT
```

**3. Use Axiom's dataset separation:**

```bash
# Development
AXIOM_DATASET=saas-dev

# Production
AXIOM_DATASET=saas-production
```

**4. Use local console logging in development:**

```typescript
export const devLogger = {
  info: console.log,
  error: console.error,
  warn: console.warn,
};
```
