# Billing Provider Comparison

Pricing and feature notes below are based on current 2025-2026 public docs. Always re-check production pricing for your region before launch because card mix, local methods, negotiated discounts, and tax treatment can change your effective rate.

## Quick Comparison Table

| Platform | Category | Public baseline | Strongest reason to choose it | Main caution |
|---|---|---|---|---|
| **Stripe** | Processor | 2.9% + 30¢ cards in the US | Deepest API surface and billing flexibility | You own tax/compliance unless you add Stripe Tax |
| **Polar** | MoR | 4% + 40¢ | Best DX fit for this repo, strong creator/dev tooling | Younger platform than Stripe/Paddle |
| **Creem** | MoR | 3.9% + 40¢ | Cheapest public MoR baseline | Still early-stage and docs are evolving |
| **Paddle** | MoR | 5% + 50¢ | Mature global SaaS operations and buyer support | Approval/onboarding is slower |
| **Lemon Squeezy** | MoR | 5% + 50¢ | Familiar digital product workflow, affiliate tooling | Stripe-owned and less compelling for new greenfield SaaS |
| **Chargebee** | Billing platform | Starter free to first $250K cumulative billings, then 0.75% overage | Best for complex B2B catalogs, quoting, and entitlements | You still need a gateway and tax setup |

## Stripe

**Type**: Payment processor  
**Baseline pricing**: 2.9% + 30¢ per successful online domestic card charge in the US

### What changed in 2025-2026

- Stripe Billing still has a pay-as-you-go tier at **0.7% of billing volume**, with an annual subscription alternative.
- Stripe Tax pricing remains split between:
  - **0.5%** for no-code tax collection on Checkout, Payment Links, and Invoicing.
  - **$0.50 per transaction** for tax calculation through custom/API flows in supported tax-registered regions.
- Stripe now documents:
  - **flexible billing mode**
  - **mixed interval subscriptions**
  - **billing meter events**
  - **migration/import tooling for subscriptions**

### Pros

- Best overall API and SDK quality.
- Works for one-time, recurring, metered, prepaid credit, and marketplace-style flows.
- Strong hosted products: Checkout, Customer Portal, Billing Portal, Tax, Radar.
- Best fit if you expect deep pricing experiments or usage-based AI billing.

### Cons

- You remain merchant of record.
- International VAT/GST/sales-tax handling is your job unless you layer Stripe Tax plus filings.
- The raw processing fee looks cheap until you add Billing, Tax, finance operations, and dispute handling.

### Best For

Teams that want maximum control, custom pricing logic, or expect to outgrow a simple MoR setup quickly.

## Polar

**Type**: Merchant of record  
**Baseline pricing**: 4% + 40¢

### Current pricing details

- International cards: **+1.5%**
- Subscription payments: **+0.5%**
- Monthly payout fee in active payout months: **$2**
- Stripe passthrough payout fee: **0.25% + $0.25**
- Cross-border payout markup: **0.25% to 1%**

### What changed in 2025-2026

- Official docs now surface:
  - **customer sessions / portal**
  - **usage-based billing**
  - **Next.js integration helpers**
  - **seat-based pricing** in private beta
- Polar publicly announced a **$10M seed round in 2025**, which matters because many teams worry about vendor longevity with younger MoRs.

### Pros

- Closest fit to this boilerplate's existing code and schema.
- Good TypeScript/Next.js developer experience.
- Handles tax, invoicing, and merchant-of-record burden.
- Strong fit for SaaS, OSS, API products, and developer tools.

### Cons

- Less enterprise-proven than Paddle or Stripe.
- Checkout customization is lighter than Stripe.
- The real effective rate rises on international recurring revenue because the 1.5% and 0.5% add-ons stack.

### Best For

Greenfield SaaS teams who want the fastest path from this repo to production billing with minimal tax complexity.

## Creem

**Type**: Merchant of record  
**Baseline pricing**: 3.9% + 40¢ on the public pricing page

### Important pricing note

Creem's pricing page and payout docs currently show **3.9% + 40¢**, while some intro copy in docs still references **30¢**. Treat the pricing page as the safer baseline and confirm the live quote in the dashboard before launch.

