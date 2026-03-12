# Security Hardening Setup Guide

Numbered steps for each security area. Complete each section independently — they are additive and do not depend on each other unless noted.

## Prerequisites

```bash
# Create a safety branch before starting
git checkout -b saas-security-hardening

# Verify baseline is working
npm run type-check
npm run dev  # Confirm app starts without errors
```

---

## Step 1: Add Missing HTTP Security Headers (CSP)

**Files modified:** `next.config.ts`
**Time:** 15 minutes
**Risk:** Low — start with `Content-Security-Policy-Report-Only`

1. Open `next.config.ts`.
2. In the `headers()` array, after the existing four headers, add:
   - `Strict-Transport-Security`: `max-age=63072000; includeSubDomains; preload`
   - `Cross-Origin-Opener-Policy`: `same-origin`
   - `Cross-Origin-Resource-Policy`: `same-origin`
   - `Content-Security-Policy-Report-Only` with your domains (see `examples.md` § 1)
3. Set `NEXT_PUBLIC_SUPABASE_URL` in `.env` if not already set — needed for the `connect-src` directive.
4. Verify:
   ```bash
   npm run type-check
   npm run dev
   curl -I http://localhost:3000 | grep -i "content-security"
   ```
5. Check browser DevTools Console for CSP violation reports for 24-48 hours before enforcing.
6. When no violations appear, change `Content-Security-Policy-Report-Only` to `Content-Security-Policy`.

### Provider branch: Vercel deployment

Add the following to `vercel.json` as well (Vercel caches `next.config.ts` headers differently):

```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "Strict-Transport-Security", "value": "max-age=63072000; includeSubDomains; preload" }
      ]
    }
  ]
}
```

---

## Step 2: Configure CORS for API Routes

**Files modified:** `src/lib/cors.ts` (new), `src/app/api/webhooks/polar/route.ts`
**Time:** 20 minutes
**Risk:** Low

1. Create `src/lib/cors.ts` with the `corsHeaders()` and `handleCorsPreflightRequest()` functions (see `examples.md` § 2).
2. Update `src/app/api/webhooks/polar/route.ts` to use the CORS helpers.
3. Add your production domain to `ALLOWED_ORIGINS` in `src/lib/cors.ts`, or read it from `process.env.NEXT_PUBLIC_SITE_URL`.
4. Verify:
   ```bash
   npm run type-check
   # Test CORS preflight
   curl -X OPTIONS http://localhost:3000/api/webhooks/polar \
     -H "Origin: https://api.polar.sh" \
     -I
   # Should return Access-Control-Allow-Origin: https://api.polar.sh
   ```

---

## Step 3: Enable Supabase Row Level Security (RLS)

**Files modified:** Supabase SQL (not tracked in code)
**Time:** 20 minutes
**Risk:** Medium — test RLS policies with both authenticated and unauthenticated clients before deploying

1. Open Supabase Dashboard → SQL Editor (or use `npx supabase db diff`).
2. Run the RLS policies from `examples.md` § 5.
3. Test with the Supabase Table Editor: switch to an authenticated user context and verify you can only see your own rows.
4. Test with the anon key: confirm no rows are returned without auth.

### For local development (Supabase CLI)

Add RLS policies to `supabase/seed.sql` or a new migration:

```bash
# Create a new migration
npx supabase migration new add_rls_policies

# Add the RLS SQL from examples.md to the migration file
# Then apply:
npx supabase db reset
```

### Important: Prisma uses service_role

Prisma queries via `DATABASE_URL` (the pooled URL) run as `service_role` and **bypass RLS**. This is intentional for Server Actions — they authenticate via `requireAuth()` first, then query Prisma. Do not change `DATABASE_URL` to the anon key.

---

## Step 4: Add Webhook Signature Verification

**Files modified:** `src/app/api/webhooks/polar/route.ts`
**Time:** 15 minutes
**Risk:** Low — but test with a real Polar webhook before deploying

1. In the Polar Dashboard, go to Webhooks → your endpoint → copy the webhook secret.
2. Add to `.env`:
   ```
   POLAR_WEBHOOK_SECRET=whsec_...
   ```
