# Infrastructure Pricing Reference

> All prices as of March 2026. Verify at official pricing pages before budgeting.

---

## 1. BaaS / Database + Auth

### Free Tier Comparison

| Service | DB Storage | Auth MAU | Bandwidth | Projects | Notable Limits |
|---------|-----------|----------|-----------|----------|----------------|
| **Supabase** | 500MB | 50K | 5GB egress | 2 | Pauses after 1 week inactive |
| **Firebase** | 1GiB Firestore | Blaze: 50K MAU free, Spark: 3K DAU after Identity Platform upgrade | 10GiB outbound/month | One free Firestore DB/project | Default bucket requires Blaze by Feb 3, 2026 |
| **Neon** | 0.5GB | 60K (Auth included) | — | 100 | 100 CU-hours/project/month |
| **PlanetScale** | — | — | 100GB egress included on starter Postgres configs | — | No durable free tier |
| **Convex** | 0.5GB DB + 1GB file storage | Built-in Auth | 1GB DB + 1GB file bandwidth | 40 deployments | Free/Starter or Pro at $25/dev |
| **Appwrite** | 2GB | 75K | 5GB | 2 | Pauses after 1 week inactive |
| **Turso** | 5GB | — | Syncs and row quotas apply | 100 DB on Free | PITR 1 day, active-DB overages on paid tiers |

### Volume-Based Cost Estimates

#### Supabase

| Usage Level | Monthly Cost | Notes |
|-------------|-------------|-------|
| Starter (< 500MB DB, < 50K MAU) | **$0** | Free plan |
| Small SaaS (8GB DB, 100K MAU, 100GB storage) | **$25** | Pro plan |
| Growing (50GB DB, 500K MAU) | **~$100–200** | Pro + overages |
| Scale (200GB DB, 1M MAU) | **~$599** | Team plan |
| Enterprise | Custom | — |

Pro overage rates: DB $0.125/GB, Storage $0.021/GB, MAU $0.00325/MAU, Egress $0.09/GB

#### Neon

| Usage Level | Monthly Cost | Notes |
|-------------|-------------|-------|
| Dev / Hobby | **$0** | Free: 100 CU-hrs/project |
| Small SaaS (~50 CU-hr/day) | **~$15** | Launch: $0.106/CU-hr |
| Medium SaaS (~200 CU-hr/day) | **~$60** | Launch usage-based |
| Scale (>500 CU-hr/day) | **~$200–700+** | Scale: $0.222/CU-hr |

Storage: $0.35/GB-month on paid plans. History (point-in-time restore) storage is billed separately at $0.20/GB-month on paid plans. No monthly minimum on paid plans — bills reflect actual usage only.

#### Firebase (Blaze / Pay-as-you-go)

| Operation | Free Daily Allowance | Price Beyond Free |
|-----------|---------------------|-------------------|
| Firestore reads | 50K/day | $0.06/100K |
| Firestore writes | 20K/day | $0.18/100K |
| Firestore deletes | 20K/day | $0.02/100K |
| Firestore storage | 1GiB | $0.18/GiB-month |
| Auth MAU | 50K/month | ~$0.0055/MAU beyond |
| Auth verifications | 50K/month | $0.01/verification beyond |
| Enterprise SSO (SAML/OIDC) | — | $0.015/MAU (Blaze required) |

**Cloud Storage pricing (effective August 1, 2025)**:
- Storage: free up to 5 GB, then $0.10/GB-month
- Egress: free up to 10 GiB/month, then $0.20/GiB (uncached) / $0.15/GiB (cached)

**Estimated monthly cost at 10K DAU**: $50–150 (highly dependent on read/write patterns)

#### PlanetScale

| Option | Monthly Cost |
|--------|-------------|
| Postgres Single Node | $5/month |
| Postgres HA | Starts at $15/month |
| Postgres Metal | $50+/month |
| Vitess clusters | Resource-based |

#### Convex

| Option | Monthly Cost |
|--------|-------------|
| Free / Starter | $0 |
| Professional | $25 per developer/month |
| EU hosting surcharge | +30% pass-through |

#### Turso

| Plan | Monthly Cost | DBs | Storage | PITR |
|------|-------------|-----|---------|------|
| Free | $0 | 500 | 5GB | 1 day |
| Developer | $4.99 | 500 | 9GB | 10 days |
| Scaler | $24.92 | 2,500 | 24GB | 30 days |
| Pro | $416.58 | 10,000 | 50GB | 90 days |

