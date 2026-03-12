# /ci-cd

## Overview

This skill configures production-ready CI/CD pipelines and deployment infrastructure for the SaaS boilerplate. It compares managed, container, and self-hosted approaches, then scaffolds the chosen pipeline while preserving the boilerplate's Next.js 16 App Router, Prisma 6, Supabase, and environment-variable patterns.

## Decision Flowchart

```
What matters most to you?
│
├─ Fastest time to production, minimal DevOps?
│   └─ Vercel ✅ RECOMMENDED for most teams
│       - Best Next.js-native deployment experience
│       - Preview deployments per branch / PR
│       - Deployment protection and shareable preview links
│
├─ Need full control over CI steps (lint, type-check, build, migrations)?
│   └─ GitHub Actions (pairs with any deploy target)
│       - Private repos include 2,000 / 3,000 / 50,000 minutes by plan
│       - Public repos remain free
│       - Self-hosted runners are still viable and commonly used
│
├─ Want containerized, portable deployments?
│   └─ Docker + GitHub Actions
│       - Deploy anywhere (VPS, ECS, Cloud Run, Coolify, Railway)
│       - Full reproducibility
│       - More DevOps overhead
│
├─ Want self-hosted PaaS on your own VPS?
│   └─ Coolify
│       - Self-hosted control plane is free forever
│       - Cloud control plane pricing is now base-plan driven, not flat per-server only
│       - Pull request deployments and managed add-ons are available
│
└─ Want managed container hosting with simple repo-based deploys?
    └─ Railway
        - Railpack build system by default
        - Trial + Free + Hobby + Pro pricing
        - PR environment overrides and easy team collaboration
```

## Deployment Model Comparison

### Managed Serverless (Vercel)
```
Git push → Build (Vercel infra) → Deploy
                                   ↓
                              Preview URL
                              Production URL
```
- No server management
- First-class Git integration for previews and promotions
- New projects use Fluid Compute by default, so older 60s/300s timeout guidance is often stale
- Best for: teams that want the fastest, least-friction Next.js deployment path

### Container (Docker + any host)
```
Git push → GitHub Actions → Docker build → Push to registry
                                              ↓
                                         Deploy to host
                                    (VPS / ECS / Cloud Run / Coolify / Railway)
```
- Full control and portability
- Reproducible builds across environments
- Best for: teams with DevOps experience or existing container infrastructure

### Self-Hosted PaaS (Coolify)
```
Git push → Coolify detects change → Build on your server → Deploy
```
- Open-source PaaS on your own VPS
- Self-hosted is free; Cloud pricing now starts with a base plan that includes connected servers
- Best for: cost-sensitive teams wanting PaaS ergonomics without Vercel-style seat pricing

### Managed Container PaaS (Railway)
```
Git push → Railway builds → Deploys as service
```
- Usage-based billing with trial and free entry points
- Railpack default build flow, Dockerfile when you need more control
- Best for: teams wanting Heroku-like simplicity with modern DX

## Project State Scan

Before configuring CI/CD, this skill checks:

1. `package.json` — available scripts (`build`, `lint`, `type-check`)
2. `.env.sample` / `.env.sample.en` — required environment variables to configure as secrets
3. `prisma/schema.prisma` — database migration commands and `directUrl`
4. `next.config.ts` — custom build configuration such as `serverExternalPackages`
5. Existing CI files: `.github/workflows/`, `Dockerfile`, `docker-compose.yml`
6. Git remote — detect GitHub, GitLab, or other

## Required Environment Variables for CI/CD

These variables from `.env.sample` should be wired into the right place:

