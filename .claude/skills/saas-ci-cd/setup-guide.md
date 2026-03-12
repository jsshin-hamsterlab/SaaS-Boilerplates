# CI/CD — Step-by-Step Setup Guide

## Prerequisites

- GitHub repository (public or private)
- `npm run build` passes locally
- `npm run type-check` passes locally
- `.env.sample` lists all required variables

---

## Platform A: Vercel

### Step 1: Install Vercel CLI

```bash
npm install -g vercel
vercel --version  # confirm install
```

### Step 2: Link Project

```bash
cd /path/to/your/project
vercel link
# Follow prompts: select team/account, name your project
```

This creates `.vercel/project.json` — add to `.gitignore`:

```bash
echo ".vercel" >> .gitignore
```

### Step 3: Set Environment Variables

```bash
# Set production variables
vercel env add DATABASE_URL production
vercel env add DIRECT_URL production
vercel env add NEXT_PUBLIC_SUPABASE_URL production
vercel env add NEXT_PUBLIC_SUPABASE_ANON_KEY production
vercel env add SUPABASE_SERVICE_ROLE_KEY production
vercel env add POLAR_WEBHOOK_SECRET production
vercel env add UPSTASH_REDIS_REST_URL production
vercel env add UPSTASH_REDIS_REST_TOKEN production
vercel env add PAYMENT_GATEWAY production
# Enter "polar" or "mock" for PAYMENT_GATEWAY

# Or set in bulk via dashboard: vercel.com/[team]/[project]/settings/environment-variables
```

### Step 4: Add `vercel.json`

Create `vercel.json` at project root:

```json
{
  "framework": "nextjs",
  "functions": {
    "src/app/api/webhooks/**": {
      "maxDuration": 30
    }
  }
}
```

### Step 5: Deploy

```bash
# Preview deployment
vercel

# Production deployment
vercel --prod
```

### Step 6: Configure GitHub Integration (recommended)

In Vercel dashboard: Project → Settings → Git → Connect GitHub repository.

From this point, every push to `main` deploys to production. Every PR gets a preview URL.

### Step 7: Add Prisma Migration to Deploy

Do not run `prisma migrate deploy` inside every Vercel `build` for this boilerplate. It is safer to run migrations in a dedicated CI step that only executes on protected branches:

```json
{
  "scripts": {
    "build": "prisma generate && next build",
    "postinstall": "prisma generate"
  }
}
```

Then run `npx prisma migrate deploy` from GitHub Actions, Railway `preDeployCommand`, or Coolify pre-deployment commands using `DIRECT_URL`.

### Verify

1. Push to main → Vercel dashboard shows deployment
2. Visit `https://your-app.vercel.app/api/health` → `{ "status": "ok" }`
3. Check Functions tab for any runtime errors

---

## Platform B: GitHub Actions

GitHub Actions is the CI layer — combine it with any deployment target.

### Step 1: Create Workflow Directory

```bash
mkdir -p .github/workflows
```

### Step 2: Add CI Workflow

Create `.github/workflows/ci.yml` (see `examples.md` for full content).

### Step 3: Add GitHub Secrets

In GitHub: Repository → Settings → Secrets and variables → Actions → New repository secret.

Add secrets:

| Secret Name | Value |
|------------|-------|
| `DATABASE_URL` | Pooled Supabase connection string |
| `DIRECT_URL` | Direct Supabase connection string (for migrations) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key |
| `VERCEL_TOKEN` | Vercel API token (if deploying to Vercel) |
| `VERCEL_ORG_ID` | Vercel org ID |
| `VERCEL_PROJECT_ID` | Vercel project ID |

**Get Vercel credentials**:

```bash
# Vercel token: vercel.com/account/tokens → Create Token
# Org and Project IDs: .vercel/project.json after running `vercel link`
cat .vercel/project.json
# {"orgId": "...", "projectId": "..."}
```

### Step 4: Enable Branch Protection

GitHub: Repository → Settings → Branches → Add rule for `main`:

- [x] Require a pull request before merging
- [x] Require status checks to pass before merging
  - Add: `Lint & Type Check`
  - Add: `Build`
- [x] Require branches to be up to date before merging

### Verify

1. Open a PR → GitHub Actions tab shows CI running
2. CI passes → green checkmark on PR
3. Merge to main → deploy workflow triggers

---

## Platform C: Docker

### Step 1: Enable Standalone Output

Add to `next.config.ts`:

```typescript
const nextConfig: NextConfig = {
  output: "standalone",
  // ...existing config
};
```

### Step 2: Create Dockerfile

Create `Dockerfile` at project root (see `examples.md` for full multi-stage Dockerfile).

### Step 3: Create `.dockerignore`

Create `.dockerignore` (see `examples.md`).

### Step 4: Test Local Docker Build

```bash
docker build \
  --build-arg NEXT_PUBLIC_SUPABASE_URL=your_url \
  --build-arg NEXT_PUBLIC_SUPABASE_ANON_KEY=your_key \
  -t saas-app:test .

docker run -p 3000:3000 \
  --env-file .env.local \
  saas-app:test
```

