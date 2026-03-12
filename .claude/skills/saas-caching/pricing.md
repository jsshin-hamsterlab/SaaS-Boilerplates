# Pricing

> Pricing verified from official sources as of March 2026. Always confirm current pricing at the links provided before making production decisions.
> Lines marked `<!-- NEEDS_MANUAL_REVIEW -->` could not be fully verified from publicly available documentation at the time of writing.

---

## Upstash Redis

**Source**: https://upstash.com/pricing/redis

### Free Tier

| Resource | Limit |
|----------|-------|
| Data size | 256 MB |
| Commands/month | 500,000 |
| Databases | 1 |
| Bandwidth | Included |

**Best for**: Development, prototypes, early-stage SaaS (< 5K MAU)

### Pay As You Go (PAYG)

| Resource | Cost |
|----------|------|
| Commands | $0.20 per 100,000 |
| Data size | Up to 100 GB |
| Bandwidth | Included |
| First 200 GB/month | Free |
| Beyond 200 GB | $0.03/GB <!-- NEEDS_MANUAL_REVIEW --> |

**Best for**: Variable traffic with unpredictable cache usage

### Fixed Plans

| Plan | Price/month | Storage | Bandwidth |
|------|-------------|---------|-----------|
| 250 MB | $10 | 250 MB | 50 GB |
| 1 GB | $20 | 1 GB | 50 GB |
| 5 GB | ~$50 | 5 GB | 50 GB <!-- NEEDS_MANUAL_REVIEW --> |
| 10 GB | ~$100 | 10 GB | 50 GB <!-- NEEDS_MANUAL_REVIEW --> |

Additional read regions: +$5/month per region.

**Best for**: Predictable workloads where command-based billing is hard to budget

### Prod Pack Add-on

| Feature | Cost |
|---------|------|
| Uptime SLA | +$200/month per database |
| RBAC | Included |
| Encryption at rest | Included |
| SOC-2 compliance | Included |
| Prometheus + Datadog | Included |

**Best for**: Production SaaS requiring compliance certifications

### Real-World Cost Estimates (Upstash)

| Scenario | Monthly Commands | Est. Monthly Cost |
|----------|-----------------|-------------------|
| Early SaaS (1K MAU, 10 cache reads/session) | ~300K | $0 (free tier) |
| Growth stage (10K MAU) | ~3M | $4–6 |
| Scale (100K MAU) | ~30M | $60 |
| High scale (1M MAU) | ~300M | $600 |

At the growth stage, switching from PAYG to a Fixed $10 plan becomes cost-effective around 5M commands/month.

---

## Dragonfly Cloud

**Source**: https://www.dragonflydb.io/pricing

### Community (Free — Self-Managed)

- Dragonfly open-source, self-hosted via Docker or Kubernetes
- Redis/Memcached API compatible
- No managed infrastructure — you run it
- Suitable for: self-hosted Next.js on VPS/Docker (not Vercel serverless)

### Business Plan (Managed Cloud)

| Resource | Cost |
|----------|------|
| Price | $8.00 per GB/month |
| Max per instance | 600 GB |
| Trial credits | $100 |
| Supported clouds | AWS, GCP, Azure |

**Example costs**:

| Size | Monthly Cost |
|------|-------------|
| 1 GB | $8 |
| 5 GB | $40 |
| 10 GB | $80 |
| 50 GB | $400 |
| 100 GB | $800 |

### Enterprise Plan

Custom pricing. Best for workloads > 500 GB, with BYOC (Bring Your Own Cloud), SLA, and unlimited auto-scaling.

### Dragonfly vs. Redis Cost Comparison (from vendor benchmarks)

| Scenario | Redis Cloud | Dragonfly Cloud | Savings |
|----------|-------------|----------------|---------|
| 100 GB high-throughput | $5,100/month | $1,600/month | ~69% |
| 310 GB adtech cache (13 nodes) | $5,722/month | $1,960/month (1 node) | ~66% |

The savings come from Dragonfly's ~40% memory efficiency advantage and single-node vertical scaling vs. Redis cluster sharding.

**Important caveat**: Dragonfly Cloud requires TCP/TLS connections. It is **not compatible with Vercel serverless** without a connection proxy. Only use Dragonfly when deploying Next.js on a persistent server (Docker, Railway, Coolify, VPS).

---

## Next.js Built-in Caching (ISR, PPR, Data Cache)

**Cost: $0**

These are framework-native features included in Next.js at no additional charge:

| Feature | Cost | Hosting requirement |
|---------|------|---------------------|
| ISR (`export const revalidate`) | $0 | Any Next.js hosting |
| PPR (`cacheComponents: true`) | $0 | Vercel or self-hosted |
| `use cache` directive | $0 | Any Next.js hosting |
| Full Route Cache | $0 | Any Next.js hosting |
| Router Cache (client) | $0 | Client-side, always free |

On Vercel, the Full Route Cache and ISR are stored in Vercel's infrastructure and included in the hosting cost at no extra per-request charge. <!-- NEEDS_MANUAL_REVIEW: Vercel Edge Cache storage limits per plan not publicly documented in granular detail -->

---

## Vercel KV (Deprecated)

**Vercel KV was deprecated in December 2024.** All existing Vercel KV stores were automatically migrated to Upstash Redis. No new Vercel KV stores can be created.

For new projects, install [Upstash Redis from the Vercel Marketplace](https://vercel.com/marketplace/upstash) directly. Pricing is identical to standard Upstash Redis pricing above.

---

## CDN Caching

### Vercel Edge Network (included with Vercel hosting)

| Plan | CDN included |
|------|-------------|
| Hobby | Yes (global edge) |
| Pro ($20/month) | Yes (global edge, higher limits) |
| Enterprise | Custom |

Cache-Control headers on Next.js responses are honored by Vercel's edge network automatically. No extra configuration or cost for CDN caching of static assets and ISR pages.

### Cloudflare (if using Cloudflare as proxy)

| Plan | Monthly Cost | Cache features |
|------|-------------|----------------|
| Free | $0 | Unlimited CDN requests, basic caching |
| Pro | $20/month | Custom cache rules, polish |
| Business | $200/month | Custom cache TTL, advanced rules |

<!-- NEEDS_MANUAL_REVIEW: Cloudflare 2026 plan pricing — verify at cloudflare.com/plans before committing -->

---

## Cost Decision Matrix

| Your Situation | Recommended Option | Est. Monthly Cost |
|---------------|-------------------|-------------------|
| < 5K MAU, Vercel hosted | Upstash free tier + ISR | $0 |
| 5K–50K MAU, Vercel hosted | Upstash PAYG or $10 fixed + ISR + PPR | $0–10 |
| 50K–500K MAU, Vercel hosted | Upstash $50+ fixed plan + `use cache` | $50–200 |
| > 500K MAU, Vercel hosted | Upstash enterprise or PAYG + monitor | $200–600+ |
| Self-hosted Docker/Railway | Dragonfly Community (free) or Cloud | $0–80 |
| Self-hosted, > 100 GB cache | Dragonfly Business or Enterprise | $800+ |
| Compliance required (SOC-2) | Upstash Prod Pack | +$200/mo |

---

## Pricing References

- Upstash Redis: https://upstash.com/pricing/redis
- Dragonfly Cloud: https://www.dragonflydb.io/pricing
- Vercel KV (deprecated): https://vercel.com/docs/redis
- Vercel Plans: https://vercel.com/pricing
- Cloudflare Plans: https://www.cloudflare.com/plans/
- Next.js Caching docs: https://nextjs.org/docs/app/guides/caching
