# Security Overview — Next.js 16 SaaS Boilerplate

## What This Skill Covers

This skill hardens security **beyond the existing baseline**. Understanding what is already in place is essential before adding more layers.

## Existing Security Baseline (Already Implemented)

The boilerplate ships with the following security controls out of the box:

| Control | Location | Details |
|---------|----------|---------|
| Rate limiting | `src/lib/rate-limit.ts` | Upstash Sliding Window: auth 10/min, default 60/min, api 30/min, subscription 3/min, webhook 60/min. Falls back to in-memory limiter when Upstash is not configured. |
| Session management | `src/lib/supabase/middleware.ts` | Supabase SSR session refresh on every request |
| Route protection | `src/middleware.ts` | Unauthenticated users redirected from protected routes |
| X-Frame-Options | `next.config.ts` | Set to `DENY` — prevents clickjacking |
| X-Content-Type-Options | `next.config.ts` | Set to `nosniff` — prevents MIME sniffing |
| Referrer-Policy | `next.config.ts` | `strict-origin-when-cross-origin` |
| Permissions-Policy | `next.config.ts` | Camera, microphone, geolocation disabled |
| Input validation | `src/actions/*.ts` | Zod schemas on all Server Action inputs |
| Auth error normalization | `src/actions/auth.ts` | Generic error messages prevent user enumeration |
| Server Action origin restriction | `next.config.ts` | `allowedOrigins: ["localhost:3000"]` (extend for production) |

## Security Gaps This Skill Addresses

### 1. Content Security Policy (CSP)
**Risk:** Without CSP, XSS attacks can execute arbitrary JavaScript in users' browsers.
**What to add:** `Content-Security-Policy` header in `next.config.ts` with nonce-based script allowlisting or strict-dynamic.

### 2. Bot Protection and DDoS Mitigation
**Risk:** The Upstash limiter stops excessive requests per IP, but does not detect bot patterns, credential stuffing, or distributed attacks across many IPs.
**What to add:** Arcjet layered on top of `checkRateLimit()` — bot detection, shield protection, email validation at the edge.

### 3. CORS for API Routes
**Risk:** API routes under `/api/` may accept cross-origin requests from any domain.
**What to add:** Explicit CORS headers on `/api/webhooks/polar` and any future public API routes.

### 4. Supabase Row Level Security (RLS)
**Risk:** If Prisma queries run without user context filtering, a misconfigured query could expose other users' data.
**What to add:** RLS policies on `profiles` and `subscriptions` tables ensuring users can only read/write their own rows.

### 5. Dependency Vulnerability Scanning
**Risk:** `npm audit` only catches CVEs in the npm advisory database. Supply chain attacks (typosquatting, dependency confusion) are not caught.
**What to add:** Automated `npm audit` in CI, optional Snyk or Socket for deeper scanning.

### 6. Auth Hardening
**Risk:** Session fixation, missing PKCE on OAuth, lack of account lockout after failed attempts (mitigated but not eliminated by rate limiting).
**What to add:** Explicit PKCE verification, session invalidation on password change, audit logging for auth events.

### 7. Input Sanitization Beyond Zod
**Risk:** Zod validates shape and type but does not sanitize HTML/script content. Stored XSS is possible if user input is rendered as HTML.
**What to add:** DOMPurify (client) or `sanitize-html` (server) for any field that may render HTML.

### 8. Webhook Signature Verification
**Risk:** The Polar webhook endpoint accepts any POST request unless the signature is verified.
**What to add:** Verify `polar-signature` header on every webhook call before processing.

## Security Landscape for Next.js 16 SaaS

### OWASP Top 10 (2021, still current as of 2025-2026) — Applicability Map

| OWASP Risk | Relevance to This Stack | Covered By |
|-----------|------------------------|-----------|
| A01: Broken Access Control | High — multi-tenant data in Postgres | Supabase RLS + `requireAuth()` |
| A02: Cryptographic Failures | Medium — passwords managed by Supabase Auth | Supabase (bcrypt, TLS) |
| A03: Injection | Medium — Prisma ORM prevents SQL injection | Prisma parameterized queries; add sanitization for HTML fields |
| A04: Insecure Design | Medium — rate limiting exists but bot protection is missing | Arcjet layering |
| A05: Security Misconfiguration | High — missing CSP, weak CORS | This skill: CSP + CORS |
| A06: Vulnerable Components | Medium — npm dependencies | `npm audit` + Snyk/Socket in CI |
| A07: Auth & Session Management | Medium — Supabase handles most; PKCE and lockout need review | Auth hardening steps |
| A08: Software and Data Integrity | Medium — Polar webhook needs signature verification | Webhook verification pattern |
| A09: Logging & Monitoring | Low-Medium — covered by saas-monitoring skill | Out of scope here |
| A10: Server-Side Request Forgery | Low — no dynamic URL fetching in this stack | N/A |

## Decision Flowchart

```
Start: What security concern are you addressing?
│
├─► "Users might inject scripts into my app"
│     → Add CSP headers (see examples.md § CSP)
│
├─► "My API is getting hammered by bots / credential stuffing"
│     → Add Arcjet on top of existing Upstash limiter (see examples.md § Arcjet)
│     NOTE: Do NOT remove checkRateLimit() — Arcjet is additive
│
├─► "Cross-origin requests hitting my API routes"
│     → Add CORS middleware (see examples.md § CORS)
│
├─► "Users might read each other's data via direct DB access"
│     → Enable Supabase RLS (see examples.md § RLS)
│
├─► "Worried about vulnerable npm packages"
│     → Run npm audit + set up CI scanning (see setup-guide.md § audit)
│
├─► "OAuth callback might be hijacked"
│     → Verify PKCE is enabled in Supabase dashboard + add state parameter check
│
├─► "Polar webhook might be spoofed"
│     → Add signature verification (see examples.md § Webhook)
│
└─► "All of the above — full hardening"
      → Follow setup-guide.md in order (CSP → CORS → RLS → Arcjet → Audit)
```

## What This Skill Does NOT Cover

- **Error tracking / observability** — see the `saas-monitoring` skill
- **CI/CD pipeline setup** — see the `saas-ci-cd` skill
- **Team/RBAC access control** — see the `saas-team` skill
- **Infrastructure-level security** (VPC, firewall, WAF at the CDN layer) — see the `saas-infra` skill
- **Replacing the existing Upstash rate limiter** — `checkRateLimit()` stays; Arcjet layers on top

## Security Header Checklist

After full hardening, `curl -I https://yourdomain.com` should include:

```
content-security-policy: default-src 'self'; script-src 'self' 'nonce-{random}'; ...
x-frame-options: DENY
x-content-type-options: nosniff
referrer-policy: strict-origin-when-cross-origin
permissions-policy: camera=(), microphone=(), geolocation=()
strict-transport-security: max-age=63072000; includeSubDomains; preload
cross-origin-opener-policy: same-origin
cross-origin-resource-policy: same-origin
```

Items in bold that are NOT yet in `next.config.ts` (as of baseline): `Content-Security-Policy`, `Strict-Transport-Security`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy`.
