# Monitoring Pricing Comparison

All pricing as of early 2026. Verify current rates on vendor pricing pages before committing.

---

## Free Tier Comparison

| Platform | Errors/mo | Sessions/mo | Logs/mo | Retention | Seats |
|----------|-----------|-------------|---------|-----------|-------|
| **Sentry** | 5,000 | 50 replays | 5GB logs | 14 days | 1 |
| **Datadog** | No meaningful free error allowance | No free RUM allowance | Limited infra free tier / trials | 1 day infra metrics | N/A |
| **Axiom** | No issue grouping | N/A | Personal: 500GB loading | 30 days | Unlimited |
| **BetterStack** | 100,000 exceptions | 5,000 replays | 3GB logs + 30GB metrics | 3 days logs | Unlimited |
| **Highlight.io** | ⚠️ Deprecated Feb 2026 — migrated to LaunchDarkly Observability (early access) | — | — | — | — |

**Best free tier for errors:** BetterStack (100K exceptions/mo)
**Best free tier for logs:** Axiom Personal (500GB/mo loading) or Highlight (1M logs for app-centric use)
**Best free tier for session replay:** BetterStack (5K replays)

---

## Cost by Error Volume

### 10,000 errors/month

| Platform | Monthly Cost | Plan | Notes |
|----------|-------------|------|-------|
| **Sentry** | $26 | Team | 50K errors included; PAYG beyond |
| **Datadog** | $25 + APM/RUM | Error Tracking + APM | Error Tracking is billed separately from APM/RUM |
| **Axiom** | $0 | Free | No error tracking — pair with Sentry |
| **BetterStack** | $0 | Free | 100K exceptions free tier covers this |
| **Highlight.io** | ⚠️ Deprecated Feb 2026 | — | Now LaunchDarkly Observability (early access) |

**Cheapest at 10K errors:** BetterStack (free). Sentry Team ($26) for error grouping quality.

---

### 100,000 errors/month

| Platform | Monthly Cost | Plan | Notes |
|----------|-------------|------|-------|
| **Sentry** | ~$26–$80 | Team or Business | Team covers 50K; Business covers 200K |
| **Datadog** | $25 + APM/RUM | Error Tracking + APM | First 50K errors is a separate SKU |
| **Axiom** | $0 | Free | No error tracking |
| **BetterStack** | $0 | Free | 100K exceptions included free |
| **Highlight.io** | ⚠️ Deprecated Feb 2026 | — | Now LaunchDarkly Observability (early access) |

**Cheapest at 100K errors:** BetterStack (free tier exactly covers 100K).

---

### 1,000,000 errors/month

| Platform | Monthly Cost | Plan | Notes |
|----------|-------------|------|-------|
| **Sentry** | High | Business + PAYG | Great tooling, but it becomes expensive at sustained 7-figure error volume |
| **Sentry (reserved)** | Lower than on-demand | Business + reserved | Reserved capacity usually saves ~20% |
| **Datadog** | High | Enterprise | Per-host + error tracking + log/RUM costs stack quickly |
| **Axiom** | $0 | Free/Cloud | No error tracking |
| **BetterStack** | ~$67 | PAYG | $0.000075 × 900K overages = $67.50 |
| **Highlight.io** | ⚠️ Deprecated Feb 2026 | — | Now LaunchDarkly Observability (early access) |

**Cheapest at 1M errors:** BetterStack (~$68/mo). Sentry is most expensive at this volume but offers the best error analysis tooling.

---

## Cost by Log Volume

### 10GB logs/month

| Platform | Monthly Cost | Notes |
|----------|-------------|-------|
| **Sentry** | Included | Good for application logs, but still lighter than Axiom or Datadog for infra-wide pipelines |
| **Datadog** | ~$2-3/mo + platform costs | $0.10/GB ingest plus indexed/flex log charges |
| **Axiom** | $0 | Personal tier easily covers 10GB/month |
| **BetterStack** | ~$25/mo | Starter bundle (~50GB) is the practical entry point once you exceed free logs |
| **Highlight.io** | ⚠️ Deprecated Feb 2026 | — |

---

### 100GB logs/month

