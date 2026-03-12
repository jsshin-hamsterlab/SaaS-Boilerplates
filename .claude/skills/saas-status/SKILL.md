---
description: "Scan the codebase to detect which SaaS skills have been applied. Reports status with evidence (env vars, packages, routes, models). Detection is heuristic — may have false positives/negatives."
allowed-tools: Read, Bash, Glob, Grep
argument-hint: ""
depends-on: []
modifies: []
---

# /saas-status

Read-only diagnostic skill for the SaaS boilerplate. Scans environment files, `package.json`, `prisma/schema.prisma`, and source paths to determine which of the 18 `saas-*` skills have been applied. Outputs a status table with evidence for each detection.

> **Heuristic limitation**: Detection is based on file presence, package names, env var keys, and Prisma model names. It cannot verify that a skill is fully configured or functioning correctly. A skill may show as detected if a package is installed but not wired up (false positive), or as not detected if a custom implementation does not use the expected markers (false negative). Treat results as a diagnostic starting point.

## Pre-flight

1. No safety branch required — this skill makes no file changes.
2. Run from the project root (where `package.json` and `prisma/` live).

## Workflow

1. **Read marker definitions** — Read `${CLAUDE_SKILL_DIR}/markers.md` for the full detection marker table covering all 18 skills.
2. **Scan env files** — Check `.env`, `.env.local`, `.env.sample`, and `.env.sample.en` for the env var markers listed in `markers.md`.
3. **Scan package.json** — Read `dependencies` and `devDependencies` for the package markers listed in `markers.md`.
4. **Scan Prisma schema** — Read `prisma/schema.prisma` for the model name markers listed in `markers.md`.
5. **Scan file paths** — Use Glob/Grep to check for the route and file path markers listed in `markers.md`.
6. **Build status table** — For each skill, determine status and collect evidence:
   - `DETECTED` — one or more markers found; list the specific evidence
   - `NOT DETECTED` — no markers found
   - `PARTIAL` — some but not all expected markers found (e.g., package installed but no route created)
7. **Output the table** — Present results in the format specified in `markers.md`.

## Verification

- Status table generated covering all 18 `saas-*` skills.
- Each detected skill includes at least one piece of concrete evidence.
- No files were modified.

## Rollback

This skill is read-only. No rollback needed.

## Rules

- Never modify any project files. This skill is purely diagnostic.
- Always include the heuristic limitation disclaimer in the output.
- Use `markers.md` as the single source of truth for what to scan. Do not invent new markers.
- List specific evidence (e.g., exact env var key, package name, file path) for each detected skill — never just "detected".
- If a skill shows `PARTIAL`, explain which markers were found and which were missing.
- Do not recommend or apply any skills — only report status.
