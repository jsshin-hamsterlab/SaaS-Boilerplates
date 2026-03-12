# Analytics Code Examples

Production-ready examples for this boilerplate's stack: Next.js 16 App Router, TypeScript, Prisma 6, Supabase Auth, and Server Actions.

---

## 1. Typed Event Catalog

Use a shared event catalog first. This keeps dashboards, migrations, and provider swaps manageable.

```typescript
// src/lib/analytics/events.ts
export const ANALYTICS_EVENTS = {
  PAGE_VIEWED: "page_viewed",
  SIGN_IN_COMPLETED: "sign_in_completed",
  SIGN_UP_COMPLETED: "sign_up_completed",
  CHECKOUT_STARTED: "checkout_started",
  SUBSCRIPTION_CANCELED: "subscription_canceled",
  SETTINGS_UPDATED: "settings_updated",
  FEATURE_USED: "feature_used",
} as const;

export type AnalyticsEventName =
  (typeof ANALYTICS_EVENTS)[keyof typeof ANALYTICS_EVENTS];

export type AnalyticsProperties = Record<string, string | number | boolean | null>;
```

---

## 2. Thin Browser Abstraction

Keep app code vendor-agnostic. Provider components can swap in the real adapter later.

```typescript
// src/lib/analytics/client.ts
"use client";

import type { AnalyticsEventName, AnalyticsProperties } from "@/lib/analytics/events";

export interface AnalyticsAdapter {
  identify: (userId: string, traits?: AnalyticsProperties) => void;
  track: (event: AnalyticsEventName, properties?: AnalyticsProperties) => void;
  reset: () => void;
}

const noopAdapter: AnalyticsAdapter = {
  identify: () => {},
  track: () => {},
  reset: () => {},
};

let adapter: AnalyticsAdapter = noopAdapter;

export function setAnalyticsAdapter(nextAdapter: AnalyticsAdapter) {
  adapter = nextAdapter;
}

export function identify(userId: string, traits?: AnalyticsProperties) {
  adapter.identify(userId, traits);
}

export function track(event: AnalyticsEventName, properties?: AnalyticsProperties) {
  adapter.track(event, properties);
}

export function resetAnalytics() {
  adapter.reset();
}
```

---

## 3. PostHog: Preferred Next.js 16 Setup

PostHog's current docs prefer `instrumentation-client.ts` for bootstrapping in App Router.

### Client bootstrap

```typescript
// instrumentation-client.ts
import posthog from "posthog-js";

posthog.init(process.env.NEXT_PUBLIC_POSTHOG_KEY!, {
  api_host: process.env.NEXT_PUBLIC_POSTHOG_HOST ?? "https://us.i.posthog.com",
  capture_pageview: false,
  capture_pageleave: true,
  defaults: "2026-01-30",
});
```

### Provider component

```typescript
// src/components/analytics/posthog-provider.tsx
"use client";

import { useEffect } from "react";
import posthog from "posthog-js";
import { PostHogProvider } from "posthog-js/react";
import { setAnalyticsAdapter } from "@/lib/analytics/client";
import type { AnalyticsProperties } from "@/lib/analytics/events";

function normalizeTraits(traits?: AnalyticsProperties) {
  return traits ?? {};
}

export function AnalyticsProvider({
  children,
}: {
  children: React.ReactNode;
}) {
  useEffect(() => {
    setAnalyticsAdapter({
      identify: (userId, traits) => {
        posthog.identify(userId, normalizeTraits(traits));
      },
      track: (event, properties) => {
        posthog.capture(event, properties);
      },
      reset: () => {
        posthog.reset();
      },
    });
  }, []);

  return <PostHogProvider client={posthog}>{children}</PostHogProvider>;
}
```

### Route-change pageviews

```typescript
// src/components/analytics/posthog-pageview.tsx
"use client";

import { useEffect } from "react";
import { usePathname, useSearchParams } from "next/navigation";
import posthog from "posthog-js";

export function PostHogPageview() {
  const pathname = usePathname();
  const searchParams = useSearchParams();

  useEffect(() => {
    const query = searchParams.toString();
    const url = query ? `${pathname}?${query}` : pathname;

    posthog.capture("$pageview", {
      $current_url: url,
    });
  }, [pathname, searchParams]);

  return null;
}
```

### Root layout wiring

```typescript
// src/app/layout.tsx
import { Suspense } from "react";
import { AnalyticsProvider } from "@/components/analytics/posthog-provider";
import { PostHogPageview } from "@/components/analytics/posthog-pageview";

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body>
        <AnalyticsProvider>
          <Suspense fallback={null}>
            <PostHogPageview />
          </Suspense>
          {children}
        </AnalyticsProvider>
      </body>
    </html>
  );
}
```

### Identify the signed-in Supabase user

```typescript
// src/components/analytics/posthog-identify.tsx
"use client";

import { useEffect } from "react";
import { identify } from "@/lib/analytics/client";

export function PostHogIdentify({
  userId,
  email,
}: {
  userId: string;
  email: string | null;
}) {
  useEffect(() => {
    identify(userId, { email });
  }, [userId, email]);

  return null;
}
```

