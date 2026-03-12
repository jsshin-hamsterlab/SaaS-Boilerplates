---
description: "Optimize SEO for this SaaS boilerplate. Configure metadata, sitemaps, OG images, structured data, and Core Web Vitals for maximum search visibility."
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: "[metadata|sitemap|og-image|schema|vitals]"
depends-on: []
modifies: ["src/app/layout.tsx", "next.config.ts"]
---

# /saas-seo

This skill helps you set up and tune SEO for the SaaS boilerplate (Next.js 16 + Prisma 6 + Supabase + shadcn/ui).

## Pre-flight

1. Verify `src/app/layout.tsx` has a `<head>` or metadata export; note any existing metadata config before overwriting.
2. Create a safety branch: `git checkout -b saas-seo-setup`

## Workflow

1. **Read overview** - Start with `${CLAUDE_SKILL_DIR}/overview.md` for the decision flow and implementation order
2. **Choose the focus area** - Use `$ARGUMENTS` to scope work to `metadata`, `sitemap`, `og-image`, `schema`, or `vitals`
3. **Compare built-in vs optional tooling** - Read `${CLAUDE_SKILL_DIR}/comparison.md` before adding third-party packages
4. **Check pricing only when needed** - Read `${CLAUDE_SKILL_DIR}/pricing.md` for current 2026 costs of SEO monitoring and auditing tools
5. **Follow the setup guide** - Use `${CLAUDE_SKILL_DIR}/setup-guide.md` for the recommended implementation path
6. **Reference code examples** - Use `${CLAUDE_SKILL_DIR}/examples.md` for Next.js 16, Prisma 6, and Supabase-friendly patterns
7. **Review migration paths** - If replacing legacy SEO code, read `${CLAUDE_SKILL_DIR}/migration.md`
8. **Review FAQ** - Use `${CLAUDE_SKILL_DIR}/faq.md` for crawler, caching, and indexing pitfalls

## Verification

- `npm run type-check` passes with zero errors
- `curl -s localhost:3000 | grep '<meta'` outputs expected meta tags (title, description, OG)

## Rollback

- `git stash` or `git checkout main` to discard changes
- `npm uninstall` any newly installed SEO packages
- Revert `next.config.ts` and `src/app/layout.tsx` to restore original metadata config

## Rules

- Prefer Next.js built-in Metadata APIs and file conventions before adding packages
- Treat `robots.txt` as crawl management, not deindexing; use `noindex` for crawlable pages you want removed from search
- Keep secrets in environment variables only
- Verify examples with `npm run type-check` after adapting them to the project
- Follow existing project patterns for Prisma access, Supabase helpers, and route organization
