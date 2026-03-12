# Email — Setup Guide

Step-by-step setup for each supported provider. These steps assume a Next.js 16 App Router project with Prisma 6 and Supabase already running.

## Directory Structure

Create the email directories first:

```bash
mkdir -p src/lib/email/providers
mkdir -p src/lib/email/templates
mkdir -p src/app/api/webhooks/email
```

Suggested structure:

```text
src/lib/email/
  types.ts
  provider.ts
  render.ts
  providers/
    mock.ts
    resend.ts
    ses.ts
    sendgrid.ts
    postmark.ts
    mailgun.ts
    plunk.ts
  templates/
    welcome.tsx
    reset-password.tsx
    notification.tsx
src/actions/email.ts
src/app/api/webhooks/email/route.ts
```

## Shared Dependencies

Install the shared email rendering packages once:

```bash
npm install @react-email/components @react-email/render react-email
```

## Resend Setup

### 1. Install dependencies

```bash
npm install resend
```

### 2. Create API key

1. Sign up at `resend.com`.
2. Create an API key with the smallest scope that still allows sending.

### 3. Verify a sending domain

1. Add a domain in the Resend dashboard.
2. Prefer a subdomain such as `mail.yourdomain.com` or `auth.yourdomain.com`.
3. Copy the exact DNS records Resend generates for that domain.
   - Resend domain verification currently uses DNS records for SPF, DKIM, and the service MX / return-path setup.
4. Wait for the domain to verify.

### 4. Environment variables

```bash
EMAIL_PROVIDER=resend
RESEND_API_KEY=re_xxxxxxxxxxxx
EMAIL_FROM=hello@mail.yourdomain.com
EMAIL_REPLY_TO=support@yourdomain.com
RESEND_WEBHOOK_SECRET=whsec_xxxxxxxxxxxx
```

### 5. Supabase Auth SMTP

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

Notes:

- Resend SMTP supports ports `25`, `465`, `587`, `2465`, and `2587`.
- If you need duplicate-send protection, add `Resend-Idempotency-Key` when using SMTP or use API idempotency keys over HTTP.

## AWS SES Setup

### 1. Install dependencies

```bash
npm install @aws-sdk/client-sesv2
```

### 2. Create IAM credentials

1. Create a dedicated IAM user or role for SES sending.
2. Grant only the permissions you need, usually `ses:SendEmail` and `ses:SendRawEmail`.

Minimal example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ses:SendEmail", "ses:SendRawEmail"],
      "Resource": "*"
    }
  ]
}
```

### 3. Verify your identity and leave sandbox

1. Verify a domain in SES.
2. Add the DNS records SES provides.
3. Request production access if your account is still sandboxed.

### 4. Environment variables

```bash
EMAIL_PROVIDER=ses
AWS_SES_REGION=us-east-1
AWS_ACCESS_KEY_ID=AKIAxxxxxxxxxx
AWS_SECRET_ACCESS_KEY=xxxxxxxxxxxxxxxx
EMAIL_FROM=hello@mail.yourdomain.com
```

Notes:

- SES is cheapest at scale, but setup is the heaviest.
- If you need Global Endpoints or Deliverability tooling, configure those separately in AWS.

## SendGrid Setup

### 1. Install dependencies

```bash
npm install @sendgrid/mail
```

### 2. Create API key

1. In SendGrid, create a Restricted Access API key.
2. Enable Mail Send permissions.

### 3. Authenticate your sender domain

1. Open Sender Authentication.
2. Use domain authentication, not single-sender verification, for production.
3. Add the delegated subdomain CNAME records SendGrid gives you.

### 4. Environment variables

```bash
EMAIL_PROVIDER=sendgrid
SENDGRID_API_KEY=SG.xxxxxxxxxx
EMAIL_FROM=hello@mail.yourdomain.com
```

### 5. Optional SMTP

```text
Host: smtp.sendgrid.net
Port: 587
User: apikey
Password: <SENDGRID_API_KEY>
```

Notes:

- SendGrid no longer has a permanent free tier. The free tier was retired on July 26, 2025. New accounts receive a 60-day trial capped at 100 emails/day, after which a paid plan is required.
- EU regional sending uses `https://api.eu.sendgrid.com` and requires the Pro tier or above.

