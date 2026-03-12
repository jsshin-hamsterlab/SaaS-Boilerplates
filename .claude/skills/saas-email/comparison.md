# Email Provider Comparison

Detailed comparison of the six providers covered by this skill. Pricing and feature notes were re-checked against official pricing and documentation in March 2026.

## Quick Reference Table

| Provider | Free / Trial | Paid Start | API / SMTP | React Email Fit | Best For |
|----------|--------------|------------|------------|-----------------|----------|
| **Resend** | 3,000 emails/mo, 100/day | $20/mo for 50k | API + SMTP | Best native JSX fit | Default choice for Next.js SaaS |
| **AWS SES** | 3,000 message charges/mo for 12 months | Pay as you go | API + SMTP | Good after `render()` | Lowest cost at scale |
| **SendGrid** | 60-day trial only (no permanent free tier as of July 2025) | $19.95/mo | API + SMTP | Good after `render()` | Existing Twilio / SendGrid customers |
| **Postmark** | 100 emails/mo | $15/mo for 10k | API + SMTP | Good after `render()` | Highest confidence transactional delivery |
| **Mailgun** | 100/day | $15/mo for 10k | API + SMTP | Good after `render()` | Inbound routing, EU region, validation |
| **Plunk** | 1,000 emails/mo | $0.001/email | API + SMTP | Good after `render()` | Open-source / self-hosted option |

## Resend

### Pricing

| Plan | Cost | Included | Notes |
|------|------|----------|-------|
| Free | $0 | 3,000/mo, 100/day | 1-day retention, production access from day one |
| Pro | $20/mo | 50,000/mo | 3-day retention |
| Scale | $90/mo | 100,000/mo | 7-day retention |
| Enterprise | Custom | Custom | Flexible retention and limits |

- Paid transactional plans can enable pay-as-you-go overages.
- Overage billing is currently $0.90 per extra 1,000 emails on paid transactional plans and is billed in 1,000-email buckets.
- Dedicated IPs are a $30/mo add-on for Scale customers sending more than 500 emails/day.

### Platform Notes

- First-class Next.js fit: the Node SDK accepts `react:` directly, so you can pass JSX without a separate HTML render step.
- Signed webhooks are built in, and the signing secret is returned when creating webhook endpoints.
- Idempotency keys are supported on both `POST /emails` and `POST /emails/batch`.
- Batch sending supports up to 100 emails per API call.
- Multi-region sending and inbound email are now standard platform capabilities.
- Broadcasts launched in 2025: a marketing email product with a WYSIWYG editor, real-time collaboration, contact segmentation, Topics, custom contact properties, activity tracking, and a full Broadcast API. Marketing email pricing is based on contacts, not sends.

### Best For

Teams that want the cleanest React Email workflow, immediate production access, and a modern dashboard without AWS complexity.

### Watch Outs

- Free tier has a tight daily cap.
- Resend is still more expensive than SES once you cross serious volume.
- Data retention on lower tiers is intentionally short.

## AWS SES

### Pricing

| Item | Cost |
|------|------|
| Free tier | 3,000 message charges/mo for first 12 months (accounts created before July 15, 2025); up to $200 in AWS Free Tier credits for accounts created on or after July 15, 2025 |
| Outbound email | $0.10 / 1,000 emails |
| Inbound email | $0.10 / 1,000 emails |
| Global Endpoints | +$0.03 / 1,000 emails |
| Dedicated IP (standard) | $24.95 / IP / month |
| Dedicated IP (managed) | $15 / account / month + usage |
| Virtual Deliverability Manager | Starts at $0.07 / 1,000 emails |

### Platform Notes

- Pure pay-as-you-go with no monthly base plan.
- Official SDK is `@aws-sdk/client-sesv2`.
- Best used through the SES v2 API, not legacy SDK examples.
- Recent SES platform additions make the product broader than "just send mail": Global Endpoints, Mail Manager, Email Validation, and Deliverability tooling all matter now.
- React Email works well, but you must render HTML/text first.

### Best For

Teams already on AWS, or anyone sending enough mail that unit cost matters more than developer experience.

### Watch Outs

- Highest setup burden in this list.
- Sandbox / production-access flow still trips people up.
- Pricing gets harder to reason about once you add Global Endpoints, VDM, or managed dedicated IPs.

## SendGrid

### Pricing

| Plan | Cost | Notes |
|------|------|-------|
| Free trial | $0 for 60 days | 100 emails/day; no permanent free plan as of July 26, 2025 |
| Essentials | Starts at $19.95/mo | Volume-based Email API pricing |
| Pro | Starts at $89.95/mo | Dedicated IPs, subuser management, advanced security |
| Premier | Custom | Enterprise support and scale |

- The permanent free Email API tier was retired on July 26, 2025. Any prior free accounts that were not upgraded were automatically paused.
- New accounts (from March 25, 2025 onward) start on a 60-day trial with 100 emails/day.
- Marketing Campaigns pricing is separate from Email API pricing.
- Overage charges on paid plans are $0.00088 per email.

