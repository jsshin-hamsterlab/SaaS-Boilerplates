# Billing Pricing Guide

Use this file to estimate cost before you choose a provider. The safest way to compare billing systems is:

`monthly cost = fixed per-transaction fees + percentage fees on GMV + optional add-ons + internal tax/finance overhead`

The raw processor price is only part of the picture.

## Current Public Pricing Baselines

| Provider | Baseline public pricing | Notable add-ons or caveats |
|---|---|---|
| Stripe | 2.9% + 30¢ | Billing 0.7% pay-as-you-go. Tax 0.5% for no-code flows or $0.50 per API-calculated taxed transaction in supported regions. |
| Polar | 4% + 40¢ | +1.5% international cards, +0.5% subscriptions, payout fees apply. |
| Creem | 3.9% + 40¢ | Revenue splits +2%, affiliates +2%, recovered carts +5%. |
| Paddle | 5% + 50¢ | Public pricing is all-in and includes tax handling. |
| Lemon Squeezy | 5% + 50¢ | +1.5% international cards, +1.5% PayPal, +0.5% subscriptions. |
| Chargebee | Starter free until first $250K cumulative billings, then 0.75% | Gateway fees are separate. |

## Quick Estimation Formula

### Stripe

```text
processor cost
= (GMV * 0.029) + (transaction_count * 0.30)

optional billing add-on
= GMV * 0.007

optional tax add-on
= GMV * 0.005
  OR
= taxed_transaction_count * 0.50
```

### Polar

```text
cost
= (GMV * 0.04) + (transaction_count * 0.40)
+ (international_gmv * 0.015)
+ (subscription_gmv * 0.005)
+ payout fees
```

### Creem

```text
cost
= (GMV * 0.039) + (transaction_count * 0.40)
+ optional split / affiliate / recovered-cart fees if enabled
```

### Paddle

```text
cost
= (GMV * 0.05) + (transaction_count * 0.50)
```

### Lemon Squeezy

```text
cost
= (GMV * 0.05) + (transaction_count * 0.50)
+ (international_gmv * 0.015)
+ (paypal_gmv * 0.015)
+ (subscription_gmv * 0.005)
```

### Chargebee + Stripe

```text
cost
= stripe processor fees
+ chargebee overage after first $250K cumulative billings
```

## Worked Example Assumptions

These examples use:

- average order value: **$20**
- 70% subscription GMV
- 25% international GMV
- no negotiated enterprise pricing

They are directionally useful, not invoice-accurate.

## Scenario A: 1,000 Monthly Transactions ($20K GMV)

| Provider | Approximate monthly cost | Notes |
|---|---|---|
| Stripe only | **$880** | Lowest raw processing cost if you manage tax/compliance yourself. |
| Stripe + Billing | **$1,020** | Adds 0.7% of GMV. |
| Stripe + Billing + Tax (0.5% path) | **$1,120** | Good benchmark when you need automation but still want Stripe. |
| Polar | **~$1,345 + payout fees** | Base 4%+40¢ plus international and subscription add-ons. |
| Creem | **~$1,180** | Strong MoR value if you do not need paid add-on features. |
| Paddle | **$1,500** | Higher headline cost, but tax/compliance and operations are included. |
| Lemon Squeezy | **~$1,645** | Most expensive public MoR baseline in this group once add-ons stack. |
| Chargebee + Stripe | **$880** before crossing $250K cumulative | Starter threshold means early cost can look deceptively low. |

## Scenario B: 10,000 Monthly Transactions ($200K GMV)

| Provider | Approximate monthly cost | Notes |
|---|---|---|
| Stripe only | **$8,800** | Cheapest if you truly want to own billing ops and tax. |
| Stripe + Billing | **$10,200** | Still highly competitive for complex usage-based SaaS. |
| Stripe + Billing + Tax (0.5% path) | **$11,200** | Often the practical comparison point against MoRs. |
| Polar | **~$13,450 + payout fees** | Good balance if global tax burden matters. |
| Creem | **~$11,800** | Cheapest public MoR in pure fee terms. |
| Paddle | **$15,000** | Premium for mature operations and tax handling. |
| Lemon Squeezy | **~$16,450** | Harder to justify unless you specifically want its workflow. |
| Chargebee + Stripe | **$10,200 to $11,700** | Depends on whether you have crossed the $250K cumulative threshold yet. |

## Scenario C: 100,000 Monthly Transactions ($2M GMV)

At this level, list pricing stops being the real answer because every serious vendor will quote custom terms.

Directionally:

- **Stripe** usually becomes more attractive if you can negotiate down processor pricing and you are ready to own tax/compliance.
- **Polar, Creem, and Paddle** remain appealing if avoiding global tax complexity is worth paying a higher platform margin.
- **Chargebee + Stripe** becomes viable if your pricing model is advanced enough to justify the extra software layer.

## Hidden Costs People Miss

### Tax and Finance Operations

If you choose Stripe without MoR coverage, add internal cost for:

- tax registration
- VAT/GST filing
- finance operations
- customer refund/dispute handling

For a globally selling SaaS, that overhead can erase the apparent savings from a lower payment-processing rate.

### Payment Recovery and Buyer Support

MoRs often bundle:

- hosted receipts and invoices
- dispute operations
- local tax handling
- payment retries and buyer support

Those do not show up in the fee table, but they absolutely affect team workload.

### International Revenue Mix

The more non-US revenue you expect, the more attractive MoR pricing becomes because:

- Stripe's tax and compliance burden grows.
- Polar and Lemon Squeezy add explicit international card fees.
- Paddle's higher baseline becomes easier to justify if it removes operational drag.

## Best Choice By Stage

| Stage | Best default |
|---|---|
| Pre-launch / early MVP | **Polar** or **Creem** |
| Small but global SaaS | **Polar** |
| US-first, usage-heavy SaaS | **Stripe** |
| Scaling B2B with compliance needs | **Paddle** |
| Complex enterprise catalog / contracts | **Chargebee + Stripe** |

## Practical Rule Of Thumb

- If you expect mostly US revenue and want advanced pricing logic, choose **Stripe**.
- If you expect meaningful global revenue and do not want to become a tax company, choose an **MoR**.
- If your pricing model is already complicated enough to need package pricing, variants, entitlements, or quoting, choose **Chargebee + Stripe**.