## Postmark Setup

### 1. Install dependencies

```bash
npm install postmark
```

### 2. Create a server and copy the Server API Token

1. Create a Postmark Server for the app.
2. Copy the Server API Token.
3. Decide whether you need only the default transactional stream or additional streams.

### 3. Authenticate a domain

1. Add a domain or sender signature.
2. Verify DKIM.
3. Add the custom Return-Path CNAME so SPF aligns as well.
4. Add DMARC on your domain if you have not already.

### 4. Environment variables

```bash
EMAIL_PROVIDER=postmark
POSTMARK_API_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
POSTMARK_MESSAGE_STREAM=outbound
EMAIL_FROM=hello@mail.yourdomain.com
```

### 5. SMTP settings

```text
Host: smtp.postmarkapp.com
Port: 587
User: <POSTMARK_API_KEY>
Password: <POSTMARK_API_KEY>
```

Notes:

- Postmark's API remains the recommended integration path.
- `POST /email/batch` supports up to 500 messages per API call.

## Mailgun Setup

### 1. Install dependencies

```bash
npm install mailgun.js form-data
```

### 2. Create API key and domain

1. Create a private API key.
2. Add a Mailgun sending domain such as `mg.yourdomain.com`.
3. Choose US or EU region when creating the domain.

### 3. Add DNS records

1. Add the SPF and DKIM records Mailgun shows.
2. Add tracking and inbound records if you need those features.

### 4. Environment variables

```bash
EMAIL_PROVIDER=mailgun
MAILGUN_API_KEY=key-xxxxxxxxxxxx
MAILGUN_DOMAIN=mg.yourdomain.com
MAILGUN_BASE_URL=https://api.mailgun.net
EMAIL_FROM=hello@mg.yourdomain.com
```

For EU:

```bash
MAILGUN_BASE_URL=https://api.eu.mailgun.net
```

### 5. Optional SMTP

Use Mailgun SMTP only when needed by external systems. For app code, Mailgun's own docs still recommend the HTTP API.

Notes:

- The current Node SDK expects Node 18+.
- Mailgun webhooks are signed and should be verified before processing.

## Plunk Setup

### 1. Install dependencies

```bash
npm install @plunk/node
```

### 2. Hosted setup

1. Create a project in Plunk.
2. Copy the secret API key from project settings.

### 3. Environment variables

```bash
EMAIL_PROVIDER=plunk
PLUNK_API_KEY=sk_xxxxxxxxxxxx
EMAIL_FROM=hello@yourdomain.com
PLUNK_API_URL=https://api.useplunk.com/v1
```

### 4. SMTP

```text
Host: smtp.useplunk.com
Port: 465 or 587
User: plunk
Password: <PLUNK_API_KEY>
```

### 5. Self-hosting

Plunk self-hosting is possible, but it is not a lightweight path:

- You still need AWS SES credentials.
- You also need PostgreSQL and Redis.
- SNS + SES configuration is part of the install, not an optional extra.

Use self-hosting only when open-source control or data residency is more important than time-to-value.

## Local Development

For development without real sends:

```bash
EMAIL_PROVIDER=mock
```

The mock provider should log metadata only, never full email bodies.

## Supabase Auth Notes

Supabase's built-in SMTP service is intentionally limited and not suitable for production:

- It only sends to pre-authorized team addresses until you configure custom SMTP.
- The default service is currently limited to 2 messages per hour.
- After you save custom SMTP settings, Supabase still imposes a low default Auth rate limit of 30 messages/hour until you adjust rate limits in the dashboard.

Supabase explicitly recommends:

- Separate Auth and marketing sending domains.
- Separate From addresses for Auth and marketing.
- A backup SMTP provider for incident response.

## Verification Checklist

After setup:

1. Send one test email through the provider API.
2. Send one Supabase Auth email if custom SMTP is enabled.
3. Verify SPF, DKIM, and DMARC publicly.
4. Confirm webhooks reach `src/app/api/webhooks/email/route.ts`.
5. Run `npm run type-check`.
6. Run `npm run lint`.
