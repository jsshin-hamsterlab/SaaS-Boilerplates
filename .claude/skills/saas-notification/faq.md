# Notification — FAQ

## Q1: Which browsers support web push notifications?

Web push support varies by browser and operating system. As of 2025–2026:

| Browser | Web Push | Notes |
|---------|----------|-------|
| Chrome (desktop) | Yes | Full support |
| Chrome (Android) | Yes | Full support |
| Edge | Yes | Full support (Chromium-based) |
| Firefox (desktop) | Yes | Standard VAPID push |
| Firefox (Android) | Yes | Enabled by default since Firefox 116 |
| Safari (macOS 13+) | Yes | Added in Safari 16 (macOS Ventura) |
| Safari (iOS 16.4+) | Yes | Added in iOS 16.4 — requires PWA (Add to Home Screen) |
| Samsung Internet | Yes | Chromium-based |
| Opera | Yes | Chromium-based |
| Brave | Yes | Chromium-based |

**Key limitations**:

- **Safari on iOS**: Push only works when the web app is installed as a PWA via "Add to Home Screen." Regular browser tabs on iOS Safari cannot receive web push.
- **FCM on the web**: Works through the standard Push API plus a service worker. Treat Firefox and Safari as browser-specific QA targets because delivery behavior can differ from Chromium browsers.
- **In-app notifications have no browser restriction** — they use WebSocket/SSE, which all browsers support. If push compatibility is a concern, in-app notifications are the safer fallback.

**Practical recommendation**: Implement in-app notifications as the baseline. Add web push as a progressive enhancement. Check `'Notification' in window && 'serviceWorker' in navigator` before showing the "Enable notifications" button.

---

## Q2: When and how should I ask for push notification permission?

**Never request permission on page load.** Browsers flag sites that do this, and users click "Block" reflexively when they see a permission dialog with no context.

**Best UX pattern — contextual permission request**:

1. Show a "Enable notifications" button in a settings page or after a meaningful user action (e.g., after creating their first project)
2. Explain what they will receive: "Get notified when your exports finish and when teammates mention you"
3. On button click, call `Notification.requestPermission()`
4. If denied, show a gentle fallback message explaining how to re-enable in browser settings

**Implementation**:

```tsx
// src/components/push-permission-button.tsx
'use client';

import { useState } from 'react';
import { Button } from '@/components/ui/button';
import { Bell, BellOff } from 'lucide-react';
import { requestPushPermission } from '@/lib/notification/push';
import { savePushToken } from '@/actions/notification';
import { toast } from 'sonner';

export function PushPermissionButton() {
  const [status, setStatus] = useState<NotificationPermission>(
    typeof window !== 'undefined' ? Notification.permission : 'default'
  );

  async function handleEnable() {
    const token = await requestPushPermission();
    if (token) {
      await savePushToken(token);
      setStatus('granted');
      toast.success('Push notifications enabled');
    } else {
      setStatus(Notification.permission);
      if (Notification.permission === 'denied') {
        toast.error('Permission denied. Enable in browser settings → Site Settings.');
      }
    }
  }

  if (status === 'granted') {
    return (
      <div className="flex items-center gap-2 text-sm text-muted-foreground">
        <Bell className="h-4 w-4 text-green-500" />
        Push notifications are enabled
      </div>
    );
  }

  if (status === 'denied') {
    return (
      <div className="flex items-center gap-2 text-sm text-destructive">
        <BellOff className="h-4 w-4" />
        Push blocked — re-enable in browser Site Settings
      </div>
    );
  }

  return (
    <Button variant="outline" onClick={handleEnable}>
      <Bell className="mr-2 h-4 w-4" />
      Enable push notifications
    </Button>
  );
}
```

---

## Q3: What are silent notifications and when should I use them?

A **silent notification** (also called a "data-only" or "background sync" push) is a push message delivered to the service worker that does not display a visible OS notification. It wakes up the service worker to perform background tasks.

**Use cases**:
- Refresh a local cache (e.g., update dashboard data without the user noticing)
- Trigger a background sync
- Pre-fetch content before the user opens the app
- Update unread counts shown on the PWA icon badge

**Implementation (FCM)**:

Server-side — send without `notification` key, only `data`:

```typescript
await getMessaging().send({
  token: pushToken,
  data: {
    type: 'cache-invalidate',
    resource: 'invoices',
  },
  // No `notification` field = silent
  android: { priority: 'high' },
  webpush: {
    headers: { Urgency: 'high' },
  },
});
```

Service worker — handle in `onBackgroundMessage`:

```javascript
messaging.onBackgroundMessage((payload) => {
  if (payload.data?.type === 'cache-invalidate') {
    // Update cache, no showNotification() call
    return;
  }
  // Show notification for other types
  self.registration.showNotification(payload.notification.title, { ... });
});
```

**Limitation**: Safari on iOS does not support silent pushes. On desktop browsers, silent pushes can be throttled, and browser vendors may suppress background work aggressively to save battery. Do not rely on silent push for time-critical background operations — use polling or Server-Sent Events instead.

---

## Q4: How do I group or batch notifications to prevent notification fatigue?

Sending one notification per event causes fatigue when events are frequent (e.g., 50 comments in 10 minutes). Use **digest/batching** to group events into a single notification.

**Option A: Novu Digest step (recommended)**

In the Novu workflow builder, add a **Digest** step before the delivery step:

- Window: 15 minutes
- Batching key: `userId` (group by recipient)
- Result: "You have 12 new notifications" instead of 12 separate ones

No code changes required — configured in the workflow UI.

**Option B: Knock Batch**

