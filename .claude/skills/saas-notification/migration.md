# Notification — Migration Guide

Switching between notification providers. All migrations follow the same pattern: add new provider, migrate subscriber data, switch env var, verify, clean up.

---

## General Migration Strategy

1. **Identify all trigger call sites** — search for `triggerNotification()` and direct provider SDK calls
2. **Export subscriber/user data** from the old provider
3. **Import into the new provider** using their bulk import API
4. **Run both providers in parallel** during transition (dual-write)
5. **Switch `NOTIFICATION_PROVIDER` env var**
6. **Monitor for 48 hours**, then remove old provider

---

## OneSignal → Novu

### Why migrate?
- Need in-app notification feed (OneSignal has no web in-app component)
- Need multi-channel orchestration (email + push + in-app from one workflow)
- Need user preference management

### Step 1: Export OneSignal users and subscriptions

```bash
# The old Player model is legacy. Prefer the Dashboard CSV export or the current Users/Subscriptions export APIs.
# Dashboard: Audience -> Users -> Export CSV
```

For large subscriber lists, export a CSV with at least: `external_id`, email, locale, and any tags you rely on for routing.

### Step 2: Create Novu subscribers in bulk

```typescript
// scripts/migrate-to-novu.ts
import { Novu } from '@novu/api';
import subscribers from './onesignal-subscribers.json';

const novu = new Novu({ secretKey: process.env.NOVU_API_KEY! });

for (const user of subscribers) {
  if (!user.external_id) continue;

  await novu.subscribers.create({
    subscriberId: user.external_id,
    email: user.email,
    locale: user.language ?? 'en',
    data: {
      onesignalTags: user.tags ?? {},
    },
  });
  await new Promise((r) => setTimeout(r, 50));
}
```

Run: `npx tsx scripts/migrate-to-novu.ts`

### Step 3: Recreate workflows in Novu

For each OneSignal notification template:
1. Novu Dashboard → Workflows → Create Workflow
2. Add In-App step: map `{{ title }}` and `{{ message }}` variables
3. Add Push step if web/mobile push is still needed
4. Note the workflow identifier

### Step 4: Update trigger call sites

Before (OneSignal direct):
```typescript
await fetch('https://onesignal.com/api/v1/notifications', {
  method: 'POST',
  body: JSON.stringify({
    app_id: process.env.ONESIGNAL_APP_ID,
    include_aliases: { external_id: [userId] },
    target_channel: 'push',
    headings: { en: 'New message' },
    contents: { en: body },
  }),
});
```

After (through provider abstraction):
```typescript
const provider = getNotificationProvider();
await provider.trigger({
  userId,
  workflowId: 'new-message',
  payload: { title: 'New message', body },
});
```

### Step 5: Switch env var

```bash
NOTIFICATION_PROVIDER=novu
NOVU_API_KEY=nv_xxxxxxxxxxxx
NEXT_PUBLIC_NOVU_APP_ID=your-app-id
```

### Step 6: Add Novu Inbox component

Add `<NotificationBell />` to dashboard layout (see `setup-guide.md` → Novu section).

### Step 7: Clean up

After 48-hour validation:

```bash
npm uninstall react-onesignal
# Remove ONESIGNAL_* env vars
# Remove OneSignalSDKWorker.js from /public/
```

---

## FCM → OneSignal

### Why migrate?
- FCM push token management is complex; OneSignal handles it automatically
- Need analytics, A/B testing, and journey builder

### Step 1: Export FCM tokens from Prisma

```typescript
// scripts/export-fcm-tokens.ts
import { prisma } from '../src/lib/prisma';

const tokens = await prisma.pushToken.findMany({
  include: { profile: { select: { id: true, email: true } } },
});

console.log(JSON.stringify(tokens));
```

### Step 2: Plan the OneSignal re-subscription flow

For web push, do not assume you can bulk-port browser permission state from FCM to OneSignal. The safe migration is:

1. keep the `PushToken` table for your user mapping
2. deploy OneSignal in parallel
3. call `OneSignal.login(userId)` after sign-in
4. ask existing users to re-enable push from your notification settings screen

If you also ship native apps, migrate those SDKs separately using the platform-specific OneSignal setup guides.

```typescript
// Client-side after login:
await OneSignal.login(userId);
```

### Step 3: Replace service worker

Remove `/public/firebase-messaging-sw.js`.

Add OneSignal service worker files to `/public/`:
- `OneSignalSDKWorker.js`

Download from OneSignal Dashboard → Settings → Setup (Web Push).

### Step 4: Replace client SDK

