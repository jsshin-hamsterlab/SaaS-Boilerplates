# CI/CD Platform Comparison

> Last updated: March 2026. Prices and features reflect current official docs and pricing pages.

## Quick Reference Table

| Platform | Deployment Model | Free Tier | Starting Paid | Preview Deployments | DB Integration | Next.js Support |
|----------|-----------------|-----------|--------------|--------------------|--------------:|----------------|
| **Vercel** | Managed serverless / edge | Hobby (personal / non-commercial) | Pro from $20/member/mo | Yes, per branch / PR | External (Supabase, Neon, PlanetScale) | First-class |
| **GitHub Actions** | CI runner (pairs with deploy) | Public repos free; private repos get 2,000 min on Free | Team from $4/user/mo | Via workflow + deploy target | N/A (executes scripts) | Any via scripts |
| **Docker** | Container (self-managed) | Docker itself is free | VPS from ~$6/mo | Via CI + tagged images | Sidecar or external | Full control |
| **Coolify** | Self-hosted PaaS | Self-hosted free forever | Cloud base plan from $5/mo | Yes, including PR deployments | PostgreSQL, MySQL, Redis, MongoDB built in | Yes |
| **Railway** | Managed container PaaS | Trial plus Free plan with $1/mo credit | Hobby from $5 minimum usage | Yes, via PR environments | PostgreSQL, MySQL, Redis, MongoDB | Yes |

---

## 1. Vercel

**Model**: Managed serverless and edge platform built around the Next.js deployment workflow.

### How It Works

Vercel connects directly to your Git provider, builds your Next.js app on its infrastructure, creates a preview deployment for each branch or PR, and promotes protected branches to production.

### Strengths

- Best-in-class Next.js deployment experience
- Automatic preview deployments
- Built-in deployment protection and shareable links
- Easy environment variable and domain management
- Strong CDN and platform-level caching story

### Weaknesses

- Compute, bandwidth, and image costs can rise with traffic
- Edge or platform-specific behavior can create vendor lock-in
- Still not ideal for long-lived sockets or queue-style workers
- Hobby remains a personal / non-commercial tier

### Pricing Notes (2026)

| Plan | Cost | Notes |
|------|------|------|
| Hobby | Free | Personal / non-commercial, single member |
| Pro | From $20/member/month | Includes $20 usage credit and higher platform limits |
| Enterprise | Custom | Security, compliance, enterprise controls |

**Important update**:
- Older docs that say "60s on Hobby, 300s on Pro" are outdated for many new projects.
- With Fluid Compute enabled by default, function duration guidance is now materially higher.

### Best For

Teams wanting the fastest path from Git push to production for a Next.js app.

---

## 2. GitHub Actions

**Model**: CI runner system. It is not a hosting platform by itself, but it pairs well with Vercel, Docker, Coolify, Railway, or any custom deploy target.

### How It Works

You define `.github/workflows/*.yml` files. GitHub runs jobs on hosted or self-hosted runners when pushes, PRs, schedules, or manual triggers fire.

### Strengths

- Tight PR / branch-protection integration
- Flexible enough to run lint, type-check, build, tests, migrations, and deploys
- Good secrets and environment support
- Large marketplace ecosystem
- Self-hosted runners are still commonly used for custom infrastructure or cost control

### Weaknesses

- YAML-heavy for complex pipelines
- Requires a separate deployment target
- Debugging failed pipelines is slower than Git-native managed deploy platforms
- Billing details differ by plan, runner OS, and runner size

### Pricing Notes (2026)

| Plan | Included private-repo minutes | Artifact storage | Cost |
|------|-------------------------------|------------------|------|
| Free | 2,000 | 500 MB | $0 |
| Team | 3,000 | 2 GB | $4/user/mo |
| Enterprise Cloud | 50,000 | 50 GB | $21/user/mo |
| Public repos | Unlimited standard usage | N/A | Free |

**Billing notes**:
- Linux counts 1x against included minutes, Windows 2x, macOS 10x.
- Self-hosted runners are still documented as free to use.
- GitHub announced a March 2026 cloud-platform charge affecting Actions billing, but current official billing docs still describe self-hosted usage as free, so treat older "fee is already active" statements with caution.

