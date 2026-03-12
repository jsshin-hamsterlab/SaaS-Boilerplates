# Infrastructure Comparison

> Pricing as of March 2026 from official documentation. Always verify current pricing before making production decisions.

---

## 1. BaaS / Database + Auth

| Service | DB Engine | Auth | Realtime | Open Source | Free Tier | Self-Host |
|---------|-----------|------|----------|-------------|-----------|-----------|
| **Supabase** | PostgreSQL | Built-in (GoTrue) | Yes | Yes (Apache 2.0) | 2 projects, 500MB/project | Docker |
| **Firebase** | Firestore / Realtime DB | Built-in | Built-in | No | Spark + Blaze-based upgrades | No |
| **Neon** | PostgreSQL | Built-in (Neon Auth) | No | No (managed service) | 100 projects, 0.5GB/project | No |
| **PlanetScale** | Postgres or Vitess (MySQL-compatible) | No | No | Partial (Vitess) | No permanent free tier | No |
| **Convex** | Reactive (custom) | Built-in + external | Built-in | Yes (FSL → Apache 2.0) | 1M function calls | Docker |
| **Appwrite** | MariaDB-based | Built-in | Built-in | Yes (BSD-3) | 2 projects, 2GB storage | Docker |
| **Turso** | libSQL (SQLite) | No | No | Yes (MIT) | 100 DB, 5GB | Yes |

### Supabase (This boilerplate default)

**Pricing (March 2026)**
- Free: 2 active projects, 500MB DB/project, 1GB Storage, 50K Auth MAU, 5GB egress
- Pro: starts at $25/month — 8GB disk/project, 100GB Storage, 100K Auth MAU, 250GB egress
- Team: $599/month — SOC 2, HIPAA, SSO, higher limits
- Enterprise: custom pricing

