# Feature Flags FAQ

---

## General

**Q: Should I evaluate flags on the server or client?**

Prefer server-side evaluation in Server Components and Server Actions. This approach avoids:
- Sending SDK credentials to the browser
- Flash-of-wrong-content (FOWC) when the flag state loads after initial render
- Client bundle bloat from a full flag SDK

Use client-side evaluation only when you need real-time flag updates (e.g., a live feature toggle without a page reload) or when evaluating flags inside an event handler that runs entirely in the browser.

---

**Q: Will flag evaluation slow down my pages?**

With local evaluation mode (available in PostHog, Flagsmith, Statsig, and Unleash SDKs), the flag spec is downloaded once at startup and cached in memory. Per-request evaluation is a local hash computation — effectively zero latency. Network-based evaluation adds 20–100ms per request depending on provider and region.

Always use local evaluation mode in production. See each provider's setup guide for how to enable it.

---

**Q: How do I avoid re-initializing the SDK on every request in Next.js?**

Use a module-level singleton:

```typescript
// src/lib/flags/client.ts
let _client: SdkClient | null = null;

export function getClient(): SdkClient {
  if (_client) return _client;
  _client = new SdkClient(process.env.SDK_KEY!);
  return _client;
}
```

Next.js module scope persists across requests in the same process. This pattern works correctly in both `nodejs` runtime and Edge Runtime (with Edge-compatible SDKs).

---

**Q: What happens if the flag provider goes down?**

All examples in this skill use a `try/catch` that returns a safe default on error. For subscription gates (where the flag returning `false` means "access denied"), the safe default should be `false` — fail closed. For feature rollout flags (where `false` means "show old behavior"), failing closed is also correct. For kill switches (where `true` means "maintenance mode"), the safe default depends on your risk tolerance.

Document your chosen default for each flag in `src/lib/flags/keys.ts` comments.

---

## SSR and Hydration

**Q: Can flags cause React hydration mismatches?**

Yes, if you evaluate a flag differently on the server and client. The safest pattern is server-only evaluation: evaluate the flag in a Server Component and pass the result as a prop to Client Components. Never re-evaluate the same flag on the client after SSR.

If you need client-side evaluation, use a `useEffect` to load flag state after hydration and render a loading state until the flag is resolved. Do not render different content during SSR versus after hydration.

---

**Q: How do I pass server-evaluated flag values to Client Components?**

Pass them as props from the Server Component:

```tsx
// Server Component
const showFeature = await checkFlag(FLAGS.NEW_DASHBOARD);
return <FeaturePanel enabled={showFeature} />;

// Client Component receives a stable boolean prop — no hydration mismatch
"use client";
export function FeaturePanel({ enabled }: { enabled: boolean }) {
  return enabled ? <NewPanel /> : <OldPanel />;
}
```

---

## Subscription Gating

**Q: Should I gate features in the database, in the flag system, or both?**

For subscription tier gating (STARTER vs PRO), the source of truth for whether a user has access is the `Subscription` table in Prisma. The flag system adds a layer of control on top — useful for gradual rollouts of paid features. A common pattern:

1. Check Prisma subscription first (authoritative source of truth for billing).
2. Pass the plan as a targeting property to the flag SDK.
3. The flag dashboard controls rollout percentage within each plan tier.

Do not rely solely on the flag system for billing-critical access control. Always verify the subscription status from the database in Server Actions that perform sensitive operations.

---

**Q: What if a user's subscription lapses? Does the flag system update automatically?**

No. Flag targeting rules use the properties you pass at evaluation time. If you pass `planId: "PRO"` for a user whose subscription just lapsed (but whose Prisma record has not been updated yet), the flag will return `true` incorrectly. Always read the subscription from Prisma at evaluation time rather than caching it in a session or cookie.

---

## A/B Testing

**Q: How long should I run an A/B test?**

Until you reach statistical significance for your primary metric. PostHog, Statsig, and LaunchDarkly all show statistical significance indicators in their experiment dashboards. A common minimum is 2 weeks with at least 200 conversions per variant. Do not stop a test early because one variant looks better — early stopping inflates false positive rates.

---

**Q: Can I use feature flags for A/B tests that affect billing pages?**

Yes, but be cautious. Test copy, layout, and pricing display. Do not A/B test the actual price charged — that creates significant legal and billing reconciliation complexity. Use the flag only to control what is shown, not what is stored in Prisma.

---

## Operations

**Q: How do I manage flags across development, staging, and production environments?**

All providers support multiple environments. Use separate SDK keys for each environment. The `development` environment flag state should never affect `production`. In development, enable flags freely for testing. Only enable flags in `production` through a deliberate change in the provider dashboard.

---

**Q: How many flags is too many?**

There is no hard limit, but flags have a maintenance cost. A flag that is never cleaned up becomes dead code. A good heuristic:

- Short-lived rollout flags: remove within 4–8 weeks of reaching 100%
- A/B test flags: remove within 2 weeks of declaring a winner
- Subscription gates: these are long-lived and acceptable to keep indefinitely
- Kill switches: keep them, but document what they control

Run a quarterly audit: `grep -rn "FLAGS\." src` and cross-check with the provider dashboard.

---

**Q: Do I need to add feature flags to `.env.sample`?**

Yes. Add the provider key to both `.env.sample` and `.env.sample.en` with a placeholder value and a comment explaining where to find the key:

```bash
# Feature Flags (PostHog)
# Get your server-side API key from: app.posthog.com → Settings → Project → Project API Key
POSTHOG_API_KEY=phc_your_key_here
POSTHOG_HOST=https://us.i.posthog.com
```

This ensures the next developer who clones the repo knows what credentials are needed.
