# i18n Code Examples

All examples are for next-intl 4.x on Next.js 16 App Router with TypeScript, Prisma 6, Supabase SSR auth, and shadcn/ui. Adjust for other libraries as needed.

---

## File Structure After Setup

```
messages/
  ko.json                        # Korean (default locale)
  en.json                        # English
src/
  i18n/
    routing.ts                   # Locale routing config
    request.ts                   # Per-request config (message loading)
    navigation.ts                # Locale-aware Link, redirect, usePathname
  app/
    [locale]/
      layout.tsx                 # Locale layout (NextIntlClientProvider)
      page.tsx                   # Landing page (was app/page.tsx)
      (auth)/
        sign-in/page.tsx
        sign-up/page.tsx
      (dashboard)/
        dashboard/page.tsx
        settings/page.tsx
        billing/page.tsx
  proxy.ts                       # Chained: next-intl + Supabase auth on Next.js 16
next.config.ts                   # Wrapped with createNextIntlPlugin
```

---

## src/i18n/routing.ts

```typescript
import { defineRouting } from 'next-intl/routing';

export const routing = defineRouting({
  locales: ['ko', 'en'],
  defaultLocale: 'ko',
  // 'always'    → /ko/dashboard and /en/dashboard
  // 'as-needed' → /dashboard (Korean) and /en/dashboard (English)
  localePrefix: 'always',
});
```

---

## src/i18n/navigation.ts

```typescript
import { createNavigation } from 'next-intl/navigation';
import { routing } from './routing';

// Export locale-aware replacements for next/navigation and next/link
export const { Link, redirect, usePathname, useRouter, getPathname } =
  createNavigation(routing);
```

Usage in components:
```typescript
// Before migration
import Link from 'next/link';
import { redirect } from 'next/navigation';

// After migration — locale is injected automatically
import { Link, redirect } from '@/i18n/navigation';
```

---

## src/i18n/request.ts

```typescript
import { getRequestConfig } from 'next-intl/server';
import { routing } from './routing';

export default getRequestConfig(async ({ requestLocale }) => {
  // requestLocale is the locale from the [locale] segment
  let locale = await requestLocale;

  // Validate locale — fall back to default if invalid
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

## next.config.ts

```typescript
import type { NextConfig } from 'next';
import createNextIntlPlugin from 'next-intl/plugin';

const withNextIntl = createNextIntlPlugin('./src/i18n/request.ts');

const nextConfig: NextConfig = {
  serverExternalPackages: ['@polar-sh/sdk'],
  // ... existing config preserved
};

export default withNextIntl(nextConfig);
```

---

## Message Files

### messages/ko.json
```json
{
  "common": {
    "loading": "로딩 중...",
    "error": "오류가 발생했습니다",
    "save": "저장",
    "cancel": "취소",
    "delete": "삭제",
    "confirm": "확인"
  },
  "auth": {
    "signIn": "로그인",
    "signUp": "회원가입",
    "signOut": "로그아웃",
    "email": "이메일",
    "password": "비밀번호",
    "forgotPassword": "비밀번호를 잊으셨나요?",
    "noAccount": "계정이 없으신가요?",
    "hasAccount": "이미 계정이 있으신가요?",
    "signInWithGoogle": "Google로 로그인",
    "errors": {
      "invalidCredentials": "이메일 또는 비밀번호가 올바르지 않습니다",
      "emailRequired": "이메일을 입력해주세요",
      "passwordRequired": "비밀번호를 입력해주세요",
      "emailInvalid": "올바른 이메일 형식이 아닙니다"
    }
  },
  "dashboard": {
    "title": "대시보드",
    "welcome": "{name}님, 환영합니다!",
    "overview": "개요"
  },
  "settings": {
    "title": "설정",
    "profile": "프로필",
    "name": "이름",
    "email": "이메일",
    "saveChanges": "변경사항 저장",
    "saved": "저장되었습니다"
  },
  "billing": {
    "title": "결제 관리",
    "currentPlan": "현재 플랜",
    "upgrade": "업그레이드",
    "cancel": "구독 취소",
    "plans": {
      "starter": "스타터",
      "pro": "프로",
      "perMonth": "월"
    }
  },
  "nav": {
    "dashboard": "대시보드",
    "settings": "설정",
    "billing": "결제",
    "signOut": "로그아웃"
  }
}
```

### messages/en.json
```json
{
  "common": {
    "loading": "Loading...",
    "error": "An error occurred",
    "save": "Save",
    "cancel": "Cancel",
    "delete": "Delete",
    "confirm": "Confirm"
  },
  "auth": {
    "signIn": "Sign In",
    "signUp": "Sign Up",
    "signOut": "Sign Out",
    "email": "Email",
    "password": "Password",
    "forgotPassword": "Forgot your password?",
    "noAccount": "Don't have an account?",
    "hasAccount": "Already have an account?",
    "signInWithGoogle": "Sign in with Google",
    "errors": {
      "invalidCredentials": "Invalid email or password",
      "emailRequired": "Email is required",
      "passwordRequired": "Password is required",
      "emailInvalid": "Please enter a valid email address"
    }
  },
  "dashboard": {
    "title": "Dashboard",
    "welcome": "Welcome, {name}!",
    "overview": "Overview"
  },
  "settings": {
    "title": "Settings",
    "profile": "Profile",
    "name": "Name",
    "email": "Email",
    "saveChanges": "Save Changes",
    "saved": "Saved"
  },
  "billing": {
    "title": "Billing",
    "currentPlan": "Current Plan",
    "upgrade": "Upgrade",
    "cancel": "Cancel Subscription",
    "plans": {
      "starter": "Starter",
      "pro": "Pro",
      "perMonth": "/ month"
    }
  },
  "nav": {
    "dashboard": "Dashboard",
    "settings": "Settings",
    "billing": "Billing",
    "signOut": "Sign Out"
  }
}
```

---

## src/app/[locale]/layout.tsx

```typescript
import { NextIntlClientProvider } from 'next-intl';
import { getMessages } from 'next-intl/server';
import { notFound } from 'next/navigation';
import { routing } from '@/i18n/routing';

