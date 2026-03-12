# CI/CD — Migration Guide

## Overview

This guide covers migration paths between deployment platforms: moving from one hosting provider to another while preserving uptime, environment configuration, and database continuity.

---

## Migration 1: Vercel → Docker Self-Host (Coolify or VPS)

### Why Migrate

- Vercel costs growing with traffic (bandwidth, function invocations)
- Need WebSockets or long-running background jobs Vercel can't support
- Want more control over infrastructure
- Team has DevOps capacity

### Pre-Migration Checklist

```
[ ] Document all environment variables from Vercel dashboard
[ ] Note Vercel-specific features in use (Edge Config, KV, Blob, AI Gateway, Deployment Protection)
[ ] Export any Vercel KV data if used
[ ] Identify any vercel-specific npm packages or APIs
[ ] Set up monitoring/alerting for new host before cutover
```

### Step 1: Enable Standalone Output

Add to `next.config.ts` (if not already present):

```typescript
const nextConfig: NextConfig = {
  output: "standalone",
};
```

Commit and verify `npm run build` produces `.next/standalone/`.

### Step 2: Create Dockerfile

Use the multi-stage Dockerfile from `examples.md`. Test locally:

```bash
docker build \
  --build-arg NEXT_PUBLIC_SUPABASE_URL=$NEXT_PUBLIC_SUPABASE_URL \
  --build-arg NEXT_PUBLIC_SUPABASE_ANON_KEY=$NEXT_PUBLIC_SUPABASE_ANON_KEY \
  -t saas-app:migration-test .

docker run --env-file .env.local -p 3001:3000 saas-app:migration-test
# Test on port 3001 while prod still runs on Vercel
```

### Step 3: Provision New Host

**Option A: Coolify on Hetzner CX22**

```bash
# Create Hetzner account → create server (Ubuntu 24.04, CX22)
# Install Coolify
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

**Option B: Direct VPS with docker-compose**

```bash
# Install Docker on VPS
sudo apt update && sudo apt install -y docker.io docker-compose-plugin
sudo systemctl enable --now docker
```

### Step 4: Deploy to New Host (Parallel to Vercel)

Deploy to new host with your current production domain pointing at Vercel. Use a test subdomain for the new host:

```
staging.yourdomain.com → new Docker/Coolify host
yourdomain.com → Vercel (still production)
```

Test all critical paths on staging:
- Sign in / sign up
- Dashboard access
- Subscription checkout
- Polar webhook (update POLAR_WEBHOOK_SECRET pointing to staging temporarily)
- `/api/health` response

### Step 5: DNS Cutover

Once staging is verified:

```bash
# Lower DNS TTL 24h before cutover (e.g., set to 60 seconds)
# On cutover day:
# Update A record: yourdomain.com → new host IP
# Keep Vercel deployment active for 24h (rollback option)
```

### Step 6: Decommission Vercel

After 48h with no issues:

```bash
# Remove Vercel integration
vercel remove <project-name>

# Or keep project inactive (no cost if not deployed to)
```

### Watch Out For

| Issue | Mitigation |
|-------|-----------|
| Vercel Edge Middleware behavior | Test middleware on Docker — no Edge runtime restrictions |
| `@vercel/analytics` package | Remove or replace with Plausible/Umami |
| `@vercel/og` (OG image generation) | Replace with `satori` directly |
| Vercel Serverless → Docker | Max function duration limit no longer applies |

---

## Migration 2: Railway → Coolify

### Why Migrate

- Railway costs growing because usage is consistently above the included Hobby or Pro credit
- Want to self-host and reduce variable billing
- Need more control over build process

### Step 1: Export Railway Environment Variables

In Railway: Service → Variables → Export as `.env` file, or copy manually.

Save to `.env.production.railway` (not committed):

```bash
railway variables --service web > .env.production.railway
```

### Step 2: Provision Coolify

Same as Migration 1 Step 3 above.

### Step 3: Configure Coolify with Railway Env Vars

Import environment variables from `.env.production.railway` into Coolify dashboard.

### Step 4: Point Database to Existing Instance

If using Supabase for your database (as this boilerplate is configured), no database migration is needed — just update connection strings in Coolify env vars to match Railway's values.

If using Railway Postgres:

```bash
# Export Railway Postgres data
railway connect postgresql
pg_dump -h localhost -U postgres <db_name> > railway_backup.sql

# Import to new Postgres (Coolify-provisioned or Supabase)
psql $NEW_DATABASE_URL < railway_backup.sql
```

### Step 5: Parallel Testing

Same approach as Migration 1: use a staging subdomain to verify Coolify deployment before DNS cutover.

### Step 6: Cancel Railway Subscription

After successful cutover:
- Railway dashboard → Settings → Danger Zone → Delete Project
- Cancel Railway subscription

---

## Migration 3: GitHub Actions → GitLab CI

### Why Migrate

- Moving git hosting from GitHub to GitLab
- GitLab's built-in container registry, runners, and CD are appealing
- Organization uses GitLab for compliance reasons

### Step 1: Map GitHub Actions Concepts to GitLab CI

| GitHub Actions | GitLab CI Equivalent |
|---------------|---------------------|
| `.github/workflows/ci.yml` | `.gitlab-ci.yml` |
| `jobs` | `stages` + `jobs` |
| `secrets` | GitLab CI/CD Variables |
| `actions/checkout@v4` | Built-in (automatic) |
| `actions/setup-node@v4` | `image: node:20-alpine` |
| `actions/cache@v4` | `cache:` directive |
| GitHub Container Registry | GitLab Container Registry (`$CI_REGISTRY`) |
| Environments | GitLab Environments |

### Step 2: Create `.gitlab-ci.yml`

```yaml
stages:
  - lint
  - build
  - deploy

