# [Skill Name] — Setup Guide

<!-- Target length: 150-300 lines -->
<!-- This file is read during step 5 of the SKILL.md workflow. -->
<!-- Purpose: step-by-step setup instructions covering dashboard config, env vars, packages, and local testing. -->

## Prerequisites

Before starting, confirm:

- [ ] TODO: Prerequisite 1 (e.g., "Node.js 18+ installed")
- [ ] TODO: Prerequisite 2 (e.g., "saas-infra applied: DATABASE_URL set, Prisma Profile model exists")
- [ ] TODO: Prerequisite 3 (e.g., "Account created at service provider")
- [ ] Safety branch created: `git checkout -b saas-[name]-setup`

---

## Step 1: Create a [Provider] Account

TODO: Instructions for creating an account and reaching the relevant dashboard section.

1. Go to TODO: URL
2. TODO: Click / navigate to ...
3. TODO: Create project / organization / workspace

---

## Step 2: Get API Credentials

TODO: Instructions for finding and copying the credentials needed.

1. Navigate to **TODO: Settings → API** (or equivalent)
2. Copy the following values:

   | Variable | Where to Find |
   |----------|---------------|
   | `TODO_SERVICE_API_KEY` | TODO: path in dashboard |
   | `TODO_SERVICE_WEBHOOK_SECRET` | TODO: path in dashboard |
   | `TODO_SERVICE_ORG_ID` | TODO: path in dashboard |

3. Add them to `.env.local`:

```bash
TODO_SERVICE_API_KEY=your_key_here
TODO_SERVICE_WEBHOOK_SECRET=your_secret_here
TODO_SERVICE_ORG_ID=your_org_id_here
```

---

## Step 3: Install Dependencies

```bash
npm install TODO-package-name
# TODO: add any additional packages (e.g., dev dependencies)
# npm install -D TODO-dev-package
```

Verify installation:

```bash
npm ls TODO-package-name
```

---

## Step 4: Update Prisma Schema

TODO: If this skill requires DB schema changes, provide them here.
If no schema changes are needed, remove this step.

1. Open `prisma/schema.prisma`
2. Add the following model(s):

```prisma
// TODO: paste schema additions here
```

3. Run migration:

```bash
npm run db:migrate
# When prompted for migration name, enter: add_[feature_name]
```

4. Verify in Prisma Studio:

```bash
npm run db:studio
```

---

## Step 5: Create Library Files

TODO: List the files to create and what each does.

1. Create `src/lib/[name]/client.ts` — service client singleton
2. Create `src/lib/[name]/index.ts` — helper functions

See `examples.md` for the full file contents.

---

## Step 6: Configure Webhook (if applicable)

TODO: Remove this step if no webhook is needed.

1. In the provider dashboard, navigate to **TODO: Webhooks** section
2. Create a new webhook endpoint:
   - **URL**: `https://your-domain.com/api/webhooks/[name]`
   - **Events**: TODO: list which events to subscribe to
3. Copy the webhook signing secret to `.env.local`:

```bash
TODO_SERVICE_WEBHOOK_SECRET=whsec_...
```

4. Create the webhook route handler:

```bash
# File to create:
src/app/api/webhooks/[name]/route.ts
```

See `examples.md` Example 4 for the route handler implementation.

---

## Step 7: Add Server Actions

TODO: List the Server Actions to create.

1. Create `src/actions/[name].ts`
2. Add the required exports (see `examples.md` Example 3)
3. Run type check:

```bash
npm run type-check
```

---

## Step 8: Wire UI Components

TODO: Describe UI integration steps.

1. TODO: Create or modify page components
2. TODO: Add navigation links if needed
3. TODO: Update layout if needed

---

## Step 9: Local Testing

### Development Mode

TODO: Describe how to test in development (mock mode, test credentials, local tunnels, etc.)

```bash
# Start dev server
npm run dev

# TODO: Test the feature locally
# e.g., curl http://localhost:3000/api/[name]
```

### Webhook Testing (if applicable)

TODO: Instructions for testing webhooks locally (e.g., using a tunnel).

```bash
# Option 1: Use provider's CLI webhook forwarder
TODO: provider-cli listen --forward-to localhost:3000/api/webhooks/[name]

# Option 2: Use ngrok
ngrok http 3000
# Then update webhook URL in provider dashboard to: https://<ngrok-id>.ngrok.io/api/webhooks/[name]
```

---

## Step 10: Production Deployment

TODO: Production-specific checklist.

- [ ] Replace test/sandbox credentials with production credentials in environment variables
- [ ] Update webhook URL to production domain in provider dashboard
- [ ] TODO: Add any production-specific configuration steps
- [ ] Verify `npm run type-check` passes
- [ ] Deploy and confirm webhook events are received

---

## Environment Variables Reference

Full list of environment variables introduced by this skill:

```bash
# Required
TODO_SERVICE_API_KEY=           # API key from provider dashboard
TODO_SERVICE_WEBHOOK_SECRET=    # Webhook signing secret

# Optional
TODO_SERVICE_ENV=sandbox        # sandbox | production (default: sandbox)
TODO_SERVICE_DEBUG=false        # Enable debug logging (default: false)
```

Add these to `.env.sample` for documentation:

```bash
# [Provider Name] — https://provider.com/docs
TODO_SERVICE_API_KEY=
TODO_SERVICE_WEBHOOK_SECRET=
TODO_SERVICE_ENV=sandbox
```

---

## Troubleshooting

### TODO: Common Error 1

**Symptom**: TODO: describe error message or behavior
**Cause**: TODO: explain root cause
**Fix**: TODO: describe solution

### TODO: Common Error 2

**Symptom**: TODO
**Cause**: TODO
**Fix**: TODO

### TODO: Common Error 3

**Symptom**: TODO
**Cause**: TODO
**Fix**: TODO

---

## Verification Checklist

After completing setup, confirm:

- [ ] `npm run type-check` passes with zero errors
- [ ] `npm run lint` passes with zero warnings
- [ ] TODO: Feature-specific check 1 (e.g., "Webhook route returns 405 for GET")
- [ ] TODO: Feature-specific check 2 (e.g., "Test event processed successfully")
- [ ] TODO: Feature-specific check 3 (e.g., "Data appears in Prisma Studio")
