# Billing Setup Guide

Follow the section for the provider you choose. All flows assume:

1. `npm run dev` works locally.
2. You have a public callback/webhook URL for local testing.
3. You will keep `PAYMENT_GATEWAY=mock` until the new provider is verified.

## Shared Repo Work

No matter which provider you choose:

1. Update `.env.local` and `.env.sample`.
2. Add provider price/product IDs to `src/lib/payment/plans.ts`.
3. Update `src/lib/payment/gateway.ts`.
4. Add a webhook route under `src/app/api/webhooks/<provider>/route.ts` if the provider uses server-to-server subscription events.
5. Extend Prisma if you need IDs that are not already in the Polar-shaped schema.

## Polar Setup

**Best fit for this repo today**

### Dashboard

1. Create `Starter` and `Pro` recurring products in Polar.
2. Generate an access token with checkout and subscription scopes.
3. Add a webhook destination:
   - local: `https://YOUR_TUNNEL/api/webhooks/polar`
   - prod: `https://YOUR_DOMAIN/api/webhooks/polar`
4. Subscribe to the subscription lifecycle events your route handles.

### Environment

```bash
PAYMENT_GATEWAY=polar
NEXT_PUBLIC_SITE_URL=http://localhost:3000

POLAR_ACCESS_TOKEN=pat_xxxxxxxxxxxxxxxxx
POLAR_WEBHOOK_SECRET=whsec_xxxxxxxxxxxxxxxxx
POLAR_ENV=sandbox

POLAR_STARTER_PRODUCT_ID=prod_xxxxx
POLAR_PRO_PRODUCT_ID=prod_xxxxx
```

### Code Notes

- The repo already contains `src/lib/payment/polar.ts`.
- The existing webhook route is at `src/app/api/webhooks/polar/route.ts`.
- Upgrade that route to verify signatures with the raw request body before production launch.

## Stripe Setup

**Best if you want full API control**

### Dashboard

1. Create `Starter` and `Pro` products and recurring prices.
2. Enable Checkout and Billing Portal.
3. Decide whether you also want:
   - Stripe Billing
   - Stripe Tax
   - meter events / usage-based billing
4. Create a webhook endpoint:
   - local via Stripe CLI
   - prod in Stripe Dashboard

Recommended webhook events:

- `checkout.session.completed`
- `customer.subscription.created`
- `customer.subscription.updated`
- `customer.subscription.deleted`
- `invoice.paid`
- `invoice.payment_failed`

### Environment

```bash
PAYMENT_GATEWAY=stripe
NEXT_PUBLIC_SITE_URL=http://localhost:3000

STRIPE_SECRET_KEY=sk_test_xxxxx
STRIPE_PUBLISHABLE_KEY=pk_test_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx

STRIPE_STARTER_PRICE_ID=price_xxxxx
STRIPE_PRO_PRICE_ID=price_xxxxx
```

### Local Testing

```bash
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

Test card:

- `4242 4242 4242 4242`

### Code Notes

- Add `src/lib/payment/stripe.ts`.
- Extend Prisma before persisting Stripe customer/subscription IDs.
- In App Router route handlers, read the raw body with `request.text()`. Do not use legacy Pages Router body-parser config.
- If you need usage-based or mixed-interval subscriptions, consider Stripe's flexible billing mode from the start.

## Creem Setup

**Good MoR option when fee sensitivity is high**

### Dashboard

1. Create products for `Starter` and `Pro`.
2. Generate an API key.
3. Configure a hosted checkout and customer portal flow.
4. Add a webhook endpoint for subscription lifecycle updates.

### Environment

```bash
PAYMENT_GATEWAY=creem
NEXT_PUBLIC_SITE_URL=http://localhost:3000

CREEM_API_KEY=creem_xxxxx
CREEM_WEBHOOK_SECRET=creem_whsec_xxxxx

