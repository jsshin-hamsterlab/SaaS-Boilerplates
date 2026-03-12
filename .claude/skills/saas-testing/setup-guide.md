# Setup Guide

Step-by-step setup for Vitest + Playwright (recommended defaults). Provider-specific branches cover Jest and Cypress alternatives.

---

## Prerequisites

```bash
# Verify Node version (18+ required)
node -v  # expect v18.x, v20.x, or v22.x

# Confirm project compiles
npm run type-check

# Create safety branch
git checkout -b chore/add-testing
```

---

## Part A: Vitest (Unit + Integration)

### Step 1 — Install packages

```bash
npm install -D \
  vitest \
  @vitest/coverage-v8 \
  @vitejs/plugin-react \
  vite-tsconfig-paths \
  @testing-library/react \
  @testing-library/jest-dom \
  @testing-library/user-event \
  msw \
  jsdom
```

### Step 2 — Create `vitest.config.ts`

```typescript
// vitest.config.ts (project root)
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [react(), tsconfigPaths()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
    include: ['src/**/*.{test,spec}.{ts,tsx}'],
    exclude: ['e2e/**', 'node_modules/**', '.next/**'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      include: ['src/actions/**', 'src/lib/**'],
      exclude: ['src/test/**', 'src/components/ui/**', '**/*.d.ts'],
      thresholds: {
        lines: 70,
        functions: 70,
        branches: 65,
      },
    },
    // forks pool: more compatible with Prisma binary engine
    pool: 'forks',
  },
})
```

### Step 3 — Add test scripts to `package.json`

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage",
    "test:ui": "vitest --ui"
  }
}
```

### Step 4 — Create global setup file

```typescript
// src/test/setup.ts
import '@testing-library/jest-dom'
import { afterAll, afterEach, beforeAll } from 'vitest'
import { server } from '@/test/helpers/mocks/server'

