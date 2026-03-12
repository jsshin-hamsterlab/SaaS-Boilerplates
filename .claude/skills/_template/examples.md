# [Skill Name] — Code Examples

<!-- Target length: 250-400 lines -->
<!-- This file is read during step 6 of the SKILL.md workflow. -->
<!-- Purpose: working code examples targeting Next.js 16 App Router + Prisma 6 + Supabase. -->
<!-- CONSISTENCY RULES:
  - Use @/ import alias (never relative imports for lib/)
  - Server Actions follow: requireAuth() → checkRateLimit() → zod validation → Prisma → revalidatePath()
  - Error returns: { error: string } | { success: true }
  - 'use server' at top of Server Action files
  - 'use client' only when interaction is needed
  - Prisma client from @/lib/prisma
  - Supabase auth from @/lib/supabase/server
-->

## Stack Context

All examples target:
- **Next.js**: 16.1.6 (App Router, Server Actions, Route Handlers)
- **Prisma**: 6.x (PostgreSQL via Supabase)
- **TypeScript**: strict mode
- **Auth**: Supabase Auth via `@supabase/ssr`
- **UI**: Tailwind CSS v3 + shadcn/ui (new-york)

---

## Example 1: [Name — e.g., Basic Configuration]

TODO: Brief description of what this example demonstrates.

### Prisma Schema Addition

```prisma
// prisma/schema.prisma

// TODO: Add any new models or fields this skill requires.
// Example:
model TodoModel {
  id        String   @id @default(cuid())
  userId    String
  // TODO: add fields
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  profile   Profile  @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
}
```

### Environment Variables

```bash
# .env.local additions
TODO_SERVICE_API_KEY=your_api_key_here
TODO_SERVICE_WEBHOOK_SECRET=your_webhook_secret_here
# TODO: add more env vars as needed
```

---

## Example 2: [Name — e.g., Library Setup]

TODO: Description.

### `src/lib/[name]/client.ts`

```typescript
// src/lib/[name]/client.ts
import "server-only";

// TODO: Initialize and export the service client.
// Pattern: singleton export, configured from env vars.

if (!process.env.TODO_SERVICE_API_KEY) {
  throw new Error("TODO_SERVICE_API_KEY is not set");
}

export const todoClient = new TodoServiceClient({
  apiKey: process.env.TODO_SERVICE_API_KEY,
});
```

### `src/lib/[name]/index.ts`

```typescript
// src/lib/[name]/index.ts
import "server-only";
import { todoClient } from "./client";
import { prisma } from "@/lib/prisma";

// TODO: Add helper functions that wrap the service client.
// Keep business logic here, not in Server Actions.

export async function exampleHelper(userId: string) {
  // TODO: implement
}
```

---

## Example 3: [Name — e.g., Server Action]

TODO: Description. Server Actions are the primary mutation mechanism in this boilerplate.

### `src/actions/[name].ts`

```typescript
// src/actions/[name].ts
"use server";

import { revalidatePath } from "next/cache";
import { z } from "zod";
import { requireAuth } from "@/lib/supabase/server";
import { checkRateLimit } from "@/lib/rate-limit";
import { prisma } from "@/lib/prisma";
// TODO: import service client

const schema = z.object({
  // TODO: define input schema
  field: z.string().min(1),
});

export async function exampleAction(
  formData: FormData
): Promise<{ error: string } | { success: true }> {
  // 1. Auth check
  const user = await requireAuth();

  // 2. Rate limit check
  const { success: rateLimitOk } = await checkRateLimit(user.id, "default");
  if (!rateLimitOk) {
    return { error: "요청이 너무 많습니다." };
  }

  // 3. Input validation
  const parsed = schema.safeParse({
    field: formData.get("field"),
  });
  if (!parsed.success) {
    return { error: parsed.error.errors[0].message };
  }

  try {
    // 4. Business logic + DB write
    // TODO: implement

    // 5. Cache invalidation
    revalidatePath("/dashboard");
    return { success: true };
  } catch (error) {
    console.error("[exampleAction]", error);
    return { error: "알 수 없는 오류가 발생했습니다." };
  }
}
```

---

## Example 4: [Name — e.g., API Route Handler]

TODO: Description. Use Route Handlers for webhooks, third-party callbacks, or public APIs.

### `src/app/api/[name]/route.ts`

```typescript
// src/app/api/[name]/route.ts
import { NextRequest, NextResponse } from "next/server";
import { checkRateLimit } from "@/lib/rate-limit";
// TODO: import service client

export async function POST(request: NextRequest) {
  // TODO: validate webhook signature if applicable
  // const signature = request.headers.get("x-signature");

  try {
    const body = await request.json();

    // TODO: process webhook/request body

    return NextResponse.json({ received: true });
  } catch (error) {
    console.error("[api/[name]]", error);
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    );
  }
}

// Reject non-POST requests
export async function GET() {
  return NextResponse.json({ error: "Method not allowed" }, { status: 405 });
}
```

---

## Example 5: [Name — e.g., Server Component Integration]

TODO: Description. Reading data in a Server Component (no client state needed).

### `src/app/(dashboard)/[page]/page.tsx`

```typescript
// src/app/(dashboard)/[page]/page.tsx
import { getCurrentUser } from "@/lib/supabase/server";
import { redirect } from "next/navigation";
import { prisma } from "@/lib/prisma";
// TODO: import additional lib helpers

export default async function ExamplePage() {
  const user = await getCurrentUser();
  if (!user) redirect("/sign-in");

  // TODO: fetch data from Prisma or service
  const data = await prisma.todoModel.findMany({
    where: { userId: user.id },
    orderBy: { createdAt: "desc" },
  });

  return (
    <div className="space-y-4">
      <h1 className="text-2xl font-bold">TODO: Page Title</h1>
      {/* TODO: render data */}
    </div>
  );
}
```

---

## Example 6: [Name — e.g., Client Component with Form]

TODO: Description. Use 'use client' only when you need interactivity (forms, state, event handlers).

### `src/components/[name]-form.tsx`

```typescript
// src/components/[name]-form.tsx
"use client";

import { useState, useTransition } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { exampleAction } from "@/actions/[name]";

export function ExampleForm() {
  const [isPending, startTransition] = useTransition();
  const [error, setError] = useState<string | null>(null);

  function handleSubmit(formData: FormData) {
    setError(null);
    startTransition(async () => {
      const result = await exampleAction(formData);
      if ("error" in result) {
        setError(result.error);
      }
    });
  }

  return (
    <form action={handleSubmit} className="space-y-4">
      <div className="space-y-2">
        <Label htmlFor="field">TODO: Label</Label>
        <Input
          id="field"
          name="field"
          placeholder="TODO: placeholder"
          required
        />
      </div>

      {error && (
        <p className="text-sm text-destructive">{error}</p>
      )}

      <Button type="submit" disabled={isPending}>
        {isPending ? "처리 중..." : "TODO: Button text"}
      </Button>
    </form>
  );
}
```

---

## Example 7: [Name — e.g., Type Definitions]

TODO: Description.

### `src/types/index.ts` additions

```typescript
// Add to src/types/index.ts

// TODO: Add shared types for this feature.
export type ExampleStatus = "active" | "inactive" | "pending";

export interface ExampleConfig {
  // TODO: define config shape
  enabled: boolean;
  setting: string;
}
```

---

## Testing These Examples

```bash
# Type check all new files
npm run type-check

# Lint
npm run lint

# Test specific route
curl -X POST http://localhost:3000/api/[name] \
  -H "Content-Type: application/json" \
  -d '{"test": true}'

# TODO: add skill-specific test commands
```
