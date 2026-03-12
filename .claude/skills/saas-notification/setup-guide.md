# Notification — Setup Guide

Step-by-step setup for each supported provider.

## Directory Structure

```bash
mkdir -p src/lib/notification/providers
mkdir -p src/components
```

Final structure:

```
src/lib/notification/
├── types.ts
├── provider.ts
├── providers/
│   ├── mock.ts
│   └── novu.ts          # (or onesignal.ts, knock.ts, etc.)
src/components/
├── notification-bell.tsx
└── notification-preferences.tsx
src/actions/notification.ts
public/
└── service-worker.js    # (push providers only)
```

---

## Novu Setup

### 1. Install dependencies

```bash
npm install @novu/api @novu/nextjs
```

### 2. Create Novu account and workflow

1. Sign up at [dashboard.novu.co](https://dashboard.novu.co)
2. Dashboard → Workflows → Create Workflow
3. Add steps: In-App, Email, etc.
4. Note the **Workflow ID** (used as `workflowId` in `trigger()` calls)
5. Settings → API Keys → copy **Secret Key** and **Application Identifier**
6. Settings → Security → generate a **Subscriber Hash Secret** for authenticated Inbox sessions

### 3. Create subscriber on sign-up

Novu requires subscribers to exist before triggering. Create them in your auth sign-up action:

```typescript
// In src/actions/auth.ts, after successful Supabase sign-up:
import { Novu } from '@novu/api';

// Use class constructor; the v0.x singleton (novu.apiKey = ...) was removed
const novu = new Novu({ secretKey: process.env.NOVU_API_KEY! });

await novu.subscribers.create({
  subscriberId: userId,
  email: user.email,
  firstName: user.user_metadata?.full_name ?? '',
});
```

### 4. Environment variables

```bash
# .env.local
NOTIFICATION_PROVIDER=novu
NOVU_API_KEY=nv_xxxxxxxxxxxx
NEXT_PUBLIC_NOVU_APP_ID=your-application-identifier
NOVU_SUBSCRIBER_HASH_SECRET=xxxxxxxxxxxx
```

### 5. Add bell to dashboard layout

```tsx
// src/app/(dashboard)/layout.tsx
import { NotificationBell } from '@/components/notification-bell';
import { generateNovuHmac } from '@/lib/notification/hmac';
import { getCurrentUser } from '@/lib/supabase/server';

export default async function DashboardLayout({ children }) {
  const user = await getCurrentUser();
  const hmac = user ? generateNovuHmac(user.id) : '';

  return (
    <div>
      <header>
        {user && <NotificationBell userId={user.id} userHmac={hmac} />}
      </header>
      {children}
    </div>
  );
}
```

### 6. Self-hosted Novu (optional)

```bash
# Requires Docker Compose
git clone https://github.com/novuhq/novu
cd novu
cp .env.example .env
# Edit .env: set JWT_SECRET, MONGO_URL, REDIS_HOST
docker-compose up -d
```

Update env to point at self-hosted instance:

```bash
NOVU_API_URL=http://localhost:3000
```

---

## OneSignal Setup

### 1. Install dependencies

```bash
npm install react-onesignal
```

### 2. Create OneSignal app

1. Sign up at [onesignal.com](https://onesignal.com)
2. New App → Web Push
3. Site URL: your production URL (e.g. `https://yourdomain.com`)
4. Add the required worker at `/public/OneSignalSDKWorker.js`
5. Settings → Keys & IDs → copy **App ID** and **REST API Key**

### 3. Initialize in client layout

```tsx
// src/components/onesignal-init.tsx
'use client';

import { useEffect } from 'react';
import OneSignal from 'react-onesignal';

export function OneSignalInit({ userId }: { userId: string }) {
  useEffect(() => {
    OneSignal.init({
      appId: process.env.NEXT_PUBLIC_ONESIGNAL_APP_ID!,
      notifyButton: { enable: false },  // use custom button instead
    }).then(() => {
      OneSignal.login(userId);  // link push subscriber to your user ID
    });
  }, [userId]);

  return null;
}
```

Add to dashboard layout (Client Component):

```tsx
import { OneSignalInit } from '@/components/onesignal-init';
// <OneSignalInit userId={user.id} />
```

### 4. Environment variables

```bash
# .env.local
NOTIFICATION_PROVIDER=onesignal
NEXT_PUBLIC_ONESIGNAL_APP_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
ONESIGNAL_API_KEY=os_v2_app_xxxxxxxxxxxx
```

### 5. Send push from server

```typescript
// src/lib/notification/providers/onesignal.ts
import 'server-only';
import type { NotificationMessage, NotificationProvider } from '../types';

export class OneSignalProvider implements NotificationProvider {
  async trigger(message: NotificationMessage): Promise<{ id: string }> {
    const response = await fetch('https://onesignal.com/api/v1/notifications', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Key ${process.env.ONESIGNAL_API_KEY}`,
      },
      body: JSON.stringify({
        app_id: process.env.NEXT_PUBLIC_ONESIGNAL_APP_ID,
        include_aliases: { external_id: [message.userId] },
        target_channel: 'push',
        headings: { en: String(message.payload?.title ?? 'New notification') },
        contents: { en: String(message.payload?.body ?? '') },
        url: String(message.payload?.url ?? `${process.env.NEXT_PUBLIC_APP_URL}/dashboard`),
      }),
    });

    const data = await response.json();
    if (data.errors) throw new Error(JSON.stringify(data.errors));
    return { id: data.id };
  }
}
```

---

## Firebase Cloud Messaging (FCM) Setup

### 1. Install dependencies

```bash
npm install firebase firebase-admin
```

### 2. Create Firebase project

1. [console.firebase.google.com](https://console.firebase.google.com) → New Project
2. Project Settings → General → Add Web App → copy `firebaseConfig`
3. Project Settings → Cloud Messaging → Web Push certificates → Generate key pair → copy **VAPID key**
4. Project Settings → Service Accounts → Generate new private key → download JSON

### 3. Place service worker

Copy `public/firebase-messaging-sw.js` from `examples.md`. The service worker must be served at the root scope.

### 4. Initialize Firebase Admin (server)

```typescript
// src/lib/notification/firebase-admin.ts
import 'server-only';
import { initializeApp, getApps, cert } from 'firebase-admin/app';

