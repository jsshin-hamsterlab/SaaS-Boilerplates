# Notification — Pricing Reference

Volume-based cost comparison. All prices reflect 2025–2026 public pricing pages.

---

## Free Tier Comparison

| Provider | Free Tier | Limits | Expiry |
|----------|-----------|--------|--------|
| **Novu** | 10,000 workflow runs/month | 1 team member, 1 environment, 100 subscribers | None |
| **OneSignal** | Free push/email/in-app tier | Unlimited mobile push, web push to 10k subscribers per send, 10k email sends/mo | None |
| **FCM** | Free always | No messaging volume limits | None |
| **Knock** | 10,000 messages/month | 500 monthly active users | None |
| **Engagespot** | 10,000 event triggers/month | Managed inbox + workflow tooling; paid plans from $15/mo | None |

**FCM** is the only permanently free unlimited option, but requires the most implementation work.
**Novu** is still the best self-hosted and open-source orchestration choice, but its free cloud tier is much smaller than older 30k-event guides suggest.

---

## Monthly Cost by Volume

### 1,000 notifications/month

| Provider | Cost | Plan | Notes |
|----------|------|------|-------|
| Novu | $0 | Free | Well within 10k workflow runs |
| OneSignal | $0 | Free | Unlimited push |
| FCM | $0 | Free | Always free |
| Knock | $0 | Developer | Within 10k messages |
| Engagespot | $0 | Launch | Within 10k event triggers |

At 1,000 notifications/month, all providers are free.

### 10,000 notifications/month

| Provider | Cost | Plan | Notes |
|----------|------|------|-------|
| Novu | $30/mo | Pro | Free caps at 10k workflow runs |
| OneSignal | $0 | Free | Push is unlimited |
| FCM | $0 | Free | — |
| Knock | $0 | Developer | Within 10k messages |
| Engagespot | $0 | Launch | Free tier is trigger-based, not subscriber-based |

At 10k/month, Knock and Engagespot can still stay free if you remain within their MAU/trigger caps. Novu usually moves to `Pro` once you cross 10k workflow runs.

### 50,000 notifications/month

| Provider | Cost | Plan | Notes |
|----------|------|------|-------|
| Novu | $30/mo+ | Pro / Business | 30k included on Pro; confirm the current upgrade path once you exceed that |
| OneSignal | $19/mo+ | Growth | Usage billing starts once you need paid channels/features |
| FCM | $0 | Free | — |
| Knock | $250/mo | Starter | Exceeds 10k Developer limit |
| Engagespot | $15/mo+ | Starter / Scale | Paid plans start at $15/mo; Scale is contact sales |

### 100,000 notifications/month

| Provider | Cost | Plan | Notes |
|----------|------|------|-------|
| Novu | $250/mo | Business | Includes 250k workflow runs |
| OneSignal | Variable | Growth | Channel-based pricing by subscribers, MAUs, email, and SMS |
| FCM | $0 | Free | — |
| Knock | $250/mo + overages | Starter | $0.005/message over 50k → +$250 overage = ~$500 |
| Engagespot | Custom | Scale | Contact sales once Launch volume is insufficient |

### 500,000 notifications/month

| Provider | Estimated Cost | Notes |
|----------|---------------|-------|
| Novu | $250/mo (Business, 250k) + custom | Enterprise above 250k workflow runs |
| OneSignal | Contact sales | Paid channels and enterprise negotiation dominate here |
| FCM | $0 | — |
| Knock | Contact sales (Enterprise) | Volume-based custom pricing |
| Engagespot | Contact sales (Enterprise) | — |

FCM remains free at any volume, but only covers push — no in-app feed, no workflow orchestration.

---

## OneSignal Growth Plan Usage-Based Breakdown

Growth plan pricing is channel-specific and changes more often than the other providers, so re-check OneSignal's calculator before committing:

| Channel | Unit | Cost |
|---------|------|------|
| Mobile push | Per monthly active user (MAU) | usage-based |
| Web push | Per web push subscriber | usage-based |
| Email | Per 1,000 sends beyond included allotment | usage-based |
| SMS | Per message / market | usage-based |

**Example at 10,000 web push subscribers:**
- Base: starts at $19/mo
- Web push overage depends on the current calculator and contract terms
- **Total: estimate from the live pricing calculator before launch**

**Example at 50,000 mobile MAUs:**
- Base: starts at $19/mo
- Mobile push cost depends on MAUs, add-ons, and retention features enabled
- **Total: confirm against the current calculator**

OneSignal's paid tiers scale significantly with subscriber count and paid-channel usage. At higher MAU counts, treat the pricing calculator as the source of truth and expect sales involvement.

---

## Knock Overage Calculation

Starter plan ($250/mo) includes 50,000 messages. Overage: $0.005/message.

| Monthly Messages | Base Cost | Overage | Total |
|----------------|-----------|---------|-------|
| 50,000 | $250 | $0 | $250 |
| 100,000 | $250 | $250 | $500 |
| 250,000 | $250 | $1,000 | $1,250 |
| 500,000 | Custom (Enterprise) | — | Contact |

---

## Self-Hosted Novu Cost Estimation

Self-hosting Novu requires infrastructure for the application, database, cache, and queue.

### Minimum (small team, < 10k notifications/day)

| Component | Service | Cost/month |
|-----------|---------|-----------|
| App server | Hetzner CX32 (4 vCPU, 8GB) | ~$15/mo |
| MongoDB | MongoDB Atlas M10 | ~$57/mo |
| Redis | Upstash Redis (already in stack) | $0–$10/mo |
| PostgreSQL | Supabase (already in stack) | $0/mo |
| **Total** | | **~$72–82/mo** |

### Medium (50k–200k notifications/day)

| Component | Service | Cost/month |
|-----------|---------|-----------|
| App servers (2x) | Hetzner CX42 | ~$60/mo |
| MongoDB | Atlas M30 | ~$190/mo |
| Redis | Upstash or Redis Cloud | ~$30/mo |
| Load balancer | Hetzner LB | ~$6/mo |
| **Total** | | **~$286/mo** |

Compare: Novu Business managed = $250/mo for 250k workflow runs. Self-hosted at medium scale is comparable or more expensive once ops time is factored in.

**Self-hosting is cost-effective when**:
- Volume > 1M events/month (managed would require Enterprise pricing)
- Data residency requirements prevent using managed services
- Team has existing infrastructure expertise

---

## Cost Summary: Which Provider at Which Stage?

| Stage | Recommended | Monthly Cost | Reason |
|-------|-------------|-------------|--------|
| MVP (0–10k notifications) | OneSignal Free, FCM, or Engagespot Launch | $0 | Best free options depending on push-only vs inbox needs |
| Early growth (10k–50k) | Novu Pro or Knock Developer/Starter | $30–$250 | Novu is cheapest orchestration step-up; Knock wins on polish |
| Growth (50k–250k) | Novu Business or Knock Starter | $250+ | Multi-channel orchestration at fixed-ish pricing |
| Scale (250k–1M) | Novu Enterprise, OneSignal paid, or Knock Enterprise | Custom | Negotiate volume pricing based on your dominant channel |
| Push-only at scale | FCM + custom inbox | $0 infra + eng time | Cheapest raw transport, highest product/ops burden |
