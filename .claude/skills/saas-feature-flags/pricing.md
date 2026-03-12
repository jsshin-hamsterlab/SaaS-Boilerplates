# Feature Flag Provider Pricing

Pricing data below is based on web research conducted in March 2026. Provider pricing changes frequently — always verify directly on each provider's pricing page before making a final decision.

<!-- NEEDS_MANUAL_REVIEW: All pricing figures below should be verified against the provider's live pricing page before production use. -->

---

## LaunchDarkly

**Source**: [launchdarkly.com/pricing](https://launchdarkly.com/pricing) — last researched March 2026

| Tier | Price | Limits |
|---|---|---|
| Developer (free) | $0 | 1,000 client-side MAU/mo, 1 project, 3 environments |
| Foundation | $10/service connection/mo (annual) or $12/mo (monthly) | Unlimited projects and environments, SSO included |
| Enterprise | Custom | Full governance, approval workflows, SLAs |

**Additional usage costs**:
- Additional client-side MAU: $10/1,000 MAU/mo
- SSO/SAML add-on: $10/seat/mo (if not on Foundation+)
- Experimentation (A/B tests): requires add-on on non-Enterprise plans

**Typical annual spend**:
- Small team (< 1K MAU): $0 (Developer tier)
- Growth SaaS (5K MAU, 3 seats): ~$600–$1,200/year
- Mid-market: $20,000–$120,000/year (enterprise contracts)

**Cost model**: Primarily seat + MAU based. Predictable for small teams; can escalate quickly with high MAU or enterprise features.

**Verdict**: Expensive relative to alternatives unless you specifically need enterprise governance features (approvals, audit logs, SLAs).

<!-- NEEDS_MANUAL_REVIEW: LaunchDarkly pricing tiers and MAU costs should be verified at launchdarkly.com/pricing before committing. -->

---

## Flagsmith

**Source**: [flagsmith.com/pricing](https://www.flagsmith.com/pricing) — last researched March 2026

| Tier | Price | Limits |
|---|---|---|
| Cloud Free | $0 | 50,000 requests/mo, 1 user, 1 project |
| Cloud Start-Up | $45/mo | Up to 1M requests/mo, 3 users; $7/100K overage |
| Cloud Scale | Custom | Unlimited, SLAs |
| Self-hosted OSS | $0 | Unlimited requests, unlimited users, unlimited projects |
| Private Cloud | Custom | Isolated single-tenant in your cloud region |

**What the OSS version includes**:
- Boolean flags, remote config (string/number/JSON values)
- Segments and targeting rules
- All standard SDK features

**What OSS does NOT include** (Enterprise/cloud only):
- SAML/SSO
- Change requests and approval workflows
- Audit logs
- Role-based access control beyond basic permissions

**Cost model**: Request-volume based for cloud. OSS is free forever with no usage limits.

**Verdict**: Best cost/value for teams that can self-host. Cloud Start-Up at $45/mo is reasonable for early-stage SaaS up to 1M requests/mo.

---

## PostHog Feature Flags

**Source**: [posthog.com/pricing](https://posthog.com/pricing) — last researched March 2026

| Tier | Price | Flag request limits |
|---|---|---|
| Free | $0 | 1,000,000 flag requests/mo (resets monthly) |
| Paid (usage-based) | See below | Beyond 1M |

**Flag request pricing (paid tier)**:
| Volume | Price per request |
|---|---|
| 1–2M | $0.0001 |
| 2–10M | $0.000045 |
| 10–50M | $0.000025 |
| 50M+ | $0.00001 |

**Important notes**:
- Flag requests are priced separately from analytics events, session replays, and A/B tests.
- No credit card required to start with the free tier.
- When you exceed the billing limit, the `/flags` endpoint returns a `quota_limited` response rather than failing hard.
- PostHog charges for the entire platform across products; you only pay for what you use.

**Example monthly costs**:
- 500K flag requests/mo: $0 (free tier)
- 2M flag requests/mo: ~$100 (first 1M free, next 1M at $0.0001)
- 5M flag requests/mo: ~$235 (1M free + 1M at $0.0001 + 3M at $0.000045)

**Verdict**: Best free tier for small/medium SaaS. 1M requests/mo covers most early-stage apps at no cost. The all-in-one platform value is strong if you also need analytics.

---

## Statsig

**Source**: [statsig.com/pricing](https://statsig.com/pricing) — last researched March 2026

| Tier | Price | Limits |
|---|---|---|
| Free | $0 | Unlimited feature flags, 2M metered events/mo |
| Pro | See below | 5M metered events/mo included |
| Enterprise | Custom annual | Unlimited |

**Pro tier pricing**:
- 5M events/mo included
- $0.05 per additional 1,000 events beyond 5M

**Key pricing philosophy**: Feature flags themselves are unlimited and free. You pay for metered events (analytics exposures, custom events). Every flag evaluation that generates an exposure event counts toward your event quota.

**What "metered events" includes**:
- Feature gate exposures (each flag check = 1 exposure event)
- Experiment exposures
- Custom analytics events
- Layer parameter exposures

**Example monthly costs**:
- Small app (< 2M total events): $0 (free tier)
- 10M events/mo: ~$250 (5M included on Pro + 5M overage at $0.05/1K)
- High-traffic app (100M events/mo): ~$4,750/mo

**No credit card required** to start with free tier.

**Verdict**: Most generous free tier for flags specifically. Unlimited flags is a strong differentiator. Costs can grow if your app generates many analytics events, but for pure flag usage with minimal analytics, the free tier covers most cases.

---

## Vercel Edge Config

**Source**: [vercel.com/docs/edge-config/edge-config-limits](https://vercel.com/docs/edge-config/edge-config-limits) and [vercel.com/docs/flags/vercel-flags/limits-and-pricing](https://vercel.com/docs/flags/vercel-flags/limits-and-pricing) — last researched March 2026

**Edge Config (raw key-value store)**:
- Included on all Vercel plans (Hobby, Pro, Enterprise)
- Reads are billed as part of Vercel's standard data transfer
- Edge Config reads complete within 15ms at P99 globally, often under 1ms

**Vercel Flags SDK (typed flag abstraction layer)**:
- $30 per 1M flag requests ($0.00003/event)
- Free allocation included varies by Vercel plan

**Vercel plan context**:
| Vercel Plan | Monthly cost | Edge Config |
|---|---|---|
| Hobby | $0 | Included |
| Pro | $20/seat/mo | Included |
| Enterprise | Custom | Included |

**Important limitations of Edge Config for feature flags**:
- No targeting UI — flags are raw JSON keys
- No percentage rollout logic built in — you implement it
- No audit trail beyond Vercel's deployment history
- Best suited for simple on/off flags or environment-based config, not complex targeting

**Verdict**: Zero additional cost if already on Vercel. Unbeatable for simple flags needing sub-millisecond reads at the edge. Not a replacement for a full flag management platform.

<!-- NEEDS_MANUAL_REVIEW: Verify current Edge Config read limits per plan at vercel.com/docs/edge-config/edge-config-limits before launch. -->

---

## Unleash

**Source**: [getunleash.io/pricing](https://www.getunleash.io/pricing) — last researched March 2026

| Tier | Price | Notes |
|---|---|---|
| OSS (self-hosted) | $0 | Unlimited flags, users, environments |
| Cloud (pay-as-you-go) | $80/mo minimum | 2 environments, 3 projects, 5 members |
| Cloud Enterprise | $75/seat/mo (annual, 5-seat minimum) | Full governance, SLAs |

**Self-hosted OSS includes**:
- All activation strategies (gradual rollout, user ID, custom)
- Unlimited projects, environments, flags
- All official SDKs (30+ languages)
- Basic metrics and event history

**Self-hosted Enterprise adds** (paid license):
- SAML/SSO
- Change requests and approval workflows
- Audit logs
- Advanced RBAC
- Premium support

**Typical cloud costs**:
- Small team (5 seats): $375/mo minimum (annual)
- Medium team (10 seats): $750/mo

**Verdict**: Best total-cost option if you self-host. OSS is fully functional for most SaaS use cases. Cloud pricing is expensive compared to PostHog or Flagsmith for teams that cannot self-host.

---

## Cost Comparison Summary

| Provider | Free tier | Paid starts at | Best for |
|---|---|---|---|
| **LaunchDarkly** | 1K MAU | ~$120/mo (Foundation) | Enterprise governance |
| **Flagsmith** | 50K req/mo | $45/mo | Low-cost managed or self-hosted OSS |
| **PostHog** | 1M req/mo | Pay-as-you-go | All-in-one platform, generous free tier |
| **Statsig** | Unlimited flags, 2M events | Pro tier for 5M events | Generous flag free tier, strong stats |
| **Vercel Edge Config** | Included in Vercel plan | Flags SDK: $30/1M req | Already-on-Vercel teams needing edge speed |
| **Unleash** | Unlimited (self-hosted OSS) | $80/mo (cloud) | Self-hosted control, no vendor lock-in |

**Recommendation for this boilerplate**:
- Start free: **PostHog** (1M requests/mo free, no credit card) or **Vercel Edge Config** (included in Vercel plan)
- Scale cheap: **Flagsmith Start-Up** ($45/mo for up to 1M requests/mo)
- Scale with analytics: **PostHog** or **Statsig** (both have usage-based pricing that scales with traffic)
- Enterprise: **LaunchDarkly** or **Unleash Enterprise**
