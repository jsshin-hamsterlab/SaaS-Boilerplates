# Notification Provider Comparison

Detailed comparison of all five supported notification platforms. Pricing reflects 2025–2026 public pricing pages.

## Quick Reference Table

| Provider | In-App | Web Push | Mobile Push | Email | SMS | Self-Host | Free Tier |
|----------|--------|----------|-------------|-------|-----|-----------|-----------|
| **Novu** | Yes | Yes | Yes | Yes | Yes | Yes (MIT) | 10k workflow runs/mo |
| **OneSignal** | No web feed | Yes | Yes | Yes | Yes | No | Free tier across push/email/in-app messaging with usage caps |
| **FCM** | No | Yes | Yes | No | No | No | Free always |
| **Knock** | Yes | Yes | Yes | Yes | Yes | No | 10k messages/mo |
| **Engagespot** | Yes | Yes | Yes | Yes | Yes | No | 10k event triggers/mo |

---

## Novu

### Overview

Open-source notification infrastructure platform. MIT licensed. Supports email, SMS, chat, push, and in-app delivery from one workflow engine, and is still the main self-hosted choice in this space.

### Pricing (2025–2026)

| Plan | Monthly Cost | Included Volume | Notes |
|------|-------------|-----------------|-------|
| Free (Cloud) | $0 | 10,000 workflow runs | 1 team member, 1 environment, 100 subscribers |
| Pro | $30/mo | 30,000 workflow runs | 3 team members, custom branding removal |
| Business | $250/mo | 250,000 workflow runs | 10 team members, 5 environments, 5k subscribers |
| Enterprise | Custom | Custom | SAML SSO, HIPAA, SLA |
| Self-hosted | $0 (software) | Unlimited | Infra + operations costs only |

- Novu prices by workflow runs, not raw messages
- Self-hosting still requires multiple backing services and operational ownership

### Channels Supported

Email, SMS, push (web + mobile), in-app, chat (Slack, Discord, MS Teams), WhatsApp (via providers)

### Key Features

- Visual workflow builder and code-first workflows
- Digest aggregation (batch N events into one notification)
- User preference management built-in
- `<Inbox />` React component plus headless options
- Subscriber management with topics (broadcast groups)
- Translation support
- `@novu/api` JavaScript SDK and REST API

### React / Next.js Integration

```typescript
// Novu Cloud — class-based initialization (v0.x singleton pattern removed)
import { Novu } from '@novu/api';
// npm install @novu/api
const novu = new Novu({ secretKey: process.env.NOVU_API_KEY! });

// React Inbox component
import { Inbox } from '@novu/nextjs';
// npm install @novu/nextjs
```

The `<Inbox />` component renders a pre-built notification bell + feed powered by WebSocket. Customizable via `appearance` props.

### Pros
- Open-source (MIT), full audit capability
- Most complete multi-channel support
- Self-hostable for complete data control
- Best self-hosted option in the category
- Active development (GitHub: 36k+ stars, 2026)
- React Inbox component ships ready-to-use
- Workflow builder without code changes

### Cons
- Self-hosted setup requires Docker + 3 data stores
- Free tier is tighter than older guides suggest
- Workflow builder UI has learning curve
- Self-hosted upgrades require manual migration management

### Best For
Teams needing multi-channel (in-app + push + email) from one platform, especially if self-hosting or open-source compliance matters.

---

## OneSignal

### Overview

Large push-notification platform focused on web push, mobile push, journeys, and subscriber segmentation. Excellent when push is the product surface that matters most.

### Pricing (2025–2026)

| Plan | Monthly Cost | Notes |
|------|-------------|-------|
| Free | $0 | Unlimited mobile push, web push to up to 10k subscribers per send, 10k email sends/mo, 1 active in-app message |
| Growth | $19/mo + usage | Adds live activities, confirmed delivery, lower retention limits removed |
| Professional | Contact sales | More in-app, segmentation, reporting, support |
| Enterprise | Contact sales | SSO, SLA, security reviews, custom contracts |

- Growth pricing is channel-specific: mobile users, web subscribers, email sends, and SMS volume each bill differently
- The free plan is still compelling for push-first SaaS, but not for a web inbox

### Channels Supported

Web push, mobile push (iOS, Android), in-app messaging, email, SMS

### Key Features

- Largest user base / proven delivery infrastructure
- Journeys and event-triggered automations
- A/B testing for push copy
- Users, aliases, segments, and Data Tags for targeting
- REST API + multiple SDKs (JS, iOS, Android, Unity, etc.)
- Mature delivery analytics and confirmed delivery options on paid plans

