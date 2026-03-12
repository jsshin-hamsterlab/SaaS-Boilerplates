# Testing Examples

Production-ready test patterns for the SaaS boilerplate. All imports use the `@/` alias. All examples target Vitest 3.x + MSW 2.x + Playwright 1.50+.

---

## Test Setup Files

### `src/test/setup.ts` — Global test setup

```typescript
import '@testing-library/jest-dom'
import { afterAll, afterEach, beforeAll } from 'vitest'
import { server } from '@/test/helpers/mocks/server'

// Start MSW Node server before all tests
beforeAll(() => server.listen({ onUnhandledRequest: 'warn' }))

// Reset handlers after each test to prevent test pollution
afterEach(() => server.resetHandlers())

// Clean up after all tests
afterAll(() => server.close())
```

### `src/test/helpers/mocks/server.ts` — MSW Node server

```typescript
import { setupServer } from 'msw/node'
import { handlers } from '@/test/helpers/mocks/handlers'

export const server = setupServer(...handlers)
```

### `src/test/helpers/mocks/handlers.ts` — MSW request handlers

```typescript
import { http, HttpResponse } from 'msw'

const SUPABASE_URL = process.env.NEXT_PUBLIC_SUPABASE_URL ?? 'http://127.0.0.1:54321'
const POLAR_API_URL = 'https://api.polar.sh'

export const handlers = [
  // Supabase Auth: get current user
  http.get(`${SUPABASE_URL}/auth/v1/user`, () => {
    return HttpResponse.json({
      id: 'test-user-id',
      email: 'test@example.com',
      role: 'authenticated',
      aud: 'authenticated',
    })
  }),

  // Supabase Auth: sign in with password
  http.post(`${SUPABASE_URL}/auth/v1/token`, () => {
    return HttpResponse.json({
      access_token: 'mock-access-token',
      refresh_token: 'mock-refresh-token',
      token_type: 'bearer',
      expires_in: 3600,
      user: {
        id: 'test-user-id',
        email: 'test@example.com',
      },
    })
  }),

  // Polar: create checkout session
  http.post(`${POLAR_API_URL}/v1/checkouts/custom`, () => {
    return HttpResponse.json({
      id: 'checkout-session-id',
      url: 'https://buy.polar.sh/test-checkout',
      status: 'open',
    })
  }),

  // Polar: get subscription
  http.get(`${POLAR_API_URL}/v1/subscriptions/:id`, () => {
    return HttpResponse.json({
      id: 'sub-test-id',
      status: 'active',
      product_id: 'prod-starter-id',
    })
  }),
]
```

### `src/test/helpers/auth.ts` — Mock auth helpers

```typescript
import { vi } from 'vitest'
import type { User } from '@supabase/supabase-js'

export const mockUser: User = {
  id: 'test-user-id',
  email: 'test@example.com',
  aud: 'authenticated',
  role: 'authenticated',
  created_at: new Date().toISOString(),
  updated_at: new Date().toISOString(),
  app_metadata: {},
  user_metadata: {},
  identities: [],
  factors: [],
}

/** Mock requireAuth() to return a user without hitting Supabase */
export function mockRequireAuth(user: Partial<User> = {}) {
  const merged = { ...mockUser, ...user }
  vi.mock('@/lib/supabase/server', () => ({
    createServerClient: vi.fn(),
  }))
  // requireAuth is defined in src/actions/* — mock at the call site
  return merged
}

/** Mock getCurrentUser() returning null (unauthenticated) */
export function mockUnauthenticated() {
  vi.mock('@/lib/supabase/server', () => ({
    createServerClient: vi.fn(() => ({
      auth: {
        getUser: vi.fn().mockResolvedValue({ data: { user: null }, error: null }),
      },
    })),
  }))
}
```

### `src/test/helpers/prisma.ts` — Test Prisma client

```typescript
import { PrismaClient } from '@prisma/client'

// Use a dedicated test database URL
const prisma = new PrismaClient({
  datasources: {
    db: {
      url: process.env.DATABASE_URL,
    },
  },
})

export { prisma }

/** Clean up test data after each test */
export async function cleanDatabase() {
  await prisma.$transaction([
    prisma.subscription.deleteMany(),
    prisma.profile.deleteMany(),
  ])
}
```

---

