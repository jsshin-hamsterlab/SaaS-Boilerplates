# Monitoring Setup Guide

Step-by-step setup for each monitoring provider with this Next.js boilerplate.

---

## Sentry (Recommended Starting Point)

### 1. Install SDK

```bash
npm install @sentry/nextjs
```

### 2. Run the Wizard (Easiest)

```bash
npx @sentry/wizard@latest -i nextjs
```

The wizard:
- Creates `sentry.client.config.ts`, `sentry.server.config.ts`, `sentry.edge.config.ts`
- Creates/updates `src/instrumentation.ts`
- Wraps `next.config.ts` with `withSentryConfig()`
- Adds example error pages
- Prompts for DSN and auth token

### 3. Manual Setup (Alternative)

Create `sentry.client.config.ts` in the project root:

```typescript
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: process.env.NODE_ENV === 'production' ? 0.1 : 1.0,
  replaysSessionSampleRate: 0.01,
  replaysOnErrorSampleRate: 1.0,
  integrations: [Sentry.replayIntegration({ maskAllText: true, blockAllMedia: true })],
  enabled: process.env.NODE_ENV === 'production',
});
```

Create `sentry.server.config.ts`:

```typescript
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: process.env.NODE_ENV === 'production' ? 0.05 : 1.0,
  enabled: process.env.NODE_ENV === 'production',
});
```

Create `sentry.edge.config.ts`:

```typescript
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.05,
  enabled: process.env.NODE_ENV === 'production',
});
```

Update `src/instrumentation.ts`:

```typescript
import * as Sentry from '@sentry/nextjs';

export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    await import('../sentry.server.config');
  }
  if (process.env.NEXT_RUNTIME === 'edge') {
    await import('../sentry.edge.config');
  }
}

export const onRequestError = Sentry.captureRequestError;
```

Update `next.config.ts`:

```typescript
import { withSentryConfig } from '@sentry/nextjs';
// ... existing config object ...
export default withSentryConfig(nextConfig, {
  org: process.env.SENTRY_ORG,
  project: process.env.SENTRY_PROJECT,
  authToken: process.env.SENTRY_AUTH_TOKEN,
  silent: !process.env.CI,
  sourcemaps: { deleteSourcemapsAfterUpload: true },
  telemetry: false,
});
```

### 4. Environment Variables

Add to `.env.local`:

```bash
NEXT_PUBLIC_SENTRY_DSN=https://xxx@oXXX.ingest.sentry.io/XXX
SENTRY_AUTH_TOKEN=sntrys_xxxx   # From Settings > Auth Tokens in Sentry dashboard
SENTRY_ORG=your-org-slug
SENTRY_PROJECT=your-project-slug
```

Add `SENTRY_AUTH_TOKEN` to CI/CD (Vercel env vars, GitHub Actions secrets) — never commit it.

### 5. Verify Setup

```bash
npm run build
# Look for: "Successfully uploaded source maps to Sentry"

npm run dev
# Visit http://localhost:3000
# Trigger a test error in the browser console:
# throw new Error("Test Sentry error")
# Check Sentry dashboard for the event
```

### 6. Source Map Upload (CI/CD)

For Vercel deployments, add to Vercel environment variables:
- `SENTRY_AUTH_TOKEN` (Production + Preview)
- `SENTRY_ORG`
- `SENTRY_PROJECT`

Source maps are uploaded automatically during `npm run build` when `SENTRY_AUTH_TOKEN` is present.

### Sentry Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| No events in dashboard | Wrong DSN | Copy DSN from Project Settings > Client Keys |
| Stack traces show minified code | Source maps not uploaded | Verify `SENTRY_AUTH_TOKEN` is set in CI |
| Build hangs on source map upload | Network timeout | Set `sourcemaps: { disable: true }` temporarily |
| `instrumentation.ts` not loading | `experimental.instrumentationHook` missing | Not needed in Next.js 15+; remove if added |
| Too many events in dev | `enabled` not set | Add `enabled: process.env.NODE_ENV === 'production'` |

