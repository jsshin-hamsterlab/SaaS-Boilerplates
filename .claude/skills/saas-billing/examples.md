# Billing Code Examples

These examples are aligned with this boilerplate's current stack:

- Next.js 16 App Router
- TypeScript
- Prisma 6
- Supabase auth via `requireAuth()`
- route handlers under `src/app/api`

## Important Schema Note

The stock boilerplate schema only stores Polar identifiers:

- `polarSubscriptionId`
- `polarCustomerId`

Before wiring Stripe, Paddle, Lemon Squeezy, or Creem in production, extend Prisma with either:

- provider-neutral fields such as `provider`, `externalCustomerId`, `externalSubscriptionId`
- or explicit provider-specific columns for each gateway

## Gateway Interface (Repo-Aligned)

```typescript
// src/lib/payment/gateway.ts
import "server-only";
import { createCheckoutUrl, getCustomerPortalUrl } from "./polar";
import { PLANS, type PlanId } from "./plans";

export interface PaymentGateway {
  createCheckout(planId: PlanId, userId: string, email: string): Promise<string>;
  getPortalUrl(customerId: string): Promise<string>;
}

class PolarGateway implements PaymentGateway {
  async createCheckout(planId: PlanId, userId: string, email: string) {
    const plan = PLANS[planId];
    if (!plan.polarProductId) {
      throw new Error(`Polar product ID missing for ${planId}`);
    }

    const siteUrl = process.env.NEXT_PUBLIC_SITE_URL ?? "http://localhost:3000";

    return createCheckoutUrl(
      plan.polarProductId,
      `${siteUrl}/billing?success=true`,
      email
    );
  }

  async getPortalUrl(customerId: string) {
    return getCustomerPortalUrl(customerId);
  }
}

export function getPaymentGateway(): PaymentGateway {
  switch (process.env.PAYMENT_GATEWAY) {
    case "polar":
      return new PolarGateway();
    default:
      return {
        async createCheckout() {
          return `${process.env.NEXT_PUBLIC_SITE_URL ?? "http://localhost:3000"}/billing?mock=true`;
        },
        async getPortalUrl() {
          return `${process.env.NEXT_PUBLIC_SITE_URL ?? "http://localhost:3000"}/billing`;
        },
      };
  }
}
```

## Polar Gateway Example

Use this when you want to stay close to the stock repo shape.

```typescript
// src/lib/payment/polar.ts
import "server-only";
import { Polar } from "@polar-sh/sdk";

const polar = new Polar({
  accessToken: process.env.POLAR_ACCESS_TOKEN!,
  server: process.env.POLAR_ENV === "production" ? "production" : "sandbox",
});

export async function createCheckoutUrl(
  productId: string,
  successUrl: string,
  customerEmail: string
) {
  const checkout = await polar.checkouts.create({
    productId,
    successUrl,
    customerEmail,
  });

  return checkout.url;
}

export async function getCustomerPortalUrl(externalCustomerId: string) {
  const session = await polar.customerSessions.create({
    externalCustomerId,
    returnUrl: `${process.env.NEXT_PUBLIC_SITE_URL}/billing`,
  });

  return session.customerPortalUrl;
}
```

## Stripe Checkout Example

Use Stripe when you want processor-level control and are willing to extend the schema.

```typescript
// src/lib/payment/stripe.ts
import "server-only";
import Stripe from "stripe";
import { PLANS, type PlanId } from "./plans";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function createStripeCheckout(
  planId: PlanId,
  userId: string,
  email: string
) {
  const plan = PLANS[planId];
  const siteUrl = process.env.NEXT_PUBLIC_SITE_URL ?? "http://localhost:3000";

  const session = await stripe.checkout.sessions.create({
    mode: "subscription",
    customer_email: email,
    line_items: [{ price: plan.stripePriceId!, quantity: 1 }],
    success_url: `${siteUrl}/billing?success=true&session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: `${siteUrl}/billing?canceled=true`,
    metadata: { userId, planId },
    subscription_data: {
      metadata: { userId, planId },
      // Optional for new Stripe Billing builds on supported API versions:
      // billing_mode: { type: "flexible" },
    },
    allow_promotion_codes: true,
  });

  return session.url!;
}