## 1. Server Action Testing — `requireAuth()` mock

Testing `src/actions/settings.ts` → `updateProfile()`:

```typescript
// src/actions/__tests__/settings.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { mockUser } from '@/test/helpers/auth'
import { prisma, cleanDatabase } from '@/test/helpers/prisma'

// Mock the Supabase server client used by requireAuth()
vi.mock('@/lib/supabase/server', () => ({
  createServerClient: vi.fn(() => ({
    auth: {
      getUser: vi.fn().mockResolvedValue({
        data: { user: mockUser },
        error: null,
      }),
    },
  })),
}))

// Mock next/headers (cookies) — required for server actions in test env
vi.mock('next/headers', () => ({
  cookies: vi.fn(() => ({
    getAll: vi.fn().mockReturnValue([]),
    set: vi.fn(),
  })),
}))

// Mock next/cache (revalidatePath)
vi.mock('next/cache', () => ({
  revalidatePath: vi.fn(),
}))

// Mock rate limiter — use in-memory fallback
vi.mock('@/lib/rate-limit', () => ({
  checkRateLimit: vi.fn().mockResolvedValue({ success: true }),
}))

describe('updateProfile', () => {
  beforeEach(async () => {
    // Create a test profile to update
    await prisma.profile.upsert({
      where: { userId: mockUser.id },
      create: { userId: mockUser.id, name: 'Old Name' },
      update: { name: 'Old Name' },
    })
  })

  afterEach(async () => {
    await cleanDatabase()
  })

  it('updates the profile name successfully', async () => {
    const { updateProfile } = await import('@/actions/settings')

    const formData = new FormData()
    formData.append('name', 'New Name')

    const result = await updateProfile({}, formData)

    expect(result).toEqual({ success: true })

    const profile = await prisma.profile.findUnique({
      where: { userId: mockUser.id },
    })
    expect(profile?.name).toBe('New Name')
  })

  it('returns error for empty name', async () => {
    const { updateProfile } = await import('@/actions/settings')

    const formData = new FormData()
    formData.append('name', '')

    const result = await updateProfile({}, formData)

    expect(result).toHaveProperty('error')
  })

  it('rejects unauthenticated requests', async () => {
    // Override the mock for this test only
    const { createServerClient } = await import('@/lib/supabase/server')
    vi.mocked(createServerClient).mockReturnValueOnce({
      auth: {
        getUser: vi.fn().mockResolvedValue({ data: { user: null }, error: null }),
      },
    } as any)

    const { updateProfile } = await import('@/actions/settings')
    const formData = new FormData()
    formData.append('name', 'Name')

    await expect(updateProfile({}, formData)).rejects.toThrow()
  })
})
```

---

## 2. Supabase Auth Flow Testing

Testing `src/actions/auth.ts` → `signUp()`:

```typescript
// src/actions/__tests__/auth.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { server } from '@/test/helpers/mocks/server'
import { http, HttpResponse } from 'msw'

vi.mock('next/headers', () => ({
  cookies: vi.fn(() => ({
    getAll: vi.fn().mockReturnValue([]),
    set: vi.fn(),
  })),
}))

vi.mock('next/navigation', () => ({
  redirect: vi.fn(),
}))

const SUPABASE_URL = 'http://127.0.0.1:54321'

describe('signUp', () => {
  it('returns success on valid credentials', async () => {
    server.use(
      http.post(`${SUPABASE_URL}/auth/v1/signup`, () => {
        return HttpResponse.json({
          id: 'new-user-id',
          email: 'newuser@example.com',
          confirmation_sent_at: new Date().toISOString(),
        })
      })
    )

    const { signUp } = await import('@/actions/auth')
    const formData = new FormData()
    formData.append('email', 'newuser@example.com')
    formData.append('password', 'Password123!')

    const result = await signUp({}, formData)

    expect(result).toEqual({ success: true })
  })

  it('returns error when email already registered', async () => {
    server.use(
      http.post(`${SUPABASE_URL}/auth/v1/signup`, () => {
        return HttpResponse.json(
          { error_code: 'email_exists', msg: 'Email address is already registered' },
          { status: 422 }
        )
      })
    )

    const { signUp } = await import('@/actions/auth')
    const formData = new FormData()
    formData.append('email', 'existing@example.com')
    formData.append('password', 'Password123!')

    const result = await signUp({}, formData)

    expect(result).toHaveProperty('error')
  })

  it('validates email format with zod', async () => {
    const { signUp } = await import('@/actions/auth')
    const formData = new FormData()
    formData.append('email', 'not-an-email')
    formData.append('password', 'Password123!')

    const result = await signUp({}, formData)

    expect(result).toHaveProperty('error')
    expect((result as { error: string }).error).toMatch(/email/i)
  })
})
```