---

## Axiom (Log Analytics + Traces)

### 1. Install SDK

```bash
npm install @axiomhq/js @axiomhq/nextjs
```

### 2. Configure

Update `next.config.ts`:

```typescript
import { withAxiom } from '@axiomhq/nextjs';

export default withAxiom(nextConfig);
```

Create `src/lib/logger.ts`:

```typescript
import { Axiom } from '@axiomhq/js';

const axiom = new Axiom({ token: process.env.AXIOM_TOKEN! });
const dataset = process.env.AXIOM_DATASET!;

export async function logEvent(
  event: string,
  fields: Record<string, unknown> = {},
) {
  await axiom.ingest(dataset, [
    {
      event,
      ts: new Date().toISOString(),
      ...fields,
    },
  ]);
}
```

### 3. Use in Route Handlers and Middleware

```typescript
import { prisma } from '@/lib/prisma';
import { createClient } from '@/lib/supabase/server';
import { logEvent } from '@/lib/logger';

export async function GET(request: Request) {
  const supabase = await createClient();
  const {
    data: { user },
  } = await supabase.auth.getUser();

  const teams = user
    ? await prisma.team.findMany({ where: { ownerId: user.id }, take: 10 })
    : [];

  await logEvent('teams_listed', {
    userId: user?.id ?? 'anonymous',
    count: teams.length,
    path: new URL(request.url).pathname,
  });

  return Response.json({ teams });
}
```

```typescript
// In middleware — use withAxiom wrapper
import { withAxiom } from '@axiomhq/nextjs';
import type { NextRequest } from 'next/server';
import { NextResponse } from 'next/server';

export default withAxiom(async (req: NextRequest) => {
  console.info('middleware executed', { path: req.nextUrl.pathname });
  return NextResponse.next();
});
```

### 4. Environment Variables

```bash
AXIOM_DATASET=saas-boilerplate
AXIOM_TOKEN=xaat-xxxx   # From Axiom dashboard > API Tokens
```

For Vercel: use the Axiom app / log drain integration for platform logs in addition to your application instrumentation.

### 5. Verify

```bash
npm run dev
# Make a request to any API route
# Check Axiom dashboard > your dataset > Stream tab for incoming logs
```

### Axiom Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| No logs in dataset | Wrong token or dataset name | Verify in Axiom Settings > API Tokens |
| Logs appear in wrong dataset | Token scoped to different dataset | Create a dataset-specific token |
| Middleware logs are missing | Edge/runtime path not instrumented | Keep the `withAxiom` wrapper and emit explicit events from server code |

---

## BetterStack (Logs + Uptime)

### 1. Install SDK

```bash
npm install @logtail/next @logtail/node
```

### 2. Configure

Update `next.config.ts`:

```typescript
import { withBetterStack } from '@logtail/next';

export default withBetterStack(nextConfig);
```

Create `src/lib/logtail.ts`:

```typescript
import { Logtail } from '@logtail/node';

export const logtail = new Logtail(process.env.LOGTAIL_SOURCE_TOKEN!, {
  endpoint: 'https://in.logs.betterstack.com',
});
```

### 3. Use in Server Code

```typescript
import { logtail } from '@/lib/logtail';

logtail.info('user_signed_in', { userId, plan });
logtail.error('payment_failed', { userId, error: err.message });

// Always flush before response in serverless
await logtail.flush();
```

### 4. Environment Variables

```bash
LOGTAIL_SOURCE_TOKEN=xxxx   # From BetterStack > Sources > your source > Source token
```

### 5. Set Up Uptime Monitors

In BetterStack dashboard:
1. Go to Uptime > Monitors > New monitor
2. Add: `https://your-domain.com/api/health`
3. Set check interval: 1 minute
4. Add alert channels (email, Slack, PagerDuty)

### BetterStack Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Logs not appearing | Missing `await logtail.flush()` | Call flush before serverless function returns |
| Source token error | Wrong environment | Verify token in BetterStack > Sources |

