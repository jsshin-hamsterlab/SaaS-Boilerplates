# Admin Panel - Cost Comparison

Last verified against current vendor pricing pages on March 12, 2026.

## Summary Table

| Approach | Software cost | What actually drives spend |
|----------|---------------|----------------------------|
| **Custom admin** | $0/month | Engineering time |
| **next-admin** | $0/month | Engineering time for auth, RBAC, and polish |
| **AdminJS** | $0/month core | Addons, consulting, or separate-service ops |
| **React Admin OSS** | $0/month | API work and UI integration |
| **React Admin Enterprise** | From about EUR 135/month | Number of developers on the license |
| **Refine framework** | $0/month | Engineering time |
| **Refine AI builder** | Separate paid product | Token/credit tier |
| **Retool** | Seat-based plus agent/runtime surfaces | Builders, end users, external users, agents |

## Detailed Pricing

### Custom admin (shadcn/ui + Prisma + Server Actions)

| Item | Price |
|------|-------|
| shadcn/ui | Free |
| Prisma Client 6 | Free |
| Supabase Auth integration | Included in existing stack |
| `@tanstack/react-table`, Recharts | Free / MIT |
| shadcn/ui chart components (replaces Tremor) | Free / MIT |

Typical cost profile:

- Basic internal admin: 1-2 engineer days.
- Production-ready admin with audit, exports, and bulk actions: 3-5 engineer days.
- Ongoing monetary cost: effectively zero beyond normal app hosting.

### next-admin (`@premieroctet/next-admin@8.4.2`)

| Item | Price |
|------|-------|
| Package | Free, MIT |
| Prisma model CRUD | Included |
| Custom pages / auth wrappers | Engineering time |

Best viewed as a time-saver, not a paid platform.

### AdminJS (`adminjs@7.8.17`)

| Item | Price |
|------|-------|
| Core framework | Free, MIT |
| Prisma adapter | Free |
| Official server adapters | Free |
| Premium addons | One-time purchase, varies |
| Consulting | $4,000 / 40 hours |
| Development package | $9,600 / 160 hours |

Notes:

- AdminJS monetizes through marketplace addons and services, not a recurring per-seat SaaS fee.
- If you run it as a separate service, remember to include operational cost for another deployable Node app.

### React Admin (`react-admin@5.14.4`)

Community Edition:

| Item | Price |
|------|-------|
| `react-admin` | Free, MIT |
| OSS modules | Free |

Enterprise Edition:

| Plan | Price signal |
|------|--------------|
| Small | Starts around EUR 135/month |
| Medium | Starts around EUR 290/month |
| Large | Starts around EUR 590/month |

Notes:

- Pricing is developer-seat oriented, not end-user oriented.
- Enterprise cost can be rational if you would otherwise build RBAC, audit log, and advanced admin modules yourself.

### Refine (`@refinedev/core@5.0.10`)

Framework:

| Item | Price |
|------|-------|
| `@refinedev/core` | Free, MIT |
| `@refinedev/nextjs-router` | Free |
| `@refinedev/supabase` | Free |

Refine AI builder pricing page data currently exposes these tiers:

| Tier | Credits | Monthly price |
|------|---------|---------------|
| Starter | 300 | $0 |
| Pro | 1,500 | $20 |
| Pro 3K | 3,000 | $40 |
| Pro 6K | 6,000 | $80 |
| Pro 9K | 9,000 | $120 |
| Pro 15K | 15,000 | $200 |
| Pro 20K | 20,000 | $266 |
| Pro 40K | 40,000 | $533 |

Important:

- Those paid tiers are for the refine.dev AI builder workflow, not for deploying the open-source framework.
- If you are only adopting Refine as an admin framework in your app, software cost stays at $0.

### Retool

Retool pricing spans multiple products:

- Apps: per seat (standard users vs. end users priced separately).
- Workflows: per run.
- Agents: per hour.

Current plan pricing (verified March 2026):

| Plan | Standard user | End user | Workflow runs/mo | Agent hours/mo |
|------|--------------|----------|-----------------|----------------|
| Free | $0 | $0 | 500 | 20 (up to 5 users) |
| Team | $12/month | $7/month | 5,000 | Billed separately |
| Business | $65/month | $18/month | More included | Billed separately |
| Enterprise | Custom | Custom | Custom | Custom |

Important caveats:

- **Standard users** build or edit apps/workflows. **End users** only interact with UIs — they cost less.
- External users and agent/runtime usage can change the effective bill significantly.
- Annual billing is typically ~20% cheaper than monthly.
- Retool can be cheap for a tiny ops team and expensive once many internal users or AI workflows are involved.

## 3-Year TCO Heuristic

Assume a small SaaS team, one or two admins, and a fully loaded engineering rate of $100/hour.

| Approach | Rough year-1 cost | Why |
|----------|-------------------|-----|
| Custom admin | $1,600-$4,000 | 16-40 hours of engineering |
| next-admin | $400-$1,600 | Fast CRUD plus auth/polish work |
| AdminJS | $1,600-$4,000 | Setup + separate service overhead |
| React Admin OSS | $2,000-$5,000 | API work plus UI integration |
| React Admin Enterprise | License + API work | Lower feature build cost, higher recurring spend |
| Refine | $2,000-$5,000 | Framework wiring plus UI work |
| Retool | $0 to several hundred/month | Depends on seats and runtime surfaces |

## Budget-Based Recommendation

| Budget shape | Best fit |
|-------------|----------|
| Minimize recurring spend | Custom admin or next-admin |
| Minimize engineering hours right now | next-admin or Retool |
| Already have admin APIs and want enterprise modules | React Admin |
| Want free framework software with more structure than custom | Refine |
| Need a separate ops tool for non-engineers | Retool |