beforeAll(() => server.listen({ onUnhandledRequest: 'warn' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

### Step 5 — Create MSW helpers

```bash
mkdir -p src/test/helpers/mocks
```

Create `src/test/helpers/mocks/server.ts`:

```typescript
import { setupServer } from 'msw/node'
import { handlers } from './handlers'

export const server = setupServer(...handlers)
```

Create `src/test/helpers/mocks/handlers.ts` with your Supabase and Polar mock handlers.
See `${CLAUDE_SKILL_DIR}/examples.md` for the full handlers file.

### Step 6 — Create `.env.test`

```bash
cp .env.sample .env.test
```

Edit `.env.test` — fill in local Supabase values (get from `npx supabase status`):

```bash
DATABASE_URL="postgresql://postgres:postgres@127.0.0.1:54322/postgres"
DIRECT_URL="postgresql://postgres:postgres@127.0.0.1:54322/postgres"
NEXT_PUBLIC_SUPABASE_URL="http://127.0.0.1:54321"
NEXT_PUBLIC_SUPABASE_ANON_KEY="<anon-key-from-supabase-status>"
SUPABASE_SERVICE_ROLE_KEY="<service-role-key-from-supabase-status>"
PAYMENT_GATEWAY="mock"
# Leave UPSTASH_REDIS_REST_URL unset to use InMemoryRateLimiter
```

### Step 7 — Verify Vitest setup

```bash
npm run type-check   # must pass first
npm run test:run     # should report "No test files found" (clean is fine)
```

Write a smoke test to confirm setup:

```typescript
// src/test/smoke.test.ts
import { describe, it, expect } from 'vitest'
import { cn } from '@/lib/utils'

describe('smoke test', () => {
  it('cn utility merges classes', () => {
    expect(cn('a', 'b')).toBe('a b')
    expect(cn('px-4', 'px-2')).toBe('px-2') // tailwind-merge deduplication
  })
})
```

```bash
npm run test:run   # should show 1 passed
```

---

## Part B: Playwright (E2E)

### Step 1 — Install Playwright

```bash
npm install -D @playwright/test
npx playwright install --with-deps chromium firefox
```

For CI caching, only install Chromium:

```bash
npx playwright install --with-deps chromium
```

### Step 2 — Create `playwright.config.ts`

```typescript
// playwright.config.ts (project root)
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 4 : undefined,
  reporter: process.env.CI ? 'github' : 'html',
  use: {
    baseURL: process.env.PLAYWRIGHT_BASE_URL ?? 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'on-first-retry',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
  ],
})
```

### Step 3 — Add E2E scripts to `package.json`

```json
{
  "scripts": {
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:e2e:debug": "playwright test --debug"
  }
}
```

### Step 4 — Create E2E test directory and first test

```bash
mkdir e2e
```

```typescript
// e2e/smoke.spec.ts
import { test, expect } from '@playwright/test'

test('landing page loads', async ({ page }) => {
  await page.goto('/')
  await expect(page).toHaveTitle(/.+/)
  await expect(page.getByRole('main')).toBeVisible()
})
```

### Step 5 — Create `.env.e2e` for E2E credentials

```bash
# .env.e2e (never commit real credentials)
PLAYWRIGHT_BASE_URL="http://localhost:3000"
E2E_TEST_EMAIL="e2e@example.com"
E2E_TEST_PASSWORD="E2ETestPassword123!"
```

Create the E2E test user in local Supabase:

```bash
# Register via the app UI, or use Supabase CLI:
npx supabase auth admin create-user --email e2e@example.com --password E2ETestPassword123!
```

### Step 6 — Run E2E smoke test

```bash
# Start dev server in another terminal
npm run dev

# Run E2E tests
npm run test:e2e -- e2e/smoke.spec.ts
```

---

## Part C: TypeScript — Add test types to `tsconfig.json`

If `compilerOptions.types` is set explicitly, add Vitest globals:

```json
{
  "compilerOptions": {
    "types": ["vitest/globals"]
  }
}
```

Or create a `tsconfig.test.json` that extends the base:

```json
{
  "extends": "./tsconfig.json",
  "include": ["src/test/**/*", "src/**/*.test.*", "e2e/**/*"]
}
```

---

## Part D: GitHub Actions CI

```yaml
# .github/workflows/test.yml
name: Test

on:
  push:
    branches: [main]
  pull_request:

jobs:
  unit:
    name: Unit + Integration
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run type-check
      - run: npm run test:run
        env:
          DATABASE_URL: ${{ secrets.TEST_DATABASE_URL }}
          NEXT_PUBLIC_SUPABASE_URL: ${{ secrets.TEST_SUPABASE_URL }}
          NEXT_PUBLIC_SUPABASE_ANON_KEY: ${{ secrets.TEST_SUPABASE_ANON_KEY }}
          PAYMENT_GATEWAY: mock

  e2e:
    name: E2E
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - name: Cache Playwright browsers
        uses: actions/cache@v4
        with:
          path: ~/.cache/ms-playwright
          key: playwright-${{ hashFiles('package-lock.json') }}
      - run: npx playwright install --with-deps chromium
      - run: npm run build
        env:
          PAYMENT_GATEWAY: mock
          NEXT_PUBLIC_SUPABASE_URL: ${{ secrets.TEST_SUPABASE_URL }}
          NEXT_PUBLIC_SUPABASE_ANON_KEY: ${{ secrets.TEST_SUPABASE_ANON_KEY }}
      - run: npm run test:e2e -- --project=chromium
        env:
          PLAYWRIGHT_BASE_URL: http://localhost:3000
          E2E_TEST_EMAIL: ${{ secrets.E2E_TEST_EMAIL }}
          E2E_TEST_PASSWORD: ${{ secrets.E2E_TEST_PASSWORD }}
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

---

## Alternative: Jest instead of Vitest

If you need Jest (e.g., migrating an existing suite):

```bash
npm install -D jest jest-environment-jsdom @types/jest ts-jest \
  @testing-library/react @testing-library/jest-dom msw
```

Create `jest.config.ts`:

```typescript
import type { Config } from 'jest'
import nextJest from 'next/jest.js'

const createJestConfig = nextJest({ dir: './' })

const config: Config = {
  coverageProvider: 'v8',
  testEnvironment: 'jsdom',
  setupFilesAfterFramework: ['<rootDir>/src/test/setup.ts'],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
  transformIgnorePatterns: [
    '/node_modules/(?!(@supabase|@polar-sh)/)',
  ],
}

export default createJestConfig(config)
```

Add to `package.json`:

```json
{
  "scripts": {
    "test": "jest --watchAll=false",
    "test:coverage": "jest --coverage"
  }
}
```

See `migration.md` for full Jest→Vitest migration if you want to switch later.

---

## Alternative: Cypress instead of Playwright

```bash
npm install -D cypress
npx cypress open   # launches setup wizard
```

Create `cypress.config.ts`:

```typescript
import { defineConfig } from 'cypress'

export default defineConfig({
  e2e: {
    baseUrl: 'http://localhost:3000',
    specPattern: 'cypress/e2e/**/*.cy.{ts,tsx}',
    supportFile: 'cypress/support/e2e.ts',
    video: false,
    screenshotOnRunFailure: true,
  },
})
```

Add to `package.json`:

```json
{
  "scripts": {
    "test:e2e": "cypress run",
    "test:e2e:open": "cypress open"
  }
}
```
