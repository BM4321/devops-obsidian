---
title: "State Management"
type: concept
stage: "7 - Frontend Architecture"
difficulty: advanced
status: learning
prerequisites:
  - "[[Flutter Architecture]]"
  - "[[Dependency Injection]]"
related:
  - "[[Flutter Architecture]]"
  - "[[Offline-First Applications]]"
  - "[[Networking]]"
  - "[[Dependency Injection]]"
tags:
  - concept
  - frontend
  - state
  - flutter
---

# State Management

## Definition
**State management** is how a client app stores mutable data and propagates changes so the UI always reflects current truth. It answers three questions: *where does state live, how is it changed, and how does the UI learn about changes?* It ranges from a widget's own `setState` up to app-wide stores with unidirectional data flow.

## Why It Exists
A UI is a function of state: `UI = f(state)`. The hard part is that state changes constantly (taps, network responses, timers, notifications) and is shared across many widgets. If each widget owns a private copy, they drift out of sync and the UI lies to the user. State management exists to give every widget a *consistent* view of the same truth, and to make change explicit and testable instead of scattered implicit mutations.

## Mental Model
Think of state as a **single whiteboard** in a busy office, plus a **notification bell**:

- The whiteboard is the single source of truth (the store/controller). Everyone reads from it.
- People don't edit the whiteboard directly — a *scribe* (the state layer) makes changes.
- When the whiteboard changes, the scribe **rings the bell** (`notifyListeners` / stream event). Only people who *care* about that section (subscribers) look up and re-draw their own small notes.
- People who don't subscribe don't notice — they keep working.

The key is: one truth, one writer, explicit change announcements, and targeted re-renders.

## How It Works

### Local vs. app state
- **Local (widget/component) state** — belongs to one widget, e.g. a text field's input, an open/closed menu, a checkbox. No one else needs it. Use `StatefulWidget` + `setState`.
- **App (shared/global) state** — needed by many widgets or screens: the current user, conversation list, unread counts, sync status. Use a controller/provider/bloc that lives above the tree.

The mistake is reaching for global state for something that's local — it couples unrelated widgets.

### Unidirectional data flow (UDF)
The core discipline: **state flows down, events flow up.**

```mermaid
flowchart LR
    A[User action<br/>event] --> B[State layer<br/>controller/bloc]
    B -->|new state| C[UI rebuilds<br/>subscribed widgets]
    C --> A
```

- UI sends an **event** up (a method call: `controller.send("hi")`).
- The state layer computes a **new state** (immutably) and notifies subscribers.
- Subscribed widgets rebuild from the new state.
- No widget mutates shared state directly; no state layer writes the UI.

This makes the app predictable, testable, and the single place to reason about.

## Example
In the chat app, the `ChatController` owns the conversation list. When a message arrives (network or push), the controller is the only place that updates the list. Every screen that shows unread counts subscribes to the same controller, so they stay consistent without any of them knowing about each other.

## Code Example
### 1. `setState` — for local state only
```dart
class SendButton extends StatefulWidget { ... }
class _SendButtonState extends State<SendButton> {
  bool _sending = false;

  void _onSend() async {
    setState(() => _sending = true);   // rebuild just this widget
    await widget.onSend();
    setState(() => _sending = false);
  }
  // _sending is local — no one outside needs it
}
```

### 2. `ChangeNotifier` + `provider` — shared state, simple cases
```dart
class ChatController extends ChangeNotifier {
  final _messages = <Message>[];
  List<Message> get messages => List.unmodifiable(_messages);

  void addLocal(Message m) {
    _messages.add(m);          // write happens here and only here
    notifyListeners();         // ring the bell
  }
}

// expose one controller to the whole subtree
ChangeNotifierProvider(
  create: (_) => ChatController()..load(),
  child: const ChatApp(),
)

// a subscribed widget rebuilds only when this controller notifies
final msgs = context.watch<ChatController>().messages;
```

### 3. `riverpod` — compile-safe providers, async state, DI
```dart
final chatProvider = ChangeNotifierProvider<ChatController>((ref) {
  return ChatController(ref.watch(messageRepoProvider));
});

// any widget:
final msgs = ref.watch(chatProvider).messages;
```

### 4. `bloc` — events in, states out, strong separation
```dart
sealed class ChatEvent {}
class SendMessage extends ChatEvent { final String text; ... }

class ChatBloc extends Bloc<ChatEvent, ChatState> {
  @override
  Stream<ChatState> mapEventToState(ChatEvent e) async* {
    if (e is SendMessage) {
      yield Sending(e.text);                       // optimistic state
      yield* await _send(e.text);                  // then confirmed/error
    }
  }
}
```