Remove Firebase initialization from client components. Add `OneSignalInit` component (see `setup-guide.md`).

### Step 5: Clean up

```bash
npm uninstall firebase
# Remove NEXT_PUBLIC_FIREBASE_* and FIREBASE_ADMIN_SDK_JSON env vars
# Delete public/firebase-messaging-sw.js
# Drop PushToken table from Prisma if OneSignal manages subscribers now
```

---

## Novu → Knock

### Why migrate?
- Knock has better preference management and digest UI out of the box
- Knock's TypeScript SDK has cleaner types
- Team prefers managed (no self-hosted infrastructure)

### Step 1: Export Novu subscribers

```typescript
// scripts/export-novu-subscribers.ts
import { Novu } from '@novu/api';
const novu = new Novu({ secretKey: process.env.NOVU_API_KEY! });

let page = 0;
const all: any[] = [];
while (true) {
  const response = await novu.subscribers.list({ page, limit: 100 });
  const batch = response.result?.data ?? [];
  all.push(...batch);
  if (batch.length < 100) break;
  page++;
}
console.log(JSON.stringify(all));
```

### Step 2: Identify users in Knock

```typescript
// scripts/migrate-to-knock.ts
import Knock from '@knocklabs/node';
import subscribers from './novu-subscribers.json';

const knock = new Knock(process.env.KNOCK_API_KEY!);

for (const sub of subscribers) {
  await knock.users.identify(sub.subscriberId, {
    email: sub.email,
    name: sub.firstName ? `${sub.firstName} ${sub.lastName ?? ''}`.trim() : undefined,
  });
}
```

### Step 3: Recreate workflows in Knock

1. Knock Dashboard → Workflows → Create Workflow
2. Map Novu workflow steps to Knock workflow steps
3. Note the **workflow key** (used in `trigger()`)

### Step 4: Update `NOTIFICATION_PROVIDER`

```bash
NOTIFICATION_PROVIDER=knock
KNOCK_API_KEY=sk_xxxxxxxxxxxx
NEXT_PUBLIC_KNOCK_PUBLIC_KEY=pk_xxxxxxxxxxxx
NEXT_PUBLIC_KNOCK_FEED_CHANNEL_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### Step 5: Replace Inbox component

Remove `<Inbox />` from `@novu/nextjs`. Add Knock's feed components (see `setup-guide.md`).

### Step 6: Clean up

```bash
npm uninstall @novu/api @novu/nextjs
# Remove NOVU_* env vars
```

---

## Managed → Self-Hosted Novu

### Why migrate?
- GDPR/HIPAA compliance requires data on your infrastructure
- Volume cost savings at scale
- Full control over notification data

### Prerequisites
- Docker and Docker Compose on target server
- PostgreSQL + Redis + MongoDB (or managed equivalents like Supabase + Upstash + MongoDB Atlas)

### Step 1: Export data from Novu Cloud

Currently Novu Cloud does not have a one-click data export. Options:
- Use Novu API to page through subscribers and notifications
- Contact Novu support for a data export (enterprise)

### Step 2: Deploy self-hosted Novu

```bash
git clone https://github.com/novuhq/novu
cd novu
cp .env.example .env
# Configure: MONGO_URL, REDIS_HOST, JWT_SECRET, API_ROOT_URL
docker-compose -f docker-compose.yml up -d
```

### Step 3: Point SDK to self-hosted instance

```typescript
// Self-hosted Novu requires a custom base URL
const novu = new Novu({
  secretKey: process.env.NOVU_API_KEY!,
  serverURL: process.env.NOVU_API_URL!,  // e.g. https://novu.yourdomain.com
});
```

### Step 4: Update env

```bash
NOVU_API_KEY=<your-self-hosted-api-key>
NOVU_API_URL=https://novu.yourdomain.com
NEXT_PUBLIC_NOVU_APP_ID=<self-hosted-app-id>
```

---

## Subscriber Data Migration Checklist

- [ ] Count subscribers in old provider before export
- [ ] Verify exported subscriber count matches
- [ ] Test import with 10 users before bulk import
- [ ] Verify triggers work with imported users
- [ ] Set up new provider webhooks (bounce, delivery, etc.)
- [ ] Update any notification preference records to match new provider format
- [ ] Run old and new provider in parallel for 24 hours
- [ ] Verify notification delivery rates are comparable
- [ ] Switch `NOTIFICATION_PROVIDER` env var in production
- [ ] Monitor error logs and delivery rates for 48 hours
- [ ] Remove old provider SDK and env vars