3. Add to `.env.sample`:
   ```
   POLAR_WEBHOOK_SECRET=   # From Polar Dashboard → Webhooks
   ```
4. Update `src/app/api/webhooks/polar/route.ts` to verify the signature before processing (see `examples.md` § 7).
5. Test by sending a test webhook from the Polar Dashboard.

---

## Step 5: Add Arcjet Bot Protection (Optional — Additive to Upstash)

**IMPORTANT:** Arcjet layers **on top of** the existing `checkRateLimit()` in `src/lib/rate-limit.ts`. Do not remove or replace `checkRateLimit()` calls.

**Files modified:** `src/lib/arcjet.ts` (new), `src/actions/auth.ts`
**Time:** 30 minutes
**Risk:** Medium — use `DRY_RUN` mode first

1. Install Arcjet:
   ```bash
   npm install @arcjet/next
   ```
2. Sign up at [arcjet.com](https://arcjet.com) and create a site.
3. Add to `.env`:
   ```
   ARCJET_KEY=ajkey_...
   ```
4. Create `src/lib/arcjet.ts` (see `examples.md` § 3).
5. Update `src/actions/auth.ts` to call `authAj.protect()` before `checkRateLimit()`.
6. Set `mode: "DRY_RUN"` initially — Arcjet logs decisions without blocking.
7. Review the Arcjet dashboard for false positives over 24-48 hours.
8. Switch to `mode: "LIVE"` when comfortable.

### Arcjet in Next.js Middleware (optional — for edge protection)

```typescript
// src/middleware.ts — add Arcjet at the top
import arcjet, { shield } from "@arcjet/next";
import { createMiddlewareClient } from "@arcjet/next";

const aj = arcjet({
  key: process.env.ARCJET_KEY!,
  rules: [shield({ mode: "DRY_RUN" })],
});

export async function middleware(request: NextRequest) {
  // Arcjet shield check first
  const decision = await aj.protect(request);
  if (decision.isDenied()) {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }

  // ... rest of existing middleware logic unchanged
}
```

---

## Step 6: Configure Dependency Audit in CI

**Files modified:** `.github/workflows/security.yml` (new)
**Time:** 10 minutes
**Risk:** None — read-only audit

1. Create `.github/workflows/security.yml` (see `examples.md` § 4).
2. Enable GitHub Dependabot: go to repo Settings → Security → Enable Dependabot alerts and security updates.
3. Run locally to confirm:
   ```bash
   npm audit --audit-level=high
   ```
4. (Optional) Install Snyk for deeper scanning:
   ```bash
   npm install -g snyk
   snyk auth
   snyk test --severity-threshold=high
   ```

---

## Step 7: Input Sanitization for HTML Fields

**Files modified:** `src/lib/sanitize.ts` (new), relevant Server Action files
**Time:** 15 minutes
**Risk:** Low

1. Install `sanitize-html`:
   ```bash
   npm install sanitize-html
   npm install -D @types/sanitize-html
   ```
2. Create `src/lib/sanitize.ts` (see `examples.md` § 6).
3. Add `sanitizeText()` calls in Server Actions for string fields that render in the UI (especially `name`, `bio`, or any user-controlled display fields).
4. Verify:
   ```bash
   npm run type-check
   ```

---

## Step 8: Verify Full Security Posture

```bash
# Type-check passes
npm run type-check

# Build succeeds
npm run build

# Security headers present
npm run dev &
curl -I http://localhost:3000

# Check for high-severity vulnerabilities
npm audit --audit-level=high

# Run OWASP ZAP quick scan (requires Docker)
docker run -t owasp/zap2docker-stable zap-baseline.py \
  -t http://host.docker.internal:3000 \
  -I  # Don't fail on warnings
```

Expected header output after full hardening:

```
x-frame-options: DENY
x-content-type-options: nosniff
referrer-policy: strict-origin-when-cross-origin
permissions-policy: camera=(), microphone=(), geolocation=()
strict-transport-security: max-age=63072000; includeSubDomains; preload
cross-origin-opener-policy: same-origin
cross-origin-resource-policy: same-origin
content-security-policy: default-src 'self'; ...
```
