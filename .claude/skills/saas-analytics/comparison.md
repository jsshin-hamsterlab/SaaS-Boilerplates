# Analytics Provider Comparison

Detailed comparison of the supported analytics providers. Pricing and feature notes below were refreshed against the vendors' public docs and pricing pages in March 2026.

---

## Quick Comparison Table

| Platform | Best at | Current free tier | Paid entry point | Self-hostable | Cookie-free option | Notes |
|---|---|---|---|---|---|---|
| **PostHog** | All-in-one product analytics | 1M product analytics events/month | starts at `$0.00005/event` after the free tier | Yes | Yes, with memory-only mode | Best default for this boilerplate |
| **Mixpanel** | Funnels and cohorts | 1M monthly events free | usage-based overage, Growth/Enterprise upsell | No | No | Pricing model changed materially from older docs |
| **Amplitude** | Enterprise analytics + experimentation | Starter: 10K MTUs and up to 10M events | paid plans are sales-led | No | No | Starter bundle is stronger than older docs implied |
| **GA4** | Acquisition and Google ecosystem reporting | Standard GA4 is free | GA4 360 is enterprise/custom | No | No | Best if Ads/Search Console matter |
| **Plausible** | Privacy-first web analytics | No permanent free cloud tier, but a 30-day free trial | Starter plan begins at `$9/mo` for 10K pageviews | Yes | Yes | Hosted pricing now varies by plan tier and traffic |
| **Umami** | Open-source privacy-first analytics | Hobby: 100K events/month, up to 3 websites | Pro is `$20/mo` | Yes | Yes | Hosted pricing is now simpler than older 3-tier docs |

---

## 1. PostHog

**Type**: Product analytics platform with adjacent products  
**Best for**: Teams that want one vendor for product analytics, web analytics, feature flags, experiments, surveys, and session replay

### Current pricing snapshot

| Item | Current public pricing signal |
|---|---|
| Product analytics | First 1M events/month free |
| Overage | Starts at `$0.00005/event` |
| Session replay | First 5K recordings/month free, then `$0.005/recording` |
| Feature flags | First 1M requests/month free, then usage-based |
| Billing model | Usage-based, per product |

### Pros
- One vendor covers analytics, replay, flags, experiments, surveys, and warehouse exports
- Official Next.js guidance now uses `instrumentation-client.ts` and App Router-friendly pageview capture
- Open-source core and self-hosting remain available
- Strong fit for B2B SaaS because person, group, and feature-flag analytics all live together
- Good Server Action story via `posthog-node`

### Cons
- Product-by-product pricing can surprise teams that turn on many modules at once
- Easy to over-instrument without a typed event catalog
- Self-hosting is operationally heavier than the cloud plans
- Overkill if you only need simple marketing-site pageview analytics

### Notable 2025-2026 Updates
- Error tracking
- PostHog AI and LLM analytics
- Mobile session replay
- PostHog MCP server

### Best For
SaaS teams that want one default answer and do not want to stitch together multiple analytics vendors.

---

## 2. Mixpanel

**Type**: Product analytics  
**Best for**: Teams that care more about analysis quality than bundled adjacent tools

### Current pricing snapshot

| Item | Current public pricing signal |
|---|---|
| Free | `$0`, capped at 1M monthly events |
| Overage | `$0.28` per 1K events after the free cap before volume discounts |
| Free plan messaging | Includes 10K monthly session replays |
| Growth messaging | Starts at `$0`, includes 20K monthly session replays free before overage |
| Enterprise | Sales-led |

### Pros
- Best-in-class funnel and cohort analysis
- Free tier still works for early-stage apps, but the cap is much lower than older documentation claimed
- Flows visualization and strong retention analysis
- Session replay is now part of Mixpanel's pricing story instead of being entirely absent
- Official JavaScript and Node SDKs
- Feature Flags APIs now exist in the developer platform

### Cons
- No self-hosting option
- You still need a second tool for feature delivery workflows in most apps
- Requires strict event taxonomy discipline
- Pricing is more usage-based than older flat-plan docs suggest

### Notable 2025-2026 Updates
- Server-Side Stitching
- Heatmaps
- Mobile Session Replay
- Mixpanel MCP server beta
- Feature Flags APIs

### Best For
Teams that want strong analysis-first product analytics and are fine pairing it with another tool for flags, replay depth, or marketing-site analytics.

---

## 3. Amplitude

**Type**: Behavioral analytics platform  
**Best for**: Teams that want analytics, experimentation, and governance in a more enterprise-shaped package

### Current pricing snapshot

| Plan | What the public pricing page currently says |
|---|---|
| Starter | Free: 10K MTUs and up to 10M events |
| Starter bundle | Session Replay, unlimited feature flags, Web Experimentation, AI Feedback, unlimited sources/destinations |
| Plus | Starts at `$49/mo` billed annually, up to 300K MTUs or 25M events |
| Enterprise | Sales-led |

Note: the Amplitude pricing page has shown inconsistent free-tier wording in different sections. Confirm MTU limits with Amplitude if the boundary matters to your budget.

### Pros
- Strong behavioral analysis and pathfinding
- The free Starter bundle is more capable than many older comparison tables suggest
- Strong data governance, roles, and enterprise controls
- Good experimentation and replay story
- Mature integrations ecosystem

