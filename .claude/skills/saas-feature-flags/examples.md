# Feature Flag Code Examples

All examples target the boilerplate stack: Next.js 16 App Router, TypeScript, Prisma 6, Supabase Auth, `@/` import alias. All Server Component and Server Action examples are server-side only and produce no client bundle impact unless explicitly noted.

---

## TypeScript-Safe Flag Definitions

Define all flag keys in one place so typos are caught at compile time.

```typescript
// src/lib/flags/keys.ts
// Central registry of all feature flag keys used in this app.
// Add new flags here before using them anywhere else.

export const FLAGS = {
  // Feature rollout flags
  NEW_DASHBOARD: "new-dashboard",
  ADVANCED_ANALYTICS: "advanced-analytics",
  AI_ASSISTANT: "ai-assistant",

  // Subscription-tier gates
  PRO_EXPORT: "pro-export",
  PRO_API_ACCESS: "pro-api-access",
  STARTER_USAGE_REPORTING: "starter-usage-reporting",

  // A/B test flags
  PRICING_PAGE_VARIANT: "pricing-page-variant",
  ONBOARDING_FLOW_VARIANT: "onboarding-flow-variant",

  // Ops / kill switches
  MAINTENANCE_MODE: "maintenance-mode",
  DISABLE_SIGNUPS: "disable-signups",
} as const;

export type FlagKey = (typeof FLAGS)[keyof typeof FLAGS];
```

---

## Flag Client Initialization (PostHog example)

```typescript
// src/lib/flags/client.ts
import "server-only";
import { PostHog } from "posthog-node";

let _client: PostHog | null = null;

export function getFlagClient(): PostHog {
  if (_client) return _client;

  if (!process.env.POSTHOG_API_KEY) {
    throw new Error("POSTHOG_API_KEY is not set");
  }

  _client = new PostHog(process.env.POSTHOG_API_KEY, {
    host: process.env.POSTHOG_HOST ?? "https://us.i.posthog.com",
    // Disable event capture in the flag client — use a separate analytics client for events
    disableGeoip: false,
  });

  return _client;
}

// Evaluate a single boolean flag for a user.
// Returns false on any SDK error so the app degrades gracefully.
export async function isEnabled(
  flagKey: string,
  userId: string,
  properties?: Record<string, string | number | boolean>
): Promise<boolean> {
  try {
    const client = getFlagClient();
    const result = await client.isFeatureEnabled(flagKey, userId, {
      personProperties: properties,
    });
    return result ?? false;
  } catch {
    // Fail open or closed depending on your risk tolerance.
    // false = fail closed (safer for paid-feature gates)
    return false;
  }
}

// Evaluate a multivariate flag and return the variant string.
export async function getFlagVariant(
  flagKey: string,
  userId: string,
  properties?: Record<string, string | number | boolean>
): Promise<string | boolean | undefined> {
  try {
    const client = getFlagClient();
    return await client.getFeatureFlag(flagKey, userId, {
      personProperties: properties,
    });
  } catch {
    return undefined;
  }
}
```

---

## Server Component Flag Evaluation

Evaluate flags in Server Components without any client bundle impact. Use React `cache()` to avoid redundant SDK calls within a single request.

```typescript
// src/lib/flags/index.ts
import { cache } from "react";
import { getCurrentUser } from "@/lib/supabase/server";
import { isEnabled, getFlagVariant } from "./client";
import type { FlagKey } from "./keys";

// Cached per-request flag evaluation — one SDK call per flag per user per request.
export const checkFlag = cache(async (flagKey: FlagKey): Promise<boolean> => {
  const user = await getCurrentUser();
  if (!user) return false;

  return isEnabled(flagKey, user.id, {
    email: user.email ?? "",
  });
});

export const getFlagValue = cache(
  async (flagKey: FlagKey): Promise<string | boolean | undefined> => {
    const user = await getCurrentUser();
    if (!user) return undefined;

    return getFlagVariant(flagKey, user.id, {
      email: user.email ?? "",
    });
  }
);
```

