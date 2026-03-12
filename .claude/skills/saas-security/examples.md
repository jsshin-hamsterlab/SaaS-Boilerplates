# Security Implementation Examples

All examples follow the project's conventions: `@/` imports, Server Action pattern (`requireAuth()` + `checkRateLimit()` + zod + Prisma + `revalidatePath()`), and `{ error: string } | { success: true }` return types.

---

## 1. CSP Headers in `next.config.ts`

The existing `next.config.ts` already sets four security headers. Add CSP and the remaining OWASP-recommended headers:

```typescript
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  reactStrictMode: true,
  poweredByHeader: false,
  serverExternalPackages: ["@polar-sh/sdk"],
  experimental: {
    serverActions: {
      bodySizeLimit: "2mb",
      // Update for production: add your actual domain
      allowedOrigins: ["localhost:3000", process.env.NEXT_PUBLIC_SITE_URL ?? ""].filter(Boolean),
    },
  },
  async headers() {
    return [
      {
        source: "/(.*)",
        headers: [
          // --- Existing headers (keep as-is) ---
          { key: "X-Frame-Options", value: "DENY" },
          { key: "X-Content-Type-Options", value: "nosniff" },
          { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
          {
            key: "Permissions-Policy",
            value: "camera=(), microphone=(), geolocation=()",
          },
          // --- New headers added by this skill ---
          {
            key: "Strict-Transport-Security",
            value: "max-age=63072000; includeSubDomains; preload",
          },
          {
            key: "Cross-Origin-Opener-Policy",
            value: "same-origin",
          },
          {
            key: "Cross-Origin-Resource-Policy",
            value: "same-origin",
          },
          {
            key: "Cross-Origin-Embedder-Policy",
            value: "require-corp",
          },
          // --- CSP: start with report-only, then enforce ---
          // Phase 1: Use report-only to catch violations without breaking the app
          // Phase 2: Switch key to "Content-Security-Policy" when violations are resolved
          {
            key: "Content-Security-Policy-Report-Only",
            value: [
              "default-src 'self'",
              // Allow Next.js inline scripts — replace with nonce in middleware for stricter CSP
              "script-src 'self' 'unsafe-inline' 'unsafe-eval'",
              "style-src 'self' 'unsafe-inline'",
              "img-src 'self' data: blob: https:",
              // Supabase storage and auth endpoints
              `connect-src 'self' ${process.env.NEXT_PUBLIC_SUPABASE_URL ?? "https://*.supabase.co"} wss://*.supabase.co`,
              "font-src 'self'",
              "frame-src 'none'",
              "object-src 'none'",
              "base-uri 'self'",
              "form-action 'self'",
              "report-uri /api/csp-report",
            ].join("; "),
          },
        ],
      },
      // Relax COEP for static assets (images, fonts)
      {
        source: "/_next/static/(.*)",
        headers: [
          { key: "Cross-Origin-Resource-Policy", value: "cross-origin" },
        ],
      },
    ];
  },
};

export default nextConfig;
```

### Nonce-based CSP (stricter — Phase 2)

For production, generate a per-request nonce in middleware and pass it via a response header:

```typescript
// src/middleware.ts — updated to add nonce
import { type NextRequest, NextResponse } from "next/server";
import { updateSession } from "@/lib/supabase/middleware";
import { nanoid } from "nanoid"; // npm install nanoid