export async function createStripePortal(customerId: string) {
  const session = await stripe.billingPortal.sessions.create({
    customer: customerId,
    return_url: `${process.env.NEXT_PUBLIC_SITE_URL}/billing`,
  });

  return session.url;
}
```

## Stripe Webhook Route (App Router Safe)

Do not use `export const config = { api: { bodyParser: false } }` in App Router route handlers. Read the raw body with `request.text()` instead.

```typescript
// src/app/api/webhooks/stripe/route.ts
import { headers } from "next/headers";
import { NextResponse } from "next/server";
import Stripe from "stripe";
import { prisma } from "@/lib/prisma";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export const runtime = "nodejs";

export async function POST(request: Request) {
  const payload = await request.text();
  const signature = (await headers()).get("stripe-signature");

  if (!signature) {
    return NextResponse.json({ error: "Missing stripe-signature" }, { status: 400 });
  }

  let event: Stripe.Event;

  try {
    event = stripe.webhooks.constructEvent(
      payload,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch (error) {
    console.error("[stripe/webhook] verification failed", error);
    return NextResponse.json({ error: "Invalid signature" }, { status: 400 });
  }

  try {
    switch (event.type) {
      case "customer.subscription.created":
      case "customer.subscription.updated": {
        const subscription = event.data.object as Stripe.Subscription;

        await prisma.subscription.upsert({
          where: { userId: subscription.metadata.userId },
          create: {
            userId: subscription.metadata.userId,
            planId: subscription.metadata.planId as "STARTER" | "PRO",
            status: subscription.status === "past_due" ? "PAST_DUE" : "ACTIVE",
          },
          update: {
            planId: subscription.metadata.planId as "STARTER" | "PRO",
            status: subscription.status === "past_due" ? "PAST_DUE" : "ACTIVE",
            cancelAtPeriodEnd: subscription.cancel_at_period_end ?? false,
          },
        });

        break;
      }

      case "customer.subscription.deleted": {
        const subscription = event.data.object as Stripe.Subscription;

        await prisma.subscription.updateMany({
          where: { userId: subscription.metadata.userId },
          data: { status: "CANCELED", cancelAtPeriodEnd: true },
        });

        break;
      }
    }
  } catch (error) {
    console.error("[stripe/webhook] handler failed", error);
    return NextResponse.json({ error: "Webhook handling failed" }, { status: 500 });
  }

  return NextResponse.json({ received: true });
}
```

## Server Action Pattern

This follows the repo's current `requireAuth()` and `checkRateLimit()` flow.

```typescript
// src/actions/subscription.ts
"use server";

import { requireAuth } from "@/lib/supabase/server";
import { checkRateLimit } from "@/lib/rate-limit";
import { getPaymentGateway } from "@/lib/payment/gateway";
import { PLANS, type PlanId } from "@/lib/payment/plans";

export async function createCheckoutSession(planId: PlanId) {
  const user = await requireAuth();

  const { success } = await checkRateLimit(user.id, "subscription");
  if (!success) {
    return { error: "Too many requests." };
  }

  if (!PLANS[planId]) {
    return { error: "Invalid plan." };
  }

  const gateway = getPaymentGateway();
  const url = await gateway.createCheckout(planId, user.id, user.email!);

  return { url };
}
```

## Paddle Localized Price Preview

Paddle's modern frontend flow often starts with localized price preview rather than hardcoding display prices.

```tsx
// src/app/(dashboard)/billing/paddle-price.tsx
"use client";

import { useEffect, useState } from "react";

declare global {
  interface Window {
    Paddle?: {
      Environment: { set(value: "sandbox" | "production"): void };
      Initialize(input: { token: string }): void;
      PricePreview(input: { items: Array<{ priceId: string; quantity: number }> }): Promise<{
        data: { details?: { totals?: { total: string } } };
      }>;
    };
  }
}

export function PaddlePrice({ priceId }: { priceId: string }) {
  const [price, setPrice] = useState<string>("...");

  useEffect(() => {
    if (!window.Paddle) return;

    window.Paddle.Environment.set(
      process.env.NEXT_PUBLIC_PADDLE_ENV === "production" ? "production" : "sandbox"
    );
    window.Paddle.Initialize({ token: process.env.NEXT_PUBLIC_PADDLE_CLIENT_TOKEN! });

    window.Paddle.PricePreview({
      items: [{ priceId, quantity: 1 }],
    }).then((preview) => {
      setPrice(preview.data.details?.totals?.total ?? "Unavailable");
    });
  }, [priceId]);

  return <span>{price}</span>;
}
```

## Creem Next.js Adapter Example

Creem now ships a dedicated Next.js package, which is a better fit than hand-rolled route wrappers.

```typescript
// src/app/api/creem/checkout/route.ts
import { Checkout } from "@creem_io/nextjs";

export const GET = Checkout({
  productId: process.env.CREEM_PRO_PRODUCT_ID!,
  successUrl: `${process.env.NEXT_PUBLIC_SITE_URL}/billing?success=true`,
  testMode: process.env.NODE_ENV !== "production",
});
```

That pattern is especially attractive if you want the lightest-weight MoR integration after the stock Polar setup.
  const user = await requireAuth()

  await checkRateLimit(user.id, 'subscription')

  const gateway = getPaymentGateway()

  try {
    await gateway.cancelSubscription({ subscriptionId })
  } catch (err: any) {
    console.error('[cancelSubscription]', err)
    return { error: '구독 취소에 실패했습니다.' }
  }

  return { success: true }
}
```

---

## Plan Configuration

```typescript
// src/lib/payment/plans.ts
export const PLANS = {
  STARTER: {
    id: 'STARTER',
    name: 'Starter',
    price: 9,
    currency: 'USD',
    interval: 'month',
    features: ['기능 1', '기능 2', '기능 3'],
    // Provider product/price IDs — set in .env
    polarProductId: process.env.POLAR_STARTER_PRODUCT_ID ?? '',
    stripePriceId: process.env.STRIPE_STARTER_PRICE_ID ?? '',
  },
  PRO: {
    id: 'PRO',
    name: 'Pro',
    price: 29,
    currency: 'USD',
    interval: 'month',
    features: ['Starter의 모든 기능', '기능 4', '기능 5', '우선 지원'],
    polarProductId: process.env.POLAR_PRO_PRODUCT_ID ?? '',
    stripePriceId: process.env.STRIPE_PRO_PRICE_ID ?? '',
  },
} as const

export type PlanId = keyof typeof PLANS
```

---

## Best Practices

### Idempotent Webhook Handling

Always check if you've already processed an event before acting on it. Webhook providers retry on failures, so your handler will receive duplicates.

```typescript
// Check before processing (requires WebhookEvent table in schema)
const processed = await prisma.webhookEvent.findUnique({
  where: { externalId: event.eventId },
})
if (processed) return NextResponse.json({ received: true })

// Process, then record
await prisma.$transaction([
  processEventQuery,
  prisma.webhookEvent.create({ data: { externalId: event.eventId, type: event.type } }),
])
```

### Test Mode Detection

```typescript
// Utility to detect test/sandbox mode
export function isTestMode(): boolean {
  if (process.env.PAYMENT_GATEWAY === 'mock') return true
  if (process.env.STRIPE_SECRET_KEY?.startsWith('sk_test_')) return true
  if (process.env.POLAR_ENV === 'sandbox') return true
  return false
}
```

### Retry Logic for External Calls

```typescript
async function withRetry<T>(fn: () => Promise<T>, maxAttempts = 3): Promise<T> {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn()
    } catch (err: any) {
      if (attempt === maxAttempts) throw err
      // Exponential backoff: 100ms, 200ms, 400ms
      await new Promise(resolve => setTimeout(resolve, 100 * 2 ** (attempt - 1)))
    }
  }
  throw new Error('unreachable')
}

// Usage
const result = await withRetry(() =>
  polar.checkouts.create({ productId: plan.polarProductId, ... })
)
```
