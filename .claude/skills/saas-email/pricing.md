# Email — Pricing Reference

Volume-based cost comparison for the providers covered in this skill. Numbers were refreshed against official pricing pages in March 2026.

## Free / Trial Snapshot

| Provider | Free / Trial | Key Limitation |
|----------|--------------|----------------|
| Resend | 3,000 emails/mo, 100/day | Daily cap |
| AWS SES | 3,000 message charges/mo for 12 months (accounts before July 15, 2025); up to $200 AWS Free Tier credits for newer accounts | New-customer free tier only |
| SendGrid | 60-day trial, 100/day — **no permanent free plan as of July 26, 2025** | Trial expires; no fallback free tier |
| Postmark | 100 emails/mo | Testing only |
| Mailgun | 100/day | Basic feature ceiling |
| Plunk | 1,000 emails/mo | Smaller vendor / platform |

## Monthly Cost by Volume

These estimates focus on the email-delivery product itself. They do not include optional extras like dedicated IPs, validation, or deliverability add-ons.

### 1,000 emails/month

| Provider | Estimated Cost | Notes |
|----------|----------------|-------|
| Resend | $0 | Inside free tier |
| AWS SES | $0 in first-year free tier, then about $0.10 | 3,000 free message charges for first 12 months |
| SendGrid | $0 during 60-day trial, then paid plan required | No permanent free plan (free tier retired July 26, 2025) |
| Postmark | $15 | Free tier is only 100/mo |
| Mailgun | $0 | Inside free tier |
| Plunk | $0 | Inside 1,000/mo free tier |

### 10,000 emails/month

| Provider | Estimated Cost | Notes |
|----------|----------------|-------|
| Resend | $20 | Pro includes 50k |
| AWS SES | About $1.00 before free-tier discounts | Cheapest managed option by raw send cost |
| SendGrid | $19.95+ | Essentials 50k starts at $19.95/month |
| Postmark | $15 to $18 | Basic / Pro / Platform all start at 10k |
| Mailgun | $15 | Basic |
| Plunk | About $9 | 1k free, then pay-as-you-go |

### 50,000 emails/month

| Provider | Estimated Cost | Notes |
|----------|----------------|-------|
| Resend | $20 | Still inside Pro |
| AWS SES | About $5.00 | Lowest cost by far |
| SendGrid | $19.95+ | Essentials 50k starts at $19.95/month |
| Postmark | About $66 | Cheapest current paid option is usually Platform |
| Mailgun | $35 | Foundation |
| Plunk | About $49 | 1k free, then pay-as-you-go |

### 100,000 emails/month

| Provider | Estimated Cost | Notes |
|----------|----------------|-------|
| Resend | $90 | Scale includes 100k |
| AWS SES | About $10.00 | Unit-cost leader |
| SendGrid | $89.95+ | Pro 100k starts at $89.95/month |
| Postmark | About $126 | Platform 10k base + overage is currently the cheapest listed tier |
| Mailgun | $90 | Scale |
| Plunk | About $99 | 1k free, then pay-as-you-go |

### 500,000 emails/month

| Provider | Estimated Cost | Notes |
|----------|----------------|-------|
| Resend | About $450 with Scale + pay-as-you-go | $90 base + 400k overage at $0.90 / 1k |
| AWS SES | About $50 | Still unmatched on raw cost |
| SendGrid | Custom / volume pricing | Contact sales |
| Postmark | Custom / volume pricing | Contact sales |
| Mailgun | Custom / volume pricing | Contact sales |
| Plunk | About $499 | 1k free, then pay-as-you-go |

## Add-On Costs That Change the Math

| Feature | Provider | Cost |
|---------|----------|------|
| Dedicated IP | Resend | $30/mo |
| Dedicated IP (standard) | AWS SES | $24.95 / IP / month |
| Dedicated IP (managed) | AWS SES | $15 / account / month + usage |
| Dedicated IP | Postmark | Starts at $50 / month / IP |
| Dedicated IP | Mailgun | Included at some higher-volume tiers, otherwise add-on |
| Email Validation | AWS SES | $0.01 / validation via API or console |
| Virtual Deliverability Manager | AWS SES | Starts at $0.07 / 1,000 emails |
| Validation add-on | Mailgun | Tier-dependent |
| Custom retention | Postmark | Starts at $5 / month |

## Practical Guidance

### Best Value by Stage

| Stage | Recommended Provider | Why |
|-------|----------------------|-----|
| MVP / side project | Resend or Mailgun | Fast setup, real free tier |
| Auth-only / transactional MVP | Resend | Best DX and direct React Email support |
| Early growth under 50k/mo | Resend, Mailgun, or Postmark | Manageable cost with less ops load |
| Cost-sensitive scale | AWS SES | Lowest unit cost |
| Deliverability-first transactional app | Postmark | Worth paying a premium for critical mail |
| Open-source / data-control priority | Plunk self-hosted | Lower software cost, higher ops cost |

### Hidden Costs to Consider

1. **Engineering time**: SES is cheap to send with, but not cheap to operationalize.
2. **Deliverability tooling**: Dedicated IPs, warmup, and analytics are often extra.
3. **Inbound mail**: Not every provider treats inbound as a first-class feature.
4. **Retention / audit needs**: Postmark and Mailgun are stronger than short-retention providers if you need message history.
5. **Separate auth vs marketing senders**: Supabase explicitly recommends separating Auth email from marketing mail to protect reputation.

## Watch List

If a user is shopping broadly instead of strictly following this skill:

- **Loops** now bundles transactional email into paid plans that start at $49/month, making it more interesting for "product email + lifecycle" teams. The free plan supports up to 4,000 emails every 30 days.
- **ZeptoMail** is a strong pay-as-you-go transactional-only alternative if monthly plans feel wasteful.
- **Resend Broadcasts**: If you already use Resend for transactional mail, the Broadcasts product lets you add marketing email (contact-based pricing) without switching providers. Useful when a lightweight lifecycle email layer is needed without a separate tool.
