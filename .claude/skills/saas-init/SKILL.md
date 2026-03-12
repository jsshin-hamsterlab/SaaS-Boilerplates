---
description: "Advisor that plans your SaaS skill setup order. Detects already-applied skills via heuristic marker scanning and suggests next steps based on your SaaS type."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[b2b|b2c|devtool|marketplace|internal]"
depends-on: []
modifies: []
---

# /saas-init

Planning advisor for the SaaS boilerplate skill setup sequence (Next.js 16 App Router + Prisma 6 + Supabase + shadcn/ui). This skill is **read-only** — it scans your codebase and produces a recommended skill application plan. It does not modify any files.

## Pre-flight

1. No safety branch required — this skill makes no file changes.
2. Ensure you are running from the project root (where `package.json` and `prisma/` exist).

> Note: Detection is heuristic. Results may have false positives (a package installed but not wired) or false negatives (a custom implementation not using standard markers). Treat the checklist as a starting point, not ground truth.

## Workflow

1. **Read SaaS type** — Use `$ARGUMENTS` if provided (`b2b`, `b2c`, `devtool`, `marketplace`, `internal`). If not provided, ask the user which type best describes their product before proceeding.
2. **Read overview** — Read `${CLAUDE_SKILL_DIR}/overview.md` for the full skill catalog, dependency reasoning, and per-type recommended sequences.
3. **Scan for applied skills** — Run heuristic detection across the codebase. For each of the 18 `saas-*` skills, check the markers defined in `${CLAUDE_SKILL_DIR}/../saas-status/markers.md`:
   - Environment variable names in `.env`, `.env.local`, `.env.sample`
   - Prisma model names in `prisma/schema.prisma`
   - Route and file paths under `src/`
   - Package names in `package.json` (dependencies and devDependencies)
4. **Build status checklist** — For each skill in the recommended sequence for the chosen SaaS type, mark as detected or not:
   ```
   [x] saas-infra     — detected (SUPABASE_URL found in .env.sample)
   [x] saas-billing   — detected (@polar-sh/sdk in package.json)
   [ ] saas-email     — not detected
   [ ] saas-team      — not detected
   ...
   ```
5. **Identify next skill** — Based on dependency order (see `overview.md`), recommend the single highest-priority unapplied skill that has all its dependencies satisfied.
6. **Output summary** — Present the full checklist, the recommended next skill with rationale, and the complete ordered sequence for the chosen SaaS type.

> The recommended order is **advisory, not blocking**. Skills can be applied in any order as long as dependencies are satisfied. Use the sequence as a guide for greenfield projects; deviate freely for existing codebases.

## Verification

- Advisor output generated with a complete checklist for all skills in the recommended sequence.
- Next recommended skill is identified with dependency rationale.
- No files were modified.

## Rollback

This skill is read-only. No rollback needed.

## Rules

- Never modify any project files. This skill is purely advisory.
- Always surface heuristic limitations: state explicitly that detection is based on file/package markers, not runtime verification.
- If `$ARGUMENTS` is not a recognized SaaS type, ask before proceeding — do not guess.
- Reference `overview.md` for the authoritative skill catalog and dependency map.
- Reference `saas-status/markers.md` for the canonical detection marker list.
- Present the checklist in dependency order for the chosen SaaS type, not alphabetically.
- When a skill shows as not detected, do not automatically apply it — only advise.
