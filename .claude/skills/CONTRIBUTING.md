# Contributing a New Skill

This guide covers everything needed to author a new `saas-*` skill for this boilerplate.

---

## Naming Convention

- **Prefix**: All skills use the `saas-` prefix
- **Case**: lowercase-kebab-case only
- **Format**: `saas-[noun]` or `saas-[noun-noun]`
- **Examples**: `saas-email`, `saas-background-jobs`, `saas-api-design`
- **Never**: CamelCase, underscores, or numeric suffixes

---

## 8-File Pattern

Every standard skill folder must contain exactly these 8 files:

| File | Purpose | Target Length |
|------|---------|---------------|
| `SKILL.md` | Canonical skill definition: frontmatter + workflow the LLM follows | — |
| `overview.md` | Decision tree, architecture overview, tradeoffs, recommended defaults | 150–250 lines |
| `comparison.md` | Side-by-side provider/option comparison, minimum 5 differentiation criteria | 200–350 lines |
| `examples.md` | Working code examples targeting Next.js 16 + Prisma 6 + Supabase | 250–400 lines |
| `setup-guide.md` | Numbered step-by-step setup instructions | 150–300 lines |
| `migration.md` | Migration path from other providers or existing hand-rolled implementations | 100–200 lines |
| `pricing.md` | Pricing analysis and cost modeling (see naming exception below) | 100–200 lines |
| `faq.md` | Common questions and known edge cases | 80–150 lines |

Copy `_template/` as your starting point:

```bash
cp -r .claude/skills/_template .claude/skills/saas-[name]
```

Then replace every `TODO:` placeholder with real content.

### pricing.md vs tooling-costs.md

- Use **`pricing.md`** when the skill integrates an external service with usage-based or subscription pricing
  (e.g., `saas-email`, `saas-analytics`, `saas-monitoring`, `saas-search`, `saas-notification`, `saas-billing`)
- Rename to **`tooling-costs.md`** for skills that are primarily about tooling or infrastructure choices
  with no direct per-usage service cost
  (e.g., `saas-testing`, `saas-ci-cd`, `saas-api-design`, `saas-security`)

---

## Meta-Skills: Reduced File Pattern

Meta-skills (`saas-init`, `saas-status`) use a reduced file pattern and are explicitly exempt from
the 8-file requirement. They are read-only advisors that scan the codebase without modifying files.

**Meta-skill pattern**: `SKILL.md` only (plus any supporting reference files specific to that skill,
e.g., `saas-status/markers.md`, `saas-init/overview.md`).

Do not add `comparison.md`, `pricing.md`, `migration.md`, or `faq.md` to meta-skills.

---

## Frontmatter Schema

Every `SKILL.md` must begin with YAML frontmatter:

```yaml
---
description: "..."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[option1|option2|option3]"
depends-on: ["saas-infra"]
modifies: ["prisma/schema.prisma", "src/lib/name/", ".env"]
---
```

### Field Reference

| Field | Type | Functional? | Notes |
|-------|------|-------------|-------|
| `description` | string | **Yes** — loaded by Claude Code skill loader | One sentence. Include provider list and stack context. |
| `allowed-tools` | string | **Yes** — loaded by Claude Code skill loader | Always `Read, Write, Edit, Bash, Glob, Grep` for standard skills |
| `argument-hint` | string | **Yes** — shown in slash command autocomplete | Pipe-separated accepted values, e.g. `"[stripe|polar|creem]"` |
| `depends-on` | array | **Informational only** — NOT enforced by Claude Code | Hard dependencies. Supports `"recommended: saas-infra"` notation for soft deps. |
| `modifies` | array | **Informational only** — NOT enforced by Claude Code | Files/directories this skill may write or change |
| `conflicts-with` | array | **Optional, reserved** — not in initial schema | Not used currently; reserved for future conflict detection |

**Critical**: `depends-on` and `modifies` are documentation fields. Claude Code's skill loader does
not read or enforce them. They exist to help users understand the skill's impact and to power
`saas-init`/`saas-status` detection heuristics.

### depends-on: Soft Dependency Notation

Use `"recommended: [skill-name]"` for soft dependencies (works without it, but better with it):

```yaml
depends-on: ["saas-infra", "recommended: saas-billing"]
```

Hard dependency (must be applied first): just the skill name string.
Soft dependency (improves the result but not required): `"recommended: skill-name"`.

---

## Required SKILL.md Sections

Every `SKILL.md` must contain these sections in order:

1. **Pre-flight** — prerequisite checks and safety branch creation
2. **Workflow** — numbered steps referencing companion docs via `${CLAUDE_SKILL_DIR}/`
3. **Migration** — when to read `migration.md`
4. **Verification** — concrete commands with expected outputs
5. **Rollback** — how to undo the skill's changes
6. **Rules** — constraints and coding standards to enforce

