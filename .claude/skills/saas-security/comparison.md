# Security Tools Comparison

This document compares tools across five security domains relevant to this stack. The baseline Upstash rate limiter (`src/lib/rate-limit.ts`) is the starting point — each tool is evaluated for what it adds beyond that baseline.

---

## Domain 1: CSP and HTTP Security Headers

### Options

| Tool | Type | Integration | Maintained |
|------|------|-------------|-----------|
| Next.js native `headers()` | Built-in | `next.config.ts` | Yes (Next.js core) |
| `next-safe` | npm package | `next.config.ts` wrapper | Moderate (community) |
| `helmet` (Express) | npm package | Custom server only | Yes (Express ecosystem) |
| Vercel Security Headers | Platform | `vercel.json` / dashboard | Yes |

### Criteria

**1. Next.js 16 App Router compatibility**
- Native `headers()` in `next.config.ts`: Full compatibility. Already used in this boilerplate for existing headers. No additional package needed.
- `next-safe`: Works but adds a dependency for what is essentially config generation. Last meaningful release was 2023.
- `helmet`: Requires a custom Express server — incompatible with `next start` and Vercel deployment without significant scaffolding.
- Vercel Security Headers: Platform-only; locks you into Vercel and cannot be tested locally.

**Verdict:** Native `headers()` in `next.config.ts` is the correct choice for this stack. No additional package required.

**2. Nonce-based CSP (required for Next.js Script component)**
- Native: Supported via middleware-generated nonces passed to `<Script nonce={nonce}>`. Requires custom middleware logic.
- `next-safe`: Does not support dynamic nonces — generates static CSP only, which breaks `'unsafe-inline'`-free configs when using `next/script`.
- `helmet`: N/A (Express only).

**Verdict:** Native middleware approach is the only correct path for nonce-based CSP with App Router.

**3. `report-uri` / `report-to` support**
- All tools support static report URIs. Dynamic per-request nonces require native middleware.

---

## Domain 2: Vulnerability Scanning

### Options

| Tool | Type | Free Tier | CI Integration | Supply Chain |
|------|------|-----------|----------------|--------------|
| `npm audit` | Built-in CLI | Unlimited (advisory DB) | Native | No |
| GitHub Dependabot | Platform | Free (public + private repos) | Automatic PRs | Partial |
| Snyk | SaaS + CLI | 200 tests/month (OSS) | GitHub Actions | Partial |
| Socket | SaaS + CLI | Limited free | GitHub App | Yes (deep) |
| OWASP ZAP | DAST tool | Free (open source) | CI plugin | No (runtime) |

### Criteria

**1. Detection scope**
- `npm audit`: Covers known CVEs in the npm advisory database. Fast, zero config. Does not detect typosquatting, malicious code injections, or deprecated packages with no CVE.
- GitHub Dependabot: Automatic PRs when new CVEs are published for your dependencies. Covers npm, pip, Go modules. Does not detect supply chain attacks.
- Snyk: Broader CVE database than npm advisory. Detects license violations, outdated transitive deps. Free tier: 200 open-source scans/month, unlimited for public repos.
- Socket: Scans for malicious package behavior (unexpected network calls, obfuscated code, typosquatting). Best supply-chain coverage. Integrates as GitHub App for PR blocking.
- OWASP ZAP: Dynamic Application Security Testing (DAST) — scans running app endpoints for OWASP Top 10 vulnerabilities. Not a dependency scanner. Useful for API endpoint fuzzing.

**2. Zero-configuration startup**
- `npm audit`: One command, no setup. Run `npm audit --audit-level=high` in CI.
- Dependabot: Enable in GitHub repo settings → Security → Dependabot alerts. No config file needed for npm.
- Snyk: Requires `snyk auth` + `snyk test`. Free CLI available.
- Socket: Requires GitHub App installation or `socket npm` CLI wrapper.
- OWASP ZAP: Requires Docker or local Java install. Heavier setup.

**3. Actionability for this project**
For a SaaS boilerplate with ~50 npm dependencies, the recommended layered approach:
1. `npm audit --audit-level=high` in every CI run (free, immediate)
2. GitHub Dependabot enabled (free, automatic)
3. Snyk CLI for deeper scanning if team has budget (200 free/month is sufficient for small projects)
4. Socket for supply chain if you accept external contributions

---

## Domain 3: Advanced Rate Limiting and Bot Protection

### The Baseline

`src/lib/rate-limit.ts` implements Upstash Redis Sliding Window rate limiting with presets. This **stays in place**. The question is what to add on top.

### Options Beyond the Baseline

| Tool | Bot Detection | Credential Stuffing | DDoS Shield | Next.js Middleware | Pricing Model |
|------|--------------|--------------------|--------------|--------------------|---------------|
| Arcjet | Yes (categories) | Yes (email validation) | Yes (shield) | Native SDK | Free tier + usage |
| Cloudflare WAF | Yes (rules) | Partial (Turnstile) | Yes | Via proxy | Free + pro tiers |
| AWS WAF | Yes (rules) | Partial | Yes | Via ALB | Pay per use |
| Vercel Firewall | Partial | No | Partial | Platform-only | Vercel Pro required |
| Manual IP blocking | No | No | No | Middleware | Free (manual) |

### Criteria

**1. Next.js 16 Middleware native integration**
- Arcjet: Official `@arcjet/next` SDK with `withRule()` composable API. Works in Edge Middleware runtime. Documentation explicitly covers App Router.
- Cloudflare WAF: Operates at the network layer — no code changes, but requires Cloudflare as DNS proxy. Cannot compose with existing `checkRateLimit()` in code.
- Vercel Firewall: Dashboard-only config. No code integration possible. Vercel Pro required (~$20/month as of 2026).

