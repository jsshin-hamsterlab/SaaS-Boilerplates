# i18n Setup Guide (next-intl)

Step-by-step setup for next-intl 4.x with this boilerplate. For Next.js 16, use `src/proxy.ts`; if your project is still on Next.js 15 or older, keep the same logic in `src/middleware.ts`. The proxy chaining section is the most critical part.

---

## Prerequisites

- Node.js 20.9+
- This boilerplate running locally (`npm run dev` works)
- Supabase local instance running (`npm run supabase:start`)

---

## Step 1: Create Safety Branch

```bash
git checkout -b feat/i18n-$(date +%Y%m%d-%H%M%S)
```

Never apply i18n changes directly to `main`. Proxy errors can break auth for all users.

---

## Step 2: Install next-intl

```bash
npm install next-intl
```

Verify installation:
```bash
node -e "require('next-intl'); console.log('next-intl installed')"
```

---

## Step 3: Create i18n Config Files

### src/i18n/routing.ts

```typescript
import { defineRouting } from 'next-intl/routing';

export const routing = defineRouting({
  locales: ['ko', 'en'],
  defaultLocale: 'ko',
  localePrefix: 'always',
});
```

### src/i18n/navigation.ts

```typescript
import { createNavigation } from 'next-intl/navigation';
import { routing } from './routing';

export const { Link, redirect, usePathname, useRouter, getPathname } =
  createNavigation(routing);
```

### src/i18n/request.ts

```typescript
import { getRequestConfig } from 'next-intl/server';
import { routing } from './routing';

export default getRequestConfig(async ({ requestLocale }) => {
  let locale = await requestLocale;

  if (!locale || !routing.locales.includes(locale as (typeof routing.locales)[number])) {
    locale = routing.defaultLocale;
  }

  return {
    locale,
    messages: (await import(`../../messages/${locale}.json`)).default,
  };
});
```

---

## Step 4: Create Message Files

```bash
mkdir -p messages
```

Create `messages/ko.json` and `messages/en.json` — see `examples.md` for full content.

Minimal starting files:

```json
// messages/ko.json
{
  "common": { "loading": "로딩 중...", "error": "오류가 발생했습니다" },
  "auth": { "signIn": "로그인", "signUp": "회원가입", "signOut": "로그아웃" },
  "nav": { "dashboard": "대시보드", "settings": "설정", "billing": "결제" }
}
```

```json
// messages/en.json
{
  "common": { "loading": "Loading...", "error": "An error occurred" },
  "auth": { "signIn": "Sign In", "signUp": "Sign Up", "signOut": "Sign Out" },
  "nav": { "dashboard": "Dashboard", "settings": "Settings", "billing": "Billing" }
}
```

---

## Step 5: Update next.config.ts

**Read current file first:**
```bash
cat next.config.ts
```

Wrap the existing config with `createNextIntlPlugin`:

```typescript
import type { NextConfig } from 'next';
import createNextIntlPlugin from 'next-intl/plugin';

const withNextIntl = createNextIntlPlugin('./src/i18n/request.ts');

const nextConfig: NextConfig = {
  serverExternalPackages: ['@polar-sh/sdk'],
  // ALL existing config preserved here
};

export default withNextIntl(nextConfig);
```

---

## Step 6: Create [locale] Layout

Create `src/app/[locale]/layout.tsx`:

```typescript
import type { Metadata } from 'next';
import { NextIntlClientProvider } from 'next-intl';
import { getMessages } from 'next-intl/server';
import { notFound } from 'next/navigation';
import { routing } from '@/i18n/routing';
import { Providers } from '@/components/providers';

type Props = {
  children: React.ReactNode;
  params: Promise<{ locale: string }>;
};

export const metadata: Metadata = {
  title: { template: '%s | SaaS App', default: 'SaaS App' },
};

export default async function LocaleLayout({ children, params }: Props) {
  const { locale } = await params;

  if (!routing.locales.includes(locale as (typeof routing.locales)[number])) {
    notFound();
  }

  const messages = await getMessages();

  return (
    <html lang={locale} suppressHydrationWarning>
      <body>
        <NextIntlClientProvider messages={messages}>
          <Providers>{children}</Providers>
        </NextIntlClientProvider>
      </body>
    </html>
  );
}

export function generateStaticParams() {
  return routing.locales.map((locale) => ({ locale }));
}
```

---