**Section length cap**: Each section should stay within 15–20 lines. If a section grows beyond 20 lines,
extract the detail into the appropriate companion document and reference it from the section.

---

## Companion Document Requirements

### overview.md
- Must include: decision tree, architecture diagram (ASCII), files modified table, environment variables table
- Decision tree must cover all options listed in `comparison.md`

### comparison.md
- **Minimum 5 differentiation criteria** in the main feature comparison table
- Pricing must be web-searched and dated: "verified [Month Year]"
- Never hardcode prices from memory — always fetch current pricing
- Must include: Quick Pick Guide, Feature Comparison table, Provider Profiles, Risk Assessment table

### examples.md
- All code must target: Next.js 16.1.6 App Router, Prisma 6, TypeScript strict, Supabase Auth
- **Import style**: Always use `@/` alias (never relative imports for `lib/`)
- **Server Action pattern** (mandatory for all mutation examples):
  1. `requireAuth()` for auth check
  2. `checkRateLimit()` for rate limiting
  3. `zod` schema for input validation
  4. Prisma for DB operations
  5. `revalidatePath()` for cache invalidation
- **Error return shape**: `{ error: string } | { success: true }` — no exceptions
- `'use server'` at top of all Server Action files
- `'use client'` only when a component needs interactivity
- Prisma client imported from `@/lib/prisma`
- Supabase server helpers imported from `@/lib/supabase/server`

### setup-guide.md
- Steps must be numbered
- Each step that installs a package must include a verification command
- Must cover: account creation, credentials, package install, schema (if needed), local testing, production checklist

### migration.md
- Must cover at least one migration path (from a common alternative)
- Must include: pre-migration checklist, rollback plan, post-migration verification

### pricing.md / tooling-costs.md
- Prices must be verified and dated ("`verified [Month Year]`")
- Must include: Pricing Summary Table, per-provider detail, cost modeling by stage (early/growth/scale)
- Hidden costs section required

### faq.md
- Minimum 8 Q&A pairs
- Must cover: general, configuration, development, production, errors, edge cases

---

## Content Guidelines

- **Language**: All skill documentation in English
- **User-facing text** in code examples: Korean (matching boilerplate convention: `{ error: "요청이 너무 많습니다." }`)
- **Stack**: Next.js 16 App Router + Prisma 6 + Supabase Auth + Tailwind CSS v3 + shadcn/ui (new-york)
- **Pricing**: Always web-search current pricing; never cite prices from training data
- **Dates**: Include the verification date on any pricing or feature claim that may change

---

## Detection Markers for saas-status

The `saas-status` skill scans for markers to detect whether a skill has been applied.
When authoring a new skill, add detection markers to `saas-status/markers.md`.

Markers fall into four categories:

| Category | Example |
|----------|---------|
| **Environment variable** | `RESEND_API_KEY` in `.env` / `.env.local` / `.env.sample` |
| **Prisma model** | `model Team` in `prisma/schema.prisma` |
| **Route/file path** | `src/app/api/webhooks/stripe/` exists |
| **Package name** | `"resend"` in `package.json` dependencies |

At least two markers per skill are required (to reduce false positives).

To add markers, edit `.claude/skills/saas-status/markers.md` and add a row under your skill:

```markdown
| saas-[name] | package: [package-name] | env: [ENV_VAR_NAME] | path: src/lib/[name]/ | model: [ModelName] |
```

---

## Updating README.md

After writing a new skill, update `.claude/skills/README.md`:

1. Add a row to the appropriate category table in **Skill Catalog**
2. Add the skill to the **Suggested Order** for each applicable SaaS type
3. Add any dependency edges to the **Dependency Graph**

---

## PR Checklist

Before submitting a PR for a new or updated skill:

- [ ] Skill folder named `saas-[lowercase-kebab]`
- [ ] All 8 files present (or reduced pattern confirmed for meta-skill)
- [ ] `SKILL.md` frontmatter: `description`, `allowed-tools`, `argument-hint`, `depends-on`, `modifies` all filled
- [ ] `SKILL.md` contains all 6 required sections (Pre-flight, Workflow, Migration, Verification, Rollback, Rules)
- [ ] `comparison.md` has at least 5 differentiation criteria
- [ ] All pricing in `comparison.md` and `pricing.md` is web-searched and dated
- [ ] All code examples use `@/` imports, Server Action pattern, and `{ error: string } | { success: true }` returns
- [ ] No `TODO:` placeholders remaining in any file
- [ ] Detection markers added to `saas-status/markers.md`
- [ ] `README.md` updated (catalog table, suggested order, dependency graph)
- [ ] `CLAUDE.md` Claude Code Skills section updated (if adding a new skill)