```tsx
// src/app/(dashboard)/dashboard/page.tsx
import { checkFlag } from "@/lib/flags";
import { FLAGS } from "@/lib/flags/keys";

export default async function DashboardPage() {
  const showNewDashboard = await checkFlag(FLAGS.NEW_DASHBOARD);

  return (
    <div>
      {showNewDashboard ? (
        <NewDashboardLayout />
      ) : (
        <LegacyDashboardLayout />
      )}
    </div>
  );
}
```

---

## Server Action Feature Gating

Add flag checks inside Server Actions following the repo's existing `requireAuth()` + `checkRateLimit()` pattern.

```typescript
// src/actions/export.ts
"use server";

import { requireAuth } from "@/lib/supabase/server";
import { checkRateLimit } from "@/lib/rate-limit";
import { checkFlag } from "@/lib/flags";
import { FLAGS } from "@/lib/flags/keys";
import { prisma } from "@/lib/prisma";
import { revalidatePath } from "next/cache";

export async function exportData(format: "csv" | "json") {
  const user = await requireAuth();

  const { success } = await checkRateLimit(user.id, "api");
  if (!success) {
    return { error: "Too many requests." };
  }

  // Check feature flag before allowing export
  const canExport = await checkFlag(FLAGS.PRO_EXPORT);
  if (!canExport) {
    return { error: "Export is not available on your current plan." };
  }

  // Proceed with export logic
  const data = await prisma.profile.findUnique({ where: { userId: user.id } });

  revalidatePath("/dashboard");
  return { success: true, data };
}
```

---

## Subscription-Tier Feature Gating

Connect feature flags to STARTER/PRO subscription tiers. Pass the plan as a targeting attribute so the flag dashboard controls which plans get access.

```typescript
// src/lib/flags/index.ts — extended with subscription-aware evaluation
import { cache } from "react";
import { getCurrentUser } from "@/lib/supabase/server";
import { prisma } from "@/lib/prisma";
import { isEnabled } from "./client";
import type { FlagKey } from "./keys";

// Load the user's subscription plan from Prisma (cached per request).
const getUserPlan = cache(async (userId: string): Promise<string> => {
  const subscription = await prisma.subscription.findUnique({
    where: { userId },
    select: { planId: true, status: true },
  });

  if (!subscription || subscription.status !== "ACTIVE") return "FREE";
  return subscription.planId; // "STARTER" or "PRO"
});

// Subscription-aware flag check — passes planId as a targeting property.
// In the flag dashboard, create a targeting rule: planId = "PRO" → true.
export const checkFlagForPlan = cache(
  async (flagKey: FlagKey): Promise<boolean> => {
    const user = await getCurrentUser();
    if (!user) return false;

    const planId = await getUserPlan(user.id);

    return isEnabled(flagKey, user.id, {
      email: user.email ?? "",
      planId,
    });
  }
);
```

```tsx
// src/app/(dashboard)/settings/page.tsx
import { checkFlagForPlan } from "@/lib/flags";
import { FLAGS } from "@/lib/flags/keys";

export default async function SettingsPage() {
  const [canAccessApi, hasUsageReporting] = await Promise.all([
    checkFlagForPlan(FLAGS.PRO_API_ACCESS),
    checkFlagForPlan(FLAGS.STARTER_USAGE_REPORTING),
  ]);

  return (
    <div className="space-y-6">
      {hasUsageReporting && <UsageReportingCard />}

      {canAccessApi ? (
        <ApiAccessCard />
      ) : (
        <div className="rounded-lg border p-4 text-sm text-muted-foreground">
          API access is available on the PRO plan.{" "}
          <a href="/billing" className="underline">
            Upgrade
          </a>
        </div>
      )}
    </div>
  );
}
```

---

## A/B Testing Integration

Use a multivariate flag to assign users to variants and track which variant converts better.

```typescript
// src/lib/flags/ab.ts
import "server-only";
import { cache } from "react";
import { getCurrentUser } from "@/lib/supabase/server";
import { getFlagVariant } from "./client";
import type { FlagKey } from "./keys";

export type PricingVariant = "control" | "v1" | "v2";

export const getPricingVariant = cache(
  async (): Promise<PricingVariant> => {
    const user = await getCurrentUser();
    if (!user) return "control";

    const variant = await getFlagVariant("pricing-page-variant", user.id, {
      email: user.email ?? "",
    });

    if (variant === "v1" || variant === "v2") return variant;
    return "control";
  }
);
```

