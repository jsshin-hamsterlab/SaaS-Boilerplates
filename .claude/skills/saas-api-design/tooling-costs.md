# Tooling Costs

Cost breakdown for API tooling, gateways, monitoring, and licensing relevant to each approach in this boilerplate. Figures reflect publicly available information as of early 2026.

<!-- NEEDS_MANUAL_REVIEW: All pricing below should be verified against vendor pricing pages before committing to a plan. SaaS pricing changes frequently. -->

---

## REST Route Handlers — No Additional Cost

REST route handlers use Next.js built-ins. The only costs are your hosting platform.

| Resource | Cost |
|----------|------|
| Next.js route handlers | Free (included in framework) |
| Zod validation | Free (MIT) |
| `@asteasolutions/zod-to-openapi` | Free (MIT) |
| Swagger UI React | Free (Apache 2.0) |

**Total additional tooling cost: $0**

Hosting costs depend on your platform (see saas-infra skill for Vercel/Railway/Coolify comparison).

---

## tRPC 11.x

All tRPC packages are free and open source.

| Package | License | Cost |
|---------|---------|------|
| `@trpc/server` | MIT | Free |
| `@trpc/client` | MIT | Free |
| `@trpc/react-query` | MIT | Free |
| `@tanstack/react-query` v5 | MIT | Free |
| `superjson` | MIT | Free |

<!-- NEEDS_MANUAL_REVIEW: Verify tRPC 11.x is the current stable release at https://trpc.io -->

**Total additional tooling cost: $0**

No SaaS hosted services required. tRPC is pure library code running in your Next.js app.

---

## GraphQL Yoga 5.x

All GraphQL Yoga packages are free and open source under the MIT license.

| Package | License | Cost |
|---------|---------|------|
| `graphql-yoga` | MIT | Free |
| `graphql` | MIT | Free |
| `graphql-code-generator` (optional) | MIT | Free |
| Altair GraphQL Client (desktop) | MIT | Free |

<!-- NEEDS_MANUAL_REVIEW: Verify graphql-yoga 5.x is current stable at https://the-guild.dev/graphql/yoga-server -->

**Total additional tooling cost: $0**

GraphQL Yoga runs entirely in your Next.js app. No GraphQL gateway service is required.

---

## Apollo Server 4 + Apollo Studio

Apollo Server itself is free. Apollo Studio (the hosted GraphQL management platform) has a paid tier.

| Service | Free Tier | Paid Tier |
|---------|-----------|-----------|
| `@apollo/server` (self-hosted) | Free (MIT) | — |
| `@as-integrations/next` | Free (MIT) | — |
| Apollo Studio — Serverless | Free (schema checks, explorer) | — |
| Apollo Studio — Dedicated | — | ~$449/month (Dedicated plan) <!-- NEEDS_MANUAL_REVIEW --> |
| Apollo Router (for federation) | Free (self-hosted) | — |
| Apollo GraphOS (cloud router) | Free up to 10M operations/month | ~$0.03–$0.05 per 1000 ops above limit <!-- NEEDS_MANUAL_REVIEW --> |

For a single-service SaaS using this boilerplate, Apollo Studio's free tier (schema explorer, schema checks via CI, operation metrics) is sufficient.

Apollo Federation becomes relevant only when you split into multiple GraphQL subgraph services. At the boilerplate stage, this is not needed.

<!-- NEEDS_MANUAL_REVIEW: Apollo pricing at https://www.apollographql.com/pricing -->

---

## OpenAPI Tooling

### Spec Generation

| Tool | License | Cost |
|------|---------|------|
| `@asteasolutions/zod-to-openapi` | MIT | Free |
| `swagger-ui-react` | Apache 2.0 | Free |
| `redoc` (alternative UI) | MIT | Free |
| `openapi-typescript` (client gen) | MIT | Free |

### Hosted API Documentation

Optionally host your generated spec on a documentation platform:

