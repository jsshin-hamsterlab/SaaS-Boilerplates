# Email — Code Examples

These examples are written to match this boilerplate's current stack and conventions:

- Next.js 16 App Router
- TypeScript
- Prisma 6
- Supabase SSR helpers
- Server Actions + Route Handlers

## Provider Abstraction

### `src/lib/email/types.ts`

```typescript
import type { ReactElement } from "react";

export interface EmailMessage {
  to: string | string[];
  from?: string;
  subject: string;
  html?: string;
  text?: string;
  react?: ReactElement;
  replyTo?: string;
  tags?: Record<string, string>;
  idempotencyKey?: string;
}

export interface EmailSendResult {
  id: string;
}

export interface EmailProvider {
  send(message: EmailMessage): Promise<EmailSendResult>;
}
```

### `src/lib/email/render.ts`

```typescript
import { render } from "@react-email/render";
import type { ReactElement } from "react";

export async function renderEmail(
  component: ReactElement
): Promise<{ html: string; text: string }> {
  const html = await render(component);
  const text = await render(component, { plainText: true });

  return { html, text };
}
```

### `src/lib/email/provider.ts`

```typescript
import "server-only";

import type { EmailProvider } from "./types";

type ProviderName =
  | "mock"
  | "resend"
  | "ses"
  | "sendgrid"
  | "postmark"
  | "mailgun"
  | "plunk";

const DEFAULT_PROVIDER: ProviderName = "mock";

export async function getEmailProvider(): Promise<EmailProvider> {
  const provider = (process.env.EMAIL_PROVIDER ?? DEFAULT_PROVIDER) as ProviderName;

  switch (provider) {
    case "resend":
      return new (await import("./providers/resend")).ResendProvider();
    case "ses":
      return new (await import("./providers/ses")).SesProvider();
    case "sendgrid":
      return new (await import("./providers/sendgrid")).SendGridProvider();
    case "postmark":
      return new (await import("./providers/postmark")).PostmarkProvider();
    case "mailgun":
      return new (await import("./providers/mailgun")).MailgunProvider();
    case "plunk":
      return new (await import("./providers/plunk")).PlunkProvider();
    case "mock":
    default:
      return new (await import("./providers/mock")).MockProvider();
  }
}
```

### `src/lib/email/providers/mock.ts`

```typescript
import type { EmailMessage, EmailProvider, EmailSendResult } from "../types";

export class MockProvider implements EmailProvider {
  async send(message: EmailMessage): Promise<EmailSendResult> {
    const id = `mock_${Date.now()}`;

    console.info("[MockEmailProvider]", {
      id,
      to: message.to,
      subject: message.subject,
      tags: message.tags,
    });

    return { id };
  }
}
```

## Provider Implementations

### `src/lib/email/providers/resend.ts`

```typescript
import "server-only";

import { Resend } from "resend";

import { renderEmail } from "../render";
import type { EmailMessage, EmailProvider, EmailSendResult } from "../types";

export class ResendProvider implements EmailProvider {
  private client: Resend;

  constructor() {
    if (!process.env.RESEND_API_KEY) {
      throw new Error("RESEND_API_KEY is not set");
    }

    this.client = new Resend(process.env.RESEND_API_KEY);
  }

  async send(message: EmailMessage): Promise<EmailSendResult> {
    const from = message.from ?? process.env.EMAIL_FROM;

    if (!from) {
      throw new Error("EMAIL_FROM is not set");
    }

    const rendered =
      message.react && !message.html
        ? await renderEmail(message.react)
        : {
            html: message.html ?? "",
            text: message.text ?? "",
          };

    const { data, error } = await this.client.emails.send({
      from,
      to: message.to,
      subject: message.subject,
      react: message.react,
      html: message.react ? undefined : rendered.html,
      text: rendered.text || undefined,
      reply_to: message.replyTo,
      tags: message.tags
        ? Object.entries(message.tags).map(([name, value]) => ({ name, value }))
        : undefined,
    });

    if (error || !data?.id) {
      throw new Error(error?.message ?? "Resend send failed");
    }

    return { id: data.id };
  }
}
```

### `src/lib/email/providers/mailgun.ts`

```typescript
import "server-only";

import FormData from "form-data";
import Mailgun from "mailgun.js";

import type { EmailMessage, EmailProvider, EmailSendResult } from "../types";

export class MailgunProvider implements EmailProvider {
  private client;
  private domain: string;

  constructor() {
    if (!process.env.MAILGUN_API_KEY || !process.env.MAILGUN_DOMAIN) {
      throw new Error("MAILGUN_API_KEY and MAILGUN_DOMAIN are required");
    }

    const mailgun = new Mailgun(FormData);

    this.client = mailgun.client({
      username: "api",
      key: process.env.MAILGUN_API_KEY,
      url: process.env.MAILGUN_BASE_URL ?? "https://api.mailgun.net",
    });

    this.domain = process.env.MAILGUN_DOMAIN;
  }

  async send(message: EmailMessage): Promise<EmailSendResult> {
    const from = message.from ?? process.env.EMAIL_FROM;

    if (!from || !message.html) {
      throw new Error("Mailgun requires EMAIL_FROM and rendered HTML");
    }

    const data = await this.client.messages.create(this.domain, {
      from,
      to: message.to,
      subject: message.subject,
      html: message.html,
      text: message.text,
      "h:Reply-To": message.replyTo,
      "o:tag": message.tags ? Object.values(message.tags) : undefined,
    });

    return { id: data.id };
  }
}
```

## React Email Templates

### `src/lib/email/templates/welcome.tsx`