const PROTECTED_ROUTES = ["/dashboard", "/settings", "/billing"];
const AUTH_ROUTES = ["/sign-in", "/sign-up"];

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const nonce = Buffer.from(nanoid()).toString("base64");

  const { user, supabaseResponse } = await updateSession(request);

  const isProtectedRoute = PROTECTED_ROUTES.some((route) =>
    pathname.startsWith(route)
  );

  if (isProtectedRoute && !user) {
    const redirectUrl = new URL("/sign-in", request.url);
    redirectUrl.searchParams.set("redirectTo", pathname);
    return NextResponse.redirect(redirectUrl);
  }

  const isAuthRoute = AUTH_ROUTES.some((route) => pathname.startsWith(route));

  if (isAuthRoute && user) {
    return NextResponse.redirect(new URL("/dashboard", request.url));
  }

  // Add nonce to response headers for use in layout.tsx
  supabaseResponse.headers.set("x-nonce", nonce);
  supabaseResponse.headers.set(
    "Content-Security-Policy",
    [
      "default-src 'self'",
      `script-src 'self' 'nonce-${nonce}'`,
      "style-src 'self' 'unsafe-inline'",
      "img-src 'self' data: blob: https:",
      `connect-src 'self' ${process.env.NEXT_PUBLIC_SUPABASE_URL ?? "https://*.supabase.co"} wss://*.supabase.co`,
      "font-src 'self'",
      "frame-src 'none'",
      "object-src 'none'",
      "base-uri 'self'",
      "form-action 'self'",
    ].join("; ")
  );

  return supabaseResponse;
}
```

---

## 2. CORS Configuration for API Routes

Polar webhook already runs at `/api/webhooks/polar`. Add explicit CORS restriction:

```typescript
// src/lib/cors.ts
import { NextRequest, NextResponse } from "next/server";

const ALLOWED_ORIGINS = [
  "https://api.polar.sh",
  "https://polar.sh",
  process.env.NEXT_PUBLIC_SITE_URL ?? "",
].filter(Boolean);

export function corsHeaders(origin: string | null): Record<string, string> {
  const allowed = origin && ALLOWED_ORIGINS.includes(origin) ? origin : "";
  return {
    "Access-Control-Allow-Origin": allowed || "null",
    "Access-Control-Allow-Methods": "POST, OPTIONS",
    "Access-Control-Allow-Headers": "Content-Type, polar-signature",
    "Access-Control-Max-Age": "86400",
  };
}

export function handleCorsPreflightRequest(request: NextRequest): NextResponse | null {
  if (request.method === "OPTIONS") {
    const origin = request.headers.get("origin");
    return new NextResponse(null, {
      status: 204,
      headers: corsHeaders(origin),
    });
  }
  return null;
}
```

Usage in webhook route:

```typescript
// src/app/api/webhooks/polar/route.ts — add CORS
import { corsHeaders, handleCorsPreflightRequest } from "@/lib/cors";

export async function OPTIONS(request: Request) {
  const preflight = handleCorsPreflightRequest(request as any);
  return preflight ?? new Response(null, { status: 204 });
}

export async function POST(request: Request) {
  const origin = (request as any).headers?.get("origin") ?? null;
  // ... existing webhook logic ...
  return NextResponse.json({ received: true }, {
    headers: corsHeaders(origin),
  });
}
```

---

## 3. Auth Hardening: Brute Force Protection with Arcjet

Arcjet layers on top of the existing `checkRateLimit()` — it does not replace it.

```bash
npm install @arcjet/next
```

```typescript
// src/lib/arcjet.ts
import arcjet, { shield, detectBot, validateEmail, fixedWindow } from "@arcjet/next";

export const aj = arcjet({
  key: process.env.ARCJET_KEY!,
  rules: [
    // Shield detects distributed attacks, anomalous behavior
    shield({ mode: process.env.NODE_ENV === "production" ? "LIVE" : "DRY_RUN" }),
  ],
});

// Specialized instance for auth endpoints
export const authAj = arcjet({
  key: process.env.ARCJET_KEY!,
  rules: [
    shield({ mode: process.env.NODE_ENV === "production" ? "LIVE" : "DRY_RUN" }),
    detectBot({
      mode: process.env.NODE_ENV === "production" ? "LIVE" : "DRY_RUN",
      allow: [], // Block all bots on auth endpoints
    }),
    validateEmail({
      mode: process.env.NODE_ENV === "production" ? "LIVE" : "DRY_RUN",
      block: ["DISPOSABLE", "INVALID", "NO_MX_RECORDS"],
    }),
  ],
});
```

Updated `signIn` server action — Arcjet runs BEFORE the existing `checkRateLimit()`:

```typescript
// src/actions/auth.ts — with Arcjet layered on top
"use server";

import { createClient } from "@/lib/supabase/server";
import { redirect } from "next/navigation";
import { checkRateLimit } from "@/lib/rate-limit";
import { authAj } from "@/lib/arcjet";
import { headers } from "next/headers";
import { z } from "zod";
import { request as arcjetRequest } from "@arcjet/next";