---

## 3. Billing Webhook Handler Testing — Polar Events

Testing `src/app/api/webhooks/polar/route.ts`:

```typescript
// src/app/api/webhooks/polar/__tests__/route.test.ts
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest'
import { NextRequest } from 'next/server'
import { prisma, cleanDatabase } from '@/test/helpers/prisma'

// Mock Polar webhook validation
vi.mock('@polar-sh/sdk/webhooks', () => ({
  validateEvent: vi.fn(),
}))

vi.mock('@/lib/prisma', () => ({
  default: prisma,
}))

const buildPolarWebhookRequest = (payload: object, signature = 'valid-sig') => {
  return new NextRequest('http://localhost/api/webhooks/polar', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'webhook-id': 'test-webhook-id',
      'webhook-timestamp': String(Math.floor(Date.now() / 1000)),
      'webhook-signature': signature,
    },
    body: JSON.stringify(payload),
  })
}

describe('POST /api/webhooks/polar', () => {
  beforeEach(async () => {
    await prisma.profile.upsert({
      where: { userId: 'test-user-id' },
      create: { userId: 'test-user-id', name: 'Test User' },
      update: {},
    })
  })

  afterEach(async () => {
    await cleanDatabase()
  })

  it('activates subscription on subscription.created event', async () => {
    const { validateEvent } = await import('@polar-sh/sdk/webhooks')
    const subscriptionCreatedPayload = {
      type: 'subscription.created',
      data: {
        id: 'sub-new-id',
        status: 'active',
        product_id: 'prod-starter-id',
        customer: {
          email: 'test@example.com',
        },
        metadata: {
          userId: 'test-user-id',
        },
        current_period_start: new Date().toISOString(),
        current_period_end: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000).toISOString(),
      },
    }

    vi.mocked(validateEvent).mockReturnValue(subscriptionCreatedPayload as any)

    const { POST } = await import('@/app/api/webhooks/polar/route')
    const req = buildPolarWebhookRequest(subscriptionCreatedPayload)
    const res = await POST(req)

    expect(res.status).toBe(200)

    const subscription = await prisma.subscription.findUnique({
      where: { userId: 'test-user-id' },
    })
    expect(subscription?.status).toBe('ACTIVE')
    expect(subscription?.polarSubscriptionId).toBe('sub-new-id')
  })

  it('cancels subscription on subscription.canceled event', async () => {
    // Set up existing active subscription
    await prisma.subscription.create({
      data: {
        userId: 'test-user-id',
        polarSubscriptionId: 'sub-existing-id',
        status: 'ACTIVE',
        planId: 'STARTER',
      },
    })

    const { validateEvent } = await import('@polar-sh/sdk/webhooks')
    const cancelPayload = {
      type: 'subscription.canceled',
      data: {
        id: 'sub-existing-id',
        status: 'canceled',
        metadata: { userId: 'test-user-id' },
      },
    }

    vi.mocked(validateEvent).mockReturnValue(cancelPayload as any)

    const { POST } = await import('@/app/api/webhooks/polar/route')
    const req = buildPolarWebhookRequest(cancelPayload)
    const res = await POST(req)

    expect(res.status).toBe(200)

    const subscription = await prisma.subscription.findUnique({
      where: { userId: 'test-user-id' },
    })
    expect(subscription?.status).toBe('CANCELED')
  })

  it('returns 400 on invalid webhook signature', async () => {
    const { validateEvent } = await import('@polar-sh/sdk/webhooks')
    vi.mocked(validateEvent).mockImplementation(() => {
      throw new Error('Invalid webhook signature')
    })

    const { POST } = await import('@/app/api/webhooks/polar/route')
    const req = buildPolarWebhookRequest({ type: 'subscription.created' }, 'bad-sig')
    const res = await POST(req)

    expect(res.status).toBe(400)
  })
})
```

