# Billing Provider Migration Guide

Switching billing systems is always a product migration, not just an API migration. The safest strategy is:

1. keep old subscriptions active until new ones are confirmed
2. run both systems in parallel during the migration window
3. preserve each customer's remaining paid time
4. record old and new provider IDs in Prisma during the overlap

## Migration Principles

- Never cancel first and hope the new provider works.
- Migrate a small cohort before touching the full customer base.
- Keep refund/dispute access to the old provider for at least one full billing cycle after cutover.
- Extend the schema before migration day so you can track both old and new provider IDs at once.

## Provider-Neutral Data Checklist

Export and preserve:

- current subscription ID
- customer ID
- customer email
- current plan ID
- next renewal date
- current status
- promo or discount state
- your internal `userId`

## Recommended Schema During Migration

Additive fields that make migrations safer:

```prisma
model Subscription {
  // existing columns...
  provider               String?   @map("provider")
  externalCustomerId     String?   @map("external_customer_id")
  externalSubscriptionId String?   @map("external_subscription_id")
  legacyProvider         String?   @map("legacy_provider")
  legacySubscriptionId   String?   @map("legacy_subscription_id")
}
```

You can normalize back down later if you want, but this keeps the cutover understandable.

## Polar -> Stripe

**Why teams make this move**

- need marketplace or Connect features
- want meter events or advanced usage billing
- need more pricing flexibility than the current MoR setup allows

### Safe path

1. Create Stripe products and prices that mirror the Polar catalog.
2. Extend Prisma to store Stripe IDs.
3. Create Stripe customers for all active subscribers.
4. Send each customer through a migration checkout flow.
5. Honor remaining paid time by setting `trial_end` or an equivalent discount/credit.
6. Only cancel the Polar subscription after Stripe confirms activation.

### Migration checkout example

```typescript
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function createStripeMigrationCheckout(input: {
  stripeCustomerId: string;
  planPriceId: string;
  userId: string;
  currentPeriodEnd: Date;
}) {
  const session = await stripe.checkout.sessions.create({
    mode: "subscription",
    customer: input.stripeCustomerId,
    line_items: [{ price: input.planPriceId, quantity: 1 }],
    subscription_data: {
      metadata: { userId: input.userId, migratedFrom: "polar" },
      trial_end: Math.floor(input.currentPeriodEnd.getTime() / 1000),
    },
    success_url: `${process.env.NEXT_PUBLIC_SITE_URL}/billing?migrated=true`,
    cancel_url: `${process.env.NEXT_PUBLIC_SITE_URL}/billing`,
  });

  return session.url!;
}
```

### Note

If you are moving a large book of business, review Stripe's subscription migration/import tooling instead of hand-migrating every customer.

## Stripe -> Paddle

**Why teams make this move**

- global tax and MoR burden has become painful
- need stronger buyer operations and regional commerce support
- want a more mature SaaS-focused MoR than smaller alternatives

### Safe path

1. Finish Paddle account approval first.
2. Create Paddle products and prices that match the Stripe catalog.
3. Route new signups to Paddle while existing customers stay on Stripe.
4. Send legacy Stripe subscribers to Paddle migration checkout as they renew.
5. Mark legacy Stripe subscriptions as migrated, not canceled, when the switch is intentional.

### Dual-routing pattern

```typescript
export function resolveCheckoutProvider(user: { migratedToPaddle: boolean }) {
  if (process.env.PAYMENT_GATEWAY !== "paddle") return "stripe";
  return user.migratedToPaddle ? "paddle" : "stripe";
}
```

### Why this is safer

Paddle already includes migration support in onboarding guidance, and a gradual cutover avoids forcing every subscriber through one risky launch day.

## Lemon Squeezy -> Polar

**Why teams make this move**

- prefer a more actively SaaS-focused developer workflow
- want a better repo fit with the current Polar-first code shape
- want to reduce strategic dependency on the Stripe-owned Lemon Squeezy stack

### Safe path

1. Export active Lemon Squeezy subscribers.
2. Create equivalent Polar products.
3. Generate one migration link per customer.
4. Preserve remaining term with a temporary discount, coupon, or delayed renewal.
5. Cancel Lemon Squeezy only after Polar activation is confirmed.

## Chargebee -> Stripe Billing

**Why teams make this move**

- Chargebee complexity is no longer justified
- the catalog has simplified
- finance prefers a smaller stack

### Biggest risk

The challenge is not checkout. It is mapping advanced Chargebee concepts such as:

- package pricing
- percentage pricing
- entitlements
- price variants
- quotes and contracts

Only attempt this if you have first simplified the catalog or you are prepared to rebuild those concepts in Stripe plus internal code.

## Customer Communication Timeline

| Timing | What to send |
|---|---|
| 30 days before | Announcement and reason for migration |
| 14 days before | Action-required email with new checkout link |
| 7 days before | Reminder for customers who have not migrated |
| 3 days before | Final reminder |
| migration day | Update in-app billing banner and support docs |
| 7 days after | Follow-up to incomplete migrations |

## Rollback Rule

The rollback plan is simple:

- keep the old provider active
- keep the old webhook route live
- do not cancel the legacy subscription until the new one is confirmed

If you follow that rule, rollback is mostly a routing decision instead of a revenue-loss event.