```tsx
import {
  Body,
  Button,
  Container,
  Head,
  Heading,
  Html,
  Preview,
  Section,
  Text,
} from "@react-email/components";

interface WelcomeEmailProps {
  name: string;
  dashboardUrl: string;
  appName?: string;
}

export default function WelcomeEmail({
  name,
  dashboardUrl,
  appName = "Your App",
}: WelcomeEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>Welcome to {appName}</Preview>
      <Body style={body}>
        <Container style={container}>
          <Heading style={heading}>Welcome to {appName}</Heading>
          <Text style={text}>Hi {name},</Text>
          <Text style={text}>
            Your account is ready. Open your dashboard to finish setup and invite
            your team.
          </Text>
          <Section style={buttonRow}>
            <Button href={dashboardUrl} style={button}>
              Open dashboard
            </Button>
          </Section>
          <Text style={footer}>
            If this was not you, reply to this email and we will help lock the account
            down.
          </Text>
        </Container>
      </Body>
    </Html>
  );
}

const body = { backgroundColor: "#f6f9fc", fontFamily: "Arial, sans-serif" };
const container = {
  backgroundColor: "#ffffff",
  margin: "40px auto",
  padding: "32px",
  borderRadius: "12px",
  maxWidth: "560px",
};
const heading = { fontSize: "24px", marginBottom: "16px" };
const text = { fontSize: "16px", lineHeight: "24px", color: "#334155" };
const buttonRow = { marginTop: "24px", marginBottom: "24px" };
const button = {
  backgroundColor: "#111827",
  color: "#ffffff",
  padding: "12px 18px",
  borderRadius: "8px",
  textDecoration: "none",
};
const footer = { fontSize: "13px", lineHeight: "20px", color: "#64748b" };
```

## Server Action

### `src/actions/email.ts`

```typescript
"use server";

import { createElement } from "react";
import { z } from "zod";

import { getEmailProvider } from "@/lib/email/provider";
import { renderEmail } from "@/lib/email/render";
import WelcomeEmail from "@/lib/email/templates/welcome";
import { prisma } from "@/lib/prisma";
import { checkRateLimit } from "@/lib/rate-limit";
import { requireAuth } from "@/lib/supabase/server";

const sendWelcomeSchema = z.object({
  to: z.string().email(),
  name: z.string().min(1),
});

export async function sendWelcomeEmail(input: z.infer<typeof sendWelcomeSchema>) {
  const user = await requireAuth();
  const { success } = await checkRateLimit(user.id, "default");

  if (!success) {
    return { error: "Too many requests. Please try again in a minute." };
  }

  const { to, name } = sendWelcomeSchema.parse(input);

  const suppressed = await prisma.suppressedEmail.findUnique({
    where: { email: to },
  });

  if (suppressed) {
    return { error: "Recipient is currently suppressed." };
  }

  const siteUrl = process.env.NEXT_PUBLIC_SITE_URL ?? "http://localhost:3000";
  const { html, text } = await renderEmail(
    createElement(WelcomeEmail, {
      name,
      dashboardUrl: `${siteUrl}/dashboard`,
      appName: process.env.NEXT_PUBLIC_APP_NAME ?? "Your App",
    })
  );

  const provider = await getEmailProvider();
  const result = await provider.send({
    to,
    subject: `Welcome to ${process.env.NEXT_PUBLIC_APP_NAME ?? "Your App"}`,
    html,
    text,
    idempotencyKey: `welcome:${user.id}:${to}`,
    tags: {
      category: "welcome",
      actorId: user.id,
    },
  });

  return { success: true, id: result.id };
}
```

## Prisma 6 Suppression Model

### `prisma/schema.prisma`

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

## Route Handler for Webhooks

### `src/app/api/webhooks/email/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import { Webhook } from "svix";

import { prisma } from "@/lib/prisma";

function getResendWebhook(rawBody: string, request: NextRequest) {
  const secret = process.env.RESEND_WEBHOOK_SECRET;

  if (!secret) {
    throw new Error("RESEND_WEBHOOK_SECRET is not configured");
  }

  const headers = {
    "svix-id": request.headers.get("svix-id") ?? "",
    "svix-timestamp": request.headers.get("svix-timestamp") ?? "",
    "svix-signature": request.headers.get("svix-signature") ?? "",
  };

  return new Webhook(secret).verify(rawBody, headers) as {
    type: string;
    data: {
      to?: string[];
      bounce?: { type?: string };
    };
  };
}

export async function POST(request: NextRequest) {
  const rawBody = await request.text();
  const event = getResendWebhook(rawBody, request);

  if (event.type === "email.bounced" || event.type === "email.complained") {
    const email = event.data.to?.[0];

    if (email) {
      await prisma.suppressedEmail.upsert({
        where: { email },
        update: {
          provider: "resend",
          reason:
            event.type === "email.complained"
              ? "complaint"
              : event.data.bounce?.type ?? "bounce",
        },
        create: {
          email,
          provider: "resend",
          reason:
            event.type === "email.complained"
              ? "complaint"
              : event.data.bounce?.type ?? "bounce",
        },
      });
    }
  }

  return NextResponse.json({ ok: true });
}
```

## Supabase Auth SMTP

Supabase Auth mail is separate from your app-triggered mail. Configure it independently.

### `supabase/config.toml`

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

## Notes

1. Prefer the provider's HTTP API for app-triggered mail. Use SMTP when a third-party system or Supabase Auth requires it.
2. Add idempotency at your application layer even when the provider supports it natively.
3. Store suppression state in Prisma so all providers share the same pre-send safety check.
4. Keep provider factories async. It fits modern ESM-friendly Next.js code better than `require(...)`.
5. When you wire provider-native idempotency, use the exact SDK or HTTP-header shape documented by the version you install.
