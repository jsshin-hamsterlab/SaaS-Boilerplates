# Analytics Provider Migration Guide

Migration paths between analytics providers. Analytics migrations are much safer than billing migrations, but they still go wrong when teams change vendors, rename events, and change identity keys all at once.

---

## Migration Rules

1. Run old and new providers in parallel for at least 2 weeks.
2. Freeze event names before starting the migration.
3. Keep the Supabase auth user ID as the canonical identity key.
4. Move one surface at a time:
   - public-site traffic
   - authenticated app events
   - server-side business events
5. Export historical data before removing the old provider.

---

## Shared Preparation

Before any migration:

```typescript
// src/lib/analytics/events.ts
export const ANALYTICS_EVENTS = {
  PAGE_VIEWED: "page_viewed",
  SIGN_UP_COMPLETED: "sign_up_completed",
  SIGN_IN_COMPLETED: "sign_in_completed",
  CHECKOUT_STARTED: "checkout_started",
  SUBSCRIPTION_CANCELED: "subscription_canceled",
  FEATURE_USED: "feature_used",
} as const;
```

Then update all client and server tracking calls to use this catalog first. Do that before swapping providers.

---

## Migration 1: GA4 -> PostHog

**Why teams do this**
- Need product analytics instead of mostly acquisition reporting
- Want session replay, feature flags, or experiments
- Want one provider for both product and web analytics

### 1. Export historical GA4 data

Use:
- the GA4 UI for CSV exports
- BigQuery export if enabled
- Realtime/standard reports for acquisition baselines

Do not assume GA4's historical event model maps cleanly to PostHog events.

### 2. Map event names deliberately

| GA4 event | PostHog event | Notes |
|---|---|---|
| `page_view` | `$pageview` or `page_viewed` | Pick one convention and stick to it |
| `sign_up` | `sign_up_completed` | Prefer your own typed event catalog |
| `login` | `sign_in_completed` | Same rule |
| custom ecommerce events | snake_case equivalents | Keep property names stable |

### 3. Install PostHog using the current Next.js pattern

Prefer:
- `instrumentation-client.ts`
- a dedicated `PostHogPageview` component
- server-side capture for business events

Avoid older `app.posthog.com` examples and older provider-only snippets.

### 4. Parallel-run period

Keep GA4 and PostHog active together:

```typescript
// src/app/layout.tsx
<>
  <GA4Provider />
  <AnalyticsProvider />
  {children}
</>
```

### 5. Cutover checklist

Remove GA4 only after:
- pageview counts are directionally close
- signup/login events match expectations
- at least one important server-side event is landing in PostHog

---

## Migration 2: Mixpanel -> PostHog

**Why teams do this**
- Want self-hosting
- Want one vendor for analytics, replay, and feature flags
- Want to simplify the stack

### 1. Export Mixpanel events

Use Mixpanel export tools or warehouse export before changing any live code.

### 2. Keep event names, change provider second

Bad migration:
- rename `Plan Upgraded` to `subscription_upgraded`
- switch provider
- change properties

Good migration:
- keep the event catalog stable
- switch provider implementation
- clean up naming later if needed

### 3. Replace browser capture

```typescript
// Before
mixpanel.track("checkout_started", { plan_id: "pro" });

// After
posthog.capture("checkout_started", { plan_id: "pro" });
```

### 4. Replace user identity

```typescript
// Before
mixpanel.identify(user.id);
mixpanel.people.set({ email: user.email });

// After
posthog.identify(user.id, { email: user.email });
```

### 5. Validate replay and flags separately

Do not assume replay or flags map 1:1 between tools. Validate:
- replay sampling
- flag evaluation strategy
- any experiment naming conventions

---

## Migration 3: PostHog -> Mixpanel

**Why teams do this**
- Want Mixpanel's reporting depth
- Do not need PostHog's broader bundle
- Prefer a more analytics-focused vendor

### 1. Split bundled concerns first

If you use PostHog for:
- feature flags
- surveys
- experiments
- replay

Decide which of those will stay on PostHog or move elsewhere. Do not treat this as a pure analytics migration if multiple products are active.

### 2. Keep server-side events authoritative

Move Server Action capture first so billing and settings events remain reliable:

```typescript
await trackMixpanelServerEvent(user.id, "checkout_started", {
  plan_id: planId,
});
```

### 3. Rebuild dashboards, not just events

Most migration pain here is not capture code. It is:
- funnels
- cohorts
- property schema
- report parity

Budget time for dashboard rebuilds.

---

## Migration 4: Plausible or Umami -> PostHog

**Why teams do this**
- Need user-level product analytics
- Want funnels, retention, replay, or experiments

### Key difference

Plausible and Umami are optimized for privacy-first web analytics. Historical aggregate traffic data does not translate into person-level product analytics.

### Recommended approach

Keep the privacy-first tool for public pages and add PostHog only for authenticated app usage:

```typescript
// src/app/layout.tsx
<PlausibleProvider />
```

```typescript
// src/app/(dashboard)/layout.tsx
<AnalyticsProvider>{children}</AnalyticsProvider>
```

This is often better than a full replacement.

---

## Migration 5: GA4 -> Plausible or Umami

**Why teams do this**
- Need privacy-first analytics
- Want to drop cookie banners for marketing pages
- Do not need deep Google acquisition tooling

### Important tradeoff

You are trading:
- Ads/Search Console integration
- richer Google attribution

for:
- simpler privacy posture
- cleaner dashboards
- less consent overhead

### Suggested path

1. Keep GA4 during the transition.
2. Add Plausible or Umami to public pages only.
3. Compare top-level traffic trends rather than expecting exact parity.
4. Remove GA4 only if acquisition and ad workflows no longer depend on it.

---

## Data Export Notes

| Provider | Export path | Caveat |
|---|---|---|
| PostHog | Product exports, warehouse exports, APIs | Bundled products may need separate export thinking |
| Mixpanel | Export APIs and reporting exports | Check replay and flags separately |
| Amplitude | Export APIs and dashboard exports | MTU-driven setups may not map cleanly to event-only systems |
| GA4 | UI exports, BigQuery, APIs | Google event model does not map 1:1 to product analytics tools |
| Plausible | CSV and Stats API | Aggregate web analytics only |
| Umami | API and dashboard exports | Aggregate web analytics, not full product analytics |

---

## Final Cutover Checklist

- old and new providers ran in parallel
- Supabase user ID stayed stable
- event names were not renamed during the provider swap
- at least one billing or account event was verified server-side
- dashboards were rebuilt or validated
- privacy policy and consent flow were updated if needed