### React / Next.js Integration

```typescript
import OneSignal from 'react-onesignal';
// npm install react-onesignal

// Initialize in client component
await OneSignal.init({
  appId: process.env.NEXT_PUBLIC_ONESIGNAL_APP_ID!,
  notifyButton: { enable: false },
});
```

For new web setups, OneSignal documents a single root worker file:
- `OneSignalSDKWorker.js`
- `OneSignalSDK.page.es6.js` is loaded automatically by the worker

### Pros
- Very generous free push tier for mobile and low-volume web push
- Easiest push setup with OneSignal-managed service worker bootstrapping
- Largest delivery infrastructure
- A/B testing and journey builder on free plan
- Free plan still works well for low-volume email + push

### Cons
- No web inbox UI comparable to Novu/Knock/Engagespot
- Growth usage-based billing can become unpredictable quickly
- Advanced commercial features require sales involvement
- Less suited for complex multi-channel orchestration
- Data stored on OneSignal's servers (US)

### Best For
Products where web push and mobile push are the primary notification channel, and volume is either very low (free) or very high (negotiated enterprise).

---

## Firebase Cloud Messaging (FCM)

### Overview

Google's free push notification transport. It handles web push and native mobile delivery well, but it is not a notification product layer: you own preferences, templates, analytics, and inbox UX.

### Pricing (2025–2026)

| Usage | Cost |
|-------|------|
| All FCM sends | **Free — always** |
| Firebase project | Spark (free) / Blaze (pay-as-you-go) |
| Blaze required for: Cloud Functions, Storage > 5 GB, etc. | Varies |

FCM messaging itself has no per-message cost. The Firebase project cost depends on other Firebase services used.

### Channels Supported

Web push, Android push, iOS push (via APNs bridge)

### Key Features

- Free with no volume limits
- Direct VAPID web push support
- Integrates with other Firebase services (Analytics, Crashlytics)
- Admin SDK for server-side sending
- Topic-based messaging (broadcast to groups without managing individual tokens)

### React / Next.js Integration

```typescript
// Client: firebase/messaging
import { getMessaging, getToken, onMessage } from 'firebase/messaging';
// npm install firebase

// Server: firebase-admin
import { getMessaging } from 'firebase-admin/messaging';
// npm install firebase-admin
```

Requires a service worker (`firebase-messaging-sw.js`) in `/public/`.

### Pros
- Free forever with no subscriber limits
- Reliable Google infrastructure
- Standard VAPID web push (not proprietary)
- Works well if already using Firebase/GCP

### Cons
- No in-app notification feed
- No workflow builder or preference management
- Push token management (storage, refresh, expiry) is entirely your responsibility
- Browser and token lifecycle handling is fully your responsibility
- More manual implementation vs managed platforms

### Best For
Teams already on Firebase/GCP who want free push without a third-party notification vendor, and are comfortable building their own token management and UI.

---

## Knock

### Overview

Developer-focused notification infrastructure with standout preference APIs, in-app feeds, and batch/digest controls. Knock is the strongest managed option when you care about product-quality notification UX.

### Pricing (2025–2026)

| Plan | Monthly Cost | Messages | Active Users | Notes |
|------|-------------|----------|--------------|-------|
| Developer | $0 | 10,000/mo | 500 | Full feature access |
| Starter | $250/mo | 50,000/mo | 2,500 | Removes Knock branding |
| Enterprise | Custom | Custom | Custom | SAML SSO, HIPAA BAA |

- Messages = downstream deliveries, not workflow definitions
- Unlimited team members and recipients on all plans
- AI credits: 500 free (Developer), 2,000 (Starter); $0.01/additional
- Overage on Starter: $0.005/message beyond 50k

### Channels Supported

Email, SMS, push (web + mobile), in-app, chat (Slack, MS Teams, Discord)

### Key Features

- Template management with autocomplete and partials
- Preference management API + pre-built React UI components
- Batch/digest engine with configurable windows
- Cross-channel analytics (stream to Segment, Mixpanel, etc.)
- TypeScript SDK (server + client)
- `@knocklabs/react` for in-app feed component
- Strong event model for product notifications, not just campaigns

### React / Next.js Integration

