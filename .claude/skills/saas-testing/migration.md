# Migration Guide

Migration paths for common test infrastructure transitions: Jest → Vitest, Cypress → Playwright, and CRA testing → Next.js App Router testing.

---

## 1. Jest → Vitest

### Why migrate
- Vitest is 2–4× faster on TypeScript/ESM codebases due to Vite's module graph.
- No `transformIgnorePatterns` workarounds for ESM-only packages (`@supabase/ssr`, `@polar-sh/sdk`).
- `vi.*` API is a drop-in superset of `jest.*` — most test files require only import changes.

### Step-by-step

**Step 1 — Install Vitest, remove Jest**

```bash
# Install Vitest
npm install -D vitest @vitest/coverage-v8 vite-tsconfig-paths @vitejs/plugin-react

# Remove Jest
npm uninstall jest jest-environment-jsdom @types/jest ts-jest babel-jest jest-fixed-jsdom
```

**Step 2 — Replace `jest.config.ts` with `vitest.config.ts`**

```bash
rm jest.config.ts
```

Create `vitest.config.ts` — see `setup-guide.md` Step 2 for the full config.

**Step 3 — Update package.json scripts**

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

**Step 4 — Replace Jest globals with Vitest imports**

Find all test files importing from `@jest/globals` or relying on Jest auto-globals:

```bash
grep -r "from '@jest/globals'" src/
grep -r "jest\." src/ --include="*.test.*"
```

In each file, add Vitest imports at the top:

```typescript
// Before (Jest globals or @jest/globals)
import { describe, it, expect, jest } from '@jest/globals'
// or no import (relying on globals)

// After (Vitest)
import { describe, it, expect, vi } from 'vitest'
```

**Step 5 — Replace `jest.*` API calls with `vi.*`**

| Jest | Vitest equivalent |
|------|------------------|
| `jest.fn()` | `vi.fn()` |
| `jest.mock('module')` | `vi.mock('module')` |
| `jest.spyOn(obj, 'method')` | `vi.spyOn(obj, 'method')` |
| `jest.clearAllMocks()` | `vi.clearAllMocks()` |
| `jest.resetAllMocks()` | `vi.resetAllMocks()` |
| `jest.restoreAllMocks()` | `vi.restoreAllMocks()` |
| `jest.useFakeTimers()` | `vi.useFakeTimers()` |
| `jest.runAllTimers()` | `vi.runAllTimers()` |
| `jest.setTimeout(ms)` | `vi.setConfig({ testTimeout: ms })` |

Run this sed command to bulk-replace in `src/`:

```bash
find src -name "*.test.*" -o -name "*.spec.*" | xargs sed -i '' \
  -e 's/jest\.fn(/vi.fn(/g' \
  -e 's/jest\.mock(/vi.mock(/g' \
  -e 's/jest\.spyOn(/vi.spyOn(/g' \
  -e 's/jest\.clearAllMocks(/vi.clearAllMocks(/g' \
  -e 's/jest\.resetAllMocks(/vi.resetAllMocks(/g' \
  -e 's/jest\.useFakeTimers(/vi.useFakeTimers(/g'
```

**Step 6 — Update MSW to v2 if on MSW v1**

See the MSW migration section below.

**Step 7 — Run and fix**

```bash
npm run test:run 2>&1 | head -60
```

Common issues and fixes:

| Error | Fix |
|-------|-----|
| `Cannot find module 'vitest'` | Check `vitest.config.ts` exists and `vitest` is in devDependencies |
| `ReferenceError: vi is not defined` | Add `import { vi } from 'vitest'` or set `globals: true` in vitest.config.ts |
| `Cannot find module '@/...'` | Confirm `vite-tsconfig-paths` plugin is in vitest.config.ts |
| Prisma connection errors | Add `pool: 'forks'` to vitest.config.ts test options |

---

## 2. MSW v1 → MSW v2

MSW 2.0 introduced breaking API changes. If your project uses MSW 1.x:

```bash
npm install -D msw@latest
```

**Handler API changes:**

```typescript
// MSW v1
import { rest } from 'msw'

rest.get('/api/user', (req, res, ctx) => {
  return res(ctx.status(200), ctx.json({ id: '1' }))
})

// MSW v2
import { http, HttpResponse } from 'msw'

http.get('/api/user', () => {
  return HttpResponse.json({ id: '1' }, { status: 200 })
})
```

**Server setup changes:**