### Platform Notes

- `POST /v3/mail/send` remains the core send endpoint.
- Event Webhook security is built in and uses Twilio SendGrid signed webhook headers.
- Current public pricing exposes concrete 50k and 100k Email API presets, each with documented overage pricing.
- EU regional sending is available on Pro and above via the EU base URL (`https://api.eu.sendgrid.com`).
- Domain authentication uses SendGrid's automated security flow and delegated subdomains.

### Best For

Teams that already have SendGrid in production, need Twilio procurement simplicity, or want one vendor for Email API plus marketing tooling.

### Watch Outs

- Trial-based onboarding is a worse default for hobby / early-stage projects than Resend or Mailgun.
- The product surface is broad, but that also means more settings and more places to misconfigure.
- Email API and marketing pricing are easy to conflate.

## Postmark

### Pricing

| Plan | Cost | Included | Overage |
|------|------|----------|---------|
| Free | $0 | 100 emails/mo | None |
| Basic | $15/mo | 10,000/mo | $1.80 / 1,000 |
| Pro | $16.50/mo | 10,000/mo | $1.30 / 1,000 |
| Platform | $18/mo | 10,000/mo | $1.20 / 1,000 |

- Basic includes 45-day data retention.
- Pro and Platform allow customizable retention up to 365 days, with 45 days as the default.
- Dedicated IPs start at $50/month per IP and are available on Pro plans or higher for customers sending 300,000 emails/month or more.

### Platform Notes

- `POST /email` is the primary API endpoint.
- `POST /email/batch` supports up to 500 messages per API call.
- Message Streams are still the key differentiator: separate transactional and broadcast traffic on different infrastructure.
- Inbound processing is available on Pro and Platform.

### Best For

Apps where password resets, receipts, billing alerts, and account notifications must land reliably and quickly.

### Watch Outs

- Small free tier.
- Higher cost than SES at volume.
- Better for transactional mail than for all-in-one lifecycle / CRM workflows.

## Mailgun

### Pricing

| Plan | Cost | Included | Overage |
|------|------|----------|---------|
| Free | $0 | 100/day | None |
| Basic | $15/mo | 10,000/mo | $1.80 / 1,000 |
| Foundation | $35/mo after 1 free month | 50,000/mo | $1.30 / 1,000 |
| Scale | $90/mo after 1 free month | 100,000/mo | $1.10 / 1,000 |

### Platform Notes

- Mailgun still offers one of the most complete email platforms for engineering-heavy teams: sending, inbound routing, validation, analytics, and webhooks.
- EU and US API base URLs are both first-class.
- The official Node SDK is `mailgun.js`, and current docs expect Node 18+.
- Mailgun recommends the HTTP API over SMTP for serious application workloads.
- Webhooks include signed payloads using HMAC over timestamp + token + signature.

### Best For

Products that need inbound email, flexible region placement, and broader deliverability / validation tooling than "just send mail".

### Watch Outs

- The SDK flow is more verbose than Resend or Postmark.
- The platform is broad enough that small teams can over-buy features they never use.

## Plunk

### Pricing

| Option | Cost | Notes |
|--------|------|-------|
| Hosted free | $0 | 1,000 emails/mo |
| Hosted usage | $0.001/email | Same features as free |
| Self-hosted | Software is free | You still pay for SES + infra |

### Platform Notes

- Plunk was fully open-sourced under AGPL-3.0 in December 2025. The GitHub repository has accumulated significant community interest since.
- Hosted Plunk positions all plans with the same feature set: transactional, workflows, campaigns, unlimited contacts, tracking, and custom domains.
- The hosted API uses `POST https://api.useplunk.com/v1/send`.
- SMTP is available at `smtp.useplunk.com`.
- Self-hosting still depends on AWS SES and also requires PostgreSQL and Redis.

### Best For

Teams that value open source, EU-hosted defaults, and a single product that covers transactional mail plus lightweight lifecycle automation.

### Watch Outs

- Smaller vendor and ecosystem.
- Self-hosting is not "no-ops"; you still own SES, Redis, Postgres, and webhook plumbing.
- The hosted product is attractive at low volume, but maturity is lower than the larger incumbents.

## Notable Alternatives

These are worth mentioning during discovery even though this skill does not scaffold them directly:

- **Loops**: attractive if you want product + lifecycle email in one system. Paid plans now include transactional email, with free plan support up to 4,000 emails every 30 days.
- **ZeptoMail**: compelling pure transactional option if you want pay-as-you-go credits instead of monthly tiers.
- **Brevo**: useful when marketing and transactional email need to live in the same broader CRM / messaging platform.

## Recommendation Matrix

| Situation | Recommendation |
|-----------|----------------|
| Fastest path for this boilerplate | Resend |
| Cheapest at scale | AWS SES |
| Highest transactional-deliverability confidence | Postmark |
| Strong inbound + validation tooling | Mailgun |
| Existing Twilio / SendGrid account | SendGrid |
| Open-source / self-hosted preference | Plunk |
