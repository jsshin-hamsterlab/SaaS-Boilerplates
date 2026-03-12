# Security FAQ

Common questions and answers for securing this Next.js 16 SaaS boilerplate.

---

**Q1: The boilerplate already has Upstash rate limiting. Why add Arcjet on top?**

The existing `checkRateLimit()` in `src/lib/rate-limit.ts` is a Sliding Window rate limiter keyed by IP address. It is effective at stopping a single source from making too many requests. It does not detect:
- Bot traffic patterns (headless browsers, scripted requests from "human-looking" agents)
- Distributed credential stuffing (many IPs, each making only 1-2 requests)
- Disposable/invalid email addresses at signup

Arcjet's `detectBot()` and `shield()` rules add these capabilities without replacing the Upstash limiter. The two tools serve different threat models. Arcjet is additive — `checkRateLimit()` stays in every Server Action.

---

**Q2: Does adding CSP break Next.js?**

It can, if done incorrectly. Next.js 16 injects inline scripts for hydration (`__NEXT_DATA__`), which a strict `script-src 'self'` policy blocks. Solutions:

1. **Start with `Content-Security-Policy-Report-Only`** — reports violations without blocking. Fix violations before enforcing.
2. **Use nonce-based CSP** — generate a random nonce per request in middleware, add it to the CSP header, and pass it to `<Script nonce={nonce}>`. This allows Next.js inline scripts via the nonce while blocking attacker-injected scripts.
3. **Use `'unsafe-inline'` as a temporary measure** — weaker but non-breaking. Refine later.

Never add CSP in enforce mode on the first deploy without testing in report-only mode first.

---

**Q3: Does Supabase RLS affect Prisma queries?**

No. Prisma uses `DATABASE_URL`, which is the Supabase connection pooler URL authenticated as the `service_role`. The `service_role` bypasses RLS. This is intentional — Server Actions are already protected by `requireAuth()` at the application layer.

RLS applies when using the Supabase client (`createClient()`) directly, as it uses the user's JWT to set `auth.uid()` in the database context. If you add direct database access via Supabase client in Server Components (e.g., for real-time subscriptions), RLS policies will be enforced.

---

**Q4: Are Next.js Server Actions protected against CSRF?**

Yes, by default. Next.js 14+ Server Actions include built-in CSRF protection:
- When invoked from a `<form>`, Next.js validates the `Origin` header matches the app's origin
- When invoked programmatically, the `Content-Type` header check prevents cross-origin form submissions

The `allowedOrigins` field in `next.config.ts` (`serverActions.allowedOrigins`) is an allowlist for Server Action callers. Update this array to include your production domain before deploying.

Additional CSRF tokens are only needed for custom API routes (`/api/...`) that accept state-modifying POST requests without using the Server Action mechanism.

---

**Q5: How do I test that RLS is actually working?**

Use the Supabase SQL Editor to simulate queries with different user contexts:

```sql
-- Test as a specific user (replace with actual UUID)
SET LOCAL role = 'authenticated';
SET LOCAL request.jwt.claims = '{"sub": "user-uuid-here"}';
SELECT * FROM profiles;  -- Should return only the matching row

-- Test as anonymous
SET LOCAL role = 'anon';
SELECT * FROM profiles;  -- Should return empty result
```

Or write a test script using the Supabase JavaScript client with the anon key and verify empty results.

---

**Q6: What's the correct order of security checks in a Server Action?**

Following the established pattern in `src/actions/auth.ts`, the order should be:

```
1. Arcjet protect() — bot/shield check (if Arcjet is installed)
2. checkRateLimit() — Upstash Sliding Window (always present)
3. requireAuth() / getCurrentUserId() — authentication
4. zod schema validation — input shape/type
5. sanitizeText() — HTML/XSS sanitization for string fields
6. Prisma query — database operation
7. revalidatePath() — cache invalidation
```

