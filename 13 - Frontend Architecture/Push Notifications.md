---
title: "Push Notifications"
type: concept
stage: "7 - Frontend Architecture"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Networking]]"
  - "[[Client Synchronization]]"
related:
  - "[[Offline Messaging]]"
  - "[[Client Synchronization]]"
  - "[[Networking]]"
  - "[[Local Persistence]]"
tags:
  - concept
  - frontend
  - notifications
  - mobile
---

# Push Notifications

## Definition
**Push notifications** are server-initiated messages that wake a mobile app (or alert the user) even when the app is closed or in the background. They travel through a **provider** (APNs on iOS, FCM on Android) using a **device token** registered when the app installs. They are distinct from **in-app real-time** channels like WebSockets, which only work while the app is running and connected.

## Why It Exists
A WebSocket only delivers while the app is *in the foreground and connected*. The moment a user backgrounds or kills the app, that live channel is gone. But the user still needs to know — a new message arrived, a mention, a reply — and the OS is the only thing allowed to show UI over a closed app. Push exists to bridge that gap: the server hands a notification to the OS (via the provider), and the OS displays it and/or wakes the app, independent of whether your app is running.

## Mental Model
Think of **a doorman at a hotel** (the push provider) and **a mail key** (the device token):

- When you check in, you get a **key to your mailbox** — the device token, unique to your phone and app.
- When someone sends you a package (notification), the sender hands it to the **doorman** (APNs/FCM), addressed with your mail key.
- The doorman delivers it to your room **even if you're asleep** (app in background) — ringing your doorbell (the notification banner).
- You don't have to be standing by the front desk waiting (a live WebSocket). The doorman always knows where your mailbox is.

The device token is the address; the provider is the courier; push works whether or not your app is awake.

## How It Works

### 1. Device registration
At app install, the client asks the OS for a push token and sends it to your backend:
```dart
final fcm = FirebaseMessaging.instance;
final token = await fcm.getToken();
await api.registerPushToken(token);   // store on server keyed by user/device
```

### 2. The delivery path
```mermaid
sequenceDiagram
    participant S as Your server
    participant F as Provider (APNs/FCM)
    participant OS as Device OS
    participant A as Your app
    S->>F: send(device_token, payload)
    F->>OS: deliver to token
    OS->>A: if foreground → callback<br/>if background → banner/alert + optional wake
    Note over A: on tap, open app / navigate
```

### 3. Provider vs. in-app real-time
| Channel | Works when | Role |
|---------|-----------|------|
| WebSocket (in-app) | app foreground + connected | live, low-latency messages |
| Push | app background/closed, or foreground | wake + notify; OS-guaranteed delivery |

They're **complementary**, not alternatives. In the chat app: live messages stream over the WebSocket while the app is open; push covers the user when it's not (see [[Offline Messaging]]).

### 4. Foreground vs. background behavior
- **Foreground:** the OS gives the payload to your app via a callback (you decide to show an in-app banner or nothing). The provider doesn't display a system banner automatically.
- **Background:** the OS displays the notification and optionally **wakes the app** (background execution / data message) so it can pull new data — often paired with [[Client Synchronization]].
- **Terminated:** the OS shows the notification; tapping it launches the app with the payload.

### 5. Payload types
- **Notification message:** displayed by the OS (title/body) — no app code needed.
- **Data message:** silent payload delivered to the app to trigger work (e.g. "sync now") without showing a banner.

## Example
In the chat app, when a message arrives for a user whose app isn't open, the backend sends an FCM notification to the user's registered device tokens: "New message from Alice." The OS shows a banner. If it's a **data message**, it wakes the app to trigger a pull (see [[Client Synchronization]]). When the user opens the app, the synced message is already there.

## Code Example
Foreground handling in Flutter (receive while open):
```dart
FirebaseMessaging.instance.setForegroundNotificationPresentationOptions(
  alert: true, badge: true, sound: true,
);

FirebaseMessaging.onMessage.listen((RemoteMessage msg) {
  // app is open — show an in-app toast/banner, not a system popup
  showInAppBanner(msg.notification?.title, msg.notification?.body);
});

// background / terminated: navigate on tap
FirebaseMessaging.onMessageOpenedApp.listen((msg) {
  final convId = msg.data['conversationId'];
  navigator.pushNamed('/conversation', arguments: convId);
});
```