const serviceAccount = JSON.parse(process.env.FIREBASE_ADMIN_SDK_JSON!);

if (!getApps().length) {
  initializeApp({ credential: cert(serviceAccount) });
}

export { getMessaging } from 'firebase-admin/messaging';
```

### 5. Prisma schema for push tokens

```prisma
model PushToken {
  id        String   @id @default(cuid())
  userId    String
  token     String   @unique
  createdAt DateTime @default(now())

  profile   Profile  @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
}
```

### 6. Save token server action

```typescript
// In src/actions/notification.ts
export async function savePushToken(token: string) {
  const user = await requireAuth();

  await prisma.pushToken.upsert({
    where: { token },
    create: { userId: user.id, token },
    update: { userId: user.id },
  });

  return { success: true };
}
```

### 7. Environment variables

```bash
# .env.local
NOTIFICATION_PROVIDER=fcm
NEXT_PUBLIC_FIREBASE_API_KEY=AIzaxxxxxxxxxx
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=yourapp.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=yourapp
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=yourapp.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=123456789
NEXT_PUBLIC_FIREBASE_APP_ID=1:123456789:web:xxxxxxxxxxxx
NEXT_PUBLIC_FIREBASE_VAPID_KEY=BNxxxxxxxxxxxxxxxxxxxx
FIREBASE_ADMIN_SDK_JSON={"type":"service_account",...}  # JSON string of service account
```

---

## Knock Setup

### 1. Install dependencies

```bash
npm install @knocklabs/node @knocklabs/react
```

### 2. Create Knock account

1. Sign up at [knock.app](https://knock.app)
2. Developers → API Keys → copy **Secret API Key** and **Public API Key**
3. Channels → In-App Feed → Create Channel → copy **Channel ID**
4. Workflows → Create Workflow → note the workflow key

### 3. Identify users

Create Knock users when your users sign up:

```typescript
import Knock from '@knocklabs/node';
const knock = new Knock(process.env.KNOCK_API_KEY!);

