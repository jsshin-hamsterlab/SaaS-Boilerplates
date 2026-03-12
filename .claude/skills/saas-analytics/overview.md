# /analytics

## Overview

This skill adds analytics to the SaaS boilerplate without changing the overall architecture. It helps you choose the right provider, wire it into Next.js 16 App Router, and keep tracking code consistent with Supabase auth, Prisma-backed Server Actions, and existing rate-limit patterns.

All integrations should be additive. Treat analytics as a thin layer around existing user flows, not as a reason to restructure the app.

---

## Choose the Right Category

| Category | Best options | Best when you need |
|---|---|---|
| **Product analytics** | PostHog, Mixpanel, Amplitude | Funnels, retention, feature adoption, cohorts |
| **Privacy-first web analytics** | Plausible, Umami | Public traffic metrics without cookies or consent banners |
| **Ad ecosystem / acquisition analytics** | GA4 | Google Ads, Search Console, attribution, free acquisition reporting |
| **Hybrid stack** | Plausible or Umami + PostHog | Privacy-first marketing site plus richer in-app product telemetry |

---

## Decision Flow

```text
START
|
|-- Need one tool for product analytics + feature flags + session replay?
|   -> PostHog
|
|-- Need the strongest funnels and cohort tooling, and cloud-only is fine?
|   -> Mixpanel
|
|-- Need enterprise analytics with stronger governance and experimentation bundles?
|   -> Amplitude
|
|-- Need privacy-first traffic analytics for a public site?
|   -> Plausible or Umami
|
|-- Need Google Ads / Search Console / GA familiarity?
|   -> GA4
|
`-- Need marketing-site analytics and product analytics together?
    -> Plausible or Umami for public pages + PostHog or Mixpanel for the app
```

---

## Default Recommendation for This Boilerplate

**Default: PostHog**

Why it fits this repo well:
1. It covers product analytics, web analytics, session replay, feature flags, experiments, and surveys in one vendor.
2. The current cloud pricing still starts with 1M product analytics events per month free.
3. The official Next.js guidance now matches App Router well, including `instrumentation-client.ts` and a dedicated pageview component.
4. It works cleanly with the boilerplate's `requireAuth()` pattern because the Supabase auth user ID is already the stable identity key.
5. It remains the best default if you want one provider for both public-site and authenticated-app analytics.

**Best privacy-first choice: Plausible**
- Best if you want clean traffic dashboards, no cookie banner, and a polished hosted product.
- Hosted pricing now varies by plan tier and pageview volume instead of the older flat `$9 / $19 / $49` ladder.

**Best open-source cloud option: Umami**
- Best if you want a free hosted entry tier, open-source code, or self-hosting later.
- Current cloud pricing is simpler than older docs suggested: free Hobby, paid Pro, then Enterprise.

**Best analytics-only specialist: Mixpanel**
- Great if the team mainly cares about funnels, cohorts, retention, and reporting quality.
- The current pricing page emphasizes a 1M-events free tier, usage-based overage, included session replay, and Feature Flags APIs instead of the older 20M-free positioning.

---

## Project State Scan

Before adding anything, check whether analytics is already partially installed:

```bash
rg -n "posthog|mixpanel|amplitude|plausible|umami|gtag|google-analytics" package.json src .env* .claude
rg -n "analytics|track|identify|capture" src
rg -n "cookie|consent" src/components src/app
```

If analytics already exists, prefer wrapping and standardizing it instead of swapping every call site immediately.

---

## Implementation Shape

For this boilerplate, prefer this structure:

- `src/lib/analytics/events.ts`
  Typed event names and property contracts
- `src/lib/analytics/client.ts`
  Browser-safe `track()`, `identify()`, `reset()` helpers
- `src/lib/analytics/server.ts`
  Server-only capture helpers for authoritative events
- `src/components/analytics/*`
  Provider-specific client components
- `src/app/layout.tsx`
  Public-site provider wiring
- `src/app/(dashboard)/layout.tsx`
  Authenticated identify component if needed

Use Server Actions for business-critical events such as `checkout_started`, `subscription_canceled`, and `settings_updated`. Use client components for UI-only events such as CTA clicks or modal opens.

---

## Required Environment Variables

| Provider | Browser env vars | Private server env vars |
|---|---|---|
| PostHog | `NEXT_PUBLIC_POSTHOG_KEY`, `NEXT_PUBLIC_POSTHOG_HOST` | `POSTHOG_KEY`, `POSTHOG_HOST` |
| Mixpanel | `NEXT_PUBLIC_MIXPANEL_TOKEN` | `MIXPANEL_PROJECT_TOKEN` |
| Amplitude | `NEXT_PUBLIC_AMPLITUDE_API_KEY` | optional server key if using server-side ingestion |
| GA4 | `NEXT_PUBLIC_GA4_MEASUREMENT_ID` | none |
| Plausible | `NEXT_PUBLIC_PLAUSIBLE_DOMAIN`, optional `NEXT_PUBLIC_PLAUSIBLE_HOST` | none |
| Umami | `NEXT_PUBLIC_UMAMI_WEBSITE_ID`, optional `NEXT_PUBLIC_UMAMI_URL` | optional API key for dashboard API access |

---

## Verification Checklist

```bash
npm run type-check
npm run dev
```

Then verify in the browser:
- the provider script or SDK loads once
- pageview events fire on navigation
- a signed-in user is identified with the Supabase auth ID
- one Server Action event lands in the provider dashboard

---

## Privacy Notes

`Plausible` and `Umami` are the simplest options when cookie banners are a hard no.

`GA4`, `Mixpanel`, `Amplitude`, and default `PostHog` setups typically require a consent-aware implementation for EU/EEA traffic. If you choose PostHog for anonymous public traffic, either:

- gate initialization behind consent, or
- run it in memory-only mode and only identify users after consent or sign-in

See `faq.md` for the tradeoffs.