## Architecture Example
```mermaid
flowchart TB
    A[App install] -->|request token| OS[Device OS]
    OS -->|token| B[Your backend<br/>store token/device]
    SR[Other user sends] -->|event| S[Server]
    S -->|push token| P[Provider APNs/FCM]
    P -->|deliver| OS2[Device OS]
    OS2 -->|foreground| APP[App callback]
    OS2 -->|background/terminated| BAN[Banner + optional wake]
    BAN -->|tap| APP2[Open app → pull via sync]
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Reach | High | works when app closed/backgrounded |
| Latency | Near real-time | provider-dependent, usually seconds |
| Reliability | Depends on provider | APNs/FCM can be flaky, rate-limited |
| Battery/network | Small | push wakes device to notify |
| Complexity | Medium | tokens, registration, expiry, payload types |

## Common Mistakes
- **Relying on push for live in-app messages** — use WebSockets while open; push is the fallback.
- **Not handling token expiry** — stale tokens cause failed deliveries; refresh and re-register.
- **Sending the message content in the notification** — use a data message to trigger a sync pull; keep banners generic.
- **Assuming the OS shows a banner in foreground** — foreground requires your own handling.
- **Not persisting/registering tokens per device** — can't target the right device.
- **Ignoring permission denial** — users can turn push off; the app must still work (offline-first).
- **Sending a push on every event** — floods users; batch or suppress (see Offline Messaging).

## When To Use
- Any app that must notify the user when the app isn't open: chat, messaging, email, social, reminders, breaking news.

## When NOT To Use
- Pure foreground apps that never run in the background.
- When in-app real-time (WebSockets) fully covers the need and the user is always connected.

## Related Concepts
- [[Offline Messaging]] — push is the notification fallback for messages to offline users.
- [[Client Synchronization]] — push (data message) triggers the pull that delivers the actual content.
- [[Networking]] — the transport and the token registration call.
- [[Local Persistence]] — the token and sync cursor persisted locally.

## Case Study
In the **offline-first chat client**, push and sync work together. The app registers its FCM token at install and stores it with the backend. While the app is open, messages stream live over the WebSocket. When the app is backgrounded or closed, the backend sends a **data message** to the user's tokens (or a notification banner for a simpler alert). The data message wakes the app to run a background sync (see [[Client Synchronization]]) using its persisted cursor, so when the user opens the app the messages are already pulled. Tapping a banner deep-links to the specific conversation. Because the client is offline-first, even a missed or delayed push costs nothing — the next sync pulls the messages anyway; push just makes arrival feel immediate. This mirrors the server-side flow in [[Offline Messaging]]: push is the alert, sync is the delivery.

## Quiz
<details>
<summary>1. Why can't a WebSocket serve as the notification channel when the app is closed?</summary>
A WebSocket is a live connection owned by your app process; it only exists while the app is running in the foreground. When the app is backgrounded or terminated, the OS kills that channel. Push travels through the OS (via APNs/FCM) using a device token, so the OS can deliver and display it regardless of whether your app process is alive.
</details>

<details>
<summary>2. What is the difference between a notification message and a data message, and why does it matter?</summary>
A notification message is displayed by the OS (title/body) with no app code. A data message is a silent payload delivered to your app to trigger work (e.g. "sync now"). The chat app uses a data message to wake a background sync so the content is pulled via [[Client Synchronization]]; the banner is just the alert.
</details>

<details>
<summary>3. Why must push be complemented by sync, not relied on as the delivery channel?</summary>
Push is unreliable (providers can be flaky, rate-limited, or disabled by the user) and can't carry large payloads. It's an alert, not the content channel. Sync (pull) is the reliable delivery: even if a push is missed or delayed, the next pull brings the messages. Push just makes it feel immediate.
</details>

> [!challenge] Senior Engineer Challenge
> A chat user is offline for 3 days across 4 devices (phone, tablet, two desktops), and 30 messages arrive in one conversation. Design the push + sync strategy so the user is informed but not spammed, and all devices converge. Consider: (a) how many push tokens exist and how the backend decides whether to push at all vs. rely on sync, (b) how you avoid sending 30 notifications when 1 banner ("3 new messages in Conversation X") is better, (c) how a data-message wake triggers a pull that doesn't compete with the live WebSocket when the app is reopened, and (d) how you handle a device whose token expired or whose push permission was revoked. When is it acceptable to send no push at all, and how does the user still find out?

---
> [!info] Next
> [[Distributed Systems Fundamentals]] · Back to [[Software Architecture Roadmap]]
