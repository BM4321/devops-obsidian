---
title: "Flutter Architecture"
type: concept
stage: "7 - Frontend Architecture"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Software Architecture Roadmap]]"
  - "[[State Management]]"
related:
  - "[[State Management]]"
  - "[[Local Persistence]]"
  - "[[Frontend Architecture]]"
tags:
  - concept
  - frontend
  - flutter
  - dart
---

# Flutter Architecture

## Definition
**Flutter architecture** is the way a Flutter application is structured and how the framework renders UI. It has two sides: (1) the **framework's internal pipeline** — widgets, elements, and render objects — that turns declarative Dart code into pixels, and (2) the **app's own layering** — how we organize our screens, state, repositories, and data into a maintainable structure.

## Why It Exists
A mobile app is the most stateful, event-driven, device-fragile surface we build. It must react to taps, timers, network, notifications, and OS lifecycle, all while staying fast. Without understanding how Flutter renders, developers write apps that rebuild too much and jank. Without a clear app-layer structure, state leaks across screens and the codebase becomes a tangle. Flutter's architecture exists to give both the framework and the app a disciplined shape.

## Mental Model
Think of Flutter as a **declarative puppet theater**:

- The **widget** is the *script* — a lightweight, immutable description of what should be on stage ("show a green button labeled Send").
- The **element** is the *director* — it walks the widget tree each frame, decides what's new/changed/removed, and updates the actors.
- The **render object** is the *actor* — it does the actual painting and layout on the stage (the GPU canvas).

You only ever write the *script* (widgets). Flutter reads your script each frame and figures out the minimal changes to the stage. This "declarative" model is why you say *what* the UI should be, not *how* to change it.

## How It Works

### 1. The widget → element → render pipeline
```mermaid
flowchart LR
    W[Widget tree<br/>description / config] -->|inflate| E[Element tree<br/>mounted instances]
    E -->|create/update| R[Render tree<br/>layout + paint]
    R -->|paint| G[GPU]
```

- **Widgets** are immutable config objects. Cheap to create and destroy — you build them *every* rebuild.
- **Elements** are the long-lived glue. One element owns one widget config. On rebuild, Flutter diffs the new widget config against the old and calls `update` on the element only where needed.
- **Render objects** handle layout and painting. They're what actually cost time, so Flutter only rebuilds render objects whose widget config actually changed.

### 2. State — the two kinds
```dart
// StatefulWidget: state lives outside the widget and survives rebuilds
class Counter extends StatefulWidget { ... }
class _CounterState extends State<Counter> {
  int _count = 0;
  // _count survives every rebuild of this widget
}
```
Because widgets are recreated each rebuild, anything you want to *survive* must live in `State` (or higher up, in a store). The element keeps the `State` object alive for the lifetime of the widget's position in the tree.

### 3. Rebuilds and the key to performance
When `setState` (or a `ChangeNotifier` / `Provider`) marks a widget dirty, Flutter rebuilds that widget and its descendants. `const` constructors and correct `keys` let Flutter skip or reuse work:

```dart
// const: Flutter knows this subtree can never change → skip rebuild
const Padding(padding: EdgeInsets.all(8), child: Text('Hi'));
```

## Example
A chat screen in the recurring case study:

- A `ConversationListScreen` (widget) renders a list of conversation previews.
- It reads conversation data from a `ConversationController` (state) rather than owning it.
- Each list item is a lightweight stateless widget; only the row whose data changed gets rebuilt (thanks to proper element keys).

## Code Example
The four-layer app structure used throughout this curriculum:

```dart
// 1. UI layer — screens and widgets, no logic beyond presentation
class MessageList extends StatelessWidget {
  final List<Message> messages;
  const MessageList({super.key, required this.messages});

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: messages.length,
      itemBuilder: (context, i) => MessageBubble(message: messages[i]),
    );
  }
}

// 2. State layer — holds and mutates app state, exposes to widgets
class ChatController extends ChangeNotifier {
  final MessageRepository _repo;
  List<Message> _messages = [];
  List<Message> get messages => _messages;

  Future<void> send(String text) async {
    final m = Message.pending(text);       // optimistic, not-yet-synced
    _messages.add(m);
    notifyListeners();
    await _repo.send(m);                    // hands off to data layer
  }
}

// 3. Repository layer — the app's "single front door" to data
//    decides local-first vs. network, hides sources from callers
class MessageRepository {
  final LocalMessageStore _local;   // sqlite
  final MessageApi _api;            // HTTP

  Future<void> send(Message m) => _api.send(m); // or _local + sync
}

// 4. Data layer — raw sources: HTTP client, sqlite, shared_preferences
class MessageApi {
  final http.Client _client;
  Future<void> send(Message m) { /* POST /messages */ }
}
```