Visit `http://localhost:3000/api/health` — should return `{ "status": "ok" }`.

### Step 5: Create docker-compose.yml

Create `docker-compose.yml` (see `examples.md`).

### Step 6: Set Up GitHub Container Registry

```bash
# Create GitHub Personal Access Token with write:packages scope
# Set as GITHUB_TOKEN secret (automatically available in Actions)

# Or use Docker Hub:
# Set DOCKERHUB_USERNAME and DOCKERHUB_TOKEN as repo secrets
```

### Step 7: Add Docker GitHub Actions Workflow

Create `.github/workflows/docker.yml` (see `examples.md`).

### Step 8: Deploy to VPS

```bash
# On your VPS, initial setup:
sudo apt update && sudo apt install -y docker.io docker-compose-plugin

# Create app directory
sudo mkdir -p /opt/saas-app
sudo chown $USER /opt/saas-app

# Copy docker-compose.yml and .env to VPS
scp docker-compose.yml user@your-vps:/opt/saas-app/
scp .env.production user@your-vps:/opt/saas-app/.env

# Start
ssh user@your-vps "cd /opt/saas-app && docker compose up -d"
```

### Troubleshooting: Docker

**Prisma binary not found**:
```dockerfile
# Add to Dockerfile deps stage:
RUN apk add --no-cache openssl
# Ensure prisma generate runs after npm ci
```

**Container exits immediately**:
```bash
docker logs <container-id>
# Check for missing env vars or prisma errors
```

**Port conflict**:
```bash
# Check what's using port 3000
lsof -i :3000
# Or change host port in docker-compose.yml: "3001:3000"
```

---

## Platform D: Coolify (Self-Hosted)

### Step 1: Provision a VPS

Recommended: Hetzner CX22 (2 vCPU, 4 GB RAM, ~$6/mo) or DigitalOcean 2GB Basic.

Minimum for Coolify itself: 2 vCPU, 2 GB RAM. 4 GB recommended.

### Step 2: Install Coolify

```bash
# SSH into your VPS
ssh root@your-vps-ip

# Run Coolify installer
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

Coolify installs and starts. Access the dashboard at `http://your-vps-ip:8000`.

### Step 3: Connect GitHub Repository

1. Coolify dashboard → Sources → Add → GitHub App
2. Install GitHub App on your account/org
3. Select repositories to give Coolify access to

### Step 4: Create Application

1. Projects → New Project
2. Add new resource → Application
3. Select GitHub source → choose your repository
4. Build pack: Dockerfile (if you added one) or Nixpacks (auto)
5. Port: 3000
6. Domains: add your domain

### Step 5: Set Environment Variables

In Coolify: Application → Environment Variables → Add all variables from `.env.sample`.

Mark as "Secret" for sensitive values.

### Step 6: Set Pre-Deploy Command

Application → Advanced → Pre-deployment command:

```bash
npx prisma migrate deploy
```

### Step 7: Deploy

Click "Deploy" — Coolify builds and deploys. Watch logs in real-time.

### Step 8: Add Custom Domain + SSL

Application → Domains → Add domain. Coolify auto-provisions Let's Encrypt SSL.

### Verify

```bash
curl https://your-domain.com/api/health
# {"status":"ok"}
```

---

## Platform E: Railway

### Step 1: Create Railway Account

Sign up at railway.com. Install Railway CLI (optional):

```bash
npm install -g @railway/cli
railway login
```

### Step 2: Create Project from GitHub

1. Railway dashboard → New Project → Deploy from GitHub repo
2. Select your repository
3. Railway auto-detects Next.js via Railpack (or uses your Dockerfile if present)

### Step 3: Set Environment Variables

Railway dashboard: Project → Service → Variables → Add all required variables.

Or via CLI:

```bash
railway variables set DATABASE_URL="postgresql://..."
railway variables set DIRECT_URL="postgresql://..."
railway variables set NEXT_PUBLIC_SUPABASE_URL="https://..."
# ... etc
```

### Step 4: Add `railway.toml`

Create `railway.toml` at project root (see `examples.md`).

The `preDeployCommand` in `railway.toml` runs `prisma migrate deploy` before each deployment.

### Step 5: Add PostgreSQL (if not using Supabase)

Railway dashboard → Project → Add service → Database → PostgreSQL.

Railway sets `DATABASE_URL` automatically when you add a database to the same project.

### Step 6: Add Custom Domain

Railway: Project → Service → Settings → Domains → Generate Domain or add custom domain.

### Verify

```bash
railway status
railway logs
curl https://your-app.railway.app/api/health
```

---

## Shared: Health Check Endpoint

This boilerplate already includes `src/app/api/health/route.ts`. Use it as your post-deploy verification target:

```typescript
import { prisma } from "@/lib/prisma";
import { NextResponse } from "next/server";

export async function GET() {
  try {
    await prisma.$queryRaw`SELECT 1`;

    return NextResponse.json({
      status: "ok",
      timestamp: new Date().toISOString(),
    });
  } catch (err) {
    return NextResponse.json(
      { status: "error", message: "Database connection failed" },
      { status: 503 }
    );
  }
}
```