---

## 4. Rate Limiter Testing — `checkRateLimit()` mock

Testing that Server Actions enforce rate limits:

```typescript
// src/actions/__tests__/subscription.test.ts
import { describe, it, expect, vi } from 'vitest'
import { mockUser } from '@/test/helpers/auth'

vi.mock('@/lib/supabase/server', () => ({
  createServerClient: vi.fn(() => ({
    auth: {
      getUser: vi.fn().mockResolvedValue({ data: { user: mockUser }, error: null }),
    },
  })),
}))

vi.mock('next/headers', () => ({
  cookies: vi.fn(() => ({ getAll: vi.fn().mockReturnValue([]), set: vi.fn() })),
}))

vi.mock('next/navigation', () => ({
  redirect: vi.fn(),
}))

describe('createCheckoutSession rate limiting', () => {
  it('rejects requests when rate limit is exceeded', async () => {
    // Override checkRateLimit to simulate exceeded limit
    vi.mock('@/lib/rate-limit', () => ({
      checkRateLimit: vi.fn().mockResolvedValue({
        success: false,
        limit: 3,
        remaining: 0,
        reset: Date.now() + 60000,
      }),
    }))

    const { createCheckoutSession } = await import('@/actions/subscription')
    const result = await createCheckoutSession('STARTER')

    expect(result).toHaveProperty('error')
    expect((result as { error: string }).error).toMatch(/rate limit/i)
  })

  it('allows requests within rate limit', async () => {
    vi.mock('@/lib/rate-limit', () => ({
      checkRateLimit: vi.fn().mockResolvedValue({ success: true, remaining: 2 }),
    }))

    // Mock the payment gateway (set PAYMENT_GATEWAY=mock)
    vi.mock('@/lib/payment/gateway', () => ({
      getPaymentGateway: vi.fn(() => ({
        createCheckoutSession: vi.fn().mockResolvedValue({
          url: 'https://buy.polar.sh/test-checkout',
        }),
      })),
    }))

    const { createCheckoutSession } = await import('@/actions/subscription')
    const result = await createCheckoutSession('STARTER')

    // Should redirect (thrown) or return success, not a rate limit error
    expect(result).not.toHaveProperty('error')
  })
})
```

---

## 5. Prisma Integration Tests with Test Database

```typescript
// src/lib/__tests__/profile.test.ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest'
import { prisma, cleanDatabase } from '@/test/helpers/prisma'

describe('Profile DB operations', () => {
  const testUserId = 'integration-test-user-id'

  afterEach(async () => {
    await cleanDatabase()
  })

  it('creates a profile for a new user', async () => {
    const profile = await prisma.profile.create({
      data: {
        userId: testUserId,
        name: 'Integration Test User',
      },
    })

    expect(profile.userId).toBe(testUserId)
    expect(profile.name).toBe('Integration Test User')
  })

  it('upserts profile without duplicates', async () => {
    await prisma.profile.create({
      data: { userId: testUserId, name: 'First' },
    })

    const updated = await prisma.profile.upsert({
      where: { userId: testUserId },
      create: { userId: testUserId, name: 'First' },
      update: { name: 'Updated' },
    })

    expect(updated.name).toBe('Updated')

    const count = await prisma.profile.count({ where: { userId: testUserId } })
    expect(count).toBe(1)
  })

  it('finds profile by userId', async () => {
    await prisma.profile.create({
      data: { userId: testUserId, name: 'Findable User' },
    })

    const found = await prisma.profile.findUnique({ where: { userId: testUserId } })
    expect(found).not.toBeNull()
    expect(found?.name).toBe('Findable User')
  })
})
```

---

## 6. E2E: Full Sign-up to Subscription Flow