## Architecture Example
```mermaid
flowchart TB
    W1[Widget A<br/>subscribes] --> CC[ChatController<br/>single source of truth]
    W2[Widget B<br/>subscribes] --> CC
    W3[Unread badge<br/>subscribes] --> CC
    A[User tap] -->|event: send| CC
    N[Network / push] -->|event: message received| CC
    CC -->|notify| W1 & W2 & W3
```
The controller is the whiteboard; widgets subscribe; network and taps both funnel through it.

## Tradeoffs
| Approach | Scope | Strengths | Weaknesses |
|----------|-------|-----------|-----------|
| `setState` | local | zero deps, simple | can't share, manual |
| `provider` + `ChangeNotifier` | app | simple, built-in, good DI | mutable notifier, easy to misuse |
| `riverpod` | app | compile-safe, testable, DI built-in | new API to learn |
| `bloc` | app/complex | explicit events→states, great for complex flows | boilerplate, heavier |

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Complexity | Scales with tool | setState simplest → bloc heaviest |
| Testability | High for UDF | pure state transitions are easy to unit test |
| Boilerplate | Medium/high for bloc | |
| Debuggability | High with UDF | single write path, replayable |
| Performance | Depends | only subscribe to what you need |

**When each is appropriate:**
- **setState** — genuinely local state (text field, checkbox, one-widget toggle).
- **provider/ChangeNotifier** — shared app state with simple notify→rebuild needs (chat controller, current user).
- **riverpod** — larger apps wanting compile-time safety, easy DI, and async providers.
- **bloc** — complex flows with many transitions (onboarding, sync lifecycle) where explicit state machines help.

## Common Mistakes
- **Lifting everything to global state** — coupling unrelated widgets; keep local state local.
- **Mutating shared state from the UI** — violates UDF; always go through the controller.
- **Notifying without changing** — rebuild storms from redundant `notifyListeners`.
- **Subscribing too broadly** — one controller notifying a whole subtree for a single field.
- **Storing derived values** — compute unread counts from the list, don't keep a separate `_unread` that drifts.
- **Holding network/sqlite objects in widgets** — state layer should own them (DI).
- **Ignoring the widget lifecycle** — not disposing listeners/controllers leaks memory.

## When To Use
- UDF with a controller/bloc for anything shared across widgets.
- A repository layer beneath the controller for data (see [[Flutter Architecture]]).
- Immutable state objects and targeted subscriptions.

## When NOT To Use
- For trivial local toggles — a controller is overkill for a checkbox.
- When you need zero dependencies — stick to `StatefulWidget`.
- For code that never grows past one screen — a full store adds complexity without payoff.

## Related Concepts
- [[Flutter Architecture]] — where state lives in the widget/element/render model.
- [[Offline-First Applications]] — state management of sync status and the outbox.
- [[Networking]] — network responses are events that flow through the state layer.
- [[Dependency Injection]] — controllers get repositories injected, not constructed inline.

## Case Study
The **offline-first chat client** uses a `ChatController` (provider) as the single source of truth for the conversation list. UI widgets only call `controller.send(...)` and read via `context.watch`. When a message is written to the local sqlite outbox (offline), the controller updates the optimistic message and notifies only the affected list rows. When sync completes, the repository returns the confirmed message and the controller swaps it in, again notifying only the row's subscribers. The unread badge subscribes to a *derived* count computed from the list — never stored separately — so it can't drift. Because all mutations funnel through one controller, sync, offline, and user actions can't put the UI into a contradictory state.

## Quiz
<details>
<summary>1. What is unidirectional data flow, and why does it help?</summary>
State flows down (from the store to subscribed widgets) and events flow up (user actions call into the state layer, which computes new state and notifies). It creates one explicit write path, making the app predictable, testable, and easy to debug — no scattered implicit mutations.
</details>

<details>
<summary>2. When would you choose `setState` vs. a global controller?</summary>
`setState` for genuinely local state (a checkbox, a text field's input) that no other widget needs. A controller/provider/bloc for shared app state (conversation list, current user, sync status) that multiple widgets must stay consistent on. Reaching for global state for local needs couples unrelated widgets.
</details>

<details>
<summary>3. Why should derived values like unread counts be computed, not stored?</summary>
A stored derived value is a second copy that can drift out of sync with its source. Computing it from the list (e.g. `messages.where(not read).length`) guarantees it's always correct and removes a whole class of consistency bugs.
</details>

> [!challenge] Senior Engineer Challenge
> The chat client must show three things that stay perfectly consistent: the conversation list, per-conversation unread counts, and a global sync status (e.g. "2 messages queued"). A message can arrive via user action, network poll, or push, and each must update all three. Design the state layer. Decide: (a) how many controllers/stores you need and how they relate, (b) whether unread counts are derived or stored and from what, (c) how the optimistic message transitions to confirmed without flicker, and (d) how you test that all three widgets never disagree. What breaks if you give each of the three its own independent state?

---
> [!info] Next
> [[Networking]] · Back to [[Software Architecture Roadmap]]
