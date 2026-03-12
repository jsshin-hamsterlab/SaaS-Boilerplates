# Monitoring — Code Examples

## Sentry Setup (Most Common)

### Install

```bash
npm install @sentry/nextjs

# Auto-wizard (recommended — creates all config files)
npx @sentry/wizard@latest -i nextjs
```

### `sentry.client.config.ts` (Browser)

```typescript
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,

  // Capture 10% of transactions for performance monitoring in production
  tracesSampleRate: process.env.NODE_ENV === 'production' ? 0.1 : 1.0,

  // Session replay: 1% of all sessions, 100% of sessions with errors
  replaysSessionSampleRate: 0.01,
  replaysOnErrorSampleRate: 1.0,

  integrations: [
    Sentry.replayIntegration({
      // Mask all text and block all media by default (PII protection)
      maskAllText: true,
      blockAllMedia: true,
    }),
  ],

  // Do not report errors in development
  enabled: process.env.NODE_ENV === 'production',

  environment: process.env.NODE_ENV,
});
```

### `sentry.server.config.ts` (Node.js / Server Components)

```typescript
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,

  // Lower sample rate for server-side traces to reduce volume
  tracesSampleRate: process.env.NODE_ENV === 'production' ? 0.05 : 1.0,

  enabled: process.env.NODE_ENV === 'production',

  environment: process.env.NODE_ENV,

  // Attach the user's ID to all server errors (no PII — just ID)
  beforeSend(event) {
    return event;
  },
});
```

### `sentry.edge.config.ts` (Edge Runtime — middleware)

```typescript
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: process.env.NODE_ENV === 'production' ? 0.05 : 1.0,
  enabled: process.env.NODE_ENV === 'production',
});
```

### `src/instrumentation.ts` (Next.js instrumentation hook)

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

// Next.js 15+ error hook — captures server-side request errors
export const onRequestError = Sentry.captureRequestError;
```

### `next.config.ts` — wrap with Sentry

```typescript
import type { NextConfig } from 'next';
import { withSentryConfig } from '@sentry/nextjs';

const nextConfig: NextConfig = {
  serverExternalPackages: ['@polar-sh/sdk'],
  // ... existing config ...
};

export default withSentryConfig(nextConfig, {
  // Sentry organization and project (from sentry.io dashboard)
  org: process.env.SENTRY_ORG,
  project: process.env.SENTRY_PROJECT,

  // Auth token for source map upload
  authToken: process.env.SENTRY_AUTH_TOKEN,

  // Silence Sentry CLI output during builds
  silent: !process.env.CI,

  // Upload source maps and delete them after upload
  sourcemaps: {
    deleteSourcemapsAfterUpload: true,
  },

  // Disable Sentry telemetry
  telemetry: false,
});
```

---

## Custom Error Boundary (`src/components/error-boundary.tsx`)

```tsx
'use client';

import * as Sentry from '@sentry/nextjs';
import { Component, type ReactNode } from 'react';
import { Button } from '@/components/ui/button';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  eventId: string | null;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, eventId: null };
  }

  static getDerivedStateFromError(): Partial<State> {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: { componentStack: string }) {
    const eventId = Sentry.captureException(error, {
      extra: { componentStack: info.componentStack },
    });
    this.setState({ eventId });
  }

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback ?? (
          <div className="flex flex-col items-center justify-center min-h-[400px] gap-4">
            <h2 className="text-xl font-semibold">Something went wrong</h2>
            <p className="text-muted-foreground text-sm">
              Error ID: {this.state.eventId ?? 'unknown'}
            </p>
            <div className="flex gap-2">
              <Button onClick={() => this.setState({ hasError: false, eventId: null })}>
                Try again
              </Button>
              <Button
                variant="outline"
                onClick={() =>
                  Sentry.showReportDialog({ eventId: this.state.eventId ?? undefined })
                }
              >
                Report feedback
              </Button>
            </div>
          </div>
        )
      );
    }

    return this.props.children;
  }
}
```

---

## Server Action Error Tracking

```typescript
// src/app/(dashboard)/settings/actions.ts
'use server';

