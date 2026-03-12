# CI/CD — Code Examples

## Vercel Configuration (`vercel.json`)

```json
{
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm ci",
  "functions": {
    "src/app/api/webhooks/**": {
      "maxDuration": 30
    },
    "src/app/api/**": {
      "maxDuration": 10
    }
  },
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "X-Frame-Options", "value": "DENY" }
      ]
    }
  ],
  "rewrites": [],
  "redirects": []
}
```

**Notes for this boilerplate**:
- `@polar-sh/sdk` is in `serverExternalPackages` in `next.config.ts` — Vercel handles this automatically
- Webhook endpoint needs higher timeout (polar webhooks can be slow)
- No custom `outputDirectory` needed; Next.js standalone output is auto-detected

---

## GitHub Actions: CI Workflow (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint-and-typecheck:
    name: Lint & Type Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Generate Prisma client
        run: npx prisma generate
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}

      - name: Run ESLint
        run: npm run lint

      - name: Run TypeScript type check
        run: npm run type-check

  build:
    name: Build
    runs-on: ubuntu-latest
    needs: lint-and-typecheck
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Generate Prisma client
        run: npx prisma generate
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}

      - name: Build Next.js application
        run: npm run build
        env:
          # Required for Next.js build (NEXT_PUBLIC_ vars baked in at build time)
          NEXT_PUBLIC_SUPABASE_URL: ${{ secrets.NEXT_PUBLIC_SUPABASE_URL }}
          NEXT_PUBLIC_SUPABASE_ANON_KEY: ${{ secrets.NEXT_PUBLIC_SUPABASE_ANON_KEY }}
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          # Mock values for build-time only (not used at runtime in CI)
          PAYMENT_GATEWAY: mock
          UPSTASH_REDIS_REST_URL: ""
          UPSTASH_REDIS_REST_TOKEN: ""

      - name: Upload build artifacts
        uses: actions/upload-artifact@v4
        with:
          name: nextjs-build
          path: .next/
          retention-days: 1
```

---

## GitHub Actions: Deploy to Vercel (`.github/workflows/deploy.yml`)

```yaml
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    name: Deploy to Vercel
    runs-on: ubuntu-latest
    environment: production
    permissions:
      contents: read
    env:
      VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
      VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Pull Vercel project settings
        run: npx vercel pull --yes --environment=production --token=${{ secrets.VERCEL_TOKEN }}

      - name: Build Vercel deployment artifacts
        run: npx vercel build --prod --token=${{ secrets.VERCEL_TOKEN }}
        env:
          NEXT_PUBLIC_SITE_URL: ${{ secrets.NEXT_PUBLIC_SITE_URL }}
          NEXT_PUBLIC_SUPABASE_URL: ${{ secrets.NEXT_PUBLIC_SUPABASE_URL }}
          NEXT_PUBLIC_SUPABASE_ANON_KEY: ${{ secrets.NEXT_PUBLIC_SUPABASE_ANON_KEY }}
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          DIRECT_URL: ${{ secrets.DIRECT_URL }}
          PAYMENT_GATEWAY: mock
          UPSTASH_REDIS_REST_URL: ""
          UPSTASH_REDIS_REST_TOKEN: ""

      - name: Run database migrations
        run: npx prisma migrate deploy
        env:
          # Use DIRECT_URL for migrations (bypasses connection pooler)
          DATABASE_URL: ${{ secrets.DIRECT_URL }}

      - name: Deploy prebuilt output to Vercel
        id: deploy
        run: echo "deployment_url=$(npx vercel deploy --prebuilt --prod --token=${{ secrets.VERCEL_TOKEN }})" >> "$GITHUB_OUTPUT"

      - name: Health check
        run: |
          sleep 10
          curl -fsS "${{ steps.deploy.outputs.deployment_url }}/api/health"