---

## LaunchDarkly Observability (formerly Highlight.io)

> ⚠️ **Highlight.io was deprecated on February 28, 2026.** `@highlight-run/next` is no longer maintained. For new projects use `@launchdarkly/observability` + `@launchdarkly/session-replay`.
>
> Migration guide: https://nodejs.highlight.io/blog/launchdarkly-migration

### 1. Install SDK

```bash
npm install @launchdarkly/observability @launchdarkly/session-replay
```

### 2. Configure Client

Update `src/app/layout.tsx`:

```tsx
'use client';
import { LaunchDarklyObservability } from '@launchdarkly/observability/client';
import { SessionReplay } from '@launchdarkly/session-replay';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ko">
      <body>
        <LaunchDarklyObservability
          clientSideID={process.env.NEXT_PUBLIC_LD_CLIENT_SIDE_ID!}
          plugins={[
            new SessionReplay({
              privacySetting: 'default', // masks input values
            }),
          ]}
        />
        {children}
      </body>
    </html>
  );
}
```

### 3. Configure Server

Update `src/instrumentation.ts`:

```typescript
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    const { registerObservability } = await import('@launchdarkly/observability/server');
    registerObservability({
      sdkKey: process.env.LD_SDK_KEY!,
      serviceName: 'saas-boilerplate-server',
    });
  }
}
```

Note: `experimental.instrumentationHook` is **not** needed in Next.js 15+.

### 4. Environment Variables

```bash
NEXT_PUBLIC_LD_CLIENT_SIDE_ID=xxxx   # From LaunchDarkly > Projects > Client-side ID
LD_SDK_KEY=sdk-xxxx                   # From LaunchDarkly > Projects > SDK keys
```

### 5. Verify

```bash
npm run dev
# Visit your app — a LaunchDarkly Observability session should start recording
# Check LaunchDarkly dashboard > Observability > Sessions
```

### LaunchDarkly Observability Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| No sessions appearing | Wrong Client-side ID | Verify in LaunchDarkly > Projects |
| Server errors not captured | SDK key missing | Add `LD_SDK_KEY` to environment |
| Session replay not recording | Client-side ID missing `NEXT_PUBLIC_` prefix | Ensure it has `NEXT_PUBLIC_LD_CLIENT_SIDE_ID` |

---

## Datadog (Enterprise / Full APM)

### 1. Install SDK

```bash
npm install dd-trace
```

### 2. Configure (`src/instrumentation.ts`)

```typescript
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    const tracer = (await import('dd-trace')).default;
    tracer.init({
      service: 'saas-boilerplate',
      env: process.env.NODE_ENV,
      version: process.env.VERCEL_GIT_COMMIT_SHA,
      logInjection: true,
    });
  }
}
```

### 3. Environment Variables

```bash
DD_API_KEY=xxxx
DD_SITE=datadoghq.com   # or datadoghq.eu
DD_ENV=production
DD_SERVICE=saas-boilerplate
```

### 4. Log Forwarding to Datadog

For Vercel: use the Datadog Vercel integration. For self-hosted: configure the Datadog agent as a log forwarder.

### Datadog Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| No traces in APM | `dd-trace` not initialized before Next.js | Ensure `register()` in `instrumentation.ts` runs first |
| Missing logs | Log forwarder not configured | Enable log forwarding in Datadog agent config |
| High cost | Default 100% sampling | Set `sampleRate: 0.1` in tracer init |

---

## Release Tracking (All Providers)

Track which code version is running by passing the git SHA to your monitoring SDK:

```bash
# Add to Vercel project environment variables:
NEXT_PUBLIC_APP_VERSION=$VERCEL_GIT_COMMIT_SHA
```

```typescript
// In Sentry.init():
release: process.env.NEXT_PUBLIC_APP_VERSION,

// In dd-trace init():
version: process.env.NEXT_PUBLIC_APP_VERSION,
```

This correlates errors to specific deploys, making regression detection trivial.