## Step 7: Migrate Pages to [locale] Segment

Move all pages from `src/app/` to `src/app/[locale]/`:

```
Before:                           After:
src/app/
  page.tsx                   →    src/app/[locale]/page.tsx
  (auth)/                    →    src/app/[locale]/(auth)/
    sign-in/page.tsx         →      sign-in/page.tsx
    sign-up/page.tsx         →      sign-up/page.tsx
  (dashboard)/               →    src/app/[locale]/(dashboard)/
    dashboard/page.tsx       →      dashboard/page.tsx
    settings/page.tsx        →      settings/page.tsx
    billing/page.tsx         →      billing/page.tsx
  layout.tsx                 →    Keep as root layout (minimal)
```

The root `src/app/layout.tsx` should be kept minimal — it no longer needs `<html>` or `<body>` tags since those are in the locale layout:

```typescript
// src/app/layout.tsx — keep minimal
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return children;
}
```

---

## Step 8: Update Proxy (CRITICAL)

**Read the current proxy or middleware in full before editing:**
```bash
cat src/proxy.ts 2>/dev/null || cat src/middleware.ts
```

This is the highest-risk change. On Next.js 16, create or replace `src/proxy.ts` with the chained version below:

```typescript
import createMiddleware from 'next-intl/middleware';
import { routing } from './i18n/routing';
import { updateSession } from '@/lib/supabase/middleware';
import { NextRequest, NextResponse } from 'next/server';

const intlMiddleware = createMiddleware(routing);

// Routes that require authentication (without locale prefix)
const PROTECTED_ROUTES = ['/dashboard', '/settings', '/billing'];
// Routes that should redirect authenticated users away
const AUTH_ROUTES = ['/sign-in', '/sign-up'];

export default async function proxy(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Skip static files (belt-and-suspenders beyond the matcher)
  if (
    pathname.startsWith('/_next') ||
    pathname.startsWith('/api/') ||
    pathname.includes('.')
  ) {
    return NextResponse.next();
  }

  // Step 1: Run next-intl middleware first
  // This handles: locale detection, prefix redirect, locale cookie setting
  const intlResponse = intlMiddleware(request);

  // If next-intl issued a redirect, return it immediately
  // Do NOT run auth logic on redirect responses — it causes loops
  if (intlResponse.status === 307 || intlResponse.status === 308 ||
      intlResponse.headers.has('location')) {
    return intlResponse;
  }

  // Step 2: Strip locale prefix for auth route matching
  const localeSegment = routing.locales.find(
    (locale) =>
      pathname === `/${locale}` || pathname.startsWith(`/${locale}/`)
  );
  const pathnameWithoutLocale = localeSegment
    ? pathname.slice(localeSegment.length + 1) || '/'
    : pathname;

  // Step 3: Refresh Supabase session (required on every request)
  const { user, supabaseResponse } = await updateSession(request);

  // Step 4: Auth guard using locale-stripped path
  const isProtectedRoute = PROTECTED_ROUTES.some((route) =>
    pathnameWithoutLocale.startsWith(route)
  );
  const isAuthRoute = AUTH_ROUTES.some((route) =>
    pathnameWithoutLocale.startsWith(route)
  );

  if (isProtectedRoute && !user) {
    // Redirect to sign-in, preserving locale
    const locale = localeSegment ?? routing.defaultLocale;
    const signInUrl = new URL(`/${locale}/sign-in`, request.url);
    signInUrl.searchParams.set('redirectTo', pathname);
    return NextResponse.redirect(signInUrl);
  }

  if (isAuthRoute && user) {
    // Redirect authenticated users away from auth pages
    const locale = localeSegment ?? routing.defaultLocale;
    return NextResponse.redirect(new URL(`/${locale}/dashboard`, request.url));
  }

  return supabaseResponse;
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
};
```

---

## Step 9: Migrate Components

### Replace next/link imports

```bash
# Find all files importing from next/link
rg -l "from 'next/link'" src
```

For each file, replace:
```typescript
// Before
import Link from 'next/link';

// After
import { Link } from '@/i18n/navigation';
```

### Replace next/navigation imports

```typescript
// Before
import { redirect, usePathname, useRouter } from 'next/navigation';

// After — locale-aware versions
import { redirect, usePathname, useRouter } from '@/i18n/navigation';
```

### Replace hardcoded strings