CREEM_STARTER_PRODUCT_ID=prod_xxxxx
CREEM_PRO_PRODUCT_ID=prod_xxxxx
```

### Code Notes

- Prefer `@creem_io/nextjs` instead of hand-rolling redirect routes.
- If you enable revenue splits, affiliates, or recovered-cart flows, reflect that in your pricing model because they add platform fees.

## Paddle Setup

**Best MoR for mature global SaaS operations**

### Dashboard

1. Apply for and activate a Paddle Billing account.
2. Create products and recurring prices.
3. Generate:
   - server API key
   - client-side token
4. Configure a notification destination for webhook events.

Recommended events:

- checkout completion
- subscription created
- subscription updated
- subscription canceled
- transaction paid/refunded if you mirror finance state

### Environment

```bash
PAYMENT_GATEWAY=paddle
NEXT_PUBLIC_SITE_URL=http://localhost:3000

PADDLE_API_KEY=pdl_xxxxx
PADDLE_WEBHOOK_SECRET=pdl_ntfset_xxxxx
PADDLE_ENVIRONMENT=sandbox
NEXT_PUBLIC_PADDLE_CLIENT_TOKEN=test_xxxxx

PADDLE_STARTER_PRICE_ID=pri_xxxxx
PADDLE_PRO_PRICE_ID=pri_xxxxx
```

### Code Notes

- Use Paddle Billing, not the legacy Classic flow.
- Use `PricePreview` in the UI if you want localized price display instead of hardcoding USD-only labels.
- Plan for a slightly heavier operational setup than Polar or Creem.

## Lemon Squeezy Setup

**Mostly for existing teams or teams that specifically want its product workflow**

### Dashboard

1. Create subscription variants for `Starter` and `Pro`.
2. Generate an API key.
3. Configure a webhook endpoint for subscription lifecycle events.
4. Decide whether you will use its affiliate, customer portal, or usage billing features.

### Environment

```bash
PAYMENT_GATEWAY=lemonsqueezy
NEXT_PUBLIC_SITE_URL=http://localhost:3000

LEMONSQUEEZY_API_KEY=lsq_xxxxx
LEMONSQUEEZY_WEBHOOK_SECRET=whsec_xxxxx
LEMONSQUEEZY_STORE_ID=12345

LEMONSQUEEZY_STARTER_VARIANT_ID=123456
LEMONSQUEEZY_PRO_VARIANT_ID=123457
```

### Code Notes

- Greenfield adoption is less compelling after Stripe's acquisition, so only choose it deliberately.
- Expect a schema extension similar to Stripe/Paddle if you persist subscription identifiers locally.

## Chargebee Setup

**Best for complex B2B billing, not for the fastest launch**

### Dashboard

1. Connect Stripe or another supported gateway.
2. Decide whether to model your catalog using:
   - plans
   - add-ons
   - package pricing
   - percentage pricing
   - price variants
   - entitlements
3. Create hosted pages or API-driven checkout.
4. Add webhooks for subscription and invoice lifecycle changes.

### Environment

```bash
PAYMENT_GATEWAY=chargebee
NEXT_PUBLIC_SITE_URL=http://localhost:3000

CHARGEBEE_SITE=your-site
CHARGEBEE_API_KEY=cb_xxxxx
CHARGEBEE_WEBHOOK_USERNAME=webhook
CHARGEBEE_WEBHOOK_PASSWORD=secret

CHARGEBEE_STARTER_PLAN_ID=starter-monthly
CHARGEBEE_PRO_PLAN_ID=pro-monthly
```

### Code Notes

- Chargebee does not remove tax/compliance ownership by itself.
- Starter is free only until the first `$250K` cumulative billings, after which the 0.75% overage matters.
- If you need CPQ or entitlements, design that data model before you wire checkout.

## Troubleshooting

### Webhook route returns 404

Check the route path and restart the dev server:

```bash
find src/app/api/webhooks -maxdepth 2 -type f | sort
npm run dev
```

### Signature verification fails

- Use `request.text()` for the raw payload.
- Confirm you copied the webhook secret from the right environment.
- Make sure no middleware or helper consumed the body before verification.

### Billing page shows plans but checkout fails

Check plan IDs:

```bash
node -e "require('dotenv').config({ path: '.env.local' }); console.log(process.env.PAYMENT_GATEWAY, process.env.POLAR_STARTER_PRODUCT_ID, process.env.STRIPE_STARTER_PRICE_ID)"
```

### Type errors after adding a new provider

Most common causes:

- `gateway.ts` switch statement not updated
- Prisma schema missing provider-specific fields
- `plans.ts` missing the new provider's price or product IDs

Run:

```bash
npm run type-check
```
