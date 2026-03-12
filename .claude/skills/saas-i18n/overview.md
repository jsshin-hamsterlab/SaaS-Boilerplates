
# /i18n — Internationalization Skill

## Overview

This skill adds multi-language support to the SaaS boilerplate. It compares i18n libraries, guides library selection, and scaffolds routing, message files, locale-aware navigation, locale persistence, and proxy chaining while preserving the existing Supabase auth, Polar payments, Prisma-backed settings, and rate-limiting flows.

**Default recommendation: next-intl** — best App Router fit for most SaaS teams in 2026, with Paraglide as the best alternative when compile-time key safety and tiny client bundles matter more than ecosystem size.

---

## Decision Flowchart

```
Do you need locale-based URL routing (/en/dashboard, /ko/settings)?
├── YES → Do you need compile-time type safety with zero-runtime cost?
│         ├── YES → Paraglide.js
│         └── NO  → next-intl (recommended)
└── NO  → Do you work with professional translators using PO files?
          ├── YES → Lingui
          └── NO  → next-intl (simplest path)

Are you migrating an existing react-intl project?
└── YES → See migration.md — consider staying on react-intl or migrating to next-intl

Do non-developer team members need in-context translation editing?
└── YES → Tolgee (platform-first approach) — combine with next-intl for routing
```

---

## Critical Architecture Note: Proxy Chaining

Next.js 16 renamed the file convention from `middleware.ts` to `proxy.ts`. This boilerplate's Supabase auth guard should live in `src/proxy.ts` on Next.js 16 projects. If you're still on Next.js 15 or earlier, keep the same logic in `src/middleware.ts`. Every i18n library that adds its own routing layer **must be chained correctly** — incorrect ordering is the #1 cause of auth breakage and redirect loops.

**The safe chaining pattern for next-intl on Next.js 16:**

```typescript
// src/proxy.ts
import createMiddleware from 'next-intl/middleware';
import { routing } from './i18n/routing';
import { updateSession } from '@/lib/supabase/middleware';
import { NextRequest, NextResponse } from 'next/server';

const intlMiddleware = createMiddleware(routing);

export default async function proxy(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Step 1: Let next-intl handle locale redirects first
  // e.g., /dashboard -> /ko/dashboard
  const intlResponse = intlMiddleware(request);

  // If next-intl issued a redirect, return it immediately
  if (intlResponse.status === 307 || intlResponse.status === 308 || intlResponse.headers.has('location')) {
    return intlResponse;
  }

  // Step 2: Strip locale prefix before auth route matching
  const localePrefix = routing.locales.find(
    (locale) => pathname.startsWith(`/${locale}/`) || pathname === `/${locale}`
  );
  const pathnameWithoutLocale = localePrefix
    ? pathname.slice(localePrefix.length + 1) || '/'
    : pathname;

  // Step 3: Run Supabase auth session refresh
  const { user, supabaseResponse } = await updateSession(request);

  // Step 4: Auth route guards using locale-stripped path
  const PROTECTED_ROUTES = ['/dashboard', '/settings', '/billing'];
  const AUTH_ROUTES = ['/sign-in', '/sign-up'];

  const isProtectedRoute = PROTECTED_ROUTES.some((route) =>
    pathnameWithoutLocale.startsWith(route)
  );
  const isAuthRoute = AUTH_ROUTES.some((route) =>
    pathnameWithoutLocale.startsWith(route)
  );

  if (isProtectedRoute && !user) {
    const locale = localePrefix ?? routing.defaultLocale;
    return NextResponse.redirect(new URL(`/${locale}/sign-in`, request.url));
  }

  return supabaseResponse;
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)'],
};
```

---

## Recommended Approach: next-intl