```bash
# Find hardcoded Korean strings
rg -n '[가-힣]' src --type ts
```

For each hit, extract to the message file and replace with `t('key')`.

---

## Step 10: Add TypeScript Augmentation (Optional)

```typescript
// src/types/next-intl.d.ts
import type messages from '../../messages/ko.json';

declare module 'next-intl' {
  interface AppConfig {
    messages: typeof messages;
  }
}
```

---

## Step 11: Persist Locale Preference

Use a Server Action so the selected locale survives auth refreshes and new devices:

```typescript
// src/app/[locale]/settings/actions.ts
'use server';

import { z } from 'zod';
import { prisma } from '@/lib/prisma';
import { requireAuth } from '@/lib/auth';
import { createClient } from '@/lib/supabase/server';

const localeSchema = z.enum(['ko', 'en']);

export async function saveLocalePreference(input: unknown) {
  const { locale } = localeSchema.parse(input);
  const user = await requireAuth();
  const supabase = await createClient();

  await prisma.userSettings.upsert({
    where: { userId: user.id },
    update: { locale },
    create: { userId: user.id, locale },
  });

  await supabase.auth.updateUser({
    data: { localePreference: locale },
  });
}
```

---

## Step 12: Verify

```bash
# Type check — must pass with zero errors
npm run type-check

# Lint separately — Next.js 16 no longer runs lint during build
npm run lint

# Start dev server
npm run dev

# Test locale routing
open http://localhost:3000          # Should redirect to /ko/...
open http://localhost:3000/en       # Should show English landing page
open http://localhost:3000/ko/dashboard  # Should redirect to /ko/sign-in if not authenticated
open http://localhost:3000/en/dashboard  # Same guard in English locale
```

---

## Troubleshooting

### Redirect Loop on /ko/... or /en/...

**Symptom:** Browser shows "too many redirects" on any locale URL.

**Cause:** next-intl proxy redirects, then auth logic redirects back, infinite loop.

**Fix:** Ensure the auth redirect target includes the locale prefix:
```typescript
// Wrong — redirects to /sign-in which next-intl then redirects to /ko/sign-in
return NextResponse.redirect(new URL('/sign-in', request.url));

// Correct — already has locale prefix
const locale = localeSegment ?? routing.defaultLocale;
return NextResponse.redirect(new URL(`/${locale}/sign-in`, request.url));
```

### Auth Routes No Longer Protected After i18n

**Symptom:** `/ko/dashboard` is accessible without authentication.

**Cause:** PROTECTED_ROUTES comparison uses full pathname including locale prefix, but the route constants don't have the prefix.

**Fix:** Always compare using `pathnameWithoutLocale`:
```typescript
// Wrong
const isProtected = PROTECTED_ROUTES.some(r => pathname.startsWith(r));
// /ko/dashboard does NOT start with /dashboard → unprotected!

// Correct
const isProtected = PROTECTED_ROUTES.some(r => pathnameWithoutLocale.startsWith(r));
// /dashboard starts with /dashboard → protected
```

### Locale Not Persisting Between Page Navigations

**Symptom:** Clicking a link resets to the default locale.

**Cause:** Using `next/link` instead of the locale-aware `Link` from `@/i18n/navigation`.

**Fix:**
```bash
rg -n "from 'next/link'" src
# Replace all remaining instances with @/i18n/navigation Link
```

### `<html lang="...">` Always Shows Default Locale

**Symptom:** `<html lang="ko">` even on English pages.

**Cause:** Root `app/layout.tsx` has a hardcoded `lang` attribute. The locale layout should set `lang`.

**Fix:** Move `<html lang={locale}>` to `src/app/[locale]/layout.tsx` and make root layout return `{children}` only.

### `getTranslations` Error: "No locale found"

**Symptom:** Server Component throws: `"Could not resolve the locale from the request."`

**Cause:** `src/i18n/request.ts` is not found, or `createNextIntlPlugin` path is wrong in `next.config.ts`.

**Fix:** Verify the path in `next.config.ts`:
```typescript
// Must match the actual file location
const withNextIntl = createNextIntlPlugin('./src/i18n/request.ts');
```

### API Routes Breaking

**Symptom:** `/api/health` or `/api/webhooks/polar` returning unexpected locale redirects.

**Fix:** The middleware matcher already excludes `/api/` — verify the `config.matcher` in your middleware:
```typescript
export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico|api/|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)'],
};
```