const signInSchema = z.object({
  email: z.string().email("유효한 이메일을 입력해주세요"),
  password: z.string().min(6, "비밀번호는 6자 이상이어야 합니다"),
});

export async function signIn(formData: FormData) {
  const headersList = await headers();
  const ip = headersList.get("x-forwarded-for") ?? "unknown";

  // Layer 1: Arcjet — bot detection + shield (additive, not replacing Upstash)
  const req = await arcjetRequest();
  const email = formData.get("email") as string;
  const decision = await authAj.protect(req, { email });

  if (decision.isDenied()) {
    if (decision.reason.isEmail()) {
      return { error: "유효하지 않은 이메일 주소입니다." };
    }
    return { error: "요청이 차단되었습니다. 잠시 후 다시 시도해주세요." };
  }

  // Layer 2: Upstash rate limit (existing baseline — keep this)
  const { success } = await checkRateLimit(ip, "auth");
  if (!success) {
    return { error: "너무 많은 요청이 발생했습니다. 잠시 후 다시 시도해주세요." };
  }

  const raw = {
    email,
    password: formData.get("password") as string,
  };

  const parsed = signInSchema.safeParse(raw);
  if (!parsed.success) {
    return { error: parsed.error.errors[0].message };
  }

  const supabase = await createClient();
  const { error } = await supabase.auth.signInWithPassword(parsed.data);

  if (error) {
    return { error: "이메일 또는 비밀번호가 올바르지 않습니다." };
  }

  const redirectTo = formData.get("redirectTo") as string;
  redirect(redirectTo || "/dashboard");
}
```

---

## 4. Dependency Audit Automation

### Local audit

```bash
# High-severity only (fail CI on these)
npm audit --audit-level=high

# Full report as JSON for tooling
npm audit --json > audit-report.json

# Auto-fix non-breaking patches
npm audit fix
```

### GitHub Actions CI step

```yaml
# .github/workflows/security.yml
name: Security Audit

on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: "0 6 * * 1"  # Weekly Monday 6am

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
      - run: npm ci
      - run: npm audit --audit-level=high
      - name: Snyk scan (optional — requires SNYK_TOKEN secret)
        if: ${{ env.SNYK_TOKEN != '' }}
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high
```

---

## 5. Supabase RLS Policy Patterns

Execute these in the Supabase SQL Editor or via a migration file.

```sql
-- Enable RLS on both tables (safe to run multiple times)
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;

-- profiles: users can only read and update their own row
CREATE POLICY "profiles_select_own" ON profiles
  FOR SELECT
  USING (auth.uid() = id);

CREATE POLICY "profiles_update_own" ON profiles
  FOR UPDATE
  USING (auth.uid() = id)
  WITH CHECK (auth.uid() = id);

-- profiles: insert is handled by the trigger (auth_profile_trigger.sql)
-- No INSERT policy needed for users; the service_role trigger handles it

-- subscriptions: users can only read their own subscription
CREATE POLICY "subscriptions_select_own" ON subscriptions
  FOR SELECT
  USING (auth.uid() = user_id);

-- subscriptions: INSERT and UPDATE only via service_role (webhook handler)
-- No user-level INSERT/UPDATE policy — mutations go through Server Actions with requireAuth()
-- and Prisma (which uses service_role via DATABASE_URL)
```

### Testing RLS in development

```typescript
// Verify RLS is working — add to a test script or Supabase SQL Editor
-- This should return empty result for a non-owner:
SELECT * FROM profiles WHERE id != auth.uid();

-- This should return the user's own profile only:
SELECT * FROM profiles;
```

---

## 6. Input Sanitization Beyond Zod for Server Actions

Zod validates shape; `sanitize-html` strips XSS payloads from string fields that may render as HTML.

```bash
npm install sanitize-html
npm install -D @types/sanitize-html
```

```typescript
// src/lib/sanitize.ts
import sanitizeHtml from "sanitize-html";

// Strict: strip all HTML (for fields like name, bio)
export function sanitizeText(input: string): string {
  return sanitizeHtml(input, {
    allowedTags: [],
    allowedAttributes: {},
  }).trim();
}

