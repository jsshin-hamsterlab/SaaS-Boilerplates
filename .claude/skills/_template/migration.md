# [Skill Name] — Migration Guide

<!-- Target length: 100-200 lines -->
<!-- This file is read during step 7 of the SKILL.md workflow, ONLY when replacing an existing implementation. -->
<!-- Purpose: safe migration path from an existing provider or hand-rolled solution. -->

## When to Use This Guide

Read this file when:
- You are replacing an existing [concern] implementation (e.g., switching from Provider A to Provider B)
- You have hand-rolled logic that this skill will replace
- You are upgrading from a previous version of this skill's dependencies

If you are doing a fresh install with no existing implementation, skip this file and follow `setup-guide.md` directly.

---

## Pre-Migration Checklist

Before making any changes:

- [ ] Create a safety branch: `git checkout -b migrate-[feature-name]-[timestamp]`
- [ ] Document the current implementation: which provider/package, which files modified
- [ ] Identify all references to the old implementation: `grep -r "old-package-name" src/`
- [ ] Note any active users or live data that could be affected
- [ ] TODO: Add any other pre-migration checks specific to this skill

---

## Migration Paths

### From [Option A] to [Option B]

TODO: Describe the migration steps when switching from one specific option to another.

**Risk level**: TODO: Low / Medium / High
**Estimated time**: TODO: e.g., "30 minutes"
**Data migration required**: TODO: Yes / No

#### Steps

1. **Install new dependency**

   ```bash
   npm install new-package
   npm uninstall old-package
   ```

2. **Update environment variables**

   Remove from `.env.local`:
   ```bash
   OLD_SERVICE_API_KEY=
   ```

   Add to `.env.local`:
   ```bash
   NEW_SERVICE_API_KEY=
   ```

3. **Update library files**

   TODO: Describe which files to modify and what changes to make.

4. **Update Server Actions**

   TODO: Describe which actions to modify.

5. **Migrate data** (if applicable)

   TODO: Describe any data migration steps (e.g., migrating subscription IDs, user records).

   ```sql
   -- TODO: Add any necessary SQL migration queries
   ```

6. **Run Prisma migration** (if schema changed)

   ```bash
   npm run db:migrate
   ```

---

### From [Option B] to [Option C]

TODO: Repeat the above pattern for other migration paths.

---

### From Hand-Rolled Implementation

TODO: Describe how to migrate from a custom/hand-rolled implementation.

1. TODO: Identify custom code to replace
2. TODO: Preserve any custom business logic
3. TODO: Gradually replace with skill-provided implementation

---

## Parallel Run Strategy

For production migrations, consider running both implementations simultaneously:

TODO: Describe how to run old and new implementations in parallel (feature flag, env var switch, etc.)

```typescript
// Example: env-var-based routing during migration
const useNewProvider = process.env.NEW_PROVIDER_ENABLED === "true";

if (useNewProvider) {
  // new implementation
} else {
  // old implementation
}
```

---

## Data Migration

TODO: If this skill stores data in the database, describe how to migrate existing records.

### Schema Changes

TODO: List schema changes and whether they are additive or destructive.

| Change | Type | Impact |
|--------|------|--------|
| TODO | Additive / Destructive | TODO |

### Data Backfill

TODO: Describe how to backfill existing records if needed.

```bash
# Example backfill script
npx ts-node scripts/migrate-[feature-name].ts
```

---

## Rollback Plan

If migration fails:

1. **Immediate rollback**:
   ```bash
   git stash
   # or
   git checkout main
   ```

2. **Restore packages**:
   ```bash
   npm uninstall new-package
   npm install old-package
   ```

3. **Restore env vars**: Revert `.env.local` to previous values

4. **Revert schema** (if applicable):
   ```bash
   # Revert the last Prisma migration
   npx prisma migrate resolve --rolled-back [migration-name]
   ```

---

## Post-Migration Verification

- [ ] `npm run type-check` passes
- [ ] `npm run lint` passes
- [ ] TODO: Feature-specific check 1
- [ ] TODO: Feature-specific check 2
- [ ] TODO: Remove old package from `package.json` after confirming new implementation works
- [ ] TODO: Remove feature flag / parallel run code once migration is stable