| Variable | Used In | Required For |
|----------|---------|-------------|
| `NEXT_PUBLIC_SITE_URL` | Auth redirects, canonical URLs | Build + runtime |
| `DATABASE_URL` | Prisma runtime queries | Build + runtime |
| `DIRECT_URL` | Prisma migrations | CI/CD + one-off jobs |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase browser/server clients | Build + runtime |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase browser client | Build + runtime |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side admin operations | Runtime only |
| `POLAR_ACCESS_TOKEN` | Billing API calls | Runtime only |
| `POLAR_WEBHOOK_SECRET` | Webhook verification | Runtime only |
| `POLAR_ORGANIZATION_ID` | Polar organization-scoped actions | Runtime only |
| `POLAR_STARTER_PRODUCT_ID` | Starter plan checkout mapping | Runtime only |
| `POLAR_PRO_PRODUCT_ID` | Pro plan checkout mapping | Runtime only |
| `POLAR_ENVIRONMENT` | Sandbox vs production billing mode | Runtime only |
| `UPSTASH_REDIS_REST_URL` | Rate limiting | Runtime only |
| `UPSTASH_REDIS_REST_TOKEN` | Rate limiting | Runtime only |
| `ADMIN_EMAILS` | Admin bootstrap logic | Runtime only |

## Interactive Setup Flow

### Step 1: Choose Platform

```
Which deployment platform?

  1. Vercel          — Recommended. Best Next.js-native deploy flow.
  2. GitHub Actions  — CI layer. Pair with Vercel, Docker, Coolify, or Railway.
  3. Docker          — Portable container workflow.
  4. Coolify         — Self-hosted PaaS on your own VPS.
  5. Railway         — Managed container PaaS with usage-based pricing.

Enter choice [1]:
```

### Step 2: CI Pipeline

```
Configure GitHub Actions CI (lint, type-check, build)?
This runs on every PR regardless of deploy target. [Y/n]:
```

### Step 3: Environment Layout

```
Which environments?

  1. production only
  2. production + staging
  3. production + staging + preview-per-PR

Enter choice [3]:
```

### Step 4: Database Migrations

```
Run Prisma migrations automatically in CD pipeline? [Y/n]:
Note: Requires DIRECT_URL (bypasses connection pooler).
```

## Files Created

| File | Purpose |
|------|---------|
| `.github/workflows/ci.yml` | CI: lint, type-check, build on every PR |
| `.github/workflows/deploy.yml` | CD: run migrations and deploy with the platform's first-party CLI |
| `Dockerfile` | Multi-stage Next.js standalone container image |
| `docker-compose.yml` | Local dev or VPS deployment stack |
| `.dockerignore` | Exclude local state, secrets, and build noise from images |
| `vercel.json` | Optional Vercel runtime configuration |
| `railway.toml` | Railway build / deploy configuration |

## Pipeline Stages

### CI (runs on every PR)

```
┌─────────┐    ┌──────────┐    ┌──────────┐
│  Lint   │ → │Type Check│ → │  Build   │
│(eslint) │    │  (tsc)   │    │(next build)
└─────────┘    └──────────┘    └──────────┘
```

### CD (runs on protected branches)

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Build   │ → │Migrate DB│ → │  Deploy  │ → │  Verify  │
│(platform)│   │ (DIRECT_) │   │(CLI / UI)│   │(health)  │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
```

## Rollback Strategies

| Platform | Rollback Method |
|----------|----------------|
| Vercel | Promote the previous deployment from the dashboard or CLI |
| Railway | Redeploy a previous deployment |
| Coolify | Roll back to a previous deployment / commit |
| Docker | Repoint the image tag in compose / infra manifests |

## Safety Protocol

```bash
# Test build locally before configuring CI
npm run build

# Validate Prisma schema
npx prisma validate

# Test Docker build locally when using container deploys
docker build -t saas-boilerplate:test .
docker run -p 3000:3000 --env-file .env.local saas-boilerplate:test
```

## Troubleshooting

See `faq.md` for detailed Q&A. Quick reference:

| Issue | Fix |
|-------|-----|
| Build fails on `prisma generate` | Keep `postinstall: "prisma generate"` or run `npx prisma generate` before build |
| Missing env vars in build | Check all `NEXT_PUBLIC_*` vars are set in platform secrets |
| Prisma migrate fails in CD | Use `DIRECT_URL` instead of pooled `DATABASE_URL` |
| Docker container exits immediately | Check standalone output, runtime env vars, and `CMD ["node","server.js"]` |
| Vercel function timeout | Re-check Fluid Compute defaults and move long work out of request paths |