### Cons
- MTU pricing is harder to reason about than simple event-based pricing
- No self-hosting
- Paid pricing is less transparent than PostHog, Plausible, or Umami
- More enterprise-weighted setup than this boilerplate usually needs

### Notable 2025-2026 Updates
- Session Replay GA
- AI Feedback
- AI Analytics Platform with agent workflows and MCP support

### Best For
Teams moving up-market that want analytics, replay, experimentation, and governance under a vendor with a strong enterprise reputation.

---

## 4. Google Analytics 4 (GA4)

**Type**: Web analytics plus basic event analytics  
**Best for**: Acquisition reporting, Ads integration, Search Console, and teams already fluent in GA

### Current pricing snapshot

| Tier | Cost | Notes |
|---|---|---|
| GA4 Standard | Free | Core analytics, event collection, Realtime, Ads/Search Console integrations |
| GA4 360 | Enterprise/custom | Google does not publish a simple list price on current official pages |

### Pros
- Completely free for standard use
- Deep integration with Google Ads, Search Console, Looker Studio
- Huge ecosystem and familiar reporting model
- Realtime and acquisition reporting are strong for marketing teams
- Works well as a secondary analytics source even when product analytics lives elsewhere

### Cons
- Requires cookie consent in EU/EEA setups
- Harder to use for product analytics than PostHog, Mixpanel, or Amplitude
- Event model and reporting UI remain confusing for many teams
- No self-hosting

### Notable 2025-2026 Updates
- Generated insights on the Home page
- Cross-channel budgeting beta
- Conversion attribution analysis beta
- Analytics Advisor and consent-hub improvements

### Best For
Teams that care about ad attribution and acquisition reporting more than feature-level product analysis.

---

## 5. Plausible

**Type**: Privacy-first web analytics  
**Best for**: Privacy-first hosted web analytics with a polished product

### Current pricing snapshot

| Monthly pageviews | Starter | Growth | Business |
|---|---|---|---|
| 10K | `$9` | `$14` | `$19` |
| 100K | `$19` | `$29` | `$39` |
| 1M | `$69` | `$104` | `$139` |

The hosted product currently offers a 30-day free trial with no credit card required. Self-hosting remains available.

Recent higher-tier capabilities shown across the pricing page, docs, and changelog include:
- Stats API
- Looker Studio Connector
- ecommerce revenue attribution
- funnels
- consolidated views
- goals with custom properties
- managed proxy
- SSO on enterprise

### Pros
- Cookieless by default
- No consent banner needed for the common hosted setup
- Lightweight script and simple dashboard
- Strong hosted UX for a privacy-first product
- Open source and self-hostable

### Cons
- No user-level product analytics
- Not a replacement for full product analytics in an authenticated app
- Higher hosted tiers cost more than Umami at the same traffic volume

### Best For
Privacy-conscious founders and public marketing sites. It pairs very well with PostHog or Mixpanel for authenticated in-app analytics.

---

## 6. Umami

**Type**: Privacy-first web analytics  
**Best for**: Teams that want an open-source stack with a usable free hosted tier

### Current pricing snapshot

| Plan | Cost | Limits |
|---|---|---|
| Hobby | `$0` | 100K events/month, up to 3 websites, 6 months retention |
| Pro | `$20/mo` | 1M events/month, unlimited websites, unlimited team members, 5 years retention |
| Pro overage | usage-based | `$0.00002` per additional event |
| Enterprise | Custom | custom pricing, SLA, enterprise support |
| Self-hosted | infra cost only | full control, but you operate it |

Current hosted Pro also advertises a 14-day free trial.

### Pros
- Open source (MIT)
- Cookieless tracking
- Self-hosting path with full control
- Simple script-based Next.js integration
- Custom events, attribution, API access, and custom dashboards
- Free hosted tier is materially better than older docs suggested

### Cons
- Not a full product analytics suite
- Smaller ecosystem than Plausible or GA4
- Self-hosting still means operating your own analytics service

### Notable 2025-2026 Updates
- Umami v3 UI refresh
- Segments and cohorts
- Links and pixels
- Data export improvements

### Best For
Developers who want privacy-first analytics, a free hosted entry point, or a future path to self-hosting.

---

## Side-by-Side: Product Analytics Providers

| Feature | PostHog | Mixpanel | Amplitude |
|---|---|---|---|
| Free tier headline | 1M events/mo | 1M events/mo | 10K MTUs / 10M events |
| Session replay | Yes | Yes | Yes |
| Feature flags | Yes | API support exists | Yes |
| Experimentation | Yes | No | Yes |
| Self-hostable | Yes | No | No |
| App Router docs | Strong official docs | Strong SDK docs | Strong SDK docs |
| Group / account analytics | Yes | Yes | Yes |
| Server-side capture | Yes | Yes | Yes |

## Side-by-Side: Privacy-First Web Analytics

| Feature | Plausible | Umami | GA4 |
|---|---|---|---|
| Cookieless | Yes | Yes | No |
| Open source | Yes (AGPL) | Yes (MIT) | No |
| Self-hostable | Yes | Yes | No |
| Custom events | Yes | Yes | Yes |
| Funnels | Yes | Yes | Yes, but less opinionated |
| Hosted free tier | Trial only | Yes | Yes |
| GDPR-friendly default | Yes | Yes | No |
