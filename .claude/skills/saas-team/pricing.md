# Team RBAC Pricing Comparison

All pricing as of early 2026. Verify current rates on vendor pricing pages before committing.

---

## Cost by Team Scale

### Scenario: 10 Teams

| Approach | Monthly Cost | Notes |
|----------|-------------|-------|
| **Custom Prisma** | $0 | Only Supabase/Vercel infrastructure costs |
| **CASL** | $0 | Open source library; no additional service cost |
| **Permit.io Community** | $0 | Viable for early prototypes; verify current tenant and environment limits before production |
| **Permit.io Startup** | $5/mo | Good entry point if you need GitOps, more tenants, or managed audit features |
| **WorkOS AuthKit** | $0 | 1M users free; no per-org cost at this scale |
| **WorkOS + SSO** | $125/connection | Only if SSO is required per enterprise customer |
| **Clerk free** | $0 | 100 MROs included; up to 20 members/org; invitations + custom permissions included |
| **Clerk B2B add-on** | $25/mo Pro + $1/MAO | Only needed for unlimited members, verified domains, or custom roles/role sets |
| **Supabase RLS** | $0 | Included in Supabase plan |

**Winner at 10 teams:** Custom Prisma or CASL (free). Clerk's included B2B layer is now viable at this scale if you are already committed to Clerk auth.

---

### Scenario: 100 Teams

| Approach | Monthly Cost | Notes |
|----------|-------------|-------|
| **Custom Prisma** | $0 | Infrastructure scales with your Supabase plan |
| **CASL** | $0 | No external service |
| **Permit.io Community** | $0 | Usually too constrained at 100 teams — verify current limits before committing |
| **Permit.io Startup** | $5/mo | 100 tenant limit — fits exactly |
| **Permit.io Pro** | $25/mo | If > 100 tenants or need SoC2 audit logs |
| **WorkOS AuthKit** | $0 | Still within 1M users free tier |
| **WorkOS + SSO** | ~$1,250/mo | If 10 enterprise SSO connections needed |
| **Clerk free** | $0 | 100 MROs fits exactly; 20 members/org limit applies without B2B add-on |
| **Clerk B2B add-on** | $25+/mo | Pro plan + $1/MAO after 100; needed for unlimited members, verified domains, custom roles |
| **Supabase RLS** | $0 | Still viable (not recommended with Prisma) |

**Winner at 100 teams:** Custom Prisma (free). Permit.io Startup ($5) is cost-effective if you need managed policies. Clerk's free tier fits exactly at 100 orgs but caps members at 20; add the B2B add-on ($1/MAO) for more.

---

### Scenario: 1,000 Teams

| Approach | Monthly Cost | Notes |
|----------|-------------|-------|
| **Custom Prisma** | $0 (+DB query optimization time) | No direct cost; may need DB indexes and pagination |
| **CASL** | $0 | No service cost; ability evaluation is CPU-local |
| **Permit.io Startup** | $5+/mo | Usually too constrained here; Pro is the safer default at 1,000 teams |
| **Permit.io Pro** | $25+/mo | 20,000 tenant limit — fits; SoC2 included |
| **WorkOS AuthKit** | $0 | Still within 1M users free tier |
| **WorkOS + SSO** | ~$5,000–12,500/mo | If 40–100 enterprise SSO connections |
| **Clerk free tier** | Not viable | 100 MRO limit — must add B2B Authentication add-on |
| **Clerk Pro + B2B add-on** | ~$925/mo | $25 Pro + $900 in MAO fees (900 × $1) for 1,000 organizations |

**Winner at 1,000 teams:** Custom Prisma ($0). Permit.io Pro ($25) is extremely competitive for managed policy enforcement. Clerk's new $1/MAO pricing makes 1,000 organizations cost ~$925/mo (Pro plan + 900 MAO fees).

---

## Detailed Cost Breakdown

### Permit.io