import * as Sentry from '@sentry/nextjs';
import { headers } from 'next/headers';
import { prisma } from '@/lib/prisma';
import { createClient } from '@/lib/supabase/server';

export async function updateMonitoringPreferences(input: {
  errorEmails: boolean;
  digestFrequency: 'daily' | 'weekly';
}) {
  const supabase = await createClient();
  const {
    data: { user },
    error,
  } = await supabase.auth.getUser();

  if (error || !user) {
    throw new Error('Unauthorized');
  }

  return await Sentry.withServerActionInstrumentation(
    'updateMonitoringPreferences',
    {
      headers: true,
      recordResponse: true,
    },
    async () => {
      try {
        Sentry.setUser({ id: user.id });
        Sentry.setTag('surface', 'settings-monitoring');
        Sentry.setContext('request', {
          userAgent: (await headers()).get('user-agent') ?? 'unknown',
        });

        const preferences = await prisma.monitoringPreference.upsert({
          where: { userId: user.id },
          update: {
            errorEmails: input.errorEmails,
            digestFrequency: input.digestFrequency,
          },
          create: {
            userId: user.id,
            errorEmails: input.errorEmails,
            digestFrequency: input.digestFrequency,
          },
        });

        return { success: true, preferences };
      } catch (error) {
        Sentry.captureException(error, {
          tags: { action: 'updateMonitoringPreferences' },
          extra: { userId: user.id, digestFrequency: input.digestFrequency },
        });
        return { error: 'An unexpected error occurred' };
      }
    }
  );
}
```

---

## Axiom Structured Logger (`src/lib/logger.ts`)

```typescript
// Install: npm install @axiomhq/js @axiomhq/nextjs
// Requires: AXIOM_DATASET and AXIOM_TOKEN env vars

import { Axiom } from '@axiomhq/js';

const axiom = new Axiom({
  token: process.env.AXIOM_TOKEN!,
});

const dataset = process.env.AXIOM_DATASET!;

async function ingest(event: string, fields: Record<string, unknown> = {}) {
  await axiom.ingest(dataset, [
    {
      event,
      ts: new Date().toISOString(),
      ...fields,
    },
  ]);
}

export const logger = {
  info: (message: string, fields?: Record<string, unknown>) =>
    ingest(message, { level: 'info', ...fields }),

  warn: (message: string, fields?: Record<string, unknown>) =>
    ingest(message, { level: 'warn', ...fields }),

  error: (message: string, error: unknown, fields?: Record<string, unknown>) => {
    const errorFields =
      error instanceof Error
        ? { error: error.message, stack: error.stack, name: error.name }
        : { error: String(error) };

    return ingest(message, { level: 'error', ...errorFields, ...fields });
  },

  action: (name: string, userId: string, durationMs: number, success: boolean) =>
    ingest('server_action', {
      actionName: name,
      userId,
      durationMs,
      success,
    }),
};
```

### Usage in Route Handlers and Server Actions

```typescript
// In a route handler:
import { logger } from '@/lib/logger';
import { prisma } from '@/lib/prisma';
import { createClient } from '@/lib/supabase/server';

export async function GET(request: Request) {
  const start = Date.now();
  let success = false;
  const supabase = await createClient();
  const {
    data: { user },
  } = await supabase.auth.getUser();

  try {
    if (!user) {
      return Response.json({ error: 'Unauthorized' }, { status: 401 });
    }

    const subscriptions = await prisma.subscription.findMany({
      where: { userId: user.id },
      orderBy: { createdAt: 'desc' },
      take: 5,
    });

    await logger.info('subscription_fetched', {
      userId: user.id,
      count: subscriptions.length,
      path: new URL(request.url).pathname,
    });

    success = true;
    return Response.json({ data: subscriptions });
  } catch (error) {
    await logger.error('subscription_fetch_failed', error, {
      userId: user?.id,
      path: new URL(request.url).pathname,
    });
    return Response.json({ error: 'Internal server error' }, { status: 500 });
  } finally {
    await logger.action(
      'GET /api/subscription',
      user?.id ?? 'anonymous',
      Date.now() - start,
      success,
    );
  }
}
```

---

## BetterStack Setup

```bash
npm install @logtail/next @logtail/node
```

### `src/lib/logtail.ts`

```typescript
import { Logtail } from '@logtail/node';

