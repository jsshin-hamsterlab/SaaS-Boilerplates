# Email — Migration Guide

Switching providers should be boring. The safest pattern is to add the new provider, verify it fully, send small test traffic, and only then cut over production.

## General Migration Strategy

1. Add the new provider without deleting the old one.
2. Verify the new domain, DNS, API key, and webhook endpoint.
3. Update `.env.local` first and run test sends.
4. Migrate Supabase Auth SMTP separately from app-triggered mail.
5. Monitor bounces, complaints, and webhook delivery after cutover.
6. Remove the old SDK only after the new path is stable.

## SendGrid → Resend

### Why migrate?

- SendGrid permanently retired its free Email API tier on July 26, 2025. There is no ongoing free option — only a 60-day trial for new accounts.
- Resend fits React Email and Next.js better.
- Resend gives you native idempotency and a simpler transactional-only mental model.
- If you also need marketing email, Resend Broadcasts lets you stay on one provider rather than splitting transactional and lifecycle sends.

### DNS changes

1. Add your sending domain in Resend.
2. Add the exact DNS records Resend generates.
3. Keep SendGrid in place while Resend verifies.
4. Update SPF to allow both providers during the transition.

Example transition SPF:

```text
v=spf1 include:sendgrid.net include:amazonses.com ~all
```

After cutover, remove `include:sendgrid.net`.

### Template migration

SendGrid Dynamic Templates are useful, but this boilerplate prefers React Email components stored in the app.

Before:

```html
<p>Hello {{name}},</p>
<p>{{message}}</p>
```

After:

```tsx
export default function NotificationEmail({
  name,
  message,
}: {
  name: string;
  message: string;
}) {
  return (
    <Html>
      <Body>
        <Text>Hello {name},</Text>
        <Text>{message}</Text>
      </Body>
    </Html>
  );
}
```

### Environment cutover

```bash
EMAIL_PROVIDER=resend
RESEND_API_KEY=re_xxxxxxxxxxxx
RESEND_WEBHOOK_SECRET=whsec_xxxxxxxxxxxx
```

### Cleanup

```bash
npm uninstall @sendgrid/mail
```

Keep the SendGrid env vars around until you have observed at least one clean production billing cycle or a few days of clean webhook data.

## AWS SES → Postmark

### Why migrate?

- Postmark is usually easier to operate for purely transactional mail.
- Message Streams cleanly separate transactional and broadcast traffic.
- The product is more opinionated around inbox placement and sender hygiene.

### DNS strategy

You have two safe options:

1. Use a new sending subdomain for Postmark, such as `pm.yourdomain.com`.
2. Replace SES records on the existing sending subdomain after testing.

Prefer option 1 unless you are forced to keep the same visible sender domain.

### Environment cutover

```bash
EMAIL_PROVIDER=postmark
POSTMARK_API_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
POSTMARK_MESSAGE_STREAM=outbound
```

### Important difference

Postmark expects you to think in **Message Streams**, not just "one account = one mail lane". Mirror that in your application config if you ever add broadcast sends later.

## Mailgun → Resend

### Why migrate?

- Resend has the cleaner React Email developer experience.
- Mailgun is broader; if you only need transactional app mail, Resend is simpler.

### What you lose

- Mature inbound routing
- deeper validation / deliverability product surface
- US / EU account-region flexibility

If those matter, stay on Mailgun.

### Environment cutover

```bash
EMAIL_PROVIDER=resend
RESEND_API_KEY=re_xxxxxxxxxxxx
```

### Cleanup

```bash
npm uninstall mailgun.js form-data
```

## Any Provider → Mock Rollback

Use this when you need an emergency stop on outbound sends in local or staging environments.

```bash
EMAIL_PROVIDER=mock
```

This keeps the rest of the app path intact while preventing real delivery.

## Supabase Auth SMTP Migration

Treat Supabase Auth mail as a separate system.

Supabase's default SMTP service is intentionally limited and not production-ready, so the migration is usually worth doing even if your app-triggered mail is already working.

### Example `supabase/config.toml`

```toml
[auth.email.smtp]
enabled = true
host = "smtp.resend.com"
port = 465
user = "resend"
pass = "env(RESEND_API_KEY)"
admin_email = "no-reply@auth.yourdomain.com"
sender_name = "Your App"
```

### Production dashboard changes

Update:

- SMTP host
- SMTP port
- SMTP username
- SMTP password
- sender email
- sender name

Then trigger a real password-reset or magic-link flow before declaring success.

## DNS Cutover Checklist

1. Lower TTL 24 hours before the move if you control the zone.
2. Add the new provider's records before removing the old provider's records.
3. Keep SPF transitional when both providers may send.
4. Do not mix auth and marketing traffic on the same new subdomain.
5. Re-test after propagation from an external resolver, not just your local DNS cache.

## Post-Cutover Checks

1. Send a welcome email from the app.
2. Trigger a Supabase password reset.
3. Confirm the provider dashboard shows the send.
4. Confirm the webhook route receives delivery / bounce events.
5. Check that suppressions are still respected before sends.
6. Run `npm run type-check` and `npm run lint`.
