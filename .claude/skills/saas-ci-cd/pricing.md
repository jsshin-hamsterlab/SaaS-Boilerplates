# CI/CD — Platform Pricing Comparison

> Last updated: March 2026. All prices in USD unless noted. Always re-check the official pricing page before committing to a provider.

## Summary Table

| Platform | Free Tier | Entry Paid | Mid Tier | Enterprise |
|----------|-----------|-----------|---------|-----------|
| **Vercel** | Hobby (personal / non-commercial) | Pro: from $20/member/mo | Pro + usage | Custom |
| **GitHub Actions** | Public repos free; private repos get 2,000 included min/mo on Free | Team: $4/user/mo | Enterprise Cloud: $21/user/mo | Custom |
| **Docker (VPS)** | Docker itself: free | VPS: ~$6/mo | ~$12-20/mo | Self-managed |
| **Coolify** | Self-hosted free forever | Cloud base plan: $5/mo | $5/mo + $3/additional server + VPS | Custom |
| **Railway** | Trial plus Free plan with $1/mo credit | Hobby: minimum $5/mo | Pro: minimum $20/mo | Custom |

---

## Vercel

### Plans

| Plan | Cost | Key Notes |
|------|------|-----------|
| Hobby | Free | Personal / non-commercial, single member |
| Pro | From $20/member/month | Includes $20 usage credit and higher platform limits |
| Enterprise | Custom | Security, compliance, enterprise controls |

### Included Resource Snapshot

Current public limits and pricing docs show Hobby includes resource buckets such as:

| Resource | Included on Hobby |
|----------|-------------------|
| Fast Data Transfer | 100 GB / month |
| Active CPU | 4 hours / month |
| Function duration | 360 GB-hours / month |
| Function invocations | 1M / month |
| Build minutes | 6,000 / month |

### When Vercel Gets Expensive

Vercel spend typically grows when you combine:

- High bandwidth
- Many image transformations
- Server-heavy rendering patterns
- Large teams with multiple paid seats

### Cost Optimization Tips

1. Prefer cached or static output for public pages where possible.
2. Avoid unnecessary server-side data fetching on hot paths.
3. Track Fast Data Transfer and Active CPU monthly.
4. Keep preview and staging environments from generating production-scale load accidentally.

---

## GitHub Actions

### Plans

| Plan | Included private-repo minutes | Artifact storage | Cost |
|------|-------------------------------|------------------|------|
| Free | 2,000 | 500 MB | $0 |
| Team | 3,000 | 2 GB | $4/user/mo |
| Enterprise Cloud | 50,000 | 50 GB | $21/user/mo |
| Public repos | Unlimited standard usage | N/A | Free |

### Billing Notes

| Runner type | Minute multiplier |
|------------|-------------------|
| Linux | 1x |
| Windows | 2x |
| macOS | 10x |

Other important notes:

- Self-hosted runners are still documented as free to use.
- Larger runners and premium runner types are billed separately.
- GitHub announced a March 2026 cloud-platform charge affecting Actions billing, but current billing docs still describe self-hosted usage as free. Treat older "self-hosted fee is already active" statements as stale or conflicted.

### Typical Monthly Costs

**Solo developer (Free plan, 10 PRs/week)**:
```
10 PRs × 4 runs/PR × 5 Linux min/run = 800 Linux min/month
2,000 included minutes → $0 in usage overage
```

**Small team (Team plan, 5 devs, 20 PRs/week)**:
```
20 PRs × 4 runs × 5 Linux min = 1,600 Linux min/month
3,000 included minutes → $0 in usage overage
Team seats: 5 × $4 = $20/mo
```

### Cost Optimization Tips

1. Use `concurrency.cancel-in-progress: true`.
2. Cache package installs and build artifacts where appropriate.
3. Skip CI for docs-only changes with `paths` filters.
4. Use Linux runners unless you truly need Windows or macOS.

---

## Docker (VPS Infrastructure)

Docker itself is free. You pay for the machine and registry footprint.

### VPS Provider Comparison