// Permissive: allow safe formatting tags (for rich text fields, if any)
export function sanitizeRichText(input: string): string {
  return sanitizeHtml(input, {
    allowedTags: ["b", "i", "em", "strong", "p", "br", "ul", "ol", "li"],
    allowedAttributes: {},
  }).trim();
}
```

Usage in settings Server Action:

```typescript
// src/actions/settings.ts
"use server";

import { requireAuth } from "@/lib/supabase/server";
import { checkRateLimit } from "@/lib/rate-limit";
import { prisma } from "@/lib/prisma";
import { revalidatePath } from "next/cache";
import { z } from "zod";
import { sanitizeText } from "@/lib/sanitize";
import { headers } from "next/headers";

const updateProfileSchema = z.object({
  name: z.string().min(1).max(100),
});

export async function updateProfile(formData: FormData) {
  const user = await requireAuth();
  const headersList = await headers();
  const ip = headersList.get("x-forwarded-for") ?? "unknown";

  const { success } = await checkRateLimit(ip, "default");
  if (!success) {
    return { error: "너무 많은 요청이 발생했습니다. 잠시 후 다시 시도해주세요." };
  }

  const raw = { name: formData.get("name") as string };
  const parsed = updateProfileSchema.safeParse(raw);
  if (!parsed.success) {
    return { error: parsed.error.errors[0].message };
  }

  // Sanitize after zod validation — strips any XSS payload that passed schema shape check
  const sanitizedName = sanitizeText(parsed.data.name);

  await prisma.profile.update({
    where: { id: user.id },
    data: { name: sanitizedName },
  });

  revalidatePath("/settings");
  return { success: true as const };
}
```

---

## 7. Webhook Signature Verification (Polar)

The Polar webhook sends a `polar-signature` header. Verify it before processing:

```typescript
// src/app/api/webhooks/polar/route.ts
import { NextRequest, NextResponse } from "next/server";
import { checkRateLimit } from "@/lib/rate-limit";
import { prisma } from "@/lib/prisma";
import { headers } from "next/headers";
import { createHmac, timingSafeEqual } from "crypto";

function verifyPolarSignature(body: string, signature: string | null): boolean {
  if (!signature || !process.env.POLAR_WEBHOOK_SECRET) {
    return false;
  }
  const hmac = createHmac("sha256", process.env.POLAR_WEBHOOK_SECRET);
  hmac.update(body);
  const expected = `sha256=${hmac.digest("hex")}`;
  try {
    return timingSafeEqual(
      Buffer.from(signature),
      Buffer.from(expected)
    );
  } catch {
    return false;
  }
}

export async function POST(request: NextRequest) {
  const headersList = await headers();
  const ip = headersList.get("x-forwarded-for") ?? "unknown";

  // Rate limit webhook endpoint (existing pattern)
  const { success } = await checkRateLimit(ip, "webhook");
  if (!success) {
    return NextResponse.json({ error: "Rate limit exceeded" }, { status: 429 });
  }

  // Verify signature BEFORE parsing body
  const rawBody = await request.text();
  const signature = request.headers.get("polar-signature");

  if (!verifyPolarSignature(rawBody, signature)) {
    return NextResponse.json({ error: "Invalid signature" }, { status: 401 });
  }

  const body = JSON.parse(rawBody);

  // ... existing webhook processing logic ...

  return NextResponse.json({ received: true });
}
```

---

## 8. CSP Violation Reporting Endpoint

If using `report-uri /api/csp-report` in the CSP header, create the endpoint:

```typescript
// src/app/api/csp-report/route.ts
import { NextRequest, NextResponse } from "next/server";

export async function POST(request: NextRequest) {
  try {
    const report = await request.json();
    // Log to console in development; send to your monitoring service in production
    if (process.env.NODE_ENV === "development") {
      console.warn("[CSP Violation]", JSON.stringify(report, null, 2));
    } else {
      // Send to your logging service (e.g., from saas-monitoring skill)
      // await logger.warn("csp_violation", report);
    }
  } catch {
    // Ignore malformed reports
  }
  return new NextResponse(null, { status: 204 });
}
```
