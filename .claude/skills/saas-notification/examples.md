# Notification — Code Examples

All examples follow the existing boilerplate patterns from `src/lib/payment/gateway.ts` and `src/actions/subscription.ts`.

## Provider Abstraction

### `src/lib/notification/types.ts`

```typescript
export interface NotificationMessage {
  userId: string;
  workflowId: string;
  payload?: Record<string, unknown>;
  overrides?: Record<string, unknown>;
}

export interface NotificationProvider {
  trigger(message: NotificationMessage): Promise<{ id: string }>;
}
```

### `src/lib/notification/provider.ts` (factory — mirrors `gateway.ts`)

```typescript
import 'server-only';
import type { NotificationProvider } from './types';

export function getNotificationProvider(): NotificationProvider {
  const providerName = process.env.NOTIFICATION_PROVIDER ?? 'mock';

  switch (providerName) {
    case 'novu': {
      const { NovuProvider } = require('./providers/novu');
      return new NovuProvider();
    }
    case 'onesignal': {
      const { OneSignalProvider } = require('./providers/onesignal');
      return new OneSignalProvider();
    }
    case 'knock': {
      const { KnockProvider } = require('./providers/knock');
      return new KnockProvider();
    }
    case 'engagespot': {
      const { EngagespotProvider } = require('./providers/engagespot');
      return new EngagespotProvider();
    }
    case 'fcm': {
      const { FcmProvider } = require('./providers/fcm');
      return new FcmProvider();
    }
    case 'mock':
    default: {
      const { MockNotificationProvider } = require('./providers/mock');
      return new MockNotificationProvider();
    }
  }
}
```

### `src/lib/notification/providers/mock.ts`

```typescript
import type { NotificationMessage, NotificationProvider } from '../types';

export class MockNotificationProvider implements NotificationProvider {
  async trigger(message: NotificationMessage): Promise<{ id: string }> {
    const id = `mock_notif_${Date.now()}`;
    console.info('[MockNotificationProvider] Triggering notification:', {
      userId: message.userId,
      workflowId: message.workflowId,
      id,
    });
    return { id };
  }
}
```

---

## Provider Implementations

### `src/lib/notification/providers/novu.ts`

```typescript
import 'server-only';
import { Novu } from '@novu/api';
import type { NotificationMessage, NotificationProvider } from '../types';

export class NovuProvider implements NotificationProvider {
  private client: Novu;

  constructor() {
    if (!process.env.NOVU_API_KEY) {
      throw new Error('NOVU_API_KEY is not set');
    }
    // @novu/api v0.x singleton (novu.apiKey = ...) removed; use class constructor
    this.client = new Novu({ secretKey: process.env.NOVU_API_KEY });
  }

  async trigger(message: NotificationMessage): Promise<{ id: string }> {
    const response = await this.client.trigger({
      workflowId: message.workflowId,
      to: {
        subscriberId: message.userId,
      },
      payload: message.payload ?? {},
      overrides: message.overrides ?? {},
    });

    return {
      id:
        response.result?.acknowledged === true
          ? `${message.workflowId}_${message.userId}`
          : `novu_${Date.now()}`,
    };
  }
}
```

### `src/lib/notification/providers/knock.ts`

```typescript
import 'server-only';
import Knock from '@knocklabs/node';
import type { NotificationMessage, NotificationProvider } from '../types';

export class KnockProvider implements NotificationProvider {
  private client: Knock;

  constructor() {
    if (!process.env.KNOCK_API_KEY) {
      throw new Error('KNOCK_API_KEY is not set');
    }
    this.client = new Knock(process.env.KNOCK_API_KEY);
  }

  async trigger(message: NotificationMessage): Promise<{ id: string }> {
    const response = await this.client.workflows.trigger(message.workflowId, {
      recipients: [message.userId],
      data: message.payload ?? {},
    });

    return { id: response.workflow_run_id };
  }
}
```

---

## Novu React Inbox Component

The `<Inbox />` component from `@novu/nextjs` renders a full in-app notification feed with bell icon, unread count, and dropdown.