variables:
  NODE_VERSION: "20"

.node-base:
  image: node:20-alpine
  before_script:
    - npm ci
    - npx prisma generate
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/
      - .next/cache/

lint:
  extends: .node-base
  stage: lint
  script:
    - npm run lint
    - npm run type-check
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "main"

build:
  extends: .node-base
  stage: build
  script:
    - npm run build
  variables:
    NEXT_PUBLIC_SUPABASE_URL: $NEXT_PUBLIC_SUPABASE_URL
    NEXT_PUBLIC_SUPABASE_ANON_KEY: $NEXT_PUBLIC_SUPABASE_ANON_KEY
    DATABASE_URL: $DATABASE_URL
    PAYMENT_GATEWAY: mock
  artifacts:
    paths:
      - .next/
    expire_in: 1 hour
  rules:
    - if: $CI_COMMIT_BRANCH == "main"

deploy-docker:
  stage: deploy
  image: docker:24
  services:
    - docker:24-dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - |
      docker build \
        --build-arg NEXT_PUBLIC_SUPABASE_URL=$NEXT_PUBLIC_SUPABASE_URL \
        --build-arg NEXT_PUBLIC_SUPABASE_ANON_KEY=$NEXT_PUBLIC_SUPABASE_ANON_KEY \
        -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA \
        -t $CI_REGISTRY_IMAGE:latest .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - docker push $CI_REGISTRY_IMAGE:latest
    - |
      ssh $DEPLOY_USER@$DEPLOY_HOST "
        docker pull $CI_REGISTRY_IMAGE:latest &&
        cd /opt/saas-app &&
        docker compose up -d --no-deps app &&
        docker image prune -f
      "
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
  environment:
    name: production
    url: https://yourdomain.com
```

### Step 3: Migrate Secrets

GitHub Secrets → GitLab CI/CD Variables:

1. GitLab: Project → Settings → CI/CD → Variables
2. Add all variables from GitHub Secrets
3. Mark sensitive variables as "Masked" and "Protected"

### Step 4: Update Repository References

```bash
# Update git remote
git remote set-url origin https://gitlab.com/your-org/your-repo.git

# Push all branches and tags
git push --all origin
git push --tags origin
```

### Step 5: Update Webhooks

If Polar or Supabase webhooks pointed at GitHub Actions triggers, update them to point to the new GitLab CI pipeline or your deployment URL.

---

## Migration 4: Single Environment → Multi-Environment (Preview + Staging + Production)

### Why Migrate

- Team grows, need isolated staging environment
- Want per-PR preview environments for testing
- Need to separate production database from test data

### Environment Architecture

```
PR branch → Preview deploy (ephemeral, auto-created/deleted)
develop  → Staging (persistent, uses staging DB/Supabase project)
main     → Production (uses prod DB/Supabase project)
```

Platform notes:
- Vercel gives you preview deployments automatically from Git.
- Railway now combines `railway.toml` defaults with dashboard-managed PR environments.
- Coolify supports pull request deployments directly from the UI and API.

### Step 1: Create Separate Supabase Projects

Create three Supabase projects:
- `saas-app-preview` (shared for all previews, or per-PR)
- `saas-app-staging`
- `saas-app-production`

### Step 2: Structure GitHub Secrets by Environment

GitHub: Repository → Settings → Environments → Create three environments:
- `preview`
- `staging`
- `production`

Set environment-specific secrets in each (different `DATABASE_URL`, `SUPABASE_*` values per environment).

### Step 3: Update GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
jobs:
  deploy-staging:
    if: github.ref == 'refs/heads/develop'
    environment: staging
    # uses staging secrets

  deploy-production:
    if: github.ref == 'refs/heads/main'
    environment: production
    needs: [lint, build, test]
    # uses production secrets — requires manual approval

  deploy-preview:
    if: github.event_name == 'pull_request'
    environment: preview
    # uses preview secrets
```

### Step 4: Run Separate Migrations per Environment

```yaml
- name: Run migrations (staging)
  env:
    DATABASE_URL: ${{ secrets.STAGING_DIRECT_URL }}
  run: npx prisma migrate deploy
```

### Step 5: Update Polar Webhook URLs

Create separate Polar webhook endpoints per environment:
- Preview: `https://preview.yourdomain.com/api/webhooks/polar`
- Staging: `https://staging.yourdomain.com/api/webhooks/polar`
- Production: `https://yourdomain.com/api/webhooks/polar`

Each environment needs its own `POLAR_WEBHOOK_SECRET`.