```

**Why this changed**:
- `amondnet/vercel-action` is no longer the best default. Prefer Vercel's first-party CLI flow: `vercel pull` → `vercel build` → `vercel deploy --prebuilt`.
- If your build depends on Vercel System Environment Variables, prefer Git-based Vercel deployments instead of `--prebuilt`.

---

## GitHub Actions: Docker Build + Push (`.github/workflows/docker.yml`)

```yaml
name: Docker Build & Deploy

on:
  push:
    branches: [main]
    tags: ['v*']

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push:
    name: Build & Push Docker Image
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata for Docker
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=sha,prefix=sha-

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          build-args: |
            NEXT_PUBLIC_SUPABASE_URL=${{ secrets.NEXT_PUBLIC_SUPABASE_URL }}
            NEXT_PUBLIC_SUPABASE_ANON_KEY=${{ secrets.NEXT_PUBLIC_SUPABASE_ANON_KEY }}

  deploy:
    name: Deploy to VPS via SSH
    runs-on: ubuntu-latest
    needs: build-and-push
    environment: production

    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.DEPLOY_KEY }}
          script: |
            cd /opt/saas-app
            docker pull ghcr.io/${{ github.repository }}:main
            docker compose up -d --no-deps app
            docker compose exec -T app npx prisma migrate deploy
            docker image prune -f
```

---

## Dockerfile (Multi-stage Next.js)

```dockerfile
# Stage 1: Dependencies
FROM node:20-alpine AS deps
RUN apk add --no-cache libc6-compat openssl
WORKDIR /app

COPY package.json package-lock.json ./
COPY prisma ./prisma/

RUN npm ci --omit=dev
# Generate Prisma client for the target OS (linux/alpine)
RUN npx prisma generate

# Stage 2: Builder
FROM node:20-alpine AS builder
RUN apk add --no-cache libc6-compat openssl
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Build-time environment variables (NEXT_PUBLIC_ only)
ARG NEXT_PUBLIC_SUPABASE_URL
ARG NEXT_PUBLIC_SUPABASE_ANON_KEY
ENV NEXT_PUBLIC_SUPABASE_URL=$NEXT_PUBLIC_SUPABASE_URL
ENV NEXT_PUBLIC_SUPABASE_ANON_KEY=$NEXT_PUBLIC_SUPABASE_ANON_KEY

# Required for Prisma during build
ENV DATABASE_URL="postgresql://placeholder:placeholder@localhost:5432/placeholder"

RUN npm run build

# Stage 3: Runner
FROM node:20-alpine AS runner
RUN apk add --no-cache libc6-compat openssl
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# Copy only the standalone output
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
COPY --from=builder /app/prisma ./prisma
COPY --from=deps /app/node_modules/.prisma ./node_modules/.prisma
COPY --from=deps /app/node_modules/@prisma ./node_modules/@prisma

USER nextjs

EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
```

**Required in `next.config.ts`**:
```typescript
const nextConfig: NextConfig = {
  output: "standalone",  // ← enables standalone build for Docker
  // ...existing config
};
```

---

## docker-compose.yml (Local Dev + Production)

```yaml
version: '3.9'

services:
  app:
    image: ghcr.io/your-org/saas-app:main
    # For local dev, build from source:
    # build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      DATABASE_URL: ${DATABASE_URL}
      DIRECT_URL: ${DIRECT_URL}
      NEXT_PUBLIC_SUPABASE_URL: ${NEXT_PUBLIC_SUPABASE_URL}
      NEXT_PUBLIC_SUPABASE_ANON_KEY: ${NEXT_PUBLIC_SUPABASE_ANON_KEY}
      SUPABASE_SERVICE_ROLE_KEY: ${SUPABASE_SERVICE_ROLE_KEY}
      POLAR_WEBHOOK_SECRET: ${POLAR_WEBHOOK_SECRET}
      UPSTASH_REDIS_REST_URL: ${UPSTASH_REDIS_REST_URL}
      UPSTASH_REDIS_REST_TOKEN: ${UPSTASH_REDIS_REST_TOKEN}
      PAYMENT_GATEWAY: ${PAYMENT_GATEWAY:-mock}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: saas_dev
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Optional: local Redis for rate limiting
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --maxmemory 128mb --maxmemory-policy allkeys-lru