```typescript
// src/app/(dashboard)/layout.tsx
import { getCurrentUser } from "@/lib/supabase/server";
import { PostHogIdentify } from "@/components/analytics/posthog-identify";

export default async function DashboardLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  const user = await getCurrentUser();

  return (
    <>
      {user ? <PostHogIdentify userId={user.id} email={user.email ?? null} /> : null}
      {children}
    </>
  );
}
```

### Server-side authoritative events

```typescript
// src/lib/analytics/server.ts
import "server-only";

import { PostHog } from "posthog-node";
import type { AnalyticsEventName, AnalyticsProperties } from "@/lib/analytics/events";

const client = new PostHog(process.env.POSTHOG_KEY!, {
  host: process.env.POSTHOG_HOST ?? "https://us.i.posthog.com",
  flushAt: 1,
  flushInterval: 0,
});

export async function trackServerEvent(
  distinctId: string,
  event: AnalyticsEventName,
  properties?: AnalyticsProperties,
) {
  client.capture({
    distinctId,
    event,
    properties,
  });

  await client.flushAsync();
}
```

### Use the repo's actual Server Action pattern

```typescript
// src/actions/subscription.ts
"use server";

import { revalidatePath } from "next/cache";
import { requireAuth } from "@/lib/supabase/server";
import { checkRateLimit } from "@/lib/rate-limit";
import { prisma } from "@/lib/prisma";
import { ANALYTICS_EVENTS } from "@/lib/analytics/events";
import { trackServerEvent } from "@/lib/analytics/server";

export async function cancelSubscription() {
  const user = await requireAuth();

  const { success } = await checkRateLimit(user.id, "subscription");
  if (!success) {
    return { error: "Too many requests." };
  }

  const subscription = await prisma.subscription.findUnique({
    where: { userId: user.id },
  });

  if (!subscription || subscription.status !== "ACTIVE") {
    return { error: "No active subscription." };
  }

  await prisma.subscription.update({
    where: { id: subscription.id },
    data: { cancelAtPeriodEnd: true },
  });

  await trackServerEvent(user.id, ANALYTICS_EVENTS.SUBSCRIPTION_CANCELED, {
    plan_id: subscription.planId,
  });

  revalidatePath("/billing");
  return { success: true };
}
```

---

## 4. Mixpanel Setup Pattern

Mixpanel's current JavaScript SDK supports SPA-aware `track_pageview` modes and autocapture.

```typescript
// src/components/analytics/mixpanel-provider.tsx
"use client";

import { useEffect } from "react";
import mixpanel from "mixpanel-browser";
import { setAnalyticsAdapter } from "@/lib/analytics/client";

export function MixpanelProvider({
  children,
}: {
  children: React.ReactNode;
}) {
  useEffect(() => {
    if (!process.env.NEXT_PUBLIC_MIXPANEL_TOKEN) return;

    mixpanel.init(process.env.NEXT_PUBLIC_MIXPANEL_TOKEN, {
      track_pageview: "full-url",
      autocapture: true,
      persistence: "localStorage",
    });

    setAnalyticsAdapter({
      identify: (userId, traits) => {
        mixpanel.identify(userId);
        if (traits) {
          mixpanel.people.set(traits);
        }
      },
      track: (event, properties) => {
        mixpanel.track(event, properties);
      },
      reset: () => {
        mixpanel.reset();
      },
    });
  }, []);

  return <>{children}</>;
}
```

For server-side capture, use the Node SDK with a private project token:

```typescript
// src/lib/analytics/mixpanel-server.ts
import "server-only";

import Mixpanel from "mixpanel";

const mixpanel = Mixpanel.init(process.env.MIXPANEL_PROJECT_TOKEN!);

export async function trackMixpanelServerEvent(
  userId: string,
  event: string,
  properties?: Record<string, unknown>,
) {
  await new Promise<void>((resolve, reject) => {
    mixpanel.track(event, { distinct_id: userId, ...properties }, (error) => {
      if (error) reject(error);
      else resolve();
    });
  });
}
```

---

## 5. Amplitude Setup Pattern

Amplitude Browser SDK 2 can auto-track pageviews in SPAs, so avoid manually double-firing them unless you turn the built-in behavior off.

```typescript
// src/components/analytics/amplitude-provider.tsx
"use client";

import { useEffect } from "react";
import * as amplitude from "@amplitude/analytics-browser";
import { setAnalyticsAdapter } from "@/lib/analytics/client";

export function AmplitudeProvider({
  children,
}: {
  children: React.ReactNode;
}) {
  useEffect(() => {
    if (!process.env.NEXT_PUBLIC_AMPLITUDE_API_KEY) return;

    amplitude.init(process.env.NEXT_PUBLIC_AMPLITUDE_API_KEY, {
      autocapture: {
        pageViews: {
          trackHistoryChanges: "pathOnly",
        },
      },
    });

    setAnalyticsAdapter({
      identify: (userId, traits) => {
        amplitude.setUserId(userId);
        if (traits) {
          const identify = new amplitude.Identify();
          Object.entries(traits).forEach(([key, value]) => {
            identify.set(key, value);
          });
          amplitude.identify(identify);
        }
      },
      track: (event, properties) => {
        amplitude.track(event, properties);
      },
      reset: () => {
        amplitude.reset();
      },
    });
  }, []);

  return <>{children}</>;
}
```

