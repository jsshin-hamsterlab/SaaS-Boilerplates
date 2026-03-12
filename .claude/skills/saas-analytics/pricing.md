# Analytics Provider Cost Simulations

Volume-based cost analysis for the providers in this skill. Pricing below was refreshed against current public vendor pages in March 2026 and intentionally avoids stale self-hosting guesswork when the vendor does not publish a reliable hosted cost for it.

---

## Definitions

| Term | Definition |
|---|---|
| **Event** | A single tracked action such as a pageview, click, sign-up, or server-side mutation |
| **MTU** | Monthly Tracked User, a unique user who generated at least one tracked event that month |
| **Pageview** | One page load or route change in a web analytics product |
| **Session Replay** | A captured browser session used for behavioral debugging |

---

## Free Tier Comparison

| Provider | Free Events/Month | Free Users | Free Replays | Notes |
|---|---|---|---|---|
| PostHog | 1,000,000 product analytics events | Unlimited | 5,000 recordings | Feature flags also include 1M free requests/month |
| Mixpanel | 1,000,000 events | Unlimited | 10,000 monthly session replays on Free | Growth messaging includes 20,000 monthly replays |
| Amplitude | 10,000,000 events | 10,000 MTU | Included in Starter | Confirm MTU wording if your budget is tight |
| GA4 | Unlimited | Unlimited | None | Consent costs still matter operationally |
| Plausible | No permanent free cloud tier | N/A | N/A | 30-day free trial only |
| Umami Cloud Hobby | 100,000 events | N/A | N/A | Up to 3 websites, 6 months retention |
| Umami Self-hosted | Depends on your infra | N/A | N/A | Operational cost, not vendor cost |

**Free-tier summary**
- `PostHog` is the most generous all-in-one default for this boilerplate.
- `Mixpanel` is no longer the 20M-events free deal older docs referenced.
- `Amplitude` Starter is better than many old comparisons suggest because replay, flags, and experimentation are now bundled.
- `Umami` now has a genuinely useful hosted free tier.

---

## 10,000 Monthly Events / ~1,000 MAU

This is early-stage SaaS: handful of users, active development.

### Cloud Costs

| Provider | Monthly Cost | Notes |
|---|---|---|
| PostHog | $0 | Well within 1M free tier |
| Mixpanel | $0 | Well within 1M free tier |
| Amplitude | $0 | Within Starter if you stay under 10K MTU |
| GA4 | $0 | Free forever |
| Plausible | `$9/mo` on Starter | Growth and Business tiers cost more at the same traffic volume |
| Umami Cloud | $0 | Hobby includes 100K events/month |
| Umami Self-hosted | Infra only | Usually more work than the hosted Hobby tier at this scale |

**Recommendation at this scale**
- Use `PostHog` if you need product analytics.
- Use `Umami Hobby` if you only need privacy-first traffic analytics for free.
- Use `Plausible` only if you specifically want its hosted UX and are fine paying from day one after the trial.

---

## 100,000 Monthly Events / ~10,000 MAU

Growing SaaS: real customers, measuring funnel performance.

### Cloud Costs

| Provider | Monthly Cost | Calculation |
|---|---|---|
| PostHog | $0 | Still within 1M free tier |
| Mixpanel | $0 | Still within the 1M free tier |
| Amplitude | $0 if still under 10K MTU | Above that, treat pricing as sales-led |
| GA4 | $0 | Free |
| Plausible | `$19/mo` on Starter | Growth is `$29`, Business is `$39` at 100K pageviews |
| Umami Cloud | $0 | Hobby still covers 100K events/month |

### Hidden Costs at 100K Events

| Cost Item | Provider | Impact |
|---|---|---|
| Consent banner / CMP implementation | GA4, Mixpanel, Amplitude, default PostHog | Engineering time and legal review |
| Replay volume | PostHog, Mixpanel, Amplitude | Can move you onto paid usage faster than event counts alone |
| Multi-site / multi-user hosted plans | Plausible | Growth and Business tiers add cost even at the same traffic |
| API / SSO / managed proxy features | Plausible, Umami | Higher paid tiers or enterprise |