**Pros**
- PostgreSQL — full relational power, Prisma-compatible, extensions (pgvector, PostGIS)
- Auth + Storage + Realtime + Edge Functions in one platform
- `@supabase/ssr` gives first-class Next.js App Router support
- Row Level Security (RLS) — database-level authorization
- S3-compatible storage endpoint + TUS resumable upload
- New API key model: `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (`sb_publishable_xxx` format) replaces the old anon key
- Active open-source community, Docker self-host available
- Local development with `supabase start` (Docker)

**Cons**
- Free plan projects pause after 1 week of inactivity
- RLS policies can become complex as permissions grow
- Some PostgreSQL extensions unavailable on Free tier
- Prisma migrate and Supabase CLI can diverge if not coordinated
- Realtime: 200 concurrent connections on Free, 500 on Pro
- New projects created after November 2025 do not have legacy `anon` / `service_role` keys; migrate to publishable + secret key model

**Best for**: PostgreSQL-based full-stack SaaS needing Auth + DB + Storage integrated.

---

### Firebase

**Pricing (March 2026)**
- Firestore free quota: 1GiB storage, 50K reads/day, 20K writes/day, 20K deletes/day, 10GiB outbound/month
- Authentication on Spark: 3,000 DAU for most sign-in providers after upgrading to Firebase Authentication with Identity Platform
- Blaze: pay-as-you-go with the first 50K MAU included for most Auth providers, then per-MAU billing; Firestore remains operation-based pricing

**Important 2026 note**: Starting February 3, 2026, projects using the default `*.appspot.com` bucket must be on Blaze to retain Cloud Storage access. New default buckets created after October 30, 2024 use the `PROJECT_ID.firebasestorage.app` format and Google Cloud Storage pricing. Exception: `*.appspot.com` buckets on Blaze retain their previous no-cost usage allowance.

**August 2025 Storage pricing update**: Cloud Storage for Firebase outbound bandwidth is free up to 10 GiB/month (then $0.20/GiB uncached, $0.15/GiB cached); storage free up to 5 GB (then $0.10/GB/month).

**Pros**
- Most mature BaaS ecosystem
- Wide Auth provider support (Google, Apple, SAML, OIDC, phone)
- Firestore auto-scales horizontally without configuration
- Firebase Extensions marketplace
- Strong mobile + web cross-platform support
- Firebase Studio (AI-assisted app development)
- The Storage migration path is now documented more clearly than it was in 2024

**Cons**
- NoSQL (Firestore) — limited relational queries, not Prisma-compatible
- Significant vendor lock-in (Google Cloud dependency)
- No self-hosting option
- Cost unpredictable at scale (per read/write billing)
- Next.js App Router SSR integration is more complex than Supabase

**Best for**: Mobile-first apps, NoSQL preference, existing Google Cloud ecosystem.

---

### Neon

**Pricing (March 2026)**
- Free: $0 — 100 projects, 100 CU-hours/project/month, 0.5GB/project, Auth 60K MAU
- Launch: usage-based, ~$15/month typical — $0.106/CU-hour, $0.35/GB-month
- Scale: usage-based, ~$701/month typical — $0.222/CU-hour, $0.35/GB-month

**2025-2026 notes**
- Databricks acquired Neon in May 2025; Neon is now branded "serverless Postgres by Databricks"
- Compute prices dropped 15–25% post-acquisition; storage price fell from $1.75 → $0.35/GB-month
- Launch includes Neon Auth up to 1M MAU plus branch-scoped Data API and Auth APIs
- Free plan now clearly includes 0.5GB per project and 100 CU-hours/project/month (doubled in Oct 2025)
- No monthly minimum on paid plans; bills reflect actual usage only

**Pros**
- Serverless PostgreSQL with scale-to-zero (no idle billing)
- Git-like database branching — perfect for preview deployments
- Prisma fully compatible
- WebSocket driver for Edge Runtime
- Native Vercel integration
- Built-in Neon Auth + PostgREST-compatible Data API

**Cons**
- No file storage — must configure separately (R2, S3, etc.)
- No Realtime subscriptions
- Cold start latency on first connection after idle
- Usage-based billing can vary significantly month-to-month
- Long-term roadmap tied to Databricks strategy

**Best for**: Serverless/Edge deployment, DB branching for preview environments, Vercel users.

---

### PlanetScale

**Pricing (March 2026)**
- PlanetScale Postgres single node starts at $5/month
- High-availability Postgres starts at $15/month for the smallest 3-node cluster
- Metal Postgres starts at $50/month
- Vitess pricing remains resource-based by cluster size, storage, and VTGate configuration

**Pros**
- Now offers both Postgres and Vitess — broader choice
- PlanetScale Postgres is affordable for low-traffic workloads ($5/month single-node)
- Vitess brings proven horizontal sharding for massive scale
- Single-node and HA Postgres are both generally available
- Dedicated PgBouncer and branch-per-environment workflows are available for Postgres

**Cons**
- No Auth, Storage, or Realtime — need separate services
- No durable free tier makes experimentation costlier than Neon/Supabase
- Resource calculator pricing is harder to budget than flat plans

**Best for**: Large-scale MySQL/Vitess workloads, teams already familiar with PlanetScale.

---

### Convex

**Pricing (March 2026)**
- Free: $0 with 1M function calls/month, 20 GB-hours action compute, 0.5GB DB, 1GB file storage
- Starter: pay-as-you-go beyond the free included usage
- Professional: $25 per developer/month with 25M function calls, 50GB DB, 100GB file storage
- EU hosting is available with a 30% pass-through surcharge

**Pros**
- Real-time reactive queries by default (`useQuery` — live updates without polling)
- TypeScript-first backend with scheduler, file storage, auth, vector search, and preview deployments
- Starter became the default upgrade path in mid-2025, which makes early scaling less abrupt
- Self-host option (Docker) available
- Excellent DX for collaborative/live-updating apps

**Cons**
- Not SQL/relational — different mental model from PostgreSQL
- No Prisma compatibility
- Smaller ecosystem than PostgreSQL tooling
- FSL license (becomes Apache 2.0 after 2 years)

**Best for**: Real-time collaborative apps, TypeScript-first teams, reactive UI patterns.

---

### Appwrite

**Pricing (March 2026)**
- Free: $0 — 2 projects, 2GB storage, 750K executions/month, 75K MAU, 5GB bandwidth, 1 DB + 1 bucket + 2 functions per project
- Pro: $25/month — 2TB bandwidth, 150GB storage, 3.5M executions, 200K MAU, add-ons and budget caps
- Enterprise: custom

**2025-2026 notes**
- Free plan projects are still paused after 1 week of inactivity
- Image transformations became separately metered in 2025
- Pricing moved from per-seat to per-project in September 2025

**Pros**
- Open-source, Docker self-host, fully featured (Auth + DB + Storage + Functions + Realtime)
- Free tier is generous for small projects
- No vendor lock-in via self-hosting

**Cons**
- Not PostgreSQL — uses MariaDB-based document storage
- Not Prisma-compatible
- Free projects pause after 1 week of inactivity

**Best for**: Self-hosted deployments, open-source preference, teams wanting Firebase-like DX with no vendor lock-in.

---

### Turso

**Pricing (March 2026)**
- Free: $0 — 100 DB, 5GB storage, PITR 1 day
- Developer: $4.99/month — 500 DB, 9GB, PITR 10 days
- Scaler: $24.92/month — 2,500 DB, 24GB, PITR 30 days
- Pro: $416.58/month — 10,000 DB, 50GB, PITR 90 days, SSO, BYOK, HIPAA/SOC2

**Pros**
- SQLite/libSQL — extremely low edge read latency
- Global read replicas, embedded sync
- Drizzle ORM integration excellent; Prisma support improving
- Simple pricing, cost-effective for small apps

**Cons**
- SQLite characteristics limit high-write / complex JOIN workloads
- No Auth or Object Storage
- Enterprise features (SSO, HIPAA) only on Pro+

**Best for**: Edge-deployed apps needing SQLite, multi-tenant apps with per-tenant databases.

---

## 2. Rate Limiting / Caching

| Service | Protocol | Serverless | Free Tier | Global Distribution | SDK |
|---------|----------|------------|-----------|---------------------|-----|
| **Upstash Redis** | HTTP REST | Yes | 256MB, 500K cmds/month | Multi-region | `@upstash/redis` |
| **Momento** | Managed Valkey | Partial | No low-cost hobby tier | Yes | Dedicated SDK |
| **Redis Cloud** | TCP/TLS Redis | Limited | 30MB | Plan-dependent | `ioredis`, `redis` |
| **Cloudflare Workers KV** | Workers Binding | Yes (Workers) | 100K reads/day | Global | Workers API |

### Upstash Redis (This boilerplate default)

**Pricing (March 2026)**
- Free: $0 — 256MB, 500K commands/month
- PAYG: $0.20/100K commands, first 200GB bandwidth free, then $0.03/GB, storage $0.25/GB
- Fixed plans start at $10/month for 250MB and scale to larger sizes
- Prod Pack: +$200/month per DB for SLA, RBAC, SOC 2, and advanced monitoring

**Pros**
- HTTP/REST — works in any Serverless or Edge runtime (no persistent TCP connection needed)
- `@upstash/ratelimit` dedicated SDK with sliding window, fixed window, token bucket algorithms
- Global replication across multiple regions
- Scale-to-zero pricing — no cost when idle
- Native Vercel and Next.js integration
- Pipeline support for batching commands

**Cons**
- HTTP overhead adds ~2–5ms vs. TCP Redis
- Some Redis commands limited (Lua scripting restricted)
- Free tier 500K commands/month can run out on high-traffic apps
- Command-based billing can spike unpredictably

**Best for**: Serverless/Edge rate limiting, session caching, lightweight pub/sub.

---

### Momento

**Pricing (March 2026)**
- Flex: from $5,000/month for 20B operations
- Provisioned: from $10,000/month for 250K ops/sec
- Legacy PAYG: $1/1M operations is still listed as a legacy option

**Note**: Momento now presents itself primarily as enterprise managed Valkey. It is no longer a practical "starter SaaS" cache option.

**Pros**
- Enterprise-grade managed cache infrastructure
- Built-in auth/security controls
- High-performance regional caches for enterprise workloads
- Compliance-ready for regulated industries

**Cons**
- Minimum $5,000/month — not suitable for typical SaaS starter
- Far exceeds the needs of most early-stage applications
- Hobby/developer tier effectively eliminated

**Best for**: Enterprise workloads with very high cache throughput requirements.

---

### Redis Cloud

**Pricing (March 2026)**
- Free: 30MB, single DB, best-effort SLA
- Essentials: from $0.007/hour, about $5/month
- Pro: from $0.014/hour with a $200/month minimum for dedicated deployments

**Pros**
- Full Redis and Redis Stack compatibility (search, JSON, time-series, probabilistic modules)
- Most mature Redis tooling and operational history
- Clear growth path from Essentials → Flex → Pro
- Active-Active geo-distribution on Pro

**Cons**
- TCP/TLS requires persistent connections — awkward in Edge/Serverless
- Free tier is extremely small (30MB)
- Production cost scales quickly for small apps
- Connection pooling needed to avoid exhausting limits

**Best for**: Apps needing full Redis protocol, Redis modules (RediSearch, RedisJSON), or migrating from self-hosted Redis.

---

### Cloudflare Workers KV

**Pricing (March 2026)**
- Workers Free: 100K reads/day, 1K writes/day, 1GB stored
- Workers Paid ($5/month): 10M reads/month, 1M writes/month included; then reads $0.50/million, writes/deletes/lists $5/million, storage $0.50/GB-month

**Pros**
- Sub-millisecond read latency at Cloudflare edge (global PoPs)
- Zero egress fees
- Natural fit for Workers-based applications
- Excellent for config, feature flags, low-write caches
- No connection management needed

**Cons**
- Eventual consistency — not suitable for strong-consistency rate limit counters
- Writes are significantly more expensive than reads
- Not a general-purpose Redis replacement — KV semantics only
- Write propagation delay (seconds to minutes globally)

**Best for**: Feature flags, config caching, CDN-level caching within Cloudflare Workers ecosystem.

---

## 3. Object Storage

| Service | S3 Compatible | Egress Cost | Free Tier | CDN | Presigned URLs |
|---------|--------------|-------------|-----------|-----|----------------|
| **Cloudflare R2** | Yes | **$0** | 10GB, 1M Class A ops, 10M Class B ops | Cloudflare CDN | Yes |
| **AWS S3** | Yes (standard) | ~$0.09/GB+ | Via credits for new accounts | CloudFront (separate) | Yes |
| **Vercel Blob** | No | Blob Data Transfer $0.05/GB + standard CDN miss charges | 1GB, 10K simple ops, 2K advanced ops | Vercel Edge Network | Yes |
| **Supabase Storage** | Yes | Pro: 250GB then $0.09/GB | 1GB, 5GB egress | Supabase CDN | Yes |
| **Backblaze B2** | Yes | 3x stored free then $0.01/GB | First 10GB free | Partner CDN (free) | Yes |

### Cloudflare R2 (This boilerplate default)

**Pricing (March 2026)**
- Standard: Free 10GB + 1M Class A + 10M Class B ops/month
- Beyond free: $0.015/GB-month, Class A $4.50/million, Class B $0.36/million
- Infrequent Access: $0.01/GB-month, Class A $9/million, Class B $0.90/million, retrieval $0.01/GB; 30-day minimum storage duration; free tier does not apply
- Egress: **$0 always** (all storage classes)

**Pros**
- Zero egress cost — the single biggest differentiator vs. AWS S3
- S3-compatible API — use `@aws-sdk/client-s3` without changes
- Cloudflare edge delivery for fast global access
- Presigned URL support for direct client uploads
- Generous free tier covers most early-stage apps
- CORS configuration available via dashboard or Wrangler

**Cons**
- Missing some advanced S3 features (Object Lambda, S3 Select, some lifecycle rules)
- Multipart upload: parts limited to 10,000, minimum 5MB per part (except last)
- IAM-level per-key permission granularity not as fine as AWS IAM
- Management console less feature-rich than AWS S3

**Best for**: Egress-cost-sensitive SaaS, image/file serving, apps already on Cloudflare.

---

### AWS S3

**Pricing (March 2026)**
- S3 Standard: $0.023/GB-month for first 50TB, $0.022/GB for next 450TB, $0.021/GB beyond 500TB (us-east-1)
- PUT/COPY/POST/LIST: $0.005/1K requests
- GET/SELECT: $0.0004/1K requests
- Internet egress: first 100GB/month free (across all AWS services), then $0.09/GB (next 9.9TB), $0.085/GB (next 40TB)
- S3-to-CloudFront in the same region: free
- New accounts: check current AWS Free Tier credits (not a simple flat 5GB anymore)

**Pros**
- Industry standard — widest tooling, SDK, and vendor support
- Most complete feature set: lifecycle, versioning, replication, Object Lambda, S3 Select, Glacier
- IAM with fine-grained bucket/object/action permissions
- S3 Event notifications integrate with Lambda, SQS, SNS
- Multi-region replication, compliance certifications

**Cons**
- Egress pricing at $0.09/GB makes large-file serving expensive
- Request + transfer fees make total cost hard to predict
- Configuration complexity (IAM, bucket policies, CORS, ACLs)
- Overkill and pricier than R2 or B2 for simple SaaS file storage

**Best for**: Enterprise apps deeply in AWS ecosystem, advanced lifecycle/compliance needs.

---

### Vercel Blob

**Pricing (March 2026)**
- Hobby: 1GB storage, 10K simple ops, 2K advanced ops, 10GB Blob Data Transfer
- On-demand: storage $0.023/GB-month, simple ops $0.40/1M, advanced ops $5/1M, Blob Data Transfer $0.05/GB
- Cache misses for blobs over 512MB can repeatedly incur Edge Request and Fast Origin Transfer charges
- Hobby does not bill overages; access is blocked until usage falls back under the monthly included limits

**Pros**
- Easiest integration with Vercel + Next.js projects
- Client Uploads (direct from browser), multipart, signed URL built-in
- Public and private delivery model well-defined
- No separate service to configure — part of Vercel dashboard

**Cons**
- Not S3-compatible — vendor lock-in, harder to migrate
- Transfer/CDN costs add complexity beyond simple storage pricing
- Free tier 1GB fills quickly for user-uploaded files

**Best for**: Vercel-native projects needing the simplest possible file storage with no external service.

---

### Supabase Storage

**Pricing (March 2026)**
- Free: 1GB storage, 5GB egress
- Pro/Team: 100GB included, $0.021/GB-month beyond; 250GB egress included, $0.09/GB beyond
- Image transformation: included with Pro+

**Pros**
- Integrated with Supabase project — RLS applies to storage buckets
- S3-compatible endpoint + REST API + TUS resumable upload
- Global CDN delivery, image transformation API (resize, format conversion)
- Signed URLs for private files
- Access policies defined in same Supabase dashboard as DB policies

**Cons**
- RLS storage policies can become complex
- Egress pricing ($0.09/GB beyond quota) is high vs. R2 ($0)
- Pure storage-only comparison: R2 and B2 are more cost-effective at scale

**Best for**: Projects already on Supabase that want integrated storage with RLS, without adding another service.

---

### Backblaze B2

**Pricing (March 2026)**
- Storage: $6/TB/month ($0.006/GB-month) — first 10GB free
- Egress: free up to 3x monthly average stored data; then $0.01/GB
- B2 Overdrive starts at $15/TB/month and includes unlimited free egress
- Via partner CDNs and compute partners, standard B2 also supports free egress paths

**Pros**
- Cheapest S3-compatible storage by $/GB among the mainstream options in this comparison
- S3-compatible API (`@aws-sdk/client-s3` works)
- Object Lock, versioning, lifecycle, and compliance features are available
- Partner CDN integration can make egress effectively free for many workloads

**Cons**
- No built-in CDN — connect Cloudflare, Fastly, or another delivery layer yourself
- Some tooling assumes AWS S3 endpoints by default, so custom endpoint config is common
- Dashboard and ecosystem polish still lag AWS and Cloudflare

**Best for**: Cost-optimized storage for media archives, backups, or apps with large storage footprints.

---

## Official Pricing References

- Supabase billing: https://supabase.com/docs/guides/platform/billing-on-supabase
- Firebase Auth: https://firebase.google.com/docs/auth
- Firebase Storage bucket changes: https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024
- Neon pricing: https://neon.com/pricing
- PlanetScale pricing: https://planetscale.com/pricing
- Convex pricing: https://www.convex.dev/pricing
- Appwrite pricing: https://appwrite.io/pricing
- Turso pricing: https://turso.tech/pricing
- Upstash Redis pricing: https://upstash.com/pricing/redis
- Momento pricing: https://docs.momentohq.com/cache/support-plans
- Redis Cloud pricing: https://redis.io/pricing/
- Cloudflare Workers KV pricing: https://developers.cloudflare.com/kv/platform/pricing/
- Cloudflare R2 pricing: https://developers.cloudflare.com/r2/pricing/
- AWS S3 pricing: https://aws.amazon.com/s3/pricing/
- Vercel Blob pricing: https://vercel.com/docs/vercel-blob/usage-and-pricing
- Backblaze pricing: https://www.backblaze.com/cloud-storage/pricing
