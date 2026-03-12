# CI/CD — Frequently Asked Questions

## Preview Deployments

### Q: How do I get a preview URL for every pull request?

**A**: Each platform handles this differently:

**Vercel (automatic)**:
Connect your GitHub repo to Vercel. Every PR automatically gets a preview deployment, and you can layer Deployment Protection or Shareable Links on top when previews should not be fully public.

**Railway**:
Railway's current pattern is PR environments plus dashboard-level environment settings. Keep your shared defaults in `railway.toml`, then enable PR environments in the dashboard so Railway creates and cleans up preview deploys automatically.

**GitHub Actions + Coolify**:
Add a step to your PR workflow that triggers a Coolify pull request deployment:

```yaml
# .github/workflows/preview.yml
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  deploy-preview:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger Coolify preview deployment
        run: |
          curl \
            -H "Authorization: Bearer ${{ secrets.COOLIFY_TOKEN }}" \
            "https://your-coolify-host/api/v1/deploy?uuid=${{ secrets.COOLIFY_APP_UUID }}&pr=true&force=true"
```

**Docker on VPS (manual)**:
Create a second `docker-compose.staging.yml` that runs on a different port, deploy via SSH on PR push.

---

### Q: How do I share preview deployments with teammates who don't have accounts?

**A**: On Vercel, use Deployment Protection instead of custom middleware whenever possible. Standard Protection and Shareable Links are built for this use case.

For self-hosted previews (Docker, Coolify, custom reverse proxy), Basic Auth is still a reasonable fallback:

```typescript
// src/middleware.ts — add Basic Auth for preview environments
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  // Only apply Basic Auth on preview deployments
  if (process.env.PREVIEW_AUTH_ENABLED === "true") {
    const authHeader = request.headers.get("authorization");
    const expectedAuth = `Basic ${Buffer.from(
      `${process.env.PREVIEW_USER}:${process.env.PREVIEW_PASSWORD}`
    ).toString("base64")}`;

    if (authHeader !== expectedAuth) {
      return new NextResponse("Unauthorized", {
        status: 401,
        headers: { "WWW-Authenticate": 'Basic realm="Preview"' },
      });
    }
  }
  // ... rest of middleware
}
```

Set `PREVIEW_AUTH_ENABLED=true`, `PREVIEW_USER`, `PREVIEW_PASSWORD` only in the preview environment.

---

## Environment Variables

### Q: How do I manage different environment variables for development, staging, and production?

**A**: Use a layered approach:

```
.env                  → shared defaults (commit this, no secrets)
.env.local            → local overrides (never commit, add to .gitignore)
.env.staging          → staging values (never commit)
Platform secrets UI   → production values (Vercel/Railway/Coolify dashboard)
GitHub Secrets        → CI/CD values (GitHub repository secrets)
```

For this boilerplate, the pattern is:

```bash
# .env (committed — defaults only, no secrets)
PAYMENT_GATEWAY=mock
NODE_ENV=development

# .env.local (not committed — actual secrets for local dev)
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
# etc.
```

In CI, set the minimum required:
```yaml
env:
  DATABASE_URL: ${{ secrets.DATABASE_URL }}
  NEXT_PUBLIC_SUPABASE_URL: ${{ secrets.NEXT_PUBLIC_SUPABASE_URL }}
  NEXT_PUBLIC_SUPABASE_ANON_KEY: ${{ secrets.NEXT_PUBLIC_SUPABASE_ANON_KEY }}
  PAYMENT_GATEWAY: mock  # use mock in CI to avoid real payment calls
```

---

### Q: My build fails because `NEXT_PUBLIC_SUPABASE_URL` is not set in CI. How do I fix this?

**A**: `NEXT_PUBLIC_*` variables are baked into the JavaScript bundle at build time. They must be set as environment variables during the `next build` step — not just at runtime.

In GitHub Actions:

```yaml
- name: Build
  run: npm run build
  env:
    NEXT_PUBLIC_SUPABASE_URL: ${{ secrets.NEXT_PUBLIC_SUPABASE_URL }}
    NEXT_PUBLIC_SUPABASE_ANON_KEY: ${{ secrets.NEXT_PUBLIC_SUPABASE_ANON_KEY }}
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

In Vercel: set them in Project → Settings → Environment Variables, and ensure they're enabled for "Production" and "Preview" environments.

In Docker:

```dockerfile
ARG NEXT_PUBLIC_SUPABASE_URL
ARG NEXT_PUBLIC_SUPABASE_ANON_KEY
ENV NEXT_PUBLIC_SUPABASE_URL=$NEXT_PUBLIC_SUPABASE_URL
ENV NEXT_PUBLIC_SUPABASE_ANON_KEY=$NEXT_PUBLIC_SUPABASE_ANON_KEY
```

Pass at build time: `docker build --build-arg NEXT_PUBLIC_SUPABASE_URL=... .`

---

## Database Migrations

### Q: How do I run Prisma migrations automatically in my CD pipeline?

**A**: Run `prisma migrate deploy` as a pre-deploy step using `DIRECT_URL` (not the pooled `DATABASE_URL`).

**Why DIRECT_URL?** Supabase (and other hosted Postgres) use a connection pooler (PgBouncer) by default. Prisma's migration commands require a direct connection.

In `prisma/schema.prisma`:
```prisma
datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")       // pooled — for runtime queries
  directUrl = env("DIRECT_URL")         // direct — for migrations
}
```

In GitHub Actions:
```yaml
- name: Run database migrations
  run: npx prisma migrate deploy
  env:
    DATABASE_URL: ${{ secrets.DIRECT_URL }}  # use DIRECT_URL for migrations