| Platform | Monthly Cost | Notes |
|----------|-------------|-------|
| **Datadog** | ~$10-20/mo + indexing | Ingest is cheap; indexing/retention usually dominates |
| **Axiom** | $0 | Still within Personal allowance |
| **BetterStack Starter** | ~$25/mo | 50GB starter bundle; plan for larger bundle at 100GB |
| **BetterStack (larger)** | Contact BetterStack | For 100GB+, check current Micro/Mega bundle rates |
| **Highlight.io** | ⚠️ Deprecated Feb 2026 | — |

---

### 1,000GB (1TB) logs/month

| Platform | Monthly Cost | Notes |
|----------|-------------|-------|
| **Datadog** | ~$100-250+/mo | Log ingest + indexing + retention; actual cost depends heavily on indexing strategy |
| **Axiom** | $25 + usage | 1TB/month still tends to be the cheapest managed option in this group |
| **BetterStack** | Contact BetterStack | Larger bundles at 1TB scale; check current rates at betterstack.com/pricing |
| **Highlight.io** | ⚠️ Deprecated Feb 2026 | — |

**Cheapest for high log volume:** Axiom by significant margin.

---

## Full-Stack Combinations (Recommended)

### Solo Founder ($0/mo)

| Tool | Purpose | Cost |
|------|---------|------|
| BetterStack Free | Errors (100K/mo) + uptime (10 monitors) + 3GB logs | $0 |
| Axiom Personal | Log analytics + traces (500GB loading) | $0 |
| **Total** | | **$0/mo** |

### Early Startup (~$51/mo)

| Tool | Purpose | Cost |
|------|---------|------|
| Sentry Team | Error tracking, grouping, source maps | $26/mo |
| Axiom Cloud | Log analytics + OpenTelemetry traces | $25/mo |
| **Total** | | **$51/mo** |

### Growth Stage (~$130/mo)

| Tool | Purpose | Cost |
|------|---------|------|
| Sentry Business | Error tracking, session replay, 90-day history | $80/mo |
| Axiom Cloud | Log analytics + traces | $25/mo |
| BetterStack | Uptime monitoring + telemetry (Starter ~50GB) | ~$25/mo |
| **Total** | | **~$130/mo** |

### Session-Focused (~$51/mo+)

> ⚠️ Highlight.io is deprecated (Feb 2026). For session replay + errors, use Sentry (includes session replay from Team plan) or LaunchDarkly Observability (early access).

| Tool | Purpose | Cost |
|------|---------|------|
| Sentry Team | Error tracking + session replay (500 replays/mo) | $26/mo |
| Axiom Cloud | Log analytics | $25/mo |
| **Total** | | **$51/mo** |

### Enterprise (Datadog-centered)

| Tool | Purpose | Cost |
|------|---------|------|
| Datadog APM | Full APM, infrastructure, logs | $31+/host/mo |
| Sentry (self-hosted) | Dev-friendly error UI | Server/infra cost only |
| **Total** | | $31+/host/mo + infra |

---

## Volume Discount Notes

- **Sentry:** Reserve events upfront for 20% discount over PAYG rates
- **Axiom:** Cloud includes a large free allowance before usage pricing starts; pre-purchased credits discount heavy usage
- **Datadog:** Enterprise agreements include significant discounts (negotiate annually)
- **BetterStack:** Annual billing saves ~17% across all bundles
- **Highlight.io:** PAYG is the main paid plan; enterprise pricing is negotiated

---

## Hidden Cost Factors

| Factor | Sentry | Datadog | Axiom | BetterStack | Highlight |
|--------|--------|---------|-------|-------------|-----------|
| Source map storage | Included | N/A | N/A | N/A | Included |
| Alert rules | Unlimited (Team+) | Per alert type | Basic | Basic | Basic |
| Data retention | 90 days (Business) | 15 days (standard APM) | 30 days (free) | 30 days logs (bundles) | ⚠️ Deprecated Feb 2026 |
| Seats | 1 (free), unlimited (Team+) | Per product | Unlimited | Unlimited | — |
| SSO/SAML | Business+ | Enterprise | +$100/mo | N/A | — |
| Self-hosting | Free | Not available | Not available | Not available | OSS only (archived) |