// After Supabase sign-up:
await knock.users.identify(userId, {
  email: user.email,
  name: user.user_metadata?.full_name,
});
```

### 4. Add feed to dashboard

```tsx
// src/app/(dashboard)/layout.tsx
import { KnockProvider, KnockFeedProvider, NotificationIconButton, NotificationFeedPopover } from '@knocklabs/react';
import '@knocklabs/react/dist/index.css';

export default async function DashboardLayout({ children }) {
  const user = await getCurrentUser();

  return (
    <KnockProvider
      apiKey={process.env.NEXT_PUBLIC_KNOCK_PUBLIC_KEY!}
      userId={user.id}
    >
      <KnockFeedProvider feedId={process.env.NEXT_PUBLIC_KNOCK_FEED_CHANNEL_ID!}>
        <header>
          <NotificationIconButton />
          <NotificationFeedPopover />
        </header>
        {children}
      </KnockFeedProvider>
    </KnockProvider>
  );
}
```

### 5. Environment variables

```bash
# .env.local
NOTIFICATION_PROVIDER=knock
KNOCK_API_KEY=sk_xxxxxxxxxxxx
NEXT_PUBLIC_KNOCK_PUBLIC_KEY=pk_xxxxxxxxxxxx
NEXT_PUBLIC_KNOCK_FEED_CHANNEL_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

---

## Engagespot Setup

### 1. Install dependencies

```bash
npm install @engagespot/react-component
```

### 2. Create Engagespot account

1. Sign up at [engagespot.co](https://engagespot.co)
2. Create App → copy the **Public Key** and **Secret Key**

### 3. Add notification feed to dashboard

```tsx
// src/components/engagespot-bell.tsx
'use client';

import { EngagespotProvider, NotificationFeed } from '@engagespot/react-component';

export function EngagespotBell({ userId }: { userId: string }) {
  return (
    <EngagespotProvider
      apiKey={process.env.NEXT_PUBLIC_ENGAGESPOT_API_KEY!}
      userId={userId}
    >
      <NotificationFeed />
    </EngagespotProvider>
  );
}
```

### 4. Environment variables

```bash
# .env.local
NOTIFICATION_PROVIDER=engagespot
NEXT_PUBLIC_ENGAGESPOT_API_KEY=xxxxxxxxxxxx
ENGAGESPOT_API_SECRET=xxxxxxxxxxxx
ENGAGESPOT_APP_ID=xxxxxxxxxxxx
```

---

## Local Development (Mock)

```bash
# .env.local
NOTIFICATION_PROVIDER=mock
```

No external accounts needed. All triggers log to console only.

---

## Troubleshooting

### Push notifications not appearing
- Check browser console for service worker registration errors
- Verify `Notification.permission` is `"granted"` (not `"denied"` or `"default"`)
- For FCM: confirm VAPID key matches the certificate in Firebase Console
- Test in Chrome/Edge first — Firefox and Safari have different push support

### Novu `trigger()` returns 404
- Verify `workflowId` exactly matches the workflow identifier in Novu Dashboard
- Check subscriber exists: Novu → Subscribers → search by `subscriberId`

### Knock feed not loading
- Verify `feedId` matches the In-App Feed channel ID (not the workflow ID)
- Check browser network tab for `knock.app` requests — look for 401 (wrong API key) or 404 (wrong channel ID)

### OneSignal service worker scope conflict
- If other service workers exist in `/public/`, configure OneSignal to use a sub-path:
  ```javascript
  serviceWorkerParam: { scope: '/push/onesignal/' }
  ```
  Place `OneSignalSDKWorker.js` under `/public/push/onesignal/`

### FCM token not saving
- Tokens are device+browser specific; one user may have multiple tokens
- Handle `firebase/messaging/token-unsubscribe` errors by deleting stale tokens from Prisma

### "Notification" is not defined (SSR error)
- The `Notification` global only exists in browsers. Guard with:
  ```typescript
  if (typeof window !== 'undefined' && 'Notification' in window) {
    // request permission
  }
  ```
