# Analytics Setup Guide

Step-by-step setup for each analytics provider. Follow the section for your chosen provider.

---

## Prerequisites

All providers require:
1. a provider account or self-hosted instance
2. `npm run dev` running locally for verification
3. browser DevTools open so you can confirm events are firing
4. a decision about consent requirements before shipping to production

---

## PostHog Setup

**Sign up**: https://posthog.com  
**Official Next.js docs**: https://posthog.com/docs/libraries/next-js

### 1. Create a project

1. Create or open a PostHog project
2. Copy the **Project API key**
3. Note the host:
   - `https://us.i.posthog.com`
   - `https://eu.i.posthog.com`

### 2. Install SDKs

```bash
npm install posthog-js posthog-node
```

### 3. Add environment variables

```bash
NEXT_PUBLIC_POSTHOG_KEY=phc_xxxxxxxxxxxxxxxxxxxxxxxxxx
NEXT_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com

POSTHOG_KEY=phc_xxxxxxxxxxxxxxxxxxxxxxxxxx
POSTHOG_HOST=https://us.i.posthog.com
```

Use the EU host if you need EU data residency.

### 4. Initialize in `instrumentation-client.ts`

```typescript
import posthog from "posthog-js";

posthog.init(process.env.NEXT_PUBLIC_POSTHOG_KEY!, {
  api_host: process.env.NEXT_PUBLIC_POSTHOG_HOST ?? "https://us.i.posthog.com",
  capture_pageview: false,
  capture_pageleave: true,
  defaults: "2026-01-30",
});
```

### 5. Add provider and pageview components

Use the examples in `examples.md`:
- `src/components/analytics/posthog-provider.tsx`
- `src/components/analytics/posthog-pageview.tsx`
- `src/components/analytics/posthog-identify.tsx`
- `src/lib/analytics/server.ts`

### 6. Wire it into the app

- add the provider to `src/app/layout.tsx`
- add the identify component to `src/app/(dashboard)/layout.tsx`
- add server-side capture to important Server Actions such as billing or settings

### 7. Verify

Open DevTools and filter by:
- `i.posthog.com`
- your proxied PostHog path if you use a reverse proxy

You should see:
- a pageview event on navigation
- a user identify after sign-in
- one server-side business event after a Server Action completes

### 8. Optional: use a reverse proxy

If ad blockers matter, follow PostHog's current proxy guide instead of the older `app.posthog.com` snippets.

---

## Mixpanel Setup

**Sign up**: https://mixpanel.com/pricing/  
**SDK docs**: https://docs.mixpanel.com/docs/tracking-methods/sdks/javascript

### 1. Create a project

1. Create a Mixpanel project
2. Copy the project token

### 2. Install SDKs

```bash
npm install mixpanel-browser mixpanel
```

### 3. Add environment variables

```bash
NEXT_PUBLIC_MIXPANEL_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
MIXPANEL_PROJECT_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 4. Initialize the browser SDK

Use SPA-aware pageview tracking:

```typescript
mixpanel.init(process.env.NEXT_PUBLIC_MIXPANEL_TOKEN!, {
  track_pageview: "full-url",
  autocapture: true,
  persistence: "localStorage",
});
```

### 5. Identify Supabase users after sign-in

Call `mixpanel.identify(user.id)` after the user is known, then set people properties such as `email`.

### 6. Track authoritative server-side events

Use the Node SDK in Server Actions for billing and account mutations instead of trusting the browser alone.

### 7. Verify

Open DevTools and filter by `mixpanel.com`. In the Mixpanel UI, confirm:
- pageviews or autocaptured navigation events
- person identification
- a custom business event

---

## Amplitude Setup

**Sign up**: https://amplitude.com/pricing  
**Browser SDK docs**: https://amplitude.com/docs/sdks/analytics/browser/browser-sdk-2

### 1. Create a project

1. Create an Amplitude project
2. Copy the API key

### 2. Install SDK

```bash
npm install @amplitude/analytics-browser
```

### 3. Add environment variables

```bash
NEXT_PUBLIC_AMPLITUDE_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 4. Initialize Browser SDK 2

Prefer Amplitude's built-in pageview tracking for SPAs:

```typescript
import * as amplitude from "@amplitude/analytics-browser";

amplitude.init(process.env.NEXT_PUBLIC_AMPLITUDE_API_KEY!, {
  autocapture: {
    pageViews: {
      trackHistoryChanges: "pathOnly",
    },
  },
});
```

Avoid manually tracking route changes unless you explicitly disable the built-in behavior, or you may double-count.

### 5. Identify users

```typescript
amplitude.setUserId(user.id);

const identify = new amplitude.Identify();
identify.set("email", user.email);

amplitude.identify(identify);
```