Active DB overages: Developer $0.20/active DB, Scaler $0.05/active DB, Pro $0.025/active DB

---

## 2. Rate Limiting / Caching

### Free Tier Comparison

| Service | Storage | Commands/Requests | Notable Limits |
|---------|---------|-------------------|----------------|
| **Upstash Redis** | 256MB | 500K cmds/month | HTTP only, no persistence beyond 256MB |
| **Momento** | — | — | No meaningful free tier (enterprise focus) |
| **Redis Cloud** | 30MB | Unlimited (within 30MB) | Too small for production |
| **Cloudflare Workers KV** | 1GB | 100K reads/day, 1K writes/day | Workers Free plan only |

### Volume-Based Cost Estimates

#### Upstash Redis

| Monthly Commands | Monthly Cost |
|-----------------|-------------|
| < 500K | **$0** (free tier) |
| 1M | **$1.00** (PAYG: $0.20/100K × 500K overage) |
| 10M | **$19.00** (PAYG) |
| 50M | **$99.00** (PAYG) |
| 100M | **$50-100/month** depending on storage/bandwidth profile |
| 500M+ | **$200+/month** (Prod Pack) |

Storage: $0.25/GB on PAYG. Bandwidth: first 200GB free, then $0.03/GB.

#### Redis Cloud

| Plan | Monthly Cost | Storage | Use Case |
|------|-------------|---------|----------|
| Free | $0 | 30MB | Dev only |
| Essentials | ~$5+ | 250MB-100GB | Small apps |
| Pro | $200+ minimum | Dedicated | Production |

#### Cloudflare Workers KV

| Usage | Monthly Cost |
|-------|-------------|
| < 100K reads/day | **$0** (Workers Free) |
| Workers Paid base | **$5/month** (includes 10M reads, 1M writes/deletes/lists) |
| 100M reads | **$5 + $45** = $50 ($0.50/million beyond 10M) |
| 10M writes | **$5 + $45** = $50 ($5/million beyond 1M) |
| 10GB stored | **$5** base (storage $0.50/GB-month) |

---

## 3. Object Storage

### Free Tier Comparison

| Service | Storage | Operations | Bandwidth/Egress |
|---------|---------|-----------|-------------------|
| **Cloudflare R2** | 10GB | 1M Class A + 10M Class B/month | **$0 egress** |
| **AWS S3** | Via credits (new accounts) | Via credits | $0.09/GB after credits |
| **Vercel Blob** | 1GB | 10K simple + 2K advanced/month | 10GB transfer/month |
| **Supabase Storage** | 1GB | — | 5GB egress |
| **Backblaze B2** | First 10GB | Transaction billing applies | 3x monthly stored free |

### Volume-Based Cost Estimates

#### Cloudflare R2

| Scenario | Monthly Storage | Monthly Ops | Monthly Cost |
|----------|----------------|-------------|-------------|
| Small app | 5GB | 500K Class A, 5M Class B | **$0** (within free tier) |
| Growing (user avatars) | 50GB | 2M Class A, 20M Class B | **$0.60 + $4.50 + $3.60 = ~$9** |
| Medium (file uploads) | 200GB | 5M Class A, 50M Class B | **$2.85 + $18 + $14.40 = ~$35** |
| Large (media hosting) | 1TB | 20M Class A, 200M Class B | **$15 + $81 + $64.80 = ~$161** |

Storage: $0.015/GB-month, Class A: $4.50/million, Class B: $0.36/million. Egress: $0.
Infrequent Access: $0.01/GB-month (30-day minimum storage duration; free tier does not apply), Class A $9/million, Class B $0.90/million, retrieval $0.01/GB.

#### AWS S3 (Standard, us-east-1)

| Scenario | Storage | Egress | Monthly Cost |
|----------|---------|--------|-------------|
| Small app (50GB, 100GB egress) | $1.15 | $9.00 | **~$10** |
| Medium (200GB, 500GB egress) | $4.60 | $45.00 | **~$50** |
| Large (1TB, 2TB egress) | $23 | $180 | **~$203** |

Note: Add request costs (~$1–5/month for typical SaaS). Egress is the dominant cost.