```typescript
// e2e/billing.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Billing flow', () => {
  test.beforeEach(async ({ page }) => {
    // Sign in as test user
    await page.goto('/sign-in')
    await page.getByLabel('Email').fill(process.env.E2E_TEST_EMAIL!)
    await page.getByLabel('Password').fill(process.env.E2E_TEST_PASSWORD!)
    await page.getByRole('button', { name: /sign in/i }).click()
    await expect(page).toHaveURL('/dashboard')
  })

  test('navigates to billing page and shows plan options', async ({ page }) => {
    await page.goto('/dashboard/billing')
    await expect(page.getByRole('heading', { name: /billing/i })).toBeVisible()
    await expect(page.getByText(/starter/i)).toBeVisible()
    await expect(page.getByText(/pro/i)).toBeVisible()
  })

  test('redirects to Polar checkout on plan selection', async ({ page, context }) => {
    // Intercept the checkout redirect
    let checkoutUrl = ''
    page.on('request', (req) => {
      if (req.url().includes('polar.sh') || req.url().includes('buy.polar.sh')) {
        checkoutUrl = req.url()
      }
    })

    // Use mock payment gateway in test environment (PAYMENT_GATEWAY=mock)
    await page.goto('/dashboard/billing')

    // Mock: clicking upgrade triggers server action -> redirect
    await page.route('**/api/**', (route) => route.continue())

    const upgradeButton = page.getByRole('button', { name: /upgrade to starter/i })
    await expect(upgradeButton).toBeVisible()

    // With PAYMENT_GATEWAY=mock, the action should succeed without real Polar
    await upgradeButton.click()

    // Mock gateway returns immediately; assert dashboard reflects upgrade
    // (In a real test with Polar sandbox, we'd follow the checkout URL)
    await expect(page.getByText(/active/i)).toBeVisible({ timeout: 10000 })
  })
})
```

---

## 7. E2E: Sign-up to Dashboard

```typescript
// e2e/auth.spec.ts
import { test, expect } from '@playwright/test'

const randomEmail = () => `e2e-${Date.now()}@example.com`

test.describe('Authentication', () => {
  test('user can sign up and reach dashboard', async ({ page }) => {
    const email = randomEmail()
    const password = 'TestPassword123!'

    await page.goto('/sign-up')

    await page.getByLabel('Email').fill(email)
    await page.getByLabel('Password').fill(password)
    await page.getByRole('button', { name: /sign up/i }).click()

    // Local Supabase auto-confirms email — no email verification step
    await expect(page).toHaveURL('/dashboard', { timeout: 10000 })
    await expect(page.getByRole('heading', { name: /dashboard/i })).toBeVisible()
  })

  test('sign-out clears session and redirects to sign-in', async ({ page }) => {
    // First sign in
    await page.goto('/sign-in')
    await page.getByLabel('Email').fill(process.env.E2E_TEST_EMAIL!)
    await page.getByLabel('Password').fill(process.env.E2E_TEST_PASSWORD!)
    await page.getByRole('button', { name: /sign in/i }).click()
    await expect(page).toHaveURL('/dashboard')

    // Sign out
    await page.getByRole('button', { name: /sign out/i }).click()
    await expect(page).toHaveURL('/sign-in', { timeout: 5000 })

    // Verify protected route redirects back to sign-in
    await page.goto('/dashboard')
    await expect(page).toHaveURL('/sign-in')
  })

  test('rejects sign-in with wrong password', async ({ page }) => {
    await page.goto('/sign-in')
    await page.getByLabel('Email').fill(process.env.E2E_TEST_EMAIL!)
    await page.getByLabel('Password').fill('WrongPassword!')
    await page.getByRole('button', { name: /sign in/i }).click()

    await expect(page.getByRole('alert')).toBeVisible({ timeout: 5000 })
    await expect(page).not.toHaveURL('/dashboard')
  })
})
```

---

## 8. Vitest Config — `vitest.config.ts`

```typescript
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
    exclude: ['e2e/**', 'node_modules/**'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      include: ['src/actions/**', 'src/lib/**'],
      exclude: ['src/test/**', 'src/components/ui/**'],
    },
    // Use forks pool for Prisma binary engine compatibility
    pool: 'forks',
    poolOptions: {
      forks: {
        singleFork: false,
      },
    },
  },
})
```

## 9. Playwright Config — `playwright.config.ts`

```typescript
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
  },

  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    // Add WebKit for Safari coverage in CI
    // { name: 'webkit', use: { ...devices['Desktop Safari'] } },
  ],

  // Start dev server automatically in CI
  webServer: process.env.CI
    ? {
        command: 'npm run build && npm run start',
        url: 'http://localhost:3000',
        reuseExistingServer: false,
        timeout: 120 * 1000,
      }
    : undefined,
})
```