### 6. Verify

Filter DevTools by `amplitude.com`, then confirm events in the Amplitude dashboard.

---

## GA4 Setup

**Product page**: https://marketingplatform.google.com/about/analytics/  
**Web events docs**: https://developers.google.com/analytics/devguides/collection/ga4/events

### 1. Create a property

1. Create a GA4 property
2. Add a web data stream
3. Copy the measurement ID, which looks like `G-XXXXXXXXXX`

### 2. Add environment variables

```bash
NEXT_PUBLIC_GA4_MEASUREMENT_ID=G-XXXXXXXXXX
```

### 3. Add `gtag.js` with Consent Mode v2 defaults

Use a provider like the one in `examples.md`, with:
- a default denied consent state before interaction
- `gtag('config', ...)` after the script loads
- explicit consent updates if the user accepts analytics cookies

### 4. Use Measurement Protocol only as a supplement

If you need server-side events, use GA4 Measurement Protocol to augment browser tagging. Google does not recommend it as a full replacement for normal site tagging.

### 5. Verify

Check:
- DevTools requests to `googletagmanager.com` or `google-analytics.com`
- GA4 Realtime report

---

## Plausible Setup

**Pricing**: https://plausible.io/  
**Docs**: https://plausible.io/docs

### 1. Create a site

1. Sign in to Plausible
2. Add your domain
3. Copy the site domain

Plausible currently offers a 30-day free trial with no credit card required.

### 2. Add environment variables

```bash
NEXT_PUBLIC_PLAUSIBLE_DOMAIN=yourdomain.com
NEXT_PUBLIC_PLAUSIBLE_HOST=https://plausible.io
```

For self-hosted or proxied setups, replace the host.

### 3. Add the script

Use `next/script` in `src/app/layout.tsx` or a dedicated provider component:

```typescript
<Script
  defer
  data-domain={process.env.NEXT_PUBLIC_PLAUSIBLE_DOMAIN}
  src={`${process.env.NEXT_PUBLIC_PLAUSIBLE_HOST ?? "https://plausible.io"}/js/script.js`}
  strategy="afterInteractive"
/>
```

### 4. Track custom events

Use the browser helper from `examples.md`:

```typescript
window.plausible?.("signup_completed", {
  props: { plan: "starter" },
});
```

### 5. Use current APIs when needed

- Events API: `POST /api/event`
- Stats API: `POST /api/v2/query`

### 6. Optional: proxy the script

Plausible's current proxy docs use site-specific proxied script paths. Prefer the current proxy guide over older `script.tagged-events.js` examples.

### 7. Verify

Filter DevTools by:
- `plausible.io`
- your proxied Plausible host

Then confirm traffic in the Realtime dashboard.

---

## Umami Setup

**Pricing**: https://umami.is/pricing  
**Docs**: https://umami.is/docs

### 1. Create a website

For hosted cloud:
1. Sign in to Umami Cloud
2. Add a website
3. Copy the website ID

Current hosted pricing:
- Hobby: free, 100K events/month
- Pro: `$20/mo`, 1M events/month

### 2. Add environment variables

```bash
NEXT_PUBLIC_UMAMI_WEBSITE_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
NEXT_PUBLIC_UMAMI_URL=https://cloud.umami.is
```

Replace the host if you self-host.

### 3. Add the tracker script

```typescript
<Script
  async
  defer
  src={`${process.env.NEXT_PUBLIC_UMAMI_URL}/script.js`}
  data-website-id={process.env.NEXT_PUBLIC_UMAMI_WEBSITE_ID}
  strategy="afterInteractive"
/>
```

### 4. Track custom events and identity hints

Use the current tracker functions:

```typescript
window.umami?.track("signup_completed", { plan: "starter" });
window.umami?.identify({ plan: "pro" });
```

### 5. Use the API if needed

Umami Cloud API base URL:

```text
https://api.umami.is/v1
```

Authenticate with:

```text
x-umami-api-key: <your-api-key>
```

### 6. Verify

Check DevTools for requests to your Umami host, then confirm events in the Umami dashboard.

---

## Troubleshooting

### Events are not arriving

1. confirm the browser env var is defined
2. confirm the provider script or SDK initialized once
3. disable ad blockers locally while debugging
4. verify that the event name in code matches the event name you expect in the dashboard

### Server-side events are missing

1. confirm you used a private server key where required
2. flush the server SDK before the Server Action returns
3. log and handle provider SDK errors instead of swallowing them

### Consent-related bugs

If GA4, Mixpanel, Amplitude, or PostHog initializes before consent in an EU/EEA flow, fix that before shipping. Analytics correctness is less important than legal correctness.
