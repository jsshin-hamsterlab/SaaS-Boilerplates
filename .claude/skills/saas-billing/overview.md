# /billing

## Overview

This skill helps you choose and integrate a subscription billing stack for the SaaS boilerplate. The repo already ships with:

- `src/lib/payment/gateway.ts`
- `src/lib/payment/polar.ts`
- `src/lib/payment/plans.ts`
- `src/app/api/webhooks/polar/route.ts`
- `src/actions/subscription.ts`

The practical decision is not just "which API looks nicest?" It is:

1. Who should be the merchant of record.
2. Who should own tax and compliance.
3. How much billing flexibility you need in the next 12 months.
4. How closely the provider matches the boilerplate's current Polar-first shape.

## Payment Model Comparison

| Model | Best fit | Tax owner | Checkout control | Typical cost shape |
|---|---|---|---|---|
| **Processor** (`Stripe`) | Custom flows, marketplaces, deep usage billing | You | Highest | Lowest raw processing fee, optional billing/tax add-ons |
| **Merchant of Record** (`Polar`, `Creem`, `Paddle`, `Lemon Squeezy`) | Global SaaS, small team, fast compliance | Provider | Medium | Higher transaction fee, tax/compliance included |
| **Billing platform** (`Chargebee`) | Enterprise B2B, complex catalogs, quoting, entitlements | You | High | Platform fee plus gateway fee |

## 2026 Decision Flow

```text
START
|
|-- Need maximum control, custom checkout, marketplace payouts, or advanced usage billing?
|   `-- Stripe
|
|-- Need global tax handled for you?
|   |
|   |-- Want the best repo fit and strong developer DX?
|   |   `-- Polar
|   |
|   |-- Want the cheapest documented MoR baseline?
|   |   `-- Creem
|   |
|   |-- Need mature global B2B tooling and buyer operations?
|   |   `-- Paddle
|   |
|   `-- Already on Lemon Squeezy or need its software-selling workflow?
|       `-- Lemon Squeezy
|
|-- Need CPQ, complex catalogs, package pricing, entitlements, or deep finance workflows?
|   `-- Chargebee + Stripe
|
`-- Only building UI and settings pages right now?
    `-- Keep PAYMENT_GATEWAY=mock until launch work starts
```

## Current Recommendations

- **Default recommendation for this boilerplate**: `Polar`
  Reason: it already matches the repo's gateway and webhook structure, and its MoR model removes tax overhead.
- **Lowest-cost MoR to evaluate**: `Creem`
  Reason: public pricing remains lower than Paddle/Lemon Squeezy, but it is a younger platform.
- **Best enterprise MoR**: `Paddle`
  Reason: buyer support, tax handling, migrations, and localized price previews are all stronger than most smaller MoRs.
- **Best pure API platform**: `Stripe`
  Reason: Billing, Tax, flexible billing mode, meter events, and customer portal remain the deepest toolkit.
- **Best enterprise billing layer**: `Chargebee + Stripe`
  Reason: package pricing, percentage pricing, price variants, entitlements, and CPQ fit complex B2B catalogs.

## New Competitors To Watch

- **Dodo Payments**
  MoR focused on developer onboarding and now documents a Next.js 16 App Router flow.
- **RevenueCat Web Billing**
  Worth evaluating for app-first businesses that sell on web but activate value inside mobile apps.

These are not first-choice fits for this boilerplate yet, but they are relevant in 2025-2026 comparisons.

## Project State Scan

Before changing anything, verify the current billing surface:

```bash
find src/lib/payment -maxdepth 2 -type f | sort
find src/app/api/webhooks -maxdepth 2 -type f | sort
rg -n "PAYMENT_GATEWAY|POLAR|STRIPE|PADDLE|LEMON|CREEM|CHARGEBEE" .env* src
sed -n '1,220p' src/actions/subscription.ts
sed -n '1,220p' src/lib/payment/gateway.ts
```

What you should expect today:

- The stock schema is Polar-shaped.
- `Subscription` stores `polarSubscriptionId` and `polarCustomerId`.
- The gateway factory currently returns `PolarGateway` or `MockGateway`.
- Non-Polar providers require additive schema and gateway work before production use.

## Execution Order

1. Read `comparison.md`.
2. Confirm whether the user wants processor, MoR, or billing platform.
3. Read `pricing.md` and validate the user's expected GMV.
4. Follow `setup-guide.md` for env vars, dashboard setup, webhook events, and local testing.
5. Use `examples.md` when wiring route handlers, Prisma writes, or server actions.
6. If moving from an existing provider, read `migration.md` before changing checkout flows.
7. Re-run type-check and manually verify the billing page plus webhook route.

## Interactive Questions To Ask

1. Do you want to own tax/compliance, or outsource it to an MoR?
2. Will you need seat-based, usage-based, or quoted/contract billing soon?
3. Are you launching globally on day one?
4. Do you need the fastest path with the fewest schema changes, or the most future flexibility?

## Repo-Specific Guidance

- Keep the mock gateway available until the new provider passes local verification.
- If you add a non-Polar provider, extend Prisma with provider-neutral fields such as:
  - `provider`
  - `externalCustomerId`
  - `externalSubscriptionId`
- Keep Supabase auth as the source of truth for the current user.
- Use route handlers under `src/app/api/webhooks/<provider>/route.ts`.
- Prefer hosted checkout and hosted customer portal links over custom payment UIs.

## Verification

```bash
npm run type-check
npm run lint
git diff --stat -- src/lib/payment src/actions/subscription.ts src/app/api/webhooks prisma .env.sample
```

# Confirm gateway switch
grep "PAYMENT_GATEWAY" .env.local
```

---

## Troubleshooting

### Polar webhook failure
- Verify `POLAR_WEBHOOK_SECRET` matches the secret set in Polar dashboard
- Confirm webhook URL is publicly accessible (use ngrok for local dev)
- Check that the webhook URL uses `https://`

### Stripe webhook signature mismatch
- Verify `STRIPE_WEBHOOK_SECRET` starts with `whsec_`
- Confirm raw body is being passed to `stripe.webhooks.constructEvent()`
- Local testing requires Stripe CLI: `stripe listen --forward-to localhost:3000/api/webhooks/stripe`

### Subscription state not updating after payment
- Check webhook handler updates Prisma `Subscription` record
- Verify `revalidatePath("/billing")` is called after update
- Check webhook logs in provider dashboard for delivery failures

### Test mode accidentally charging real cards
- Stripe: confirm key starts with `sk_test_`
- Polar: confirm sandbox mode is enabled in dashboard
- Never use production keys in `.env.local` during development