volumes:
  postgres_data:
```

---

## .dockerignore

```
# Dependencies (rebuilt in Docker)
node_modules
npm-debug.log*

# Next.js build output
.next
out

# Environment files (never in image)
.env
.env.local
.env.*.local

# Development
.git
.gitignore
README.md
CLAUDE.md
*.md

# Editor
.vscode
.idea
*.swp

# OS
.DS_Store
Thumbs.db

# CI
.github

# Prisma migrations (included separately)
# prisma/migrations — keep this (migrations run at deploy time)

# Tests
**/*.test.ts
**/*.spec.ts
__tests__
coverage
```

---

## Coolify Deployment Configuration

Coolify is UI-driven — no config file required for basic deployments. For advanced settings, use environment variables in the Coolify dashboard.

**Recommended Coolify settings for this boilerplate**:

```
Build Pack: Dockerfile (if Dockerfile exists) or Nixpacks (auto-detect)
Base Directory: /
Build Command: npm run build
Start Command: node server.js  (for standalone output)
Port: 3000
Health Check Path: /api/health
Health Check Interval: 30s
```

**Pre-deploy command** (run migrations before starting):

```bash
npx prisma migrate deploy
```

Set in Coolify: Service → Advanced → Pre-deployment command.

**Preview deploy trigger via API**:

```bash
curl -H "Authorization: Bearer ${COOLIFY_TOKEN}" \
  "https://your-coolify-host/api/v1/deploy?uuid=${COOLIFY_APP_UUID}&pr=true&force=true"
```

**Environment Variables in Coolify**:

Set all variables from `.env.sample` in the Coolify dashboard under Service → Environment Variables. Mark sensitive values (keys, secrets) as "Secret" to prevent them from appearing in logs.

---

## Railway Setup (`railway.toml`)

```toml
[build]
builder = "RAILPACK"
buildCommand = "npm run build"

[deploy]
startCommand = "node .next/standalone/server.js"
healthcheckPath = "/api/health"
healthcheckTimeout = 300
restartPolicyType = "ON_FAILURE"
restartPolicyMaxRetries = 3

preDeployCommand = "npx prisma migrate deploy"
```

---

## Environment Variable Management Best Practices

### 1. Never commit secrets

```bash
# .gitignore — ensure these are always excluded
.env
.env.local
.env.*.local
```

### 2. Use different values per environment

```
.env.local          → local development
Vercel/Railway UI   → staging and production
GitHub Secrets      → CI/CD pipeline
```

### 3. Validate required variables at startup

Add to `src/lib/env.ts`:

```typescript
const required = [
  "DATABASE_URL",
  "NEXT_PUBLIC_SUPABASE_URL",
  "NEXT_PUBLIC_SUPABASE_ANON_KEY",
  "SUPABASE_SERVICE_ROLE_KEY",
] as const;

for (const key of required) {
  if (!process.env[key]) {
    throw new Error(`Missing required environment variable: ${key}`);
  }
}
```

### 4. Separate build-time from runtime variables

```typescript
export const publicEnv = {
  siteUrl: process.env.NEXT_PUBLIC_SITE_URL,
  supabaseUrl: process.env.NEXT_PUBLIC_SUPABASE_URL,
  supabaseAnonKey: process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY,
} as const;
```

Only `NEXT_PUBLIC_*` values should flow into client bundles. Keep `DATABASE_URL`, `DIRECT_URL`, and `SUPABASE_SERVICE_ROLE_KEY` server-only.

### 5. Database migrations in CD — use DIRECT_URL

```bash
# Wrong: DATABASE_URL may be a pooled connection (pgBouncer/Supabase pooler)
# Migrations can fail on pooled connections
DATABASE_URL=postgresql://...pooler...

# Correct: DIRECT_URL bypasses the pooler
DIRECT_URL=postgresql://...direct...
npx prisma migrate deploy  # uses DIRECT_URL when set
```
