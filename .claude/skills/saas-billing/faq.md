# Billing FAQ

## Q1: Should I choose a processor or an MoR?

Choose **Stripe** if you want:

- maximum API control
- custom checkout logic
- usage-based or marketplace-heavy billing
- the option to negotiate processor pricing at scale

Choose **Polar, Creem, Paddle, or Lemon Squeezy** if you want:

- tax/compliance handled for you
- faster international launch
- hosted checkout and invoices
- fewer finance operations on your team

For this boilerplate specifically, **Polar** is the smoothest default because the current code already assumes it.

## Q2: How does tax work in 2026?

### MoR providers

Polar, Creem, Paddle, and Lemon Squeezy act as merchant of record. They collect and remit tax themselves.

### Stripe

You remain the seller. Stripe can help collect tax, but it does not remove your filing/remittance responsibility.

Stripe Tax pricing now depends on how you integrate it:

- **0.5%** for supported no-code flows such as Checkout, Payment Links, and Invoicing
- **$0.50 per taxed transaction** for API-based calculations in supported tax-registered regions

### Chargebee

Chargebee is not an MoR. It helps with billing and finance logic, but tax responsibility still stays with you.

## Q3: Which provider is best for AI or usage-based SaaS?

- **Stripe** if usage billing is core to your business and you want the deepest meter/event model.
- **Polar** if you want usage-based billing but still prefer an MoR and the repo's default path.
- **Chargebee + Stripe** if usage is only one part of a more complex B2B catalog.

## Q4: How do I test locally without charging real customers?

### Polar

Use sandbox credentials and sandbox products.

### Stripe

Use test keys and the Stripe CLI:

```bash
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

Common test card:

- `4242 4242 4242 4242`

### Mock gateway

Use:

```bash
PAYMENT_GATEWAY=mock
```

This is still the best choice while building billing UI before backend wiring is finished.

## Q5: What is the most common webhook mistake in App Router?

Parsing JSON before verification.

For signed webhooks, always:

1. read the raw body with `request.text()`
2. verify the signature
3. only then parse or process the event

This matters for Stripe, Polar, Paddle, Creem, and Lemon Squeezy.

## Q6: What changed in 2025-2026 that matters most?

- **Stripe**: flexible billing mode, mixed interval subscriptions, better meter-event docs, and current Tax/Billing pricing details.
- **Polar**: clearer customer-session portal flow, stronger usage-billing support, and seat-based pricing in private beta.
- **Paddle**: stronger localized price preview guidance and clearer rate limits/documentation for the newer Billing platform.
- **Creem**: better Next.js integration story and clearer hosted checkout/customer portal docs.
- **Chargebee**: stronger catalog tooling around package pricing, percentage pricing, entitlements, and variants.

## Q7: Can I offer free trials?

Yes.

- **Stripe**: configure trials in subscription data or the product setup.
- **Polar**: configure trial behavior in the product/catalog settings and pass the resulting checkout through your normal flow.
- **Paddle, Creem, Lemon Squeezy**: all support trial-style subscription onboarding, but configure it in the dashboard or the provider's checkout settings rather than inventing it in app code.

## Q8: How should I display prices in multiple currencies?

- **Paddle**: use `PricePreview` for localized display.
- **MoRs in general**: let the hosted checkout/localization system do as much work as possible.
- **Stripe**: create explicit price objects per currency instead of relying on display-time conversion.

## Q9: What is the biggest Prisma mistake when adding a new provider?

Trying to squeeze every provider into the stock Polar columns.

Add neutral external ID columns or provider-specific columns before you ship. Do not overload `polarSubscriptionId` for Stripe, Paddle, or another provider.

## Q10: What happens if I switch providers later?

Subscriptions do not magically move between providers.

Expect to:

- export customer and subscription state
- send customers through a new checkout or payment-method confirmation flow
- preserve remaining paid time
- keep old subscriptions active until the new one is confirmed

That is why `migration.md` exists and why a gradual rollout is safer than a same-day cutover.