**R2 vs S3 cost comparison at 500GB stored + 500GB egress/month:**
- R2: ~$6.75 (storage + ops, $0 egress)
- S3: ~$11.50 (storage + ops) + $45 (egress) = **~$56.50**
- **R2 saves ~$50/month at this scale**

#### Vercel Blob

| Usage | Storage | Transfer | Monthly Cost |
|-------|---------|----------|-------------|
| Hobby | 1GB | 10GB | **$0** (included) |
| Growing | 10GB | 50GB | **$0.21 + $2 = ~$2.21** |
| Medium | 50GB | 200GB | **$1.15 + $9.50 = ~$11** |
| Large | 200GB | 1TB | **$4.60 + $49.50 = ~$54** |

Note: Large blobs (>512MB) can incur extra CDN fees on cache misses.

Client Uploads avoid upload-side data transfer charges and are the preferred browser upload pattern.

#### Supabase Storage

| Usage | Storage | Egress | Monthly Cost |
|-------|---------|--------|-------------|
| Free plan | 1GB | 5GB | **$0** |
| Pro (100GB included) | 100GB | 250GB | **$25** (included in Pro) |
| Pro + overage | 200GB | 500GB | **$25 + $2.10 + $22.50 = ~$50** |

Storage: $0.021/GB-month beyond 100GB. Egress: $0.09/GB beyond 250GB.

#### Backblaze B2

| Scenario | Storage | Egress | Monthly Cost |
|----------|---------|--------|-------------|
| Small (10GB) | $0 | $0 (free first 10GB) | **$0** |
| Medium (100GB, 50GB egress) | $0.54 | $0.17 | **~$0.71** |
| Large (1TB, 300GB egress) | $6 | $0 (within 3x allowance) | **$6** |
| Very Large (5TB, 5TB egress) | $30 | $20 | **$50** |

Storage: $0.006/GB-month. Egress: free up to 3x monthly stored, then $0.01/GB.
Via partner CDNs (Cloudflare, Fastly, bunny.net, etc.) and compute partners, standard B2 egress is effectively free. B2 Overdrive starts at $15/TB/month with unlimited free egress (requires 1 PB minimum commitment). B2 Reserve offers committed-capacity discounts (~35% savings) for 1-3 year terms.

---

## Total Infrastructure Cost Examples

### Early-Stage SaaS (< 1K MAU, < 10K monthly active users)

| Component | Service | Cost |
|-----------|---------|------|
| Database + Auth | Supabase Free | $0 |
| Rate Limiting | Upstash Free | $0 |
| Object Storage | Cloudflare R2 Free | $0 |
| **Total** | | **$0/month** |

### Growing SaaS (~10K MAU, moderate usage)

| Component | Service | Cost |
|-----------|---------|------|
| Database + Auth | Supabase Pro | $25 |
| Rate Limiting | Upstash PAYG (~5M cmds) | ~$10 |
| Object Storage | Cloudflare R2 (~100GB, ~2M ops) | ~$2 |
| **Total** | | **~$37/month** |

### Scaled SaaS (~100K MAU, high traffic)

| Component | Service | Cost |
|-----------|---------|------|
| Database + Auth | Supabase Pro + overages | ~$100 |
| Rate Limiting | Upstash Fixed or Prod Pack | $50–200 |
| Object Storage | Cloudflare R2 (~500GB) | ~$8 |
| **Total** | | **~$160–310/month** |

---

## Official Sources

- Supabase: https://supabase.com/docs/guides/platform/billing-on-supabase
- Firebase Firestore: https://firebase.google.com/docs/firestore/pricing
- Firebase Auth: https://firebase.google.com/docs/auth
- Firebase Storage change notice: https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024
- Neon: https://neon.com/pricing
- PlanetScale: https://planetscale.com/pricing
- Convex: https://www.convex.dev/pricing
- Appwrite: https://appwrite.io/pricing
- Turso: https://turso.tech/pricing
- Upstash: https://upstash.com/pricing/redis
- Momento: https://docs.momentohq.com/cache/support-plans
- Redis Cloud: https://redis.io/pricing/
- Cloudflare Workers KV: https://developers.cloudflare.com/kv/platform/pricing/
- Cloudflare R2: https://developers.cloudflare.com/r2/pricing/
- AWS S3: https://aws.amazon.com/s3/pricing/
- Vercel Blob: https://vercel.com/docs/vercel-blob/usage-and-pricing
- Backblaze B2: https://www.backblaze.com/cloud-storage/pricing