| Platform | Free Tier | Paid Tier |
|----------|-----------|-----------|
| Swagger Hub | 1 public API | From ~$75/month (Team) <!-- NEEDS_MANUAL_REVIEW --> |
| Redocly | OSS (self-hosted) | From ~$60/month (cloud hosting) <!-- NEEDS_MANUAL_REVIEW --> |
| Stoplight | Free (1 project, public) | From ~$49/month <!-- NEEDS_MANUAL_REVIEW --> |
| readme.io | — | From ~$99/month <!-- NEEDS_MANUAL_REVIEW --> |

For most SaaS projects at the boilerplate stage, self-hosting the spec at `/api/v1/openapi.json` with the free Swagger UI or Redoc is sufficient.

<!-- NEEDS_MANUAL_REVIEW: Verify current pricing at https://swagger.io/tools/swaggerhub/pricing/, https://redocly.com/pricing, https://stoplight.io/pricing -->

---

## API Gateway Costs

If you need a dedicated API gateway in front of Next.js (advanced use case):

| Service | Free Tier | Paid Starting Point |
|---------|-----------|---------------------|
| Vercel WAF / Edge Middleware | Included in Vercel plans | See Vercel pricing <!-- NEEDS_MANUAL_REVIEW --> |
| AWS API Gateway (REST) | 1M calls/month free for 12 months | ~$3.50 per million calls <!-- NEEDS_MANUAL_REVIEW --> |
| AWS API Gateway (HTTP) | 1M calls/month free for 12 months | ~$1.00 per million calls <!-- NEEDS_MANUAL_REVIEW --> |
| Kong Gateway (self-hosted) | Free (OSS) | — |
| Kong Konnect (cloud) | Free (up to 1M requests) | From ~$250/month <!-- NEEDS_MANUAL_REVIEW --> |
| Apigee (Google Cloud) | No free tier | From ~$0.01 per 1000 calls <!-- NEEDS_MANUAL_REVIEW --> |
| Zuplo (Next.js native) | Free (10K requests/day) | From ~$10/month <!-- NEEDS_MANUAL_REVIEW --> |

For the SaaS boilerplate, Vercel's built-in edge middleware handles rate limiting and auth at the CDN layer without a separate API gateway. A gateway is only needed when:
- You have multiple backend services to proxy
- You need advanced traffic management (circuit breakers, canary deployments)
- You sell API access and need usage-based billing at the gateway level

<!-- NEEDS_MANUAL_REVIEW: Verify pricing at https://aws.amazon.com/api-gateway/pricing/, https://konghq.com/pricing, https://zuplo.com/pricing -->

---

## API Monitoring Costs

Monitoring your API endpoints in production:

| Service | Free Tier | Paid Starting Point | Notes |
|---------|-----------|---------------------|-------|
| Axiom | 500 GB ingest/month free | From ~$25/month | Integrates with Next.js via `next-axiom` |
| BetterStack (Uptime) | 10 monitors free | From ~$24/month | Ping `GET /api/health` every minute |
| Sentry | 5K errors/month free | From ~$26/month | Catches unhandled route handler errors |
| Datadog | 14-day trial | From ~$15/host/month | Full APM; overkill for early-stage SaaS |
| Highlight.io | 500 sessions/month free | From ~$50/month | Full-stack session replay + error tracking |

<!-- NEEDS_MANUAL_REVIEW: Verify current pricing at vendor sites. See saas-monitoring skill for a deeper comparison. -->

---

## Cost Summary by Approach

| Approach | Tooling Cost | Hosting Cost | Monitoring Cost |
|----------|-------------|-------------|-----------------|
| REST | $0 | Platform cost | Optional |
| tRPC | $0 | Platform cost | Optional |
| GraphQL Yoga | $0 | Platform cost | Optional |
| Apollo (+ Studio free) | $0 | Platform cost | Optional |
| OpenAPI | $0 (self-host docs) | Platform cost | Optional |

All five approaches have $0 mandatory tooling cost. Costs arise from:
1. Optional hosted documentation platforms ($0–$99/month)
2. Optional API gateway services (usually not needed for single-service SaaS)
3. API monitoring (free tiers cover early-stage usage)

**Recommendation for this boilerplate**: Start with $0 tooling (REST or tRPC + self-hosted OpenAPI spec). Add BetterStack uptime monitoring on the free tier to ping `GET /api/health`. Upgrade monitoring only after reaching production traffic.
