# Security Tooling Costs

Cost analysis for security tools relevant to this stack, as of early 2026. Tools are categorized by whether they are free or have paid tiers relevant to a small SaaS.

<!-- NEEDS_MANUAL_REVIEW: Prices are estimates based on 2025-2026 publicly available information. Verify at vendor websites before committing budget. -->

---

## Free Tools (Zero Cost)

### `npm audit`
- **Cost:** Free, included with npm
- **Limits:** Unlimited scans. Uses the npm advisory database (subset of the NVD/CVE database).
- **CI usage:** Free in all CI providers (GitHub Actions, GitLab CI, etc.)
- **Verdict:** Always run this. Zero friction.

### GitHub Dependabot
- **Cost:** Free for all GitHub repositories (public and private)
- **What it does:** Automatically opens PRs when a dependency has a known vulnerability. Covers npm, pip, Go modules, Docker, and more.
- **Setup:** Repository Settings → Security → Dependabot alerts + security updates
- **Limits:** No scan limits. Runs daily by default.
- **Verdict:** Enable this immediately — it's free, automatic, and covers the most common vulnerability disclosure path.

### OWASP ZAP (Zed Attack Proxy)
- **Cost:** Free, open source (Apache 2.0)
- **What it does:** Dynamic Application Security Testing (DAST) — scans running app endpoints for OWASP Top 10 vulnerabilities
- **Hosting:** Self-hosted (local or CI via Docker)
- **CI integration:** `owasp/zap2docker-stable` Docker image
- **Limits:** No limits — runs on your own infrastructure
- **Caveats:** Requires a running app instance to scan. CPU/memory intensive. Not a substitute for dependency scanning.
- **Verdict:** Run in CI on staging environment periodically (weekly or per release). Not needed for every PR.

### Next.js Native Security Headers
- **Cost:** Free — built into `next.config.ts`
- **No package needed** — native `headers()` API
- **Verdict:** Use this before adding any third-party CSP package.

### Supabase RLS
- **Cost:** Free — part of PostgreSQL and included in all Supabase plans
- **No additional cost** — RLS is a PostgreSQL feature, not a Supabase add-on
- **Verdict:** Enable this. Zero cost, significant security benefit.

---

## Freemium Tools

### Snyk

<!-- NEEDS_MANUAL_REVIEW: Snyk pricing changes frequently. Verify at https://snyk.io/plans/ -->

| Plan | Price | Limits |
|------|-------|--------|
| Free (Open Source) | $0 | 200 open-source tests/month; unlimited for public repos on GitHub |
| Team | ~$25/user/month (2025 estimate) | Unlimited tests, PR gates, license scanning |
| Enterprise | Custom | SSO, custom policies, SLA |

**For this project:** The Free tier's 200 tests/month is sufficient for a small team running Snyk in CI on PRs. If you have more than ~5 developers merging daily, you may hit the limit.

**Key free-tier capabilities:**
- `snyk test` — CLI scan for vulnerabilities
- `snyk monitor` — continuous monitoring with alerts
- GitHub integration (limited to public repos on free tier)
- License scanning (limited)

**What requires paid tier:**
- Unlimited private repo scans
- PR blocking (must-pass gates)
- Detailed fix advice and priority scoring
- Container scanning

### Socket

<!-- NEEDS_MANUAL_REVIEW: Verify current pricing at https://socket.dev/pricing -->

| Plan | Price | What It Adds |
|------|-------|--------------|
| Community | $0 | GitHub App for public repos; basic supply chain alerts |
| Pro | ~$10-15/seat/month (estimated 2025) | Private repos, PR blocking, full supply chain analysis |
| Enterprise | Custom | Custom policies, on-prem, audit logs |

**Differentiator:** Socket detects malicious package behavior beyond CVEs — typosquatting, unexpected network calls, obfuscated code, install scripts that exfiltrate data. This is the supply chain attack vector that `npm audit` and Snyk miss.

**For this project:** Community tier (free) is suitable for public repos. For private SaaS repos, Pro tier is ~$10-15/seat/month.

---

## Paid Tools

### Arcjet

<!-- NEEDS_MANUAL_REVIEW: Verify current pricing at https://arcjet.com/pricing -->

| Plan | Price (2025-2026 estimate) | Requests/month |
|------|---------------------------|----------------|
| Hobby | $0 | 10,000 requests/month |
| Pro | ~$29-49/month | 100,000+ requests/month |
| Business | ~$199+/month | Higher volume + SLA |
| Enterprise | Custom | Unlimited + dedicated support |

**Free tier limitations:**
- 10,000 requests/month — suitable for development and early-stage SaaS (< ~300 DAU)
- All features available (shield, detectBot, validateEmail, fixedWindow, tokenBucket)
- No credit card required for Hobby tier

**Pricing note:** Arcjet bills on protected requests, not total app traffic. Only requests that pass through Arcjet rules count against the limit. If you add Arcjet only to auth endpoints (signIn, signUp), a 10k/month limit covers roughly 330 auth attempts/day — sufficient for early-stage products.

**When to upgrade to Pro:** When your auth endpoints exceed ~10k requests/month (roughly 1,000+ DAU with active session management).

**Cost at scale:**
- 1M requests/month: approximately $100-200/month (estimate)
- Compare to Cloudflare WAF (included in Cloudflare Pro at $20/month) but Cloudflare requires full DNS proxy

### Cloudflare WAF

| Plan | Price | WAF Features |
|------|-------|-------------|
| Free | $0 | Basic DDoS protection, no WAF rules |
| Pro | $20/month | WAF managed rules, rate limiting (100k requests/month included) |
| Business | $200/month | Advanced WAF, custom rules, SLA |

**Tradeoff vs. Arcjet:** Cloudflare WAF requires routing all traffic through Cloudflare (DNS proxy). Cannot be tested locally without Cloudflare Tunnel. Arcjet integrates in application code and works in local development. For this Next.js boilerplate, Arcjet is the better fit unless you are already on Cloudflare for CDN/DNS.

### Vercel Secure Compute / Firewall

<!-- NEEDS_MANUAL_REVIEW: Verify at https://vercel.com/docs/security -->

| Plan | Price | Security Features |
|------|-------|------------------|
| Pro | $20/month (base) | DDoS protection, edge rate limiting (limited) |
| Enterprise | Custom | IP allowlisting, Vercel Firewall, custom WAF rules |

**Note:** Vercel Firewall (custom WAF rules, IP blocking) requires Vercel Enterprise. The Pro plan includes basic DDoS mitigation but no code-configurable security rules.

---

## Recommended Cost Structure for Early-Stage SaaS

| Stage | Tools | Monthly Cost |
|-------|-------|-------------|
| Pre-launch / MVP | `npm audit` + Dependabot + Native headers + Supabase RLS | $0 |
| Post-launch (< 500 DAU) | Above + Arcjet Hobby + Socket Community | $0 |
| Growing (500-5k DAU) | Above + Arcjet Pro | $29-49/month |
| Scale (5k+ DAU) | Above + Snyk Team + Cloudflare Pro or Arcjet Business | ~$50-250/month |

**Bottom line:** Full security hardening (CSP, CORS, RLS, signature verification, dependency audit, basic bot protection) can be achieved at $0/month using built-in tools and free tiers. Arcjet adds meaningful bot protection starting free. Paid tiers are justified when you have paying customers whose data you are protecting at scale.