### `src/components/notification-bell.tsx`

```tsx
'use client';

import { Inbox } from '@novu/nextjs';

interface NotificationBellProps {
  userId: string;
  userHmac: string;  // HMAC for subscriber authentication
}

export function NotificationBell({ userId, userHmac }: NotificationBellProps) {
  return (
    <Inbox
      applicationIdentifier={process.env.NEXT_PUBLIC_NOVU_APP_ID!}
      subscriberId={userId}
      subscriberHash={userHmac}
      appearance={{
        elements: {
          bellContainer: 'relative cursor-pointer',
          popoverContent: 'w-80 rounded-lg border bg-popover shadow-md',
          notificationItem: 'p-3 hover:bg-accent transition-colors',
          notificationTitle: 'text-sm font-medium',
          notificationBody: 'text-sm text-muted-foreground',
        },
      }}
    />
  );
}
```

Generate HMAC server-side to authenticate the subscriber:

```typescript
// src/lib/notification/hmac.ts
import 'server-only';
import { createHmac } from 'crypto';

export function generateNovuHmac(subscriberId: string): string {
  return createHmac('sha256', process.env.NOVU_SUBSCRIBER_HASH_SECRET!)
    .update(subscriberId)
    .digest('hex');
}
```

---

## Web Push Service Worker (FCM)

### `public/firebase-messaging-sw.js`

```javascript
// Must be at /public/firebase-messaging-sw.js — served at /firebase-messaging-sw.js
importScripts('https://www.gstatic.com/firebasejs/10.13.2/firebase-app-compat.js');
importScripts('https://www.gstatic.com/firebasejs/10.13.2/firebase-messaging-compat.js');

firebase.initializeApp({
  apiKey: 'YOUR_PUBLIC_FIREBASE_API_KEY',
  authDomain: 'YOUR_PROJECT.firebaseapp.com',
  projectId: 'YOUR_PROJECT_ID',
  storageBucket: 'YOUR_PROJECT.firebasestorage.app',
  messagingSenderId: 'YOUR_MESSAGING_SENDER_ID',
  appId: 'YOUR_WEB_APP_ID',
});

const messaging = firebase.messaging();

messaging.onBackgroundMessage((payload) => {
  const { title, body, icon } = payload.notification ?? {};
  self.registration.showNotification(title ?? 'New notification', {
    body: body ?? '',
    icon: icon ?? '/icon-192x192.png',
    badge: '/badge-72x72.png',
    data: payload.data,
  });
});

self.addEventListener('notificationclick', (event) => {
  event.notification.close();
  const url = event.notification.data?.url ?? '/dashboard';
  event.waitUntil(clients.openWindow(url));
});
```

### Client-side push subscription

```typescript
// src/lib/notification/push.ts
'use client';

import { initializeApp } from 'firebase/app';
import { getMessaging, getToken, onMessage } from 'firebase/messaging';

const firebaseConfig = {
  apiKey: process.env.NEXT_PUBLIC_FIREBASE_API_KEY,
  authDomain: process.env.NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN,
  projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID,
  storageBucket: process.env.NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: process.env.NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID,
  appId: process.env.NEXT_PUBLIC_FIREBASE_APP_ID,
};

const app = initializeApp(firebaseConfig);

export async function requestPushPermission(): Promise<string | null> {
  try {
    const permission = await Notification.requestPermission();
    if (permission !== 'granted') return null;

    const registration = await navigator.serviceWorker.register('/firebase-messaging-sw.js');
    const messaging = getMessaging(app);
    const token = await getToken(messaging, {
      vapidKey: process.env.NEXT_PUBLIC_FIREBASE_VAPID_KEY,
      serviceWorkerRegistration: registration,
    });

    return token;
  } catch (err) {
    console.error('Push permission error:', err);
    return null;
  }
}

export function onForegroundMessage(
  callback: (payload: { title?: string; body?: string }) => void
) {
  const messaging = getMessaging(app);
  return onMessage(messaging, (payload) => {
    callback(payload.notification ?? {});
  });
}
```