**Why next-intl for this boilerplate:**
- First-class Next.js App Router + Server Components support
- `getTranslations()` works in Server Actions (compatible with this boilerplate's action pattern)
- ICU MessageFormat for plurals, gender, date/number formatting
- Locale-aware `Link`, `redirect`, `usePathname` from `createNavigation()`
- Type augmentation for message-key autocompletion without abandoning JSON message files
- Clear upgrade path for `proxy.ts`, localized pathnames, and document-level SEO metadata

---

## Interactive Setup Flow

When this skill runs, Claude will ask:

1. **Library selection** — show comparison table from `comparison.md`
   - `next-intl` (recommended — largest community, best App Router support)
   - `paraglide` (compile-time type safety, minimal bundle)
   - `lingui` (PO workflow, professional translator support)
   - Other (manual)

2. **Supported locales** — default: `ko`, `en`

3. **Default locale** — default: `ko`

4. **Locale prefix strategy**
   - `always` — `/ko/dashboard`, `/en/dashboard`
   - `as-needed` — `/dashboard` (default locale), `/en/dashboard` (others)
   - `never` — cookie or profile-based locale only, no locale in the pathname

5. **Migration scope**
   - All pages
   - Landing + auth pages only
   - Specific paths (enter list)

6. **String extraction scope**
   - UI text only
   - UI text + server error messages
   - UI text + server errors + email templates
7. **Locale persistence**
   - Cookie only
   - Cookie + Prisma `userSettings.locale`
   - Cookie + Prisma + Supabase user metadata

---

## Project State Scan

Before making any changes, Claude will scan:

```bash
# 1. Check installed packages
cat package.json | grep -E "next-intl|paraglide|lingui|react-intl|next-international|tolgee"

# 2. Read current proxy or middleware (critical — do not modify without reading first)
cat src/proxy.ts 2>/dev/null || cat src/middleware.ts

# 3. Check for existing i18n setup
ls src/i18n/ 2>/dev/null || echo "No i18n directory"
ls messages/ 2>/dev/null || echo "No messages directory"
ls src/app/\[locale\]/ 2>/dev/null || echo "No locale segment"

# 4. Scan for hardcoded Korean strings
rg -n '[가-힣]' src --type ts --type tsx -l

# 5. Find locale-sensitive imports
rg -n "from 'next/link'" src --type ts
rg -n "from 'next/navigation'" src --type ts
```

---

## Execution Steps (next-intl)

1. Create safety branch: `git checkout -b feat/i18n-$(date +%Y%m%d-%H%M%S)`
2. `npm install next-intl`
3. Create `src/i18n/routing.ts`
4. Create `src/i18n/navigation.ts`
5. Create `src/i18n/request.ts`
6. Create `messages/ko.json` and `messages/en.json`
7. Create `src/app/[locale]/layout.tsx`
8. Migrate pages under `src/app/[locale]/`
9. **Update `src/proxy.ts`** (or `src/middleware.ts` on Next.js <= 15) — chaining (highest risk, see above)
10. Update `next.config.ts` — wrap with `createNextIntlPlugin`
11. Migrate components: `next/link` → `@/i18n/navigation` `Link`, text → `useTranslations()`

---

## Regression Verification

```bash
# Type check
npm run type-check

# Check proxy preserved auth logic
git diff src/proxy.ts src/middleware.ts

# Locale smoke tests
curl -I http://localhost:3000/dashboard          # → redirect to /ko/dashboard
curl -I http://localhost:3000/ko/dashboard       # → 200 (if authenticated)
curl -I http://localhost:3000/en/sign-in         # → 200

# Hardcoded string re-scan
rg -n '[가-힣]' src --type ts

# Link audit
rg -n "from 'next/link'" src --type ts          # should be empty after migration
```

---

## Error Recovery

High-risk files that must be backed up before modification:
- `src/proxy.ts` (or `src/middleware.ts` if not yet on Next.js 16)
- `next.config.ts`
- `src/app/layout.tsx`

If auth breaks after proxy chaining:
1. `git stash` or `git checkout src/proxy.ts src/middleware.ts`
2. Read `setup-guide.md` troubleshooting section
3. Verify `pathnameWithoutLocale` is used for route guards, not raw `pathname`