Knock's batch API groups notifications with a configurable window:

```typescript
await knock.workflows.trigger('new-comment', {
  recipients: [userId],
  data: { comment },
  // Batch with a 5-minute window keyed by user + post
  batch: { id: `${userId}-${postId}`, window: '5m' },
});
```

**Option C: Custom database-level batching (no managed provider)**

```typescript
// src/lib/notification/batch.ts
import { prisma } from '@/lib/prisma';

export async function createNotificationOrBatch(
  userId: string,
  type: string,
  data: Record<string, unknown>
) {
  const windowStart = new Date(Date.now() - 5 * 60 * 1000);  // 5 minutes

  const existing = await prisma.notification.findFirst({
    where: {
      userId,
      title: { startsWith: type },
      createdAt: { gte: windowStart },
      read: false,
    },
    orderBy: { createdAt: 'desc' },
  });

  if (existing) {
    // Update batch count instead of creating new
    const count = (existing.body.match(/\d+/) ?? ['1'])[0];
    await prisma.notification.update({
      where: { id: existing.id },
      data: { body: `${parseInt(count) + 1} new events` },
    });
  } else {
    await prisma.notification.create({
      data: { userId, title: type, body: '1 new event' },
    });
  }
}
```

**Best practice**: Use a 5–15 minute batching window for most event types. Allow users to configure their own window in notification preferences.

---

## Q5: How do I handle GDPR consent for push notifications?

GDPR (and similar regulations like CCPA) requires explicit, informed consent before sending marketing or non-essential notifications. For push notifications:

**What requires consent**:
- Marketing notifications ("New feature available!", "Your trial is ending")
- Promotional push messages
- Any notification the user did not explicitly initiate

**What does NOT require explicit GDPR consent** (but still needs a legal basis):
- Transactional notifications triggered by user actions (e.g., "Your export is ready")
- Security alerts (e.g., "New sign-in detected")

**Implementation checklist**:

1. **Separate consent from permission** — browser push permission (`Notification.requestPermission()`) is not a GDPR consent record. Store consent separately:

```prisma
model NotificationConsent {
  id          String   @id @default(cuid())
  userId      String   @unique
  pushConsent Boolean  @default(false)
  emailMarketing Boolean @default(false)
  consentedAt DateTime?
  ipAddress   String?
  userAgent   String?

  profile Profile @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

2. **Record consent with metadata** — store timestamp, IP, and user agent when consent is given

3. **Honor withdrawal** — when user disables push in preferences, delete their stored push tokens and unsubscribe from the provider

4. **Right to erasure** — when a user deletes their account, delete all push tokens, consent records, and notification history

5. **Data processor agreements** — if using a managed provider (Novu Cloud, OneSignal, Knock), ensure you have a Data Processing Agreement (DPA) with them. Most providers offer DPAs on request or in their enterprise plans.

**Preference center pattern**:

```typescript
// When user disables push notifications:
export async function revokeNotificationConsent() {
  const user = await requireAuth();

  // Delete stored tokens
  await prisma.pushToken.deleteMany({ where: { userId: user.id } });

  // Update consent record
  await prisma.notificationConsent.upsert({
    where: { userId: user.id },
    create: { userId: user.id, pushConsent: false },
    update: { pushConsent: false, consentedAt: null },
  });

  // Unsubscribe from provider (pseudo-code; exact API varies by vendor)
  if (process.env.NOTIFICATION_PROVIDER === 'novu') {
    await disableProviderSubscriptions(user.id);
  }

  revalidatePath('/dashboard/settings');
  return { success: true };
}
```

---

## Q6: Can I use in-app notifications without any third-party service?

Yes. For in-app notifications (bell icon + feed inside the dashboard), you can use a simple Prisma table + Server-Sent Events (SSE) or polling — no external service required.

**Polling approach (simplest)**:

```typescript
// src/app/api/notifications/route.ts
import { getCurrentUser } from '@/lib/supabase/server';
import { prisma } from '@/lib/prisma';

export async function GET() {
  const user = await getCurrentUser();
  if (!user) return Response.json({ notifications: [] });

  const notifications = await prisma.notification.findMany({
    where: { userId: user.id },
    orderBy: { createdAt: 'desc' },
    take: 20,
  });

  return Response.json({ notifications });
}
```

Client-side — poll every 30 seconds using SWR or TanStack Query:

```typescript
import useSWR from 'swr';

const { data } = useSWR('/api/notifications', fetcher, {
  refreshInterval: 30_000,  // poll every 30 seconds
});
```

**SSE approach (real-time)**:

```typescript
// src/app/api/notifications/stream/route.ts
export async function GET() {
  const stream = new ReadableStream({
    start(controller) {
      const interval = setInterval(async () => {
        const notifications = await getUnreadNotifications();
        controller.enqueue(`data: ${JSON.stringify(notifications)}\n\n`);
      }, 10_000);

      return () => clearInterval(interval);
    },
  });

  return new Response(stream, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      Connection: 'keep-alive',
    },
  });
}
```

**When to choose self-built vs managed**:

| Criterion | Self-built (Prisma) | Managed (Novu/Knock) |
|-----------|--------------------|--------------------|
| Setup time | 30 min | 30 min |
| Maintenance | Your responsibility | Provider's |
| Cost | $0 (DB already paid) | $0–$250/mo |
| Multi-channel | No (in-app only) | Yes |
| Preference management | Build yourself | Built-in |
| Digest/batching | Build yourself | Built-in |

Use self-built when you only need in-app notifications and do not anticipate adding push or email channels. Use Novu when multi-channel is likely, even if only in-app today.