**2. Composability with existing Upstash rate limiter**
- Arcjet: Can be called in middleware before or after `updateSession()`. Returns a decision object — easy to short-circuit and return 429 before hitting Upstash.
- Cloudflare/Vercel: Operate at infrastructure level — cannot be composed with application-layer logic. Risk of double rate limiting with inconsistent behavior.

**3. Bot detection granularity**
- Arcjet: Detects `AUTOMATED` (scripts), `LIKELY_AUTOMATED` (headless browsers), `LIKELY_HUMAN`, `HUMAN` categories. Can allow/deny by category with `detectBot()` rule.
- Cloudflare: Bot score 0-99 with managed rules. Effective but opaque — harder to debug false positives in development.

**4. Credential stuffing protection**
- Arcjet: `validateEmail()` rule checks disposable/free email providers and invalid formats. Can block signup with role-based emails. Layered with existing `auth:10/min` Upstash preset.
- Others: Require additional CAPTCHA solutions (reCAPTCHA, hCaptcha, Turnstile) which add UX friction.

**5. Development experience**
- Arcjet: `ARCJET_ENV=development` disables blocking in local dev. Requests are analyzed but not blocked. Dashboard shows decision logs.
- Cloudflare WAF: Cannot simulate WAF rules locally without Cloudflare Tunnel. Poor local DX.

**Verdict:** Arcjet is the correct additive layer for this Next.js 16 project. It composes with `checkRateLimit()` in middleware without conflict.

---

## Domain 4: Supabase Row Level Security (RLS)

### Options

| Approach | Enforcement Location | Bypassed By Prisma? | Complexity |
|---------|---------------------|---------------------|------------|
| Supabase RLS policies | Database (PostgreSQL) | No (if using Supabase client) | Medium |
| Application-level filtering | Server Action code | Yes (developer error) | Low |
| Prisma middleware (global filter) | ORM layer | Possible (query override) | Medium |
| Combined (RLS + app filter) | Both | Resilient | Higher |

### Criteria

**1. Defense in depth**
Supabase RLS enforces access control at the database level — even if application code has a bug, the policy prevents data leakage. Application-level filtering in Prisma is not sufficient alone because:
- A developer might forget to add `.where({ userId })` to a query
- Prisma does not enforce a global tenant filter by default

**2. Prisma + Supabase RLS interaction**
- When using Prisma with `DATABASE_URL` (the pooled Supabase URL), queries run as the `service_role` — RLS is bypassed.
- To enforce RLS, you must use the Supabase client (which sets `auth.uid()` in the JWT context) OR use `SECURITY DEFINER` functions.
- Recommendation: Keep Prisma for write mutations (trusted service_role) + add RLS on `SELECT` policies for read operations via Supabase client in Server Components.

**3. Policy patterns for this schema**
- `profiles`: Users should only read and update their own row (`auth.uid() = id`)
- `subscriptions`: Users should only read their own subscription (`auth.uid() = user_id`)
- Admin operations: Use `service_role` (bypasses RLS) only in trusted Server Actions after `requireAuth()`

---

## Domain 5: Auth Hardening Patterns

### Options

| Pattern | What It Prevents | Implementation Complexity |
|---------|-----------------|--------------------------|
| PKCE on OAuth | Authorization code interception | Low (Supabase default in v2+) |
| Session invalidation on password change | Session fixation | Low (Supabase `signOut()` all sessions) |
| Generic error messages | User enumeration | Already done in `auth.ts` |
| Account lockout | Brute force | Partially covered by Upstash `auth:10/min` |
| Audit logging | Forensics, anomaly detection | Medium (requires log table) |
| CSRF tokens on forms | Cross-site request forgery | Low-Medium (Next.js SA has built-in protection) |

### Criteria

**1. Next.js Server Actions and CSRF**
Server Actions have built-in CSRF protection in Next.js 14+ via the `Same-Origin` check on the `Content-Type: multipart/form-data` or `application/x-www-form-urlencoded` header. Additional CSRF tokens are only needed for custom API routes that accept state-modifying POST requests without the Server Action mechanism.

**2. PKCE in Supabase**
Supabase Auth v2 enables PKCE by default for OAuth flows. Verify this is active in `supabase/config.toml`: `pkce = true` under `[auth]`. No code change needed if using Supabase Auth v2.

**3. Brute force beyond rate limiting**
The `auth:10/min` Upstash preset limits attempts per IP. This does not stop distributed attacks from many IPs. Arcjet's `shield()` rule adds heuristic protection against distributed credential stuffing. For high-value accounts, consider Supabase Auth's built-in captcha integration (supports hCaptcha and Turnstile).

---

## Summary Recommendation Matrix

| Need | Recommended Tool | Additive to Baseline? | Cost |
|------|-----------------|----------------------|------|
| CSP headers | Native `next.config.ts` | Yes | Free |
| CORS | Native middleware | Yes | Free |
| Bot protection | Arcjet | Yes (layers on Upstash) | Free tier available |
| Dependency CVEs | `npm audit` + Dependabot | Yes | Free |
| Supply chain | Socket | Yes | Limited free tier |
| Multi-tenant isolation | Supabase RLS | Yes | Free (Supabase feature) |
| DAST / endpoint fuzzing | OWASP ZAP | Yes | Free (open source) |
| Auth hardening | Supabase config + Arcjet | Yes | Free |
