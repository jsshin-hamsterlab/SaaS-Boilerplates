# Email — FAQ

## Q1: Should I use React Email components or provider-hosted templates?

Use **React Email** for application-triggered transactional mail.

Why:

- props are typed
- templates live next to the app code
- local preview is easier
- one template system can target every provider in this skill

Provider-hosted templates still make sense when:

- marketing owns the copy without engineering deploys
- the vendor's no-code editor is part of your workflow
- you are integrating with a legacy system that already depends on remote template IDs

For this boilerplate, React Email should be the default and provider-hosted templates should be the exception.

## Q2: Do I send through SMTP or the provider's HTTP API?

For app-triggered mail, prefer the **HTTP API**.

Why:

- richer error handling
- better provider-specific features
- easier idempotency support
- better tagging / metadata support

Use SMTP when:

- Supabase Auth requires it
- a third-party tool only supports SMTP
- you are integrating a legacy system that cannot call the provider API directly

## Q3: How should I wire Supabase Auth email?

Supabase Auth mail is separate from your app-triggered mail.

The official Supabase guidance now explicitly recommends setting up a custom SMTP provider for production. Their default SMTP service:

- only sends to pre-authorized team addresses
- is currently limited to 2 messages per hour
- has no SLA and is meant for testing only

After you switch to custom SMTP, Supabase still applies a low initial rate limit until you raise it in project settings.

Use:

- a dedicated auth subdomain such as `auth.yourdomain.com`
- a dedicated sender such as `no-reply@auth.yourdomain.com`
- a separate provider or at least a separate mail lane from marketing sends

## Q4: Do I need a queue?

Not always.

Direct sending is usually fine when:

- emails are triggered one-at-a-time by user actions
- email failure can be shown immediately to the user
- your daily volume is modest

Add a queue when:

- you send bursts of notifications
- a request path should not wait on the provider response
- retries matter
- a database transaction must commit before the email is released

For this stack, the best queue choices are usually:

- Trigger.dev
- Inngest
- BullMQ if you already operate Redis intentionally

## Q5: How should I handle bounces and complaints?

Store suppression state in Prisma and consult it before every send.

Suggested model:

```prisma
model SuppressedEmail {
  id        String   @id @default(cuid())
  email     String   @unique
  reason    String
  provider  String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

Recommended flow:

1. Receive provider webhook events in `src/app/api/webhooks/email/route.ts`.
2. Verify the webhook using the provider's official verification flow.
3. Upsert the suppressed address in Prisma.
4. Block future sends in Server Actions before the provider call happens.

Provider-specific notes:

- Resend: signed webhooks, plus explicit `email.bounced` and `email.complained` events.
- SES: usually routed through SNS notifications.
- SendGrid: signed Event Webhooks are available and should be enabled.
- Mailgun: webhook payloads are signed with timestamp + token + HMAC signature.
- Postmark: treat outbound and inbound webhooks separately and follow the current Postmark webhook docs for the exact event model you enable.
- Plunk: use their current API / webhook docs and keep suppression logic local in your app even if the provider keeps its own state.

## Q6: How do I prevent duplicate sends?

Use provider idempotency where available, and always keep an app-level key as well.

Examples:

- Resend supports idempotency keys on `POST /emails` and `POST /emails/batch`, and also via SMTP headers.
- For other providers, use a deterministic application key like:

```text
welcome:<user-id>:<recipient>
password-reset:<user-id>:<token-id>
```

Save or derive that key in the action that triggers the email. If the action retries, reuse the same key.

## Q7: Can I send email from a Server Component?

No.

Send email from:

- Server Actions
- Route Handlers
- background jobs

Do not send during render. In Next.js 16, App Router rendering is more explicitly dynamic-by-default unless you opt into caching, and render-time side effects are still the wrong place for email.

## Q8: Which provider should I default to for this boilerplate?

Default to **Resend** unless the user already has a strong reason not to.

Choose a different provider when:

- **SES**: cost is king and AWS is already in place
- **Postmark**: deliverability for critical transactional mail matters most
- **Mailgun**: inbound routing or EU region matters
- **SendGrid**: the company already uses Twilio / SendGrid (note: SendGrid retired its free tier on July 26, 2025; it is no longer a good choice for new projects without an existing contract)
- **Plunk**: open-source or self-hosting is the priority (fully AGPL-3.0 open-sourced in December 2025)

## Q9: Does Resend handle marketing email as well as transactional?

Yes, as of 2025.

Resend Broadcasts adds marketing email to the platform:

- WYSIWYG editor with slash-command content blocks
- Contact management with custom properties, activity tracking, and segmentation
- Topics for email categorization and subscription preferences
- Full Broadcast API for programmatic send and management
- Real-time performance tracking (delivered, opened, clicked, bounced)
- Marketing email is priced by contacts, not sends — separate from transactional plans

If you are already on Resend for transactional mail and want a lightweight lifecycle layer, Broadcasts avoids the need for a second provider like Loops or Mailchimp.