export const logtail = new Logtail(process.env.LOGTAIL_SOURCE_TOKEN!);
```

### `next.config.ts` with BetterStack

```typescript
import { withBetterStack } from '@logtail/next';
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  // ... existing config ...
};

export default withBetterStack(nextConfig);
```

### `src/app/api/health/route.ts`

```typescript
import { logtail } from '@/lib/logtail';
import { prisma } from '@/lib/prisma';

export async function GET() {
  const startedAt = Date.now();

  try {
    await prisma.$queryRaw`SELECT 1`;
    await logtail.info('healthcheck_ok', {
      surface: 'api',
      durationMs: Date.now() - startedAt,
    });
    await logtail.flush();
    return Response.json({ ok: true });
  } catch (error) {
    await logtail.error('healthcheck_failed', {
      error: error instanceof Error ? error.message : String(error),
      durationMs: Date.now() - startedAt,
    });
    await logtail.flush();
    return Response.json({ ok: false }, { status: 500 });
  }
}
```

---

## LaunchDarkly Observability Setup (formerly Highlight.io)

> ⚠️ **Highlight.io was deprecated on February 28, 2026** (acquired by LaunchDarkly in April 2025). The `@highlight-run/next` package is no longer maintained. Use `@launchdarkly/observability` for new projects.

```bash
npm install @launchdarkly/observability @launchdarkly/session-replay
```

### `src/app/layout.tsx` additions

```tsx
'use client';
import { LaunchDarklyObservability } from '@launchdarkly/observability/client';
import { SessionReplay } from '@launchdarkly/session-replay';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <LaunchDarklyObservability
          clientSideID={process.env.NEXT_PUBLIC_LD_CLIENT_SIDE_ID!}
          plugins={[new SessionReplay({ privacySetting: 'default' })]}
        />
        {children}
      </body>
    </html>
  );
}
```

### `src/instrumentation.ts` with LaunchDarkly Observability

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

---

## Environment Variables

Add to `.env.sample`:

```bash
# Sentry
NEXT_PUBLIC_SENTRY_DSN=https://xxx@oXXX.ingest.sentry.io/XXX
SENTRY_AUTH_TOKEN=sntrys_xxxx        # For source map uploads (CI only)
SENTRY_ORG=your-org-slug
SENTRY_PROJECT=your-project-slug

# Axiom (alternative/complementary for logs)
AXIOM_DATASET=saas-boilerplate
AXIOM_TOKEN=xaat-xxxx

# BetterStack (alternative for logs + uptime)
LOGTAIL_SOURCE_TOKEN=xxxx

# LaunchDarkly Observability (formerly Highlight.io — deprecated Feb 2026)
NEXT_PUBLIC_LD_CLIENT_SIDE_ID=xxxx
LD_SDK_KEY=sdk-xxxx
```

---

## Best Practices

1. **Never log PII in error events** — redact email, name, phone before sending to Sentry/Highlight. Use `beforeSend` to strip sensitive fields.

2. **Use `deleteSourcemapsAfterUpload: true`** in `withSentryConfig` — source maps should not be publicly accessible in `.next/static`.

3. **Set user context only with ID, not email** — `Sentry.setUser({ id: userId })` is enough. Avoid `{ email }`.

4. **Sample traces in production** — `tracesSampleRate: 0.1` or lower prevents bill shock on high-traffic routes.

5. **Add release tracking** — pass `release: process.env.VERCEL_GIT_COMMIT_SHA` to `Sentry.init()` to correlate errors with deploys.

6. **Instrument Server Actions explicitly** — Next.js Server Actions do not automatically create Sentry spans; use `withServerActionInstrumentation()`.

7. **Use structured logging** — always pass an object as the second argument to `log.info()`, never interpolate variables into the message string. This makes logs queryable.