## Architecture Example
```mermaid
flowchart TB
    UI[UI layer<br/>widgets / screens] -->|reads + notifies| ST[State layer<br/>controllers / providers]
    ST -->|commands| R[Repository layer]
    R -->|reads/writes| L[Local data<br/>sqlite / prefs]
    R -->|HTTP / WS| A[Remote API<br/>backend]
```

Dependencies point **inward**: UI depends on state, state depends on repository, repository depends on data sources. Nothing reaches back up. This is the same dependency rule as [[Clean Architecture]], applied on the client.

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Performance | High | declarative + minimal render diffs |
| Developer experience | High | hot reload, single language (Dart) |
| Single codebase | High | one Dart codebase for iOS/Android/web/desktop |
| Bundle size | Heavier | engine adds MBs vs. some native |
| Learning curve | Medium | elements/render are subtle at first |
| Custom widgets | Costly | anything non-declarative fights the model |

**Single codebase value:** because Flutter compiles to native on mobile and canvas on web/desktop, one UI layer, one state layer, one repository layer, and one offline/sync engine serve every platform. In the chat case study this is huge: one offline-first sync engine, written once, runs on the user's phone, tablet, and desktop.

## Common Mistakes
- **Mutating widget state to survive rebuilds** — store it in `State` or a controller.
- **Rebuilding huge subtrees** — missing `const`, missing proper `keys` on lists.
- **Putting business logic in `build`** — the UI layer should only present.
- **Letting widgets own repositories directly** — screens shouldn't know about HTTP/sqlite.
- **Not using a repository layer** — UI calls API directly, so swapping local-first for network-first later breaks everything.
- **Ignoring the element tree** — then you don't understand why `State` survives or when widgets are destroyed.

## When To Use
- Any cross-platform mobile/desktop/web app that needs one codebase and strong rendering performance.
- The whole Frontend Architecture stage — Flutter is the primary stack here.

## When NOT To Use
- A trivial web-only marketing page (plain web tech is lighter).
- Teams deeply invested in a native platform with no offline/sync needs.
- Where you need OS-specific native controls and reject web-render look.

## Related Concepts
- [[State Management]] — where the app's mutable data lives.
- [[Offline-First Applications]] — the repository layer makes local-first possible.
- [[Clean Architecture]] — the same dependency rule, applied on the client.
- [[Local Persistence]] — the data layer of a Flutter app.
- [[Networking]] — the other half of the repository's job.

## Case Study
The **offline-first chat client** is structured exactly as the four layers above. The UI renders from a `ChatController`. The controller calls a `MessageRepository` that decides *local-first*: reads come from sqlite instantly (no spinner), writes go to a local outbox and are synced later (see [[Offline-First Applications]] and [[Client Synchronization]]). Because all platforms share one repository, the sync engine is written once and runs on phone, tablet, and desktop — the single-codebase payoff. When Flutter hot-reloads the widget layer during development, the state and repository layers keep running, which is why state must not live in widgets.

## Quiz
<details>
<summary>1. Why are widgets recreated on every rebuild, and where does state actually live?</summary>
Widgets are immutable, cheap config objects (the "script"). Because they're recreated each rebuild, anything that must survive lives in `State` (held alive by the element), or higher in a controller/store. Rebuilding the script is cheap; only the render objects that actually changed get re-laid-out and re-painted.
</details>

<details>
<summary>2. What is the job of the element tree, and why does it matter for state?</summary>
The element tree is the long-lived glue between widgets and render objects. On each rebuild Flutter diffs the new widget config against the old element and updates only what changed. The element keeps `State` objects alive for the widget's lifetime in the tree — that's why state survives rebuilds but is lost when the widget is removed.
</details>

<details>
<summary>3. Why do we need a repository layer between state and data sources?</summary>
It's the app's single "front door" to data. It hides whether a read comes from sqlite or HTTP, and whether a write is network-first or local-first. Without it, screens know about HTTP/sqlite directly, and swapping to an offline-first design later breaks everywhere. Dependencies point inward, mirroring [[Clean Architecture]].
</details>

> [!challenge] Senior Engineer Challenge
> The chat client's `ConversationListScreen` rebuilds the entire list — and janks — whenever a single unread badge changes, even though the network and sqlite are untouched. Using what you know about Flutter's element tree, `const`, and keys, redesign the rebuild so only the affected list row repaints. Then extend it: a new message arriving should update the row's preview *without* rebuilding the whole `MessageList`. Where does the unread-count state belong so that only its row subscribes?

---
> [!info] Next
> [[State Management]] · Back to [[Software Architecture Roadmap]]
