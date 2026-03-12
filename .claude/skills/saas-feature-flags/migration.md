# Feature Flag Migration Guide

This guide covers two migration scenarios: switching from one flag provider to another, and cleaning up stale flags from your codebase.

---

## Scenario 1: Switching Flag Providers

### Before You Start

1. Audit all current flag keys in use:
   ```bash
   grep -r "checkFlag\|isEnabled\|isFeatureEnabled\|checkGate\|getEdgeFlag" src --include="*.ts" --include="*.tsx" | grep -v "node_modules"
   ```
2. List all active flags in the old provider's dashboard — do not delete them until traffic has fully migrated.
3. Create a safety branch: `git checkout -b flag-provider-migration`

### Migration Steps

**Step 1: Install the new provider's SDK alongside the old one.**

Do not remove the old SDK yet. Both can coexist during the migration window.

```bash
npm install <new-provider-sdk>
```

**Step 2: Create a new client module for the new provider.**

Add `src/lib/flags/client-new.ts` with the new provider's initialization. Do not replace `client.ts` yet.

**Step 3: Create matching flags in the new provider's dashboard.**

For every flag key that exists in the old provider, create the same key in the new provider with the same default value and targeting rules. Verify each one manually.

**Step 4: Migrate the flag evaluation layer.**

Update `src/lib/flags/index.ts` to use the new client. Because all flag calls route through `checkFlag()` and `getFlagValue()`, you only change one file:

```typescript
// src/lib/flags/index.ts — switch the import
// Before:
import { isEnabled } from "./client-old";
// After:
import { isEnabled } from "./client-new";
```

**Step 5: Test in development.**

Enable each flag in the new provider's dashboard for your own user. Verify every flag-gated feature works correctly.

**Step 6: Deploy and verify in production.**

Monitor error rates for 24–48 hours. Keep the old provider active with flags in their current state until you are confident the new provider is working correctly.

**Step 7: Clean up.**

Once the new provider is confirmed stable:
```bash
npm uninstall <old-provider-sdk>
rm src/lib/flags/client-old.ts
```

Remove old provider API keys from `.env.local`, `.env.sample`, and your hosting platform's environment settings.

---

## Scenario 2: Migrating from Vercel Edge Config to a Full Flag Platform

Edge Config is simple and fast but lacks targeting rules and a management UI. When you outgrow it:

**What changes**: Replace `getEdgeFlag()` calls with `checkFlag()` calls using the new provider.

**What stays the same**: Flag keys can remain identical. Targeting logic moves from your code into the provider's dashboard.

Before:
```typescript
// Old: flag value is a raw boolean from Edge Config
const showFeature = await getEdgeFlag("newDashboard", false);
```

After:
```typescript
// New: flag evaluated by provider SDK with targeting rules
const showFeature = await checkFlag(FLAGS.NEW_DASHBOARD);
```

The calling code in Server Components and Server Actions does not change — only the implementation behind `checkFlag()`.

---

## Scenario 3: Cleaning Up Stale Flags

Stale flags accumulate over time and create dead code paths. A flag is stale when:
- It has been at 100% rollout for more than 4 weeks
- The feature it guarded is now permanent
- The A/B test it powered is complete and a winner was chosen

### Finding Stale Flags

```bash
# Find all flag key usages in the codebase
grep -rn "FLAGS\." src --include="*.ts" --include="*.tsx"

# Find flags that are always true (100% rollout) — cross-check with provider dashboard
# These are candidates for removal
```

### Removing a Stale Flag

1. In the flag provider dashboard, confirm the flag is at 100% rollout (always returns `true`).
2. In the codebase, find every usage:
   ```bash
   grep -rn "NEW_DASHBOARD\|new-dashboard" src --include="*.ts" --include="*.tsx"
   ```
3. For each usage, inline the flag's resolved value (remove the conditional):
   ```typescript
   // Before (stale flag — always true):
   const showNewDashboard = await checkFlag(FLAGS.NEW_DASHBOARD);
   return showNewDashboard ? <NewDashboard /> : <LegacyDashboard />;

   // After (flag removed, always renders new dashboard):
   return <NewDashboard />;
   ```
4. Remove the flag key from `src/lib/flags/keys.ts`.
5. Delete the flag in the provider dashboard.
6. Run `npm run type-check` to catch any remaining references.

### Flag Lifecycle Policy

Add a comment when creating a new flag indicating its expected removal date:

```typescript
export const FLAGS = {
  // Added 2026-03-12, target removal: 2026-04-30 after full rollout confirmed
  NEW_DASHBOARD: "new-dashboard",
} as const;
```

This makes stale flags visible in code reviews before they accumulate.

---

## Rollback: Reverting to No Flag System

If you decide to remove the flag system entirely:

```bash
# 1. Remove all flag-gated conditionals (resolve each to its enabled state)
# 2. Remove the flags module
rm -rf src/lib/flags/

# 3. Uninstall provider SDK
npm uninstall posthog-node  # or whichever SDK you installed

# 4. Remove environment variables
# Remove POSTHOG_API_KEY, FLAGSMITH_SERVER_SIDE_KEY, etc. from .env.local and hosting platform

# 5. Type check
npm run type-check
```