### Add-on pricing to know about

- Revenue splits: **+2%**
- Affiliate payouts: **+2%**
- Recovered-cart purchases: **+5%**

### What changed in 2025-2026

- Creem now documents:
  - a **Next.js integration package**
  - hosted **checkout**
  - a hosted **customer portal**
  - webhooks and payout docs that are clearer than early 2024 versions

### Pros

- Lowest advertised public MoR baseline in this comparison.
- Tax, fraud, and MoR responsibilities stay off your team.
- Good option for cost-sensitive founders who still want hosted checkout.

### Cons

- Younger platform than Polar and Paddle.
- Less battle-tested for enterprise operations.
- Some documentation still changes quickly.

### Best For

Founders who want MoR simplicity and care most about lowering percentage fees without dropping to a raw processor.

## Paddle

**Type**: Merchant of record  
**Baseline pricing**: 5% + 50¢, no monthly fee

### What changed in 2025-2026

- Paddle's current docs emphasize:
  - **PricePreview** with automatic IP-based localization
  - **buyer support** and tax handling included in its MoR model
  - migration assistance as part of onboarding
- A 2026 update added explicit rate limits for price preview APIs, which matters if you render pricing dynamically at scale.

### Pros

- Most mature MoR in this list for mainstream SaaS.
- Strong support for B2B billing, tax, and localized pricing.
- Good operational fit when you need buyer support, invoicing, and more formal sales workflows.

### Cons

- Highest setup friction for small teams.
- More expensive than Polar and Creem on public pricing.
- API and frontend integration are good, but less pleasant than Stripe or Polar.

### Best For

Global SaaS selling beyond the US on day one, especially B2B products that need tax handled cleanly and want a vendor with stronger operational depth.

## Lemon Squeezy

**Type**: Merchant of record  
**Baseline pricing**: 5% + 50¢

### Pricing details

- International cards: **+1.5%**
- PayPal transactions: **+1.5%**
- Subscription payments: **+0.5%**

### 2025-2026 reality check

- Lemon Squeezy remains operational and still documents:
  - affiliate management
  - customer portal APIs
  - webhooks
  - usage-based billing endpoints
- But it has been **owned by Stripe since July 2024**, so new greenfield builds should consider roadmap concentration risk.

### Pros

- Familiar for software sellers.
- Nice built-in workflows for affiliates and digital-product style checkout.
- Reasonable DX for small software businesses.

### Cons

- Public pricing is materially higher than Polar and Creem.
- Greenfield SaaS teams now have better alternatives unless they already know the product well.
- Long-term platform direction is no longer independent.

### Best For

Existing Lemon Squeezy teams, or smaller digital-product businesses that specifically value its software-selling workflow.

## Chargebee

**Type**: Billing platform  
**Public pricing**:

- **Starter**: free for the first **$250K cumulative billings**
- **0.75% overage** after that threshold
- **Performance** and **Enterprise**: custom pricing

### What changed in 2025-2026

Chargebee's current product and docs now highlight:

- **package pricing**
- **percentage-based pricing**
- **price variants**
- **entitlements**
- **custom usage metering**
- **CPQ Lite** included on Starter for up to 50 quotes

### Pros

- Best product in this list for sophisticated catalogs and quote-to-cash flows.
- Fits B2B SaaS with contracts, custom pricing, finance workflows, and product entitlements.
- Supports many gateways, not just Stripe.

### Cons

- Not a processor or MoR.
- Total cost is Chargebee plus gateway fees plus whatever you do for tax.
- Far more setup and model complexity than most early-stage SaaS teams need.

### Best For

Enterprise B2B companies with non-trivial packaging, pricing, contracting, or rev-ops needs.

## Recommendation Matrix

| Situation | Best fit |
|---|---|
| Shipping this repo quickly with the fewest billing changes | **Polar** |
| Cheapest MoR on public pricing | **Creem** |
| Maximum API control or future marketplace plans | **Stripe** |
| Mature global SaaS operations and buyer support | **Paddle** |
| Existing digital-product workflow already on Lemon Squeezy | **Lemon Squeezy** |
| Complex B2B quote-to-cash | **Chargebee + Stripe** |