Arcjet goes first because it can reject obvious bots before the Redis round-trip. Rate limiting comes second to stop heavy traffic. Auth comes third — no point parsing or sanitizing input from unauthenticated users.

---

**Q7: My Polar webhook started returning 401 after adding signature verification. What's wrong?**

Common causes:

1. **Wrong secret format** — Polar webhook secrets start with `whsec_`. Confirm the value in `.env` matches the Polar Dashboard exactly (no trailing spaces or newlines).
2. **Body is being parsed before reading** — If you call `request.json()` before `request.text()`, the body stream is consumed. Always read `rawBody = await request.text()` first, then `JSON.parse(rawBody)`.
3. **Incorrect HMAC algorithm** — Polar uses HMAC-SHA256. Confirm your `createHmac("sha256", secret)` call matches.
4. **Clock skew** — Some webhook systems include a timestamp in the signature and reject requests older than 5 minutes. Check if Polar includes a `polar-timestamp` header and whether your verification logic accounts for it.

To debug, temporarily log the received signature and expected signature:

```typescript
console.log("received:", signature);
console.log("expected:", `sha256=${hmac.digest("hex")}`);
```

---

**Q8: Should I use `sanitize-html` on every Server Action input?**

No — only on fields that will be rendered as HTML or stored in a way that could be rendered as HTML. For this boilerplate:

- `email`, `password` — validated by Supabase Auth; no HTML rendering risk
- `name` (Profile) — rendered in the UI as text, but via React's safe text interpolation (`{user.name}`). React escapes by default. `sanitizeText()` adds defense-in-depth.
- Any future rich text / bio / description field — sanitize with `sanitizeRichText()` if you allow formatting, or `sanitizeText()` for plain text.

Zod handles type validation. `sanitize-html` handles content safety for rendered output. Use both together on fields that will be displayed.

---

**Q9: How do I verify my security headers are correct in production?**

Use these tools:
- [securityheaders.com](https://securityheaders.com) — free, scans any URL, grades headers A-F
- [observatory.mozilla.org](https://observatory.mozilla.org) — Mozilla Observatory, grades security posture
- `curl -I https://yourdomain.com` — raw header inspection

Target grade: A or A+ on both tools after full hardening.

---

**Q10: Does this skill conflict with the `saas-infra` skill?**

No, but they overlap on rate limiting. The `saas-infra` skill covers Upstash Redis setup. This skill assumes the Upstash rate limiter is already in place (baseline) and adds Arcjet on top. If you have not run `saas-infra` yet, the in-memory fallback in `src/lib/rate-limit.ts` still works — Arcjet can be added independently.

---

**Q11: What is the minimum security hardening I should do before launching?**

In priority order:

1. **Webhook signature verification** — protects payment processing. 15 minutes, high impact.
2. **Enable Dependabot** — free, automatic, protects against published CVEs. 5 minutes.
3. **Supabase RLS on `profiles` and `subscriptions`** — prevents data leakage. 20 minutes.
4. **Add `Strict-Transport-Security` header** — ensures HTTPS. 5 minutes.
5. **CSP in report-only mode** — start collecting data now. 15 minutes.

The existing Upstash rate limiting, zod validation, and generic error messages from the boilerplate baseline are already in good shape for launch.

---

**Q12: Can I skip Arcjet and just rely on Upstash rate limiting?**

Yes, especially for early-stage products. The Upstash Sliding Window limiter with the `auth:10/min` preset is meaningful protection against unsophisticated brute force. The tradeoff:

- **Arcjet adds:** bot detection, distributed attack protection, email validation at signup
- **Arcjet costs:** an API call on each protected request, small latency overhead (typically <10ms at the edge), free tier limits

For a product with fewer than 500 DAU, the existing Upstash baseline + webhook signature verification + RLS is a defensible security posture at zero additional cost. Add Arcjet when you have paying customers and want deeper protection against automated abuse.