| Tier | Price | MAU | Tenants | Key Features |
|------|-------|-----|---------|--------------|
| Community | Free | n/a | n/a | Core authorization models, embeddable interfaces, unlimited PDP microservices |
| Startup | $5+/mo | 25,000 | 100 | + GitOps CI/CD, extended audit logs, 5 environments |
| Pro | $25+/mo | 50,000 | 20,000 | + SoC2 Type II, dedicated support, 21-day audit retention, 50 environments |
| Enterprise | Custom | Unlimited | Unlimited | + HIPAA/GDPR/CCPA, on-prem, custom SLA |

### WorkOS

| Feature | Price |
|---------|-------|
| AuthKit (User Management) | Free up to 1M MAU; $2,500/mo per additional 1M |
| SSO connections (1–15) | $125/connection/mo |
| SSO connections (16–30) | $100/connection/mo (20% off) |
| SSO connections (31–50) | $80/connection/mo (36% off) |
| Directory Sync (1–15) | $125/connection/mo |
| Radar (fraud protection) | Free first 1K checks; $100/mo per 50K |
| Audit Logs | $5/org/mo (1-month retention); +$50/org/mo for 12-month retention; +$75/org/mo for SIEM streaming |
| Custom Domain | $99/mo |

**Key insight:** WorkOS is free until an enterprise customer demands SSO. First SSO connection = $125/mo. This is a viable "pay as you scale" model for B2B SaaS.

### Clerk

*(Pricing updated Feb 5, 2026 — first major update since 2023)*

| Tier | Price | Includes |
|------|-------|---------|
| Free | $0 | 50K MAUs, 100 MROs, up to 20 members/org, invitations, custom permissions |
| Pro | $25/mo | Enterprise-grade auth (SAML, OIDC); $0.02/MAU after 10K MAUs |
| B2B Authentication add-on | $1/MAO after first 100 | Unlimited org members, verified domains, custom roles, Role Sets, auto-invitations |
| Business | $250/mo (annual) | SOC2, priority support, 10 seats |

**MAO (Monthly Active Organization) cost at scale:**
- 100 orgs: included free (with any plan)
- 500 orgs: ~$400/mo in MAO fees (+ B2B add-on base at Pro)
- 1,000 orgs: ~$900/mo in MAO fees (+ Pro plan = ~$925/mo total)

---

## Total Cost of Ownership (18 months)

Includes developer time estimates at $150/hr:

| Approach | Setup (hrs) | Maintenance (hrs/yr) | Service Cost (18mo, 100 teams) | Dev Cost | **Total 18mo** |
|----------|------------|----------------------|---------------------------------|----------|----------------|
| Custom Prisma | 8–16 hrs | 2–4 hrs/yr | $0 | $1,800–$3,300 | **$1,800–$3,600** |
| CASL + Custom | 10–20 hrs | 4–6 hrs/yr | $0 | $2,250–$4,500 | **$2,250–$4,500** |
| Permit.io Startup | 4–8 hrs | 1–2 hrs/yr | $90 (18mo × $5) | $900–$1,500 | **$990–$1,590** |
| WorkOS (no SSO) | 16–24 hrs | 4–8 hrs/yr | $0 | $3,600–$6,000 | **$3,600–$6,000** |
| Clerk Pro + B2B add-on | 8–16 hrs | 2–4 hrs/yr | $450 (18mo × $25) | $1,800–$3,300 | **$2,250–$3,750** |

**Conclusion:** Custom Prisma has the highest upfront dev cost but the lowest total cost at scale. Permit.io Startup offers the best value if you want managed policy enforcement. Clerk's Feb 2026 pricing ($25/mo Pro + $1/MAO) makes small-org usage much cheaper — but cost scales linearly once you exceed 100 active organizations.

---

## When Managed Services Pay Off

| Signal | Recommended Action |
|--------|-------------------|
| Enterprise customer asks for SSO | Add WorkOS SSO ($125/connection) on top of Custom Prisma team model |
| Non-developers need to manage permissions | Switch to Permit.io Pro |
| Team can't maintain custom auth code | Migrate to Clerk (accept higher cost) |
| HIPAA/SOC2 audit requirement | Permit.io Enterprise or WorkOS (audit logs add-on) |
| > 100K users, multi-region | WorkOS or Clerk (managed infra) |
