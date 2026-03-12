# [Skill Name] — Pricing Analysis

<!-- Target length: 100-200 lines -->
<!-- This file is read during step 4 of the SKILL.md workflow. -->
<!-- Purpose: cost modeling, pricing tiers, and help the user pick an economically sound option. -->
<!--
  NAMING NOTE:
  - Use "pricing.md" for skills that integrate external services with usage-based or subscription pricing
    (e.g., saas-billing, saas-email, saas-analytics, saas-monitoring, saas-search, saas-notification)
  - Rename to "tooling-costs.md" for skills that are primarily about tooling/infrastructure choices
    with no direct per-usage service cost (e.g., saas-testing, saas-ci-cd, saas-api-design, saas-security)
-->

> **Pricing accuracy**: All prices below were verified in [TODO: Month Year].
> Pricing changes frequently — always verify at the provider's official pricing page before committing.

---

## Cost Model Overview

TODO: 2-3 sentences describing the primary cost drivers for this category.
What metrics drive cost? (events, seats, API calls, storage, bandwidth, etc.)

**Key cost drivers**:
- TODO: Cost driver 1 (e.g., "Monthly active users")
- TODO: Cost driver 2 (e.g., "Number of events tracked")
- TODO: Cost driver 3 (e.g., "Data retention period")

---

## Pricing Summary Table

| Provider | Free Tier | Entry Paid | Growth | Enterprise | Pricing Model |
|----------|-----------|------------|--------|------------|---------------|
| TODO: Option A | TODO | TODO/mo | TODO/mo | Custom | TODO: per-event / per-seat / flat |
| TODO: Option B | TODO | TODO/mo | TODO/mo | Custom | TODO |
| TODO: Option C | TODO | TODO/mo | TODO/mo | Custom | TODO |
| TODO: Option D | TODO | TODO/mo | TODO/mo | Custom | TODO |
| TODO: Option E | TODO | TODO/mo | TODO/mo | Custom | TODO |

---

## Provider Pricing Details

### Option A — [Name]

**Pricing page**: TODO: URL (verified TODO: date)

| Tier | Price | Includes |
|------|-------|----------|
| Free | $0/mo | TODO: limits |
| TODO: Tier 1 | $TODO/mo | TODO: limits |
| TODO: Tier 2 | $TODO/mo | TODO: limits |
| Enterprise | Custom | TODO |

**Overage**: TODO: describe overage costs if applicable
**Annual discount**: TODO: e.g., "20% off with annual billing"

---

### Option B — [Name]

**Pricing page**: TODO: URL (verified TODO: date)

| Tier | Price | Includes |
|------|-------|----------|
| Free | $0/mo | TODO |
| TODO | $TODO/mo | TODO |
| Enterprise | Custom | TODO |

**Overage**: TODO
**Annual discount**: TODO

---

### Option C — [Name]

**Pricing page**: TODO: URL (verified TODO: date)

| Tier | Price | Includes |
|------|-------|----------|
| Free | $0/mo | TODO |
| TODO | $TODO/mo | TODO |
| Enterprise | Custom | TODO |

**Overage**: TODO
**Annual discount**: TODO

---

### Option D — [Name]

**Pricing page**: TODO: URL (verified TODO: date)

| Tier | Price | Includes |
|------|-------|----------|
| Free | $0/mo | TODO |
| TODO | $TODO/mo | TODO |
| Enterprise | Custom | TODO |

---

### Option E — [Name]

**Pricing page**: TODO: URL (verified TODO: date)

| Tier | Price | Includes |
|------|-------|----------|
| Free | $0/mo | TODO |
| TODO | $TODO/mo | TODO |
| Enterprise | Custom | TODO |

---

## Cost Modeling by Stage

### Early Stage (0–1,000 users)

TODO: Which option is most cost-effective at this stage, and why?

**Recommendation**: TODO: Option name
**Expected monthly cost**: TODO: $X–$Y
**Rationale**: TODO

### Growth Stage (1,000–50,000 users)

TODO: How does cost scale? When do free tiers run out?

**Recommendation**: TODO
**Expected monthly cost**: TODO
**Watch out for**: TODO: e.g., "per-seat pricing becomes expensive past 20 seats"

### Scale Stage (50,000+ users)

TODO: Enterprise or self-hosted considerations.

**Recommendation**: TODO
**Expected monthly cost**: TODO
**Negotiation tips**: TODO: e.g., "annual commitment typically gets 20-30% discount"

---

## Hidden Costs

TODO: List costs that are not obvious from the pricing page.

- TODO: Hidden cost 1 (e.g., "Data export fees")
- TODO: Hidden cost 2 (e.g., "Overage charges activate automatically without warning")
- TODO: Hidden cost 3 (e.g., "Support tier required for SLA guarantees")

---

## Self-Hosting Option

TODO: If a self-hosted option exists, describe the infrastructure cost estimate.

**Self-hostable**: TODO: Yes / No / Yes (open-source edition)

If yes:
- **Infrastructure cost**: TODO: e.g., "~$20–50/mo on a small VPS for up to X users"
- **Maintenance overhead**: TODO: describe ops burden
- **When it makes sense**: TODO: e.g., "when monthly SaaS bill exceeds $200/mo"

---

## Recommendation

TODO: Final cost-based recommendation.

**For most projects starting out**: TODO: Option name — free tier covers TODO, upgrade path is predictable.

**Avoid if**: TODO: describe when a provider's pricing model becomes a liability.
