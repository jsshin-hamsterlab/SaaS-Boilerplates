# Security Migration Guide

Migration paths for moving between security configurations without breaking existing functionality.

---

## Migration 1: From No CSP to Enforcing CSP

This is the most common migration and requires a phased approach to avoid breaking the app.

### Phase 1: Report-Only Mode (Day 1)

Add `Content-Security-Policy-Report-Only` to `next.config.ts` instead of `Content-Security-Policy`. All violations are reported (to DevTools console and optionally a report endpoint) but nothing is blocked.

```typescript
// next.config.ts — Phase 1
{
  key: "Content-Security-Policy-Report-Only",
  value: "default-src 'self'; script-src 'self' 'unsafe-inline'; report-uri /api/csp-report",
}
```

### Phase 2: Tighten the Policy (Day 2-7)

Review CSP violation reports in the browser console and `/api/csp-report` logs. Common violations in this stack:
- `script-src`: Next.js injects inline scripts for hydration → requires nonce or `'unsafe-inline'`
- `connect-src`: Supabase WebSocket connections → add `wss://*.supabase.co`
- `img-src`: User avatars from external URLs → add `https:` or specific domains

Update the policy to include all legitimate sources while removing violations.

### Phase 3: Switch to Enforcement (Day 7+)

When no more violations appear for 24+ hours:

```typescript
// next.config.ts — Phase 3: change the key
{
  key: "Content-Security-Policy",  // Was "Content-Security-Policy-Report-Only"
  value: "...",
}
```

Keep both headers during transition for 48 hours:

```typescript
// Optional: keep report-only active alongside enforcement for 48 hours
{ key: "Content-Security-Policy", value: "..." },
{ key: "Content-Security-Policy-Report-Only", value: "..." },
```

---

## Migration 2: From `helmet` (Express) to Next.js Native Headers

If you previously used a custom Express server with `helmet`, migrate security headers to `next.config.ts`.

### Map `helmet` options to `next.config.ts` headers

| helmet option | Next.js header key | Recommended value |
|--------------|-------------------|------------------|
| `frameguard({ action: 'deny' })` | `X-Frame-Options` | `DENY` (already set) |
| `noSniff()` | `X-Content-Type-Options` | `nosniff` (already set) |
| `referrerPolicy()` | `Referrer-Policy` | `strict-origin-when-cross-origin` (already set) |
| `hsts()` | `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` |
| `contentSecurityPolicy()` | `Content-Security-Policy` | (custom — see Phase 1-3 above) |
| `crossOriginOpenerPolicy()` | `Cross-Origin-Opener-Policy` | `same-origin` |
| `crossOriginResourcePolicy()` | `Cross-Origin-Resource-Policy` | `same-origin` |

### Steps

1. Remove the custom Express server and `helmet` package:
   ```bash
   npm uninstall helmet
   # Remove server.js or server.ts if it only exists for helmet
   ```
2. Add all equivalent headers to `next.config.ts` `headers()` array.
3. Run `npm run build` — confirm no TypeScript errors.
4. Deploy and verify with `curl -I https://yourdomain.com`.

---

## Migration 3: Tightening CORS from Permissive to Restrictive

If API routes previously accepted requests from any origin (`Access-Control-Allow-Origin: *`):

### Step 1: Audit existing CORS usage

```bash
# Find any existing CORS headers in the codebase
grep -r "Access-Control" src/
grep -r "cors" src/ --include="*.ts"
```

### Step 2: Identify legitimate cross-origin callers

For this boilerplate:
- `/api/webhooks/polar`: Only called by Polar servers (`api.polar.sh`)
- `/api/health`: Can remain public (`*`) — no sensitive data
- Future API routes: Only your own frontend domain

### Step 3: Apply allowlist

```typescript
// Before: permissive
headers.set("Access-Control-Allow-Origin", "*");

// After: restrictive allowlist
import { corsHeaders } from "@/lib/cors";
const origin = request.headers.get("origin");
Object.entries(corsHeaders(origin)).forEach(([key, value]) => {
  response.headers.set(key, value);
});
```

### Step 4: Test with actual clients

```bash
# Test that Polar origin is allowed
curl -X OPTIONS http://localhost:3000/api/webhooks/polar \
  -H "Origin: https://api.polar.sh" -I

# Test that unknown origin is blocked
curl -X OPTIONS http://localhost:3000/api/webhooks/polar \
  -H "Origin: https://evil.com" -I
# Access-Control-Allow-Origin should be empty or "null"
```

---

## Migration 4: Adding Arcjet Without Removing Upstash

The existing `checkRateLimit()` in `src/lib/rate-limit.ts` must stay. Arcjet is additive.

### Order of operations in Server Actions

```
Request → Arcjet (bot/shield check) → checkRateLimit() (Upstash) → requireAuth() → zod → Prisma
```

Arcjet runs first because:
1. Bot detection can short-circuit before hitting Redis
2. Shield decisions are cheaper than Redis round-trips for obvious bots

### Steps

1. Install and configure Arcjet in `DRY_RUN` mode (see `setup-guide.md` § 5).
2. Add `authAj.protect()` calls BEFORE `checkRateLimit()` in auth Server Actions only.
3. Verify `checkRateLimit()` calls are still present in every Server Action.
4. Confirm with `grep -r "checkRateLimit" src/actions/` that all existing calls remain.
5. Switch to `LIVE` mode after validation period.

---

## Migration 5: Enabling Supabase RLS After Launch

If the database already has data and RLS was previously disabled, enabling it can break queries that don't pass user context.

### Safe rollout

1. **Enable RLS in `RESTRICT` mode (deny all by default)**:
   ```sql
   ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
   -- At this point, ALL reads return empty unless a policy allows them
   ```

2. **Test immediately** — confirm the app still works (Server Actions using Prisma with `service_role` are unaffected; Supabase client queries need policies).

3. **Add SELECT policies one table at a time**:
   ```sql
   CREATE POLICY "profiles_select_own" ON profiles
     FOR SELECT USING (auth.uid() = id);
   ```

4. **Verify in staging** before applying to production.

5. **Add UPDATE, INSERT, DELETE policies as needed** — the webhook uses `service_role` so Polar-triggered subscription mutations bypass RLS automatically.

### Rollback if something breaks

```sql
-- Disable RLS temporarily if urgent
ALTER TABLE profiles DISABLE ROW LEVEL SECURITY;
ALTER TABLE subscriptions DISABLE ROW LEVEL SECURITY;

-- Then investigate which queries lack user context
```

---

## Migration 6: From `npm audit` Only to Snyk CLI

1. Keep `npm audit --audit-level=high` in CI — do not remove it.
2. Add Snyk as an additional check:
   ```bash
   npm install -g snyk
   snyk auth  # Authenticate with Snyk account
   ```
3. Add `snyk test --severity-threshold=high` as a separate CI step (after `npm audit`).
4. If Snyk and `npm audit` report the same vulnerability, fix it once — both tools read from different advisory databases but report the same CVE.
5. Snyk can auto-create PRs for fixes — enable this in the Snyk dashboard if desired.