type Props = {
  children: React.ReactNode;
  params: Promise<{ locale: string }>;
};

export default async function LocaleLayout({ children, params }: Props) {
  const { locale } = await params;

  // Validate locale — show 404 for unknown locales
  if (!routing.locales.includes(locale as (typeof routing.locales)[number])) {
    notFound();
  }

  // Load all messages for this locale
  const messages = await getMessages();

  return (
    <html lang={locale}>
      <body>
        <NextIntlClientProvider messages={messages}>
          {children}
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

## Server Component Translation

```typescript
// src/app/[locale]/(dashboard)/dashboard/page.tsx
import { getTranslations } from 'next-intl/server';
import { getCurrentUser } from '@/lib/supabase/server';

export default async function DashboardPage() {
  const t = await getTranslations('dashboard');
  const user = await getCurrentUser();

  return (
    <div>
      <h1>{t('title')}</h1>
      <p>{t('welcome', { name: user?.email ?? '' })}</p>
    </div>
  );
}

// generateMetadata also works with getTranslations
export async function generateMetadata({
  params,
}: {
  params: Promise<{ locale: string }>;
}) {
  const { locale } = await params;
  const t = await getTranslations({ locale, namespace: 'dashboard' });
  return { title: t('title') };
}
```

---

## Client Component Translation

```typescript
// src/components/auth/sign-in-form.tsx
'use client';

import { useTranslations } from 'next-intl';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { signIn } from '@/actions/auth';

export function SignInForm() {
  const t = useTranslations('auth');

  return (
    <form action={signIn}>
      <Input
        type="email"
        name="email"
        placeholder={t('email')}
      />
      <Input
        type="password"
        name="password"
        placeholder={t('password')}
      />
      <Button type="submit">{t('signIn')}</Button>
      <p>{t('noAccount')}</p>
    </form>
  );
}
```

---

## Server Actions with Translations

```typescript
// src/actions/auth.ts
'use server';

import { getTranslations } from 'next-intl/server';
import { redirect } from '@/i18n/navigation';
import { createClient } from '@/lib/supabase/server';

export async function signIn(formData: FormData) {
  const t = await getTranslations('auth.errors');
  const supabase = await createClient();

  const email = formData.get('email') as string;
  if (!email) {
    return { error: t('emailRequired') };
  }

  const password = formData.get('password') as string;
  const { error } = await supabase.auth.signInWithPassword({ email, password });

  if (error) {
    return { error: t('invalidCredentials') };
  }

  redirect('/dashboard');
}
```

---

## Persist Locale Preference with Prisma + Supabase

```typescript
// src/app/[locale]/settings/actions.ts
'use server';

import { z } from 'zod';
import { redirect } from '@/i18n/navigation';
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

  redirect({ href: '/settings', locale });
}
```

```typescript
// src/lib/i18n/get-user-locale.ts
import { cookies } from 'next/headers';
import { prisma } from '@/lib/prisma';
import { createClient } from '@/lib/supabase/server';

export async function getUserLocale() {
  const cookieStore = await cookies();
  const cookieLocale = cookieStore.get('NEXT_LOCALE')?.value;

  if (cookieLocale) {
    return cookieLocale;
  }

  const supabase = await createClient();
  const {
    data: { user },
  } = await supabase.auth.getUser();

  if (!user) {
    return null;
  }

  const settings = await prisma.userSettings.findUnique({
    where: { userId: user.id },
    select: { locale: true },
  });

  return settings?.locale ?? null;
}
```

---

## src/proxy.ts

```typescript
import createMiddleware from 'next-intl/middleware';
import { NextRequest, NextResponse } from 'next/server';
import { routing } from '@/i18n/routing';
import { updateSession } from '@/lib/supabase/middleware';

const intlMiddleware = createMiddleware(routing);
const PROTECTED_ROUTES = ['/dashboard', '/settings', '/billing'];

export default async function proxy(request: NextRequest) {
  const intlResponse = intlMiddleware(request);

  if (
    intlResponse.status === 307 ||
    intlResponse.status === 308 ||
    intlResponse.headers.has('location')
  ) {
    return intlResponse;
  }

  const { pathname } = request.nextUrl;
  const localeSegment = routing.locales.find(
    (locale) => pathname === `/${locale}` || pathname.startsWith(`/${locale}/`)
  );
  const pathnameWithoutLocale = localeSegment
    ? pathname.slice(localeSegment.length + 1) || '/'
    : pathname;

  const { user, supabaseResponse } = await updateSession(request);

  const isProtectedRoute = PROTECTED_ROUTES.some((route) =>
    pathnameWithoutLocale.startsWith(route)
  );

  if (isProtectedRoute && !user) {
    const locale = localeSegment ?? routing.defaultLocale;
    return NextResponse.redirect(new URL(`/${locale}/sign-in`, request.url));
  }

  return supabaseResponse;
}

export const config = {
  matcher: ['/((?!api|trpc|_next|_vercel|.*\\..*).*)'],
};
```

---

## Locale-Aware Link Component

```typescript
// src/components/nav/nav-link.tsx
'use client';

import { useTranslations } from 'next-intl';
import { Link } from '@/i18n/navigation';  // NOT next/link

export function NavLinks() {
  const t = useTranslations('nav');

  return (
    <nav>
      {/* Link automatically prepends the current locale */}
      <Link href="/dashboard">{t('dashboard')}</Link>
      <Link href="/settings">{t('settings')}</Link>
      <Link href="/billing">{t('billing')}</Link>
    </nav>
  );
}
```

---

## Locale Switcher Component

```typescript
// src/components/locale-switcher.tsx
'use client';

import { startTransition } from 'react';
import { useLocale } from 'next-intl';
import { useRouter, usePathname } from '@/i18n/navigation';
import { routing } from '@/i18n/routing';

const LOCALE_LABELS: Record<string, string> = {
  ko: '한국어',
  en: 'English',
};

export function LocaleSwitcher() {
  const locale = useLocale();
  const router = useRouter();
  const pathname = usePathname();

  function switchLocale(newLocale: string) {
    startTransition(() => {
      router.replace(pathname, { locale: newLocale });
    });
  }

  return (
    <div>
      {routing.locales.map((loc) => (
        <button
          key={loc}
          onClick={() => switchLocale(loc)}
          disabled={loc === locale}
          style={{ fontWeight: loc === locale ? 'bold' : 'normal' }}
        >
          {LOCALE_LABELS[loc]}
        </button>
      ))}
    </div>
  );
}
```

---

## TypeScript Message Key Augmentation (Optional but Recommended)

```typescript
// src/types/next-intl.d.ts
import type messages from '../../messages/ko.json';

// This enables autocompletion for all translation keys
declare module 'next-intl' {
  interface AppConfig {
    messages: typeof messages;
  }
}
```

After this, `t('nonExistent')` will show a TypeScript error.

---

## Paraglide Setup Example

```bash
npm install @inlang/paraglide-js @inlang/paraglide-next
npx paraglide-js init
```

```typescript
// next.config.ts
import { paraglidePlugin } from '@inlang/paraglide-next/plugin';

export default paraglidePlugin(nextConfig, {
  paraglide: {
    project: './project.inlang',
    outdir: './src/paraglide',
  },
});
```

```typescript
// Usage — type-safe, tree-shaken
import * as m from '@/paraglide/messages';
import { setLanguageTag } from '@/paraglide/runtime';

// Build error if key doesn't exist
console.log(m.dashboard_title());
console.log(m.auth_signIn());
```

---

## Best Practices

### Middleware Chaining Order
Always run i18n middleware **before** auth middleware. The i18n layer converts `/dashboard` to `/ko/dashboard`. Auth logic must then operate on the locale-stripped path `/dashboard` to match `PROTECTED_ROUTES`.

### Message Namespacing
Use two levels max: `namespace.key`. Avoid deep nesting like `auth.form.validation.email.required` — it makes keys hard to scan and refactor.

```json
// Good
{ "auth": { "emailRequired": "..." } }

// Avoid
{ "auth": { "form": { "validation": { "email": { "required": "..." } } } } }
```

### AI Translation Workflow
1. Write all keys in Korean (`messages/ko.json`)
2. Use Claude or GPT to generate English: `"Translate all values in this JSON to English. Preserve the key structure and ICU placeholders like {name}."`
3. Diff `messages/ko.json` and `messages/en.json` to find missing keys
4. Scan for newly hardcoded strings: `rg -n '[가-힣]' src`

### Server Actions Pattern with i18n
Server Actions in this boilerplate return `{ error: string }`. Use `getTranslations()` inside the action to return localized error messages. The locale is available from the request context automatically via `next-intl/server`.

### Locale in SEO
```typescript
// Add hreflang alternates for all locales
export async function generateMetadata({ params }: Props) {
  const { locale } = await params;
  return {
    alternates: {
      canonical: `https://yourdomain.com/${locale}`,
      languages: {
        ko: 'https://yourdomain.com/ko',
        en: 'https://yourdomain.com/en',
      },
    },
  };
}
```