---

## In-App Notification Bell (Local Storage via Prisma)

For teams not using a managed provider, store notifications in Prisma directly.

### Prisma schema addition (`prisma/schema.prisma`)

```prisma
model Notification {
  id        String   @id @default(cuid())
  userId    String
  title     String
  body      String
  read      Boolean  @default(false)
  url       String?
  createdAt DateTime @default(now())

  profile   Profile  @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId, createdAt(sort: Desc)])
}
```

### `src/components/notification-bell.tsx` (Prisma-backed)

```tsx
'use client';

import { useState, useTransition } from 'react';
import { Bell } from 'lucide-react';
import {
  Popover,
  PopoverContent,
  PopoverTrigger,
} from '@/components/ui/popover';
import { Button } from '@/components/ui/button';
import { ScrollArea } from '@/components/ui/scroll-area';
import { markNotificationRead } from '@/actions/notification';
import { cn } from '@/lib/utils';
import type { Notification } from '@prisma/client';

interface NotificationBellProps {
  notifications: Notification[];
}

export function NotificationBell({ notifications }: NotificationBellProps) {
  const [open, setOpen] = useState(false);
  const [isPending, startTransition] = useTransition();
  const unreadCount = notifications.filter((n) => !n.read).length;

  function handleOpen(isOpen: boolean) {
    setOpen(isOpen);
    if (isOpen && unreadCount > 0) {
      startTransition(async () => {
        const unreadIds = notifications.filter((n) => !n.read).map((n) => n.id);
        await markNotificationRead(unreadIds);
      });
    }
  }

  return (
    <Popover open={open} onOpenChange={handleOpen}>
      <PopoverTrigger asChild>
        <Button variant="ghost" size="icon" className="relative" aria-label="Notifications">
          <Bell className="h-5 w-5" />
          {unreadCount > 0 && (
            <span className="absolute -top-1 -right-1 flex h-4 w-4 items-center justify-center rounded-full bg-destructive text-[10px] font-bold text-destructive-foreground">
              {unreadCount > 9 ? '9+' : unreadCount}
            </span>
          )}
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-80 p-0" align="end">
        <div className="flex items-center justify-between border-b px-4 py-3">
          <h4 className="text-sm font-semibold">Notifications</h4>
          {unreadCount > 0 && (
            <span className="text-xs text-muted-foreground">{unreadCount} unread</span>
          )}
        </div>
        <ScrollArea className="h-80">
          {notifications.length === 0 ? (
            <div className="flex h-32 items-center justify-center text-sm text-muted-foreground">
              No notifications
            </div>
          ) : (
            notifications.map((notification) => (
              <div
                key={notification.id}
                className={cn(
                  'border-b px-4 py-3 text-sm last:border-0',
                  !notification.read && 'bg-accent/50'
                )}
              >
                <p className="font-medium">{notification.title}</p>
                <p className="text-muted-foreground">{notification.body}</p>
                <p className="mt-1 text-xs text-muted-foreground">
                  {notification.createdAt.toLocaleDateString()}
                </p>
              </div>
            ))
          )}
        </ScrollArea>
      </PopoverContent>
    </Popover>
  );
}
```

---

## Notification Preference UI (shadcn/ui)

### `src/components/notification-preferences.tsx`