---

## 6. GA4 with Consent Mode v2

Use `next/script` and keep consent handling explicit.

```typescript
// src/components/analytics/ga4-provider.tsx
"use client";

import Script from "next/script";

const GA_MEASUREMENT_ID = process.env.NEXT_PUBLIC_GA4_MEASUREMENT_ID;

export function GA4Provider() {
  if (!GA_MEASUREMENT_ID) return null;

  return (
    <>
      <Script id="ga4-consent-default" strategy="beforeInteractive">
        {`
          window.dataLayer = window.dataLayer || [];
          function gtag(){dataLayer.push(arguments);}
          gtag('consent', 'default', {
            analytics_storage: 'denied',
            ad_storage: 'denied',
          });
        `}
      </Script>

      <Script
        src={`https://www.googletagmanager.com/gtag/js?id=${GA_MEASUREMENT_ID}`}
        strategy="afterInteractive"
      />

      <Script id="ga4-init" strategy="afterInteractive">
        {`
          window.dataLayer = window.dataLayer || [];
          function gtag(){dataLayer.push(arguments);}
          gtag('js', new Date());
          gtag('config', '${GA_MEASUREMENT_ID}');
        `}
      </Script>
    </>
  );
}
```

---

## 7. Plausible with Proxy-Friendly Setup

Plausible's current docs support direct scripts, optional proxied scripts, and server-side events.

```typescript
// src/components/analytics/plausible-provider.tsx
"use client";

import Script from "next/script";

const domain = process.env.NEXT_PUBLIC_PLAUSIBLE_DOMAIN;
const host = process.env.NEXT_PUBLIC_PLAUSIBLE_HOST ?? "https://plausible.io";

export function PlausibleProvider() {
  if (!domain) return null;

  return (
    <Script
      defer
      data-domain={domain}
      src={`${host}/js/script.js`}
      strategy="afterInteractive"
    />
  );
}
```

```typescript
// src/lib/analytics/plausible.ts
"use client";

declare global {
  interface Window {
    plausible?: (
      eventName: string,
      options?: { props?: Record<string, string | number | boolean> },
    ) => void;
  }
}

export function trackPlausibleEvent(
  eventName: string,
  props?: Record<string, string | number | boolean>,
) {
  window.plausible?.(eventName, { props });
}
```

Server-side and mobile events can be sent to Plausible's Events API:

```typescript
// POST https://plausible.io/api/event
```

---

## 8. Umami Setup Pattern

Umami still works best with `next/script` in App Router.

```typescript
// src/components/analytics/umami-provider.tsx
"use client";

import Script from "next/script";

const websiteId = process.env.NEXT_PUBLIC_UMAMI_WEBSITE_ID;
const url = process.env.NEXT_PUBLIC_UMAMI_URL;

export function UmamiProvider() {
  if (!websiteId || !url) return null;

  return (
    <Script
      async
      defer
      src={`${url}/script.js`}
      data-website-id={websiteId}
      strategy="afterInteractive"
    />
  );
}
```

```typescript
// src/lib/analytics/umami.ts
"use client";

declare global {
  interface Window {
    umami?: {
      track: (eventName: string, data?: Record<string, unknown>) => void;
      identify: (data: Record<string, unknown>) => void;
    };
  }
}

export function trackUmamiEvent(
  eventName: string,
  data?: Record<string, unknown>,
) {
  window.umami?.track(eventName, data);
}
```

---

## 9. Hybrid Pattern: Marketing Site + Product App

This is the cleanest split for many SaaS apps:

```typescript
// src/app/layout.tsx
import { PlausibleProvider } from "@/components/analytics/plausible-provider";

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body>
        <PlausibleProvider />
        {children}
      </body>
    </html>
  );
}
```

```typescript
// src/app/(dashboard)/layout.tsx
import { Suspense } from "react";
import { AnalyticsProvider } from "@/components/analytics/posthog-provider";
import { PostHogIdentify } from "@/components/analytics/posthog-identify";
import { PostHogPageview } from "@/components/analytics/posthog-pageview";
import { getCurrentUser } from "@/lib/supabase/server";

export default async function DashboardLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  const user = await getCurrentUser();

  return (
    <AnalyticsProvider>
      <Suspense fallback={null}>
        <PostHogPageview />
      </Suspense>
      {user ? <PostHogIdentify userId={user.id} email={user.email ?? null} /> : null}
      {children}
    </AnalyticsProvider>
  );
}
```

This gives you privacy-first public traffic analytics and richer authenticated product analytics without mixing the goals.