```typescript
// Server trigger — @knocklabs/node v1.0 (notify() renamed to workflows.trigger())
import Knock from '@knocklabs/node';
// npm install @knocklabs/node

// Client in-app feed
import { KnockFeedProvider, NotificationFeed } from '@knocklabs/react';
// npm install @knocklabs/react
```

```tsx
// Wrap dashboard layout
<KnockFeedProvider
  apiKey={process.env.NEXT_PUBLIC_KNOCK_API_KEY!}
  userId={user.id}
  feedChannelId={process.env.NEXT_PUBLIC_KNOCK_FEED_CHANNEL_ID!}
>
  <NotificationFeed />
</KnockFeedProvider>
```

### Pros
- Clean, well-documented API
- Pre-built React in-app feed component
- Excellent preference management built in
- Batch/digest prevents notification fatigue
- Developer plan is fully featured (not just trial)
- Strong TypeScript types

### Cons
- Starter plan is $250/mo — high jump from free
- 10k messages/month on free can be consumed quickly
- No self-hosting option
- Enterprise features require contract

### Best For
Product teams that want professional in-app + multi-channel notifications with minimal ops overhead, especially when preference management and digest features are required.

---

## Engagespot

### Overview

Developer-first notification infrastructure with a strong prebuilt inbox, event-triggered workflows, and preference-center tooling. Engagespot remains the fastest path to a managed in-app feed.

### Pricing (2025–2026)

| Plan | Monthly Cost | Included Volume | Notes |
|------|-------------|-----------------|-------|
| Launch | $0 | 10,000 event triggers/mo | React components, inbox, preferences, templates |
| Starter | $15/mo | Higher trigger volume | Paid entry tier for growing teams |
| Scale | Contact sales | Higher trigger volume | Multi-product and enterprise workflow support |

*Engagespot's pricing page centers on event triggers rather than subscriber counts. Paid plans start at $15/mo.*

### Channels Supported

In-app feed, web push, mobile push, email, SMS

### Key Features

- Pre-built React `<NotificationFeed />` component
- Real-time delivery via WebSocket
- Notification preference center UI component
- REST API for all operations
- Webhook support for event forwarding
- Inbox, preference, and template building are all available from the managed product

### React / Next.js Integration

```typescript
import { EngagespotProvider, NotificationFeed } from '@engagespot/react-component';
// npm install @engagespot/react-component
```

### Pros
- Fastest integration path for in-app notifications
- Pre-built React component with customization
- All channels in one SDK
- Free tier includes push + in-app

### Cons
- Smaller team / ecosystem vs Novu or OneSignal
- Commercial pricing is less transparent than OneSignal or Novu
- Less workflow orchestration vs Novu or Knock
- Smaller ecosystem and fewer third-party tutorials

### Best For
Small to mid-size SaaS products that need in-app + push quickly with minimal setup and want a stronger inbox experience than OneSignal offers.

---

## Decision Matrix

| Criterion | Novu | OneSignal | FCM | Knock | Engagespot |
|-----------|------|-----------|-----|-------|------------|
| In-app feed | ★★★★★ | ☆☆☆☆☆ | ☆☆☆☆☆ | ★★★★★ | ★★★★☆ |
| Web push | ★★★★☆ | ★★★★★ | ★★★★☆ | ★★★★☆ | ★★★☆☆ |
| Multi-channel | ★★★★★ | ★★★☆☆ | ★☆☆☆☆ | ★★★★★ | ★★★☆☆ |
| React DX | ★★★★★ | ★★★☆☆ | ★★☆☆☆ | ★★★★★ | ★★★★☆ |
| Free tier | ★★★★☆ | ★★★★★ | ★★★★★ | ★★★☆☆ | ★★★☆☆ |
| Self-hosting | ★★★★★ | ☆☆☆☆☆ | ★★☆☆☆ | ☆☆☆☆☆ | ☆☆☆☆☆ |
| Setup speed | ★★★☆☆ | ★★★★☆ | ★★☆☆☆ | ★★★★☆ | ★★★★★ |
| Preference mgmt | ★★★★★ | ★★★☆☆ | ☆☆☆☆☆ | ★★★★★ | ★★★☆☆ |

## Additional Competitors To Watch

These are not part of the default implementation paths in this skill, but they came up repeatedly in 2025-2026 research:

- **Courier**: good orchestration and templating if notifications are part of a broader messaging platform strategy
- **SuprSend**: strong batching, routing, and warehouse-friendly event ingestion for product notifications
- **Braze**: best suited to lifecycle marketing teams, usually overkill for an early-stage product-notification stack
