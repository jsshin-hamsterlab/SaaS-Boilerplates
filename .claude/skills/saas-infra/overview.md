
# /infra

Infrastructure configuration skill for this Next.js + Prisma + Supabase SaaS boilerplate.

## Sub-domains

| Domain | Default | Alternatives |
|--------|---------|--------------|
| BaaS / Database + Auth | Supabase | Firebase, Neon, PlanetScale Postgres/Vitess, Convex, Appwrite, Turso |
| Rate Limiting / Caching | Upstash Redis | Momento, Redis Cloud, Cloudflare Workers KV |
| Object Storage | Cloudflare R2 | AWS S3, Vercel Blob, Supabase Storage, Backblaze B2 |

Run with `$ARGUMENTS` to target a specific domain: `supabase`, `upstash`, `r2`, or `all`.

---

## Decision Flowchart

### BaaS / Database + Auth

```
Do you need PostgreSQL + Prisma ORM?
├── Yes → Do you need Auth + Storage bundled?
│         ├── Yes → Supabase (this boilerplate default)
│         └── No  → Neon (serverless, branching, built-in Auth/Data API) or PlanetScale Postgres
└── No  → Do you need real-time reactive queries?
          ├── Yes → Convex
          └── No  → Firebase (NoSQL, mobile-first) or Appwrite (self-hosted)

Key question: Edge/Serverless deployment?
├── Yes → Neon (scale-to-zero, edge driver) or Turso (SQLite, ultra-low latency reads)
└── No  → Supabase (full-featured, production-ready)
```

### Rate Limiting / Caching

```
Are you deploying to Edge/Serverless (Vercel, Cloudflare)?
├── Yes → Upstash Redis (HTTP REST, this boilerplate default)
│         └── Need enterprise scale with managed Valkey and enterprise support? → Momento
└── No  → Need full Redis protocol compatibility?
          ├── Yes → Redis Cloud (TCP/TLS, full Redis Stack)
          └── No  → Cloudflare Workers KV (read-heavy, config/flags)
```

### Object Storage

```
Is egress cost a concern?
├── Yes → Cloudflare R2 (zero egress, this boilerplate default)
│         └── Already on Supabase? → Supabase Storage (integrated RLS + TUS uploads)
└── No  → Do you need maximum ecosystem compatibility?
          ├── Yes → AWS S3 (industry standard)
          └── No  → Vercel Blob (Vercel-native, simplest DX)
                    Backblaze B2 (cheapest storage $/GB)
```

---

## Interactive Setup Flow

When invoked without arguments, show this menu:

```
Which infrastructure domain do you want to configure?

  1. BaaS / Database + Auth
     Current: Supabase (configured)
     Alternatives: Firebase, Neon, PlanetScale Postgres/Vitess, Convex, Appwrite, Turso

  2. Rate Limiting / Caching
     Current: Upstash Redis (check .env.local)
     Alternatives: Momento, Redis Cloud, Cloudflare Workers KV

  3. Object Storage
     Current: Cloudflare R2 (check .env.local)
     Alternatives: AWS S3, Vercel Blob, Supabase Storage, Backblaze B2

  4. All (full comparison + setup)

Enter a number or service name (e.g., "neon", "r2", "upstash"):
```

After selection, scan project state (see setup-guide.md), then proceed with configuration for the chosen service.

---

## 2025-2026 Notes

- Next.js 16 renamed `middleware.ts` to `proxy.ts`. For Supabase session refresh in App Router projects, prefer `proxy.ts` examples.
- Supabase introduced a new API key model: `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (`sb_publishable_xxx` format) replaces the legacy anon key. New projects created after November 2025 no longer have `anon` / `service_role` keys — use publishable + secret key model. Legacy projects can still use anon keys during a migration window.
- Firebase Storage now effectively requires the Blaze plan for default bucket access by February 3, 2026.
- Neon now positions itself as "serverless Postgres by Databricks" and includes Neon Auth plus a PostgREST-compatible Data API.
- Upstash Redis now has 500K free commands per month, fixed-size plans, and an optional `Prod Pack` add-on.
- Cloudflare R2 now documents both Standard and Infrequent Access storage classes.
- Vercel Blob pricing is usage-based and large cache misses above 512 MB can create extra CDN-origin charges.

---

## Project State Scan

Run before any configuration to understand current state:

```bash
# BaaS scan
echo "=== Supabase ===" && \
  test -f prisma/schema.prisma && echo "prisma/schema.prisma: found" || echo "prisma/schema.prisma: missing" && \
  test -d src/lib/supabase && echo "src/lib/supabase/: found" || echo "src/lib/supabase/: missing" && \
  grep -E "^(NEXT_PUBLIC_SUPABASE_URL|DATABASE_URL)" .env.local 2>/dev/null | sed 's/=.*/=<set>/' || echo ".env.local: not found"

# Rate limiting scan
echo "=== Upstash ===" && \
  test -f src/lib/rate-limit.ts && echo "src/lib/rate-limit.ts: found" || echo "src/lib/rate-limit.ts: missing" && \
  grep -E "^UPSTASH_" .env.local 2>/dev/null | sed 's/=.*/=<set>/' || echo "UPSTASH keys: not set"

# Storage scan
echo "=== Storage ===" && \
  test -f src/lib/r2.ts && echo "src/lib/r2.ts: found" || echo "src/lib/r2.ts: missing" && \
  grep -E "^(R2_|AWS_S3_|VERCEL_BLOB_)" .env.local 2>/dev/null | sed 's/=.*/=<set>/' || echo "Storage keys: not set"
```

---

## All changes are additive-only

Existing environment variables and application logic are never overwritten. New keys are appended. Modified files are backed up with `.bak.<timestamp>` when not in a git repository.

For detailed comparisons, see [comparison.md](./comparison.md).
For code examples, see [examples.md](./examples.md).
For step-by-step setup, see [setup-guide.md](./setup-guide.md).
For pricing details, see [pricing.md](./pricing.md).
For migration guides, see [migration.md](./migration.md).
For common questions, see [faq.md](./faq.md).