```tsx
// src/app/(dashboard)/billing/page.tsx
import { getPricingVariant } from "@/lib/flags/ab";

// Each variant is a separate Server Component to keep rendering logic clean.
import { PricingControl } from "./_components/pricing-control";
import { PricingV1 } from "./_components/pricing-v1";
import { PricingV2 } from "./_components/pricing-v2";

export default async function BillingPage() {
  const variant = await getPricingVariant();

  const variantMap = {
    control: <PricingControl />,
    v1: <PricingV1 />,
    v2: <PricingV2 />,
  };

  return (
    <div>
      {variantMap[variant]}
    </div>
  );
}
```

---

## Gradual Rollout Pattern

Use percentage rollout in the flag dashboard for a gradual release. No code changes needed when ramping the percentage — the SDK handles consistent user assignment based on a hash of the user ID.

```typescript
// src/app/(dashboard)/dashboard/new-feature-banner.tsx
// This component is only rendered if the gradual rollout flag is enabled for this user.

import { checkFlag } from "@/lib/flags";
import { FLAGS } from "@/lib/flags/keys";

export async function NewFeatureBanner() {
  const showBanner = await checkFlag(FLAGS.ADVANCED_ANALYTICS);

  if (!showBanner) return null;

  return (
    <div className="rounded-lg bg-primary/10 p-4 text-sm">
      New: Advanced Analytics is now available for your account.
    </div>
  );
}
```

In the flag dashboard, set `advanced-analytics` to 10% rollout. Increment to 25%, 50%, 100% over time. If error rates spike, set to 0% instantly — no deployment needed.

---

## Vercel Edge Config for Zero-Latency Flags

Use Edge Config for simple on/off flags that need sub-millisecond reads at the edge. Suitable for kill switches, maintenance mode, and simple feature gates that do not require per-user targeting.

```typescript
// src/lib/flags/edge.ts
// This module is Edge Runtime compatible — no Node.js APIs.
import { get } from "@vercel/edge-config";

export type EdgeFlags = {
  maintenanceMode: boolean;
  disableSignups: boolean;
  newLandingPage: boolean;
};

// Read a flag from Edge Config with a fallback default.
export async function getEdgeFlag<K extends keyof EdgeFlags>(
  key: K,
  defaultValue: EdgeFlags[K]
): Promise<EdgeFlags[K]> {
  try {
    const value = await get<EdgeFlags[K]>(key);
    return value ?? defaultValue;
  } catch {
    return defaultValue;
  }
}
```

```typescript
// src/middleware.ts — middleware-level flag routing using Edge Config
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";
import { getEdgeFlag } from "@/lib/flags/edge";
import { updateSession } from "@/lib/supabase/middleware";

export async function middleware(request: NextRequest) {
  // Check maintenance mode at the edge — zero latency, no database call.
  const maintenanceMode = await getEdgeFlag("maintenanceMode", false);

  if (
    maintenanceMode &&
    !request.nextUrl.pathname.startsWith("/maintenance")
  ) {
    return NextResponse.redirect(new URL("/maintenance", request.url));
  }

  // Check signup disable flag before allowing access to sign-up page.
  if (request.nextUrl.pathname === "/sign-up") {
    const disableSignups = await getEdgeFlag("disableSignups", false);
    if (disableSignups) {
      return NextResponse.redirect(new URL("/sign-in", request.url));
    }
  }

  return updateSession(request);
}

export const config = {
  matcher: [
    "/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)",
  ],
};
```

To update a flag without deploying, use the Vercel CLI or dashboard:

```bash
# Set maintenance mode on
vercel env pull --environment=production
# Or update directly via Vercel Edge Config dashboard
```

---

## Middleware-Level Flag Routing

Route users to different page variants at the middleware layer — before any React rendering. Useful for A/B testing landing pages or routing beta users to a new app shell.