```

In Vercel, prefer a separate migration step in GitHub Actions before the deploy, instead of running migrations during every `next build`.

In Railway `railway.toml`:
```toml
[deploy]
preDeployCommand = "npx prisma migrate deploy"
```

---

### Q: A migration failed halfway through in production. How do I recover?

**A**: Prisma migrations are transactional (for non-destructive operations). If the migration fails, Prisma rolls back automatically.

If the migration did partially apply:

```bash
# Check migration status
npx prisma migrate status

# If migration is marked as "failed":
npx prisma migrate resolve --rolled-back <migration-name>
# Then fix the migration SQL and re-run
```

For destructive migrations (dropping columns, changing types), always:

1. Test on staging first
2. Create a backup before production migration:
   ```bash
   pg_dump $PRODUCTION_DATABASE_URL > backup_$(date +%Y%m%d_%H%M%S).sql
   ```
3. Run with monitoring — watch error rates in your dashboard during migration

---

## Monorepo Support

### Q: Does this boilerplate support monorepo setups with Turborepo or Nx?

**A**: The boilerplate is a single Next.js app. To use it in a monorepo:

**With Turborepo**:

```bash
# Create monorepo structure
mkdir -p apps/web packages/ui

# Move boilerplate into apps/web
mv src apps/web/src
mv prisma apps/web/prisma
# etc.

# Create turbo.json at root
```

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "!.next/cache/**"]
    },
    "type-check": { "dependsOn": ["^build"] },
    "lint": {}
  }
}
```

**GitHub Actions with Turborepo**:

```yaml
- name: Build
  run: npx turbo run build --filter=web...
  env:
    TURBO_TOKEN: ${{ secrets.TURBO_TOKEN }}  # remote caching
    TURBO_TEAM: ${{ secrets.TURBO_TEAM }}
```

**Vercel with monorepo**:
Vercel auto-detects Turborepo monorepos. Set the root directory in Project → Settings → Root Directory to `apps/web`.

---

## Rollback Strategies

### Q: How do I roll back a bad production deployment?

**A**: Each platform has a different rollback mechanism:

**Vercel**:
```
Dashboard → Project → Deployments → find previous deployment → Promote to Production
```
Takes ~30 seconds. No code change or git revert needed.

**Railway**:
```
Service → Deployments → click on previous successful deployment → Redeploy
```

**Coolify**:
```
Application → Deployments → click on previous deployment → Rollback
```
Or via git:
```bash
git revert HEAD
git push origin main
# Coolify auto-deploys the revert commit
```

**Docker on VPS**:
```bash
# Pull and run the previous image tag
docker compose down
docker compose up -d app --no-deps
# Change image tag in docker-compose.yml to the previous SHA
# e.g., image: ghcr.io/org/repo:sha-abc123
docker compose up -d
```

### Q: What about database rollback when a migration was already deployed?

**A**: Database rollbacks are harder than app rollbacks. The safest strategies:

1. **Expand-contract pattern**: Never remove columns in the same migration that adds the replacement. First expand (add new column), deploy, then contract (remove old column) in a later deploy. This means the old app version still works.

2. **Blue-green database**: Rare for small teams, but snapshot your database before migration and restore from snapshot if needed.

3. **Revert the app, keep the migration**: If a migration is additive (new column, new table), you can roll back the app code while keeping the migration applied. The old app ignores the new column.

```bash
# Check what migration was applied
npx prisma migrate status

# For a destructive migration that needs reverting, write a new down migration
# (Prisma doesn't have automatic down migrations — write it manually)
npx prisma db execute --file ./prisma/rollback/20240315_rollback.sql
```

---

### Q: How do I set up automatic rollback if the health check fails after deploy?

**A**: Add a post-deploy health check step that triggers rollback on failure.

**GitHub Actions**:

```yaml
- name: Deploy to production
  id: deploy
  run: echo "deployment_url=$(npx vercel deploy --prebuilt --prod --token=${{ secrets.VERCEL_TOKEN }})" >> "$GITHUB_OUTPUT"

- name: Health check (retry 3 times)
  run: |
    for i in 1 2 3; do
      sleep 15
      HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" "${{ steps.deploy.outputs.deployment_url }}/api/health")
      if [ "$HTTP_STATUS" = "200" ]; then
        echo "Health check passed"
        exit 0
      fi
      echo "Attempt $i failed with status $HTTP_STATUS"
    done
    echo "Health check failed after 3 attempts"
    exit 1

- name: Rollback on failure
  if: failure()
  run: |
    # Vercel: promote previous deployment
    PREVIOUS_DEPLOYMENT=$(vercel ls --scope=your-team --token=$VERCEL_TOKEN \
      | grep "production" | head -2 | tail -1 | awk '{print $1}')
    vercel promote $PREVIOUS_DEPLOYMENT --token=$VERCEL_TOKEN
```

**Railway**: Railway supports automatic rollback on health check failure in the dashboard: Service → Settings → Enable rollback on deploy failure.

**Coolify**: Application → Advanced → Enable health check → set rollback policy.
