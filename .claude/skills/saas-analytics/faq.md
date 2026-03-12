# Analytics FAQ

---

## Q1: Do I need a cookie consent banner for analytics?

It depends on the provider and how you configure it.

**Usually no consent banner required**
- `Plausible`
- `Umami`

These tools are built around privacy-first, cookieless analytics and are the simplest option for a public marketing site.

**Usually yes, or at least consent-aware implementation required**
- `GA4`
- `Mixpanel`
- `Amplitude`
- default `PostHog`

For EU/EEA traffic, treat `GA4` as a consent-first integration. For `PostHog`, either:
- gate initialization behind consent, or
- use memory-only mode until the user has consented or signed in

---

## Q2: Should I track events client-side or server-side?

Both, but for different jobs.

**Client-side**
- CTA clicks
- modal opens
- page interactions
- feature usage that only exists in the browser

**Server-side**
- checkout started
- subscription changed
- profile updated
- invitation sent
- anything you would use for business decisions

For this boilerplate, use the existing Server Action pattern for authoritative events:

```typescript
const user = await requireAuth();
const { success } = await checkRateLimit(user.id, "default");
if (!success) return { error: "Too many requests." };
```

Then write to Prisma and emit the server-side analytics event.

---

## Q3: What event naming convention should I use?

Use `snake_case` and keep names stable across providers.

Good examples:

```typescript
"page_viewed"
"sign_in_completed"
"sign_up_completed"
"checkout_started"
"subscription_canceled"
"feature_used"
```

Property names should also be `snake_case`:

```typescript
track("checkout_started", {
  plan_id: "pro",
  billing_interval: "month",
});
```

Do not use:
- spaces
- changing names per provider
- vague names like `click` or `error`

---

## Q4: How do ad blockers affect analytics?

All browser analytics lose some data to blockers, but not equally.

**Most affected**
- GA4
- Mixpanel
- Amplitude
- default cloud PostHog

**Usually less affected**
- Plausible
- Umami
- proxied PostHog

Mitigations:
1. track business-critical events server-side
2. proxy the analytics host when the vendor documents it
3. focus on trends and funnel changes, not perfect raw counts

---

## Q5: Can I use multiple providers at the same time?

Yes, and for many SaaS apps that is the best setup.

Common pattern:
- `Plausible` or `Umami` for public pages
- `PostHog` or `Mixpanel` for authenticated app usage

This avoids over-tracking anonymous visitors while still giving the product team the data it needs.

---

## Q6: Is PostHog still the best default?

For this boilerplate, usually yes.

Why:
- strong free tier
- best fit for Next.js App Router right now
- one vendor covers analytics, replay, flags, and experiments
- easy mapping from Supabase user ID to analytics identity

Choose something else if:
- you only want privacy-first traffic analytics -> `Plausible` or `Umami`
- you mainly want reporting depth -> `Mixpanel`
- you need a more enterprise analytics package -> `Amplitude`
- you mainly care about Google acquisition reporting -> `GA4`

---

## Q7: How do I identify users correctly with Supabase?

Use the Supabase auth user ID as the analytics identity key.

In this repo, `requireAuth()` returns the full Supabase user object:

```typescript
const user = await requireAuth();
```

So use:

```typescript
identify(user.id, { email: user.email ?? null });
```

Do not invent a second analytics-specific ID unless you have a hard requirement for it.

---

## Q8: How do I avoid double-counting pageviews in Next.js 16?

Do not stack multiple pageview strategies.

Examples:
- If `Amplitude` auto-tracks pageviews with history changes, do not also manually track route changes.
- If `PostHog` has `capture_pageview: false`, then you must add a dedicated pageview component.
- If `Mixpanel` uses `track_pageview: "full-url"`, do not separately fire another pageview on route changes.

Double-counting is one of the fastest ways to make analytics look broken.

---

## Q9: Should I self-host analytics?

Maybe, but do it for the right reason.

Good reasons:
- strict data residency
- internal policy requirements
- deep platform control

Bad reasons:
- trying to save a few dollars at low scale

For this skill:
- `Umami` and `Plausible` are the lightest self-hosting candidates
- `PostHog` self-hosting is powerful but much heavier operationally

---

## Q10: What current APIs matter most?

Useful endpoints and interfaces to know:

- `PostHog`
  Browser + Node SDKs, plus usage-based feature-flag and replay billing
- `Mixpanel`
  Browser SDK, Node SDK, and Feature Flags APIs
- `Amplitude`
  Browser SDK 2 with built-in SPA pageview tracking
- `GA4`
  `gtag.js` for web, Measurement Protocol only as a supplement
- `Plausible`
  Events API: `POST /api/event`
  Stats API: `POST /api/v2/query`
- `Umami`
  Cloud API base: `https://api.umami.is/v1`

---

## Q11: What are the most useful 2025-2026 updates to know about?

Short version:
- `PostHog` got stronger around AI, error tracking, mobile replay, and its current Next.js integration pattern.
- `Mixpanel` expanded replay, heatmaps, server-side stitching, and Feature Flags APIs.
- `Amplitude` made Starter much more capable and pushed harder into AI-assisted analytics.
- `Plausible` expanded revenue reporting, consolidated views, and goals with custom properties.
- `Umami` added a major v3 refresh, cohorts, and links/pixels.
- `GA4` kept evolving reporting and attribution, but still fits marketing analytics better than product analytics.