```typescript
// MSW v1
import { setupServer } from 'msw/node'
// no change — setupServer API is the same

// MSW v2: onUnhandledRequest option moved to listen()
server.listen({ onUnhandledRequest: 'warn' })
```

**GraphQL handler changes:**

```typescript
// MSW v1
import { graphql } from 'msw'
graphql.query('GetUser', (req, res, ctx) => { ... })

// MSW v2
import { graphql, HttpResponse } from 'msw'
graphql.query('GetUser', () => {
  return HttpResponse.json({ data: { user: { id: '1' } } })
})
```

---

## 3. Cypress → Playwright

### Why migrate
- Playwright runs tests in parallel across workers by default; Cypress requires Cypress Cloud for parallelism.
- Playwright supports Chrome, Firefox, and WebKit (Safari) natively; Cypress supports only Chrome-family browsers in free tier.
- Playwright's `page.route()` is more flexible than `cy.intercept()` for complex mocking scenarios.

### Step-by-step

**Step 1 — Install Playwright, remove Cypress**

```bash
npm install -D @playwright/test
npx playwright install --with-deps chromium

npm uninstall cypress @cypress/webpack-preprocessor
rm -rf cypress cypress.config.ts
```

**Step 2 — Create `playwright.config.ts`** — see `setup-guide.md` Part B.

**Step 3 — Migrate test files**

Create an `e2e/` directory. Port Cypress tests to Playwright:

| Cypress | Playwright |
|---------|------------|
| `cy.visit('/path')` | `await page.goto('/path')` |
| `cy.get('[data-testid="x"]')` | `page.getByTestId('x')` |
| `cy.contains('text')` | `page.getByText('text')` |
| `cy.get('button').click()` | `await page.getByRole('button').click()` |
| `cy.intercept('GET', '/api/*', {...})` | `await page.route('/api/**', route => route.fulfill({...}))` |
| `cy.wait('@alias')` | `await page.waitForResponse('/api/endpoint')` |
| `cy.url().should('include', '/dashboard')` | `await expect(page).toHaveURL('/dashboard')` |
| `cy.get('input').type('text')` | `await page.getByRole('textbox').fill('text')` |
| `beforeEach(() => cy.login())` | `test.beforeEach(async ({ page }) => { await login(page) })` |

**Step 4 — Migrate custom commands to helper functions**

```typescript
// Cypress: cypress/support/commands.ts
Cypress.Commands.add('login', (email, password) => {
  cy.visit('/sign-in')
  cy.get('[name="email"]').type(email)
  cy.get('[name="password"]').type(password)
  cy.get('button[type="submit"]').click()
})

// Playwright: e2e/helpers/auth.ts
import { Page } from '@playwright/test'

export async function login(page: Page, email: string, password: string) {
  await page.goto('/sign-in')
  await page.getByLabel('Email').fill(email)
  await page.getByLabel('Password').fill(password)
  await page.getByRole('button', { name: /sign in/i }).click()
  await page.waitForURL('/dashboard')
}
```

---

## 4. CRA Testing → Next.js App Router Testing

If migrating from Create React App's built-in Jest + React Testing Library setup:

**Key differences:**

| CRA | Next.js App Router |
|-----|--------------------|
| `react-scripts test` | `vitest run` or `jest --ci` |
| `process.env.REACT_APP_*` | `process.env.NEXT_PUBLIC_*` |
| No Server Components | Server Components are async functions |
| `useEffect` for data fetching | `async` page/layout components |
| `react-router-dom` | `next/navigation` (mock required) |
| No Server Actions | Server Actions (require `requireAuth()` mock) |

**Mocks to add in `src/test/setup.ts`:**

```typescript
// Mock next/navigation globally
vi.mock('next/navigation', () => ({
  useRouter: vi.fn(() => ({
    push: vi.fn(),
    replace: vi.fn(),
    back: vi.fn(),
    prefetch: vi.fn(),
  })),
  usePathname: vi.fn(() => '/'),
  useSearchParams: vi.fn(() => new URLSearchParams()),
  redirect: vi.fn(),
}))

// Mock next/headers
vi.mock('next/headers', () => ({
  cookies: vi.fn(() => ({
    getAll: vi.fn().mockReturnValue([]),
    set: vi.fn(),
    get: vi.fn(),
  })),
  headers: vi.fn(() => new Headers()),
}))

// Mock next/cache
vi.mock('next/cache', () => ({
  revalidatePath: vi.fn(),
  revalidateTag: vi.fn(),
  unstable_cache: vi.fn((fn) => fn),
}))
```
