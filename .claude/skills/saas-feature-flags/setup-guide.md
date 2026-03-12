# Feature Flag Setup Guide

Step-by-step setup for each provider. Follow the section for your chosen provider, then run the verification steps at the bottom.

---

## Pre-Setup Checklist

Before starting:

1. Safety branch: `git checkout -b saas-feature-flags-setup`
2. Confirm `.env.local` exists: `ls -la .env.local`
3. Confirm `npm run type-check` passes before you add any new code
4. Decide which provider to use (see `comparison.md` and `pricing.md`)

---

## Option A: PostHog (Recommended for all-in-one)

### 1. Create a PostHog project

1. Sign up at [posthog.com](https://posthog.com) — no credit card required.
2. Create a new project (or use an existing one if you already have PostHog analytics).
3. Go to **Settings → Project → Project API Key** — copy the `phc_...` key.
4. Note your host: `https://us.i.posthog.com` (US) or `https://eu.i.posthog.com` (EU).

### 2. Install the SDK

```bash
npm install posthog-node
```

### 3. Add environment variables

```bash
# .env.local
POSTHOG_API_KEY=phc_xxxxxxxxxxxx
POSTHOG_HOST=https://us.i.posthog.com
```

### 4. Create the flag client

Create `src/lib/flags/client.ts` and `src/lib/flags/keys.ts` using the patterns in `examples.md`.

### 5. Create your first flag in PostHog

1. Go to **Feature Flags → New Feature Flag**.
2. Key: `new-dashboard`
3. Type: Boolean
4. Rollout: 0% (disabled by default)
5. Save.

### 6. Verify locally

```typescript
// Quick test in any Server Component or Server Action:
import { isEnabled } from "@/lib/flags/client";

const result = await isEnabled("new-dashboard", "test-user-id");
console.log("Flag result:", result); // Should be false (0% rollout)
```

Enable the flag for your own user ID in the PostHog dashboard and re-test.

---

## Option B: Vercel Edge Config (Zero-cost on Vercel)

### 1. Create an Edge Config store

1. Open your Vercel dashboard → Storage → Create Edge Config.
2. Name it `feature-flags` (or any name).
3. Click **Connect to Project** and select your project.
4. Vercel auto-injects `EDGE_CONFIG` as an environment variable to the project.

### 2. Install the SDK

```bash
npm install @vercel/edge-config
# Optional: typed flag abstraction layer
npm install @vercel/flags
```

### 3. Add your first flag

In the Vercel dashboard Edge Config editor, add:

```json
{
  "maintenanceMode": false,
  "disableSignups": false,
  "newLandingPage": false
}
```

### 4. Create the edge flag client

Create `src/lib/flags/edge.ts` using the pattern in `examples.md`.

### 5. Pull environment variables locally

```bash
vercel env pull .env.local
```

This adds `EDGE_CONFIG` to your local `.env.local`.

### 6. Verify locally

```bash
npm run dev
# In a test route or Server Component:
import { get } from "@vercel/edge-config";
const flag = await get("maintenanceMode");
console.log("maintenanceMode:", flag); // false
```

---

## Option C: Flagsmith

### 1. Create a Flagsmith account

1. Sign up at [flagsmith.com](https://www.flagsmith.com) — free tier includes 50K requests/mo.
2. Create a new Project and Environment (e.g., `Development`, `Production`).
3. Go to **SDK Keys** → copy the **Server-side SDK key** (starts with `ser.`).

### 2. Install the SDK

```bash
npm install flagsmith-nodejs
```

### 3. Add environment variables

```bash
# .env.local
FLAGSMITH_SERVER_SIDE_KEY=ser.xxxxxxxxxxxx
```

### 4. Create the flag client

Create `src/lib/flags/client.ts` using the Flagsmith pattern in `examples.md`. Enable `enableLocalEvaluation: true` to cache the flag spec and reduce latency.

### 5. Create your first flag in Flagsmith

1. Go to your Environment → Features → Create Feature.
2. Name: `new-dashboard`
3. Type: Feature Flag (boolean)
4. Enabled: off by default.

### 6. Verify locally

```bash
npm run dev
# Test flag evaluation in a Server Component
```

---

## Option D: Statsig

### 1. Create a Statsig project

1. Sign up at [statsig.com](https://statsig.com) — free tier, no credit card required.
2. Create a new project.
3. Go to **Settings → Keys** → copy the **Server Secret Key** (starts with `secret-`).

### 2. Install the SDK

```bash
npm install statsig-node
```

### 3. Add environment variables

```bash
# .env.local
STATSIG_SERVER_SECRET_KEY=secret-xxxxxxxxxxxx
```

### 4. Create the flag client

Create `src/lib/flags/client.ts` using the Statsig pattern in `examples.md`. Use a singleton initialization pattern to avoid re-initializing the SDK on every request.

### 5. Create your first gate in Statsig

1. Go to **Feature Gates → Create Feature Gate**.
2. Name: `new_dashboard` (Statsig uses underscores by convention)
3. Rules: Add a percentage rollout rule starting at 0%.
4. Save.

### 6. Verify locally

```bash
npm run dev
# Test gate evaluation in a Server Component
```

---

## Option E: LaunchDarkly

### 1. Create a LaunchDarkly project

1. Sign up at [launchdarkly.com](https://launchdarkly.com) — Developer tier is free (1,000 MAU).
2. Create a new project and environment.
3. Go to **Account Settings → Authorization → Service tokens** → create a server-side SDK key.

### 2. Install the SDK

```bash
npm install @launchdarkly/node-server-sdk
```

### 3. Add environment variables

```bash
# .env.local
LAUNCHDARKLY_SDK_KEY=sdk-xxxxxxxxxxxx
```

### 4. Create the flag client

```typescript
// src/lib/flags/client.ts
import "server-only";
import * as ld from "@launchdarkly/node-server-sdk";

let _client: ld.LDClient | null = null;

export async function getLDClient(): Promise<ld.LDClient> {
  if (_client) return _client;

  _client = ld.init(process.env.LAUNCHDARKLY_SDK_KEY!);
  await _client.waitForInitialization({ timeout: 5 });

  return _client;
}

export async function isEnabled(
  flagKey: string,
  userId: string,
  attributes?: Record<string, string | boolean | number>
): Promise<boolean> {
  try {
    const client = await getLDClient();
    const context: ld.LDContext = {
      kind: "user",
      key: userId,
      ...attributes,
    };
    return client.variation(flagKey, context, false);
  } catch {
    return false;
  }
}
```

### 5. Create your first flag in LaunchDarkly

1. Go to **Feature Flags → Create flag**.
2. Key: `new-dashboard`
3. Type: Boolean
4. Default rule: `false` (off)
5. Save.

---

## Option F: Unleash (Self-hosted)

### 1. Run Unleash locally

```bash
# Quick local setup with Docker Compose
curl -o docker-compose.yml https://raw.githubusercontent.com/Unleash/unleash/main/docker-compose.yml
docker compose up -d
# Access at http://localhost:4242 — default admin/unleash1234
```

### 2. Create an API token

1. Go to **Configure → API access → Add new API token**.
2. Type: Server-side SDK token.
3. Copy the token.

### 3. Install the SDK

```bash
npm install unleash-client
```

### 4. Add environment variables

```bash
# .env.local
UNLEASH_URL=http://localhost:4242/api
UNLEASH_API_TOKEN=your-server-side-token
```

### 5. Create the flag client

```typescript
// src/lib/flags/client.ts
import "server-only";
import { initialize, isEnabled as unleashIsEnabled } from "unleash-client";

let _initialized = false;

export async function initUnleash(): Promise<void> {
  if (_initialized) return;

  await initialize({
    url: process.env.UNLEASH_URL!,
    appName: "saas-boilerplate",
    customHeaders: { Authorization: process.env.UNLEASH_API_TOKEN! },
  });

  _initialized = true;
}

export async function isEnabled(
  flagKey: string,
  userId: string
): Promise<boolean> {
  await initUnleash();
  return unleashIsEnabled(flagKey, { userId });
}
```

---

## Verification Steps (All Providers)

After setup, run these checks:

```bash
# 1. TypeScript must pass with zero errors
npm run type-check

# 2. Confirm flag client file exists and is server-only
ls src/lib/flags/

# 3. Search for accidental client-side SDK imports
grep -r "posthog-node\|flagsmith-nodejs\|statsig-node\|@launchdarkly/node-server-sdk\|unleash-client" src/app --include="*.tsx" --include="*.ts"
# Should return zero results (server SDK must not be in client components)

# 4. Dev server starts without errors
npm run dev
```

Manual checks:
- Open a page that uses a flag and confirm it renders correctly when the flag is off.
- Enable the flag in your provider's dashboard for your user.
- Reload the page and confirm the flagged content appears.
- Disable the flag and confirm the content disappears.