```typescript
// src/middleware.ts — A/B routing at the edge
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";
import { updateSession } from "@/lib/supabase/middleware";

// Simple consistent hash for percentage rollout without SDK overhead in middleware.
function hashUserId(userId: string): number {
  let hash = 0;
  for (let i = 0; i < userId.length; i++) {
    hash = (hash << 5) - hash + userId.charCodeAt(i);
    hash |= 0;
  }
  return Math.abs(hash) % 100;
}

export async function middleware(request: NextRequest) {
  // Only apply A/B routing to the root landing page.
  if (request.nextUrl.pathname === "/") {
    // Read variant assignment from cookie to ensure consistency across page loads.
    const existingVariant = request.cookies.get("landing-variant")?.value;

    if (existingVariant === "v1") {
      return NextResponse.rewrite(new URL("/landing-v1", request.url));
    }

    // Assign new visitors to a variant using a random value stored in a cookie.
    // 50% get v1, 50% get control (no rewrite needed for control).
    if (!existingVariant) {
      const variant = Math.random() < 0.5 ? "v1" : "control";
      const response =
        variant === "v1"
          ? NextResponse.rewrite(new URL("/landing-v1", request.url))
          : NextResponse.next();

      response.cookies.set("landing-variant", variant, {
        maxAge: 60 * 60 * 24 * 30, // 30 days
        httpOnly: true,
        sameSite: "lax",
      });

      return response;
    }
  }

  return updateSession(request);
}
```

---

## Flagsmith Server-Side Example

If you choose Flagsmith over PostHog, the initialization pattern differs slightly.

```typescript
// src/lib/flags/client.ts (Flagsmith variant)
import "server-only";
import Flagsmith from "flagsmith-nodejs";

let _client: Flagsmith | null = null;

export function getFlagsmithClient(): Flagsmith {
  if (_client) return _client;

  _client = new Flagsmith({
    environmentKey: process.env.FLAGSMITH_SERVER_SIDE_KEY!,
    enableLocalEvaluation: true, // Cache flag spec locally for fast evaluation
    environmentRefreshIntervalSeconds: 60,
  });

  return _client;
}

export async function isFlagEnabled(
  flagKey: string,
  userId?: string,
  traits?: Record<string, string | number | boolean>
): Promise<boolean> {
  try {
    const client = getFlagsmithClient();

    if (userId) {
      const flags = await client.getIdentityFlags(userId, traits);
      return flags.isFeatureEnabled(flagKey);
    }

    const flags = await client.getEnvironmentFlags();
    return flags.isFeatureEnabled(flagKey);
  } catch {
    return false;
  }
}
```

---

## Statsig Server-Side Example

```typescript
// src/lib/flags/client.ts (Statsig variant)
import "server-only";
import Statsig from "statsig-node";

let _initialized = false;

export async function initStatsig(): Promise<void> {
  if (_initialized) return;

  await Statsig.initialize(process.env.STATSIG_SERVER_SECRET_KEY!, {
    localMode: process.env.NODE_ENV === "test",
  });

  _initialized = true;
}

export async function checkGate(
  gateName: string,
  userId: string,
  email?: string
): Promise<boolean> {
  await initStatsig();

  return Statsig.checkGate(
    { userID: userId, email },
    gateName
  );
}

export async function getExperiment(
  experimentName: string,
  userId: string,
  email?: string
) {
  await initStatsig();

  return Statsig.getExperiment(
    { userID: userId, email },
    experimentName
  );
}
```

---

## Environment Variable Reference

Add these to `.env.local` based on your chosen provider:

```bash
# PostHog (recommended for all-in-one)
POSTHOG_API_KEY=phc_xxxxxxxxxxxx
POSTHOG_HOST=https://us.i.posthog.com

# Flagsmith
FLAGSMITH_SERVER_SIDE_KEY=ser.xxxxxxxxxxxx

# Statsig
STATSIG_SERVER_SECRET_KEY=secret-xxxxxxxxxxxx

# LaunchDarkly
LAUNCHDARKLY_SDK_KEY=sdk-xxxxxxxxxxxx

# Vercel Edge Config (auto-injected by Vercel when you link an Edge Config)
EDGE_CONFIG=https://edge-config.vercel.com/xxx?token=xxx

# Unleash
UNLEASH_URL=https://your-unleash-instance.com/api
UNLEASH_API_TOKEN=your-api-token
```

Never expose server-side SDK keys to the client. All variables above have no `NEXT_PUBLIC_` prefix. If you need client-side flag evaluation, use a separate client-side key (e.g., PostHog project API key for browser SDK).