### Best For

Any team using GitHub that wants reliable CI regardless of deploy platform.

---

## 3. Docker

**Model**: Build a container image, push it to a registry, deploy it wherever you want.

### How It Works

You package the app with a `Dockerfile`, build and push the image in CI, then deploy it to a VPS, ECS, Cloud Run, Coolify, Railway, or another container host.

### Strengths

- Maximum portability
- Reproducible builds
- No hosting vendor lock-in
- Easy to move between providers later

### Weaknesses

- Highest DevOps overhead
- You own health checks, rollbacks, scaling, and host maintenance
- Requires a container registry and runtime infrastructure

### Pricing Notes

| Host | Starting Cost |
|------|-------------|
| Hetzner CX22 | ~$5-6/mo |
| DigitalOcean Basic | $6/mo |
| Fly.io small shared instance | ~$2-3/mo |
| AWS ECS Fargate small task | ~$10-15/mo |

### Best For

Teams that want portability or already have container infrastructure.

---

## 4. Coolify

**Model**: Open-source self-hosted PaaS. You run Coolify on infrastructure you control and get a Heroku-like deployment experience.

### How It Works

Install Coolify on a VPS, connect your Git provider, choose Dockerfile or Nixpacks builds, then let Coolify handle deploys, domains, SSL, logs, and add-on services.

### Strengths

- Self-hosted control plane is free forever
- Great balance between control and PaaS ergonomics
- Built-in databases and service templates
- Pull request preview deployments are supported
- Flat infrastructure costs instead of seat-based hosting pricing

### Weaknesses

- You still manage the VPS and uptime
- Not as turnkey as Vercel
- Scaling and operational maturity are still your responsibility

### Pricing Notes (2026)

| Option | Cost | Notes |
|--------|------|------|
| Self-hosted Coolify | Free forever | Full feature set on your own infrastructure |
| Coolify Cloud | $5/mo base | Includes 2 connected servers, then +$3/additional server |
| Your VPS | ~$5-6/mo and up | Still paid separately |

### Best For

Teams that want a PaaS-like workflow while keeping hosting costs low and infra under their control.

---

## 5. Railway

**Model**: Managed container PaaS with simple repo-based deploys and usage-based billing.

### How It Works

Connect your repo, let Railway build with Railpack by default (or a Dockerfile if present), configure services and variables, then deploy with managed domains, logs, and service-level settings.

### Strengths

- Very easy repo-to-deploy workflow
- Trial, Free, Hobby, and Pro tiers give more flexibility than older docs suggest
- Good collaboration story for small teams
- Built-in data services and service-level variables
- PR environments are supported

### Weaknesses

- Less control than Docker or Coolify
- No Vercel-style edge CDN experience
- Costs become usage-sensitive as traffic or service count grows

### Pricing Notes (2026)

| Plan | Cost | Notes |
|------|------|------|
| Trial | $0 | $5 one-time credit for 30 days |
| Free | $0 | $1/month resource credit after trial |
| Hobby | Minimum $5/month | Includes $5/month usage, single developer workspace |
| Pro | Minimum $20/month | Includes $20/month usage, unlimited workspace seats |
| Enterprise | Custom | Compliance and enterprise support |

### Best For

Indie developers and small teams that want managed infrastructure without self-hosting.

---

## Decision Matrix

| Scenario | Best Choice |
|----------|------------|
| Next.js team, fastest DX, budget available | Vercel |
| Need CI on every PR regardless of deploy target | GitHub Actions |
| Want full infra control and portability | Docker + GitHub Actions |
| Cost-sensitive, comfortable with one VPS | Coolify |
| Want managed PaaS, simple Git-push deploys | Railway |
| Enterprise, compliance, dedicated infra | Vercel Enterprise or custom cloud infra |

## Other 2026 Competitors Worth Watching

### Cloudflare Workers / Pages

- Strong edge-first alternative
- Good for globally distributed traffic
- Better fit when your app is comfortable with Workers runtime constraints

### Render

- Useful middle ground between Vercel and full self-hosting
- Simpler managed container hosting than running your own VPS