| Provider | Plan | vCPU | RAM | Storage | Price/mo |
|----------|------|------|-----|---------|---------|
| Hetzner | CX22 | 2 | 4 GB | 40 GB | ~$5.50 |
| Hetzner | CX32 | 4 | 8 GB | 80 GB | ~$11 |
| DigitalOcean | Basic | 1 | 1 GB | 25 GB | $6 |
| DigitalOcean | Basic | 2 | 2 GB | 60 GB | $18 |
| AWS ECS Fargate | Small task | — | — | — | ~$10-15 |

### Full Stack: This Boilerplate on a Small VPS

```
VPS (Hetzner CX22):    ~$5.50/mo
GHCR:                  $0.00/mo
Supabase:              external
Upstash Redis:         external
────────────────────────────────
Total hosting floor:   ~$5.50/mo
```

### Best Cost Profile

Docker is often the cheapest path once you already know how to operate a VPS.

---

## Coolify

### Pricing Model

| Option | Cost | What You Get |
|--------|------|-------------|
| Self-hosted Coolify | Free forever | Full feature set on your own infrastructure |
| Coolify Cloud | $5/mo base | Includes 2 connected servers |
| Additional connected server | +$3/server/mo | Added on top of the base plan |

**Important**: Coolify Cloud manages the control plane. You still bring and pay for the servers that run your apps.

### Example Monthly Cost

```
Hetzner CX22 VPS:      ~$5.50/mo
Coolify Cloud base:    $5.00/mo
────────────────────────────────
Total:                 ~$10.50/mo
```

If you self-host the control plane too, the software cost drops to $0 and only your VPS bill remains.

---

## Railway

### Plans

| Plan | Subscription | Usage Credit | Notes |
|------|-------------|-------------|-------|
| Trial | $0 | $5 one-time (30-day expiry) | No card required |
| Free | $0 | $1/mo after trial | Tiny projects and sandboxes |
| Hobby | Minimum $5/mo | $5/mo toward usage | Single developer workspace |
| Pro | Minimum $20/mo | $20/mo toward usage | Unlimited workspace seats |
| Enterprise | Custom | Custom | Compliance, SLAs, enterprise support |

### How Billing Works

Railway's paid plans convert the monthly minimum payment into usage credit.

```
Free plan after trial:
→ You get $1/mo in resource credit

Hobby plan, $3 in resources used:
→ You still pay $5 total

Hobby plan, $8 in resources used:
→ You pay $8 total
```

### Typical App Cost

This boilerplate on Railway with one web service can range from low double digits to much higher depending on uptime, CPU, RAM, and attached services. Railway is easy to start with, but costs scale with always-on usage faster than a single self-hosted VPS.

---

## Total Cost of Ownership: Rough 3-Year View

Assumptions: 1-developer team, ~5,000 MAU, Next.js + Supabase + Upstash Redis.

| Platform | 3-Year Rough Total |
|----------|---------------------|
| Vercel Pro (1 dev) | $720 + usage |
| GitHub Actions + Vercel | $720 + usage |
| Docker + small VPS | ~$198 + CI overages if any |
| Coolify self-hosted + small VPS | ~$198 |
| Coolify Cloud + small VPS | ~$378 |
| Railway Hobby / Pro | ~$180-720+ |

**Lowest hosting floor**: self-hosted Docker or Coolify on one small VPS.

**Best DX for Next.js**: Vercel.

**Best managed-container simplicity**: Railway.

---

## Recommendation by Stage

| Stage | Recommended Platform | Monthly Cost Range |
|-------|---------------------|--------------------|
| MVP / solo dev | Vercel Hobby or Railway Trial / Free | $0 |
| Early product | Vercel Pro, Railway Hobby, or Coolify + VPS | ~$5-20+ |
| Growing product | Vercel Pro or Coolify + VPS | ~$20-50+ |
| Scale | Vercel Enterprise, Railway Pro / Enterprise, or multi-server Coolify | $100-500+ |
| Enterprise | Vercel Enterprise or custom cloud infra | Custom |