**Recommendation at this scale**
- `PostHog` is still the cleanest default if the product team needs real behavioral analytics.
- `Plausible Starter` is inexpensive for a marketing site, but check Growth/Business if you need more sites, users, or API-heavy workflows.
- `Umami Hobby` remains a strong free option if you only need web analytics.

---

## 1,000,000 Monthly Events / ~100,000 MAU

Scale-up: analytics spend becomes a real line item.

### Cloud Costs

| Provider | Monthly Cost | Calculation |
|---|---|---|
| PostHog | $0 at exactly 1M | Overage starts after the free cap at `$0.00005/event` before discounts |
| Mixpanel | $0 at exactly 1M | Overage starts after the free cap at `$0.28` per 1K events before discounts |
| Amplitude | Still free only if MTU stays under 10K | Otherwise assume paid, sales-led pricing |
| GA4 | $0 | Free |
| Plausible | `$69` Starter / `$104` Growth / `$139` Business | 1M pageviews |
| Umami Cloud | `$20/mo` | Pro includes 1M events/month |

### Session Replay Costs at Scale

Session replay is where older comparison tables go stale fastest. Re-check replay pricing before enabling it broadly for all users.

A safe rollout pattern is:
1. start with product analytics only
2. enable replay for a small subset of sessions
3. measure replay volume separately from event volume

---

## Self-Hosted Reality Check

Self-hosting can still be the right answer for `PostHog`, `Plausible`, or `Umami`, but do not compare it to hosted pricing using only VM cost.

Also include:
- backups
- upgrades
- monitoring
- on-call time
- storage growth for events or replay assets

For this boilerplate:
- `Plausible` and `Umami` are reasonable to self-host if privacy or data residency is the real requirement.
- `PostHog` self-hosting is powerful, but it is the heaviest operational choice by far.
- At small scale, hosted plans are usually cheaper once engineering time is counted.

---

## Total Cost of Ownership Comparison

At 1M monthly events/pageviews:

| Provider | Platform Fee | Infra (if self-hosted) | Engineering Overhead | Summary |
|---|---|---|---|---|
| PostHog Cloud | `$0` at exactly 1M events | — | Low | Lowest total cost if you need product analytics |
| Mixpanel Cloud | `$0` at exactly 1M events | — | Low | Good if the analysis layer matters more than the bundle |
| Amplitude Starter | `$0` only if MTU stays within Starter | — | Low | MTU is the important constraint |
| GA4 | `$0` | — | Low | Cheapest marketing analytics option if consent is acceptable |
| Plausible Cloud | `$69` on Starter at 1M pageviews | — | Very low | Predictable hosted privacy-first pricing |
| Umami Pro | `$20` | — | Low | Cheapest hosted privacy-first option at this volume |

**Conclusion**
- `PostHog` and `Mixpanel` are still compelling at 1M monthly product events.
- `Umami Pro` is currently the cheapest hosted privacy-first option at 1M web events/pageviews.
- `Plausible` costs more than Umami, but offers a stronger hosted product and more mature higher-tier features.

---

## Recommended Cost Strategy by Stage

| Stage | Events/mo | Recommendation | Cost |
|---|---|---|---|
| Pre-launch | 0 | PostHog or Umami Hobby | $0 |
| Beta / early users | <100K | PostHog for app analytics, Umami Hobby for traffic | $0 |
| Growth | 100K–1M | PostHog, Mixpanel, or Plausible/Umami hybrid | $0 to low double-digits |
| Scale | 1M+ | Re-check replay, overage, and consent costs before broad rollout | Usage-based |
| Enterprise | 10M+ or strict compliance | Vendor negotiation or deliberate self-hosting | Custom |

Add `Plausible` when you want a privacy-first hosted marketing dashboard with a nicer hosted product than Umami and are comfortable paying for it earlier.