```tsx
'use client';

import { useTransition } from 'react';
import { Switch } from '@/components/ui/switch';
import { Label } from '@/components/ui/label';
import { updateNotificationPreferences } from '@/actions/notification';
import { toast } from 'sonner';

interface Preferences {
  emailNotifications: boolean;
  pushNotifications: boolean;
  inAppNotifications: boolean;
  marketingEmails: boolean;
}

interface NotificationPreferencesProps {
  preferences: Preferences;
}

export function NotificationPreferences({ preferences }: NotificationPreferencesProps) {
  const [isPending, startTransition] = useTransition();

  function handleChange(key: keyof Preferences, value: boolean) {
    startTransition(async () => {
      const result = await updateNotificationPreferences({ [key]: value });
      if (result.error) {
        toast.error(result.error);
      }
    });
  }

  const items: { key: keyof Preferences; label: string; description: string }[] = [
    { key: 'inAppNotifications', label: 'In-app notifications', description: 'Show notifications in the dashboard bell' },
    { key: 'emailNotifications', label: 'Email notifications', description: 'Receive important updates via email' },
    { key: 'pushNotifications', label: 'Push notifications', description: 'Browser push when you are not on the site' },
    { key: 'marketingEmails', label: 'Product updates', description: 'News, tips, and new features' },
  ];

  return (
    <div className="space-y-4">
      {items.map(({ key, label, description }) => (
        <div key={key} className="flex items-center justify-between rounded-lg border p-4">
          <div className="space-y-0.5">
            <Label className="text-sm font-medium">{label}</Label>
            <p className="text-xs text-muted-foreground">{description}</p>
          </div>
          <Switch
            checked={preferences[key]}
            onCheckedChange={(checked) => handleChange(key, checked)}
            disabled={isPending}
            aria-label={label}
          />
        </div>
      ))}
    </div>
  );
}
```

---

## Server Action

### `src/actions/notification.ts`

```typescript
'use server';

import { z } from 'zod';
import { revalidatePath } from 'next/cache';
import { requireAuth } from '@/lib/supabase/server';
import { checkRateLimit } from '@/lib/rate-limit';
import { getNotificationProvider } from '@/lib/notification/provider';
import { prisma } from '@/lib/prisma';

const triggerSchema = z.object({
  workflowId: z.string().min(1),
  payload: z.record(z.unknown()).optional(),
});

export async function triggerNotification(input: z.infer<typeof triggerSchema>) {
  const user = await requireAuth();
  await checkRateLimit(user.id, 'api');

  const { workflowId, payload } = triggerSchema.parse(input);
  const provider = getNotificationProvider();

  const { id } = await provider.trigger({
    userId: user.id,
    workflowId,
    payload,
  });

  return { success: true, id };
}

export async function markNotificationRead(notificationIds: string[]) {
  const user = await requireAuth();
  await checkRateLimit(user.id, 'default');

  await prisma.notification.updateMany({
    where: {
      id: { in: notificationIds },
      userId: user.id,  // ensure user owns these notifications
    },
    data: { read: true },
  });

  revalidatePath('/dashboard');
  return { success: true };
}

export async function getNotifications() {
  const user = await requireAuth();

  return prisma.notification.findMany({
    where: { userId: user.id },
    orderBy: { createdAt: 'desc' },
    take: 50,
  });
}

const preferencesSchema = z.object({
  emailNotifications: z.boolean().optional(),
  pushNotifications: z.boolean().optional(),
  inAppNotifications: z.boolean().optional(),
  marketingEmails: z.boolean().optional(),
});

export async function updateNotificationPreferences(
  input: z.infer<typeof preferencesSchema>
) {
  const user = await requireAuth();
  await checkRateLimit(user.id, 'default');

  const data = preferencesSchema.parse(input);

  await prisma.profile.update({
    where: { id: user.id },
    data,
  });

  revalidatePath('/dashboard/settings');
  return { success: true };
}
```

---

## Best Practices

1. **Request push permission on user action** — never request on page load. Attach to a button: "Enable notifications." Browser auto-blocks permission prompts that appear unprompted.

2. **Persist FCM tokens per device** — a user may have multiple devices. Store tokens in a `PushToken` Prisma table keyed by `userId + deviceId`.

3. **Handle token rotation** — the modern web SDK does not expose the old `onTokenRefresh` helper. Call `getToken()` on app boot and after service-worker re-registration, then upsert the latest token in Prisma.

4. **Respect notification preferences** — check `profile.pushNotifications` before triggering push. Never bypass user preferences.

5. **Deduplicate notifications** — if a user triggers multiple events within a short window (e.g., 5 comment replies), use Novu's digest or a database-level dedup before sending.

6. **In-app notifications do not require service workers** — only web push requires a service worker. Keep them separate in your implementation.
