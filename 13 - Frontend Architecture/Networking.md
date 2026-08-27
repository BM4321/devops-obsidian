---
title: "Networking"
type: concept
stage: "7 - Frontend Architecture"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
  - "[[State Management]]"
related:
  - "[[State Management]]"
  - "[[Client Synchronization]]"
  - "[[Authentication]]"
  - "[[Offline-First Applications]]"
tags:
  - concept
  - frontend
  - networking
  - flutter
---

# Networking

## Definition
**Client-side networking** is how a mobile/desktop app talks to the backend over HTTP: issuing requests, serializing data, attaching auth tokens, handling errors, and retrying. It's the client's equivalent of the backend's request lifecycle, but with the added constraints of unreliable mobile networks, limited battery, and the need to keep the UI responsive.

## Why It Exists
The client is the user-facing edge of the system. Backend [[Networking]] (Stage 4) guarantees request lifecycle on the server; the client has to be a good citizen *and* survive hostile networks: requests time out, connections drop, tokens expire, servers rate-limit. Without a disciplined networking layer, the app blocks the UI thread, leaks auth tokens, swallows errors, and retries blindly — wrecking UX and hammering the backend.

## Mental Model
Think of the client networking layer as a **reliable courier service**:

- The **repository** (see [[Flutter Architecture]]) is the dispatcher — it decides whether a request goes out now or waits (offline-first).
- The **HTTP client** is the courier — it carries the package (request) with the right credentials in its pocket (auth header).
- The **serializer** is the packager — it wraps your Dart object into JSON (outbound) and unwraps the response (inbound).
- **Error handling** is the courier's report — it returns a clear result ("delivered", "rejected: 401", "network down") instead of crashing.
- **Retry/backoff** is the courier reattempting after a doorbell that didn't ring, waiting a little longer each time.

## How It Works

### 1. Request lifecycle on the client
```mermaid
sequenceDiagram
    participant UI as State layer
    participant R as Repository
    participant C as HTTP client
    participant S as Server
    UI->>R: repository.send(msg)
    R->>R: check offline? → outbox or network
    R->>C: build request (method, url, body, headers)
    C->>C: add auth token + timeout
    C->>S: HTTP request
    S-->>C: response
    C->>C: check status + retry policy
    R->>R: parse / map to model
    R-->>UI: Result (message / error)
```

### 2. Serialization
Dart ↔ JSON. Convert your model to/from maps so the wire format is decoupled from your objects.

```dart
class Message {
  final String id;
  final String text;
  final DateTime sentAt;

  Map<String, dynamic> toJson() => {
    'id': id, 'text': text,
    'sentAt': sentAt.toIso8601String(),
  };

  factory Message.fromJson(Map<String, dynamic> json) => Message(
    id: json['id'] as String,
    text: json['text'] as String,
    sentAt: DateTime.parse(json['sentAt'] as String),
  );
}
```

### 3. Auth tokens in headers
The client holds the token and attaches it to every request:
```dart
final resp = await _client.get(
  Uri.parse('$_base/conversations'),
  headers: {'Authorization': 'Bearer $_token'},
);
```
Handle **expiry**: a 401 means the token is stale → refresh it (or re-login) once, then retry the original request. Never log tokens; store them securely (see [[Local Persistence]]).

### 4. Error handling
Classify failures so callers can react correctly:
```dart
sealed class ApiResult<T> {}
class Ok<T> extends ApiResult<T> { final T data; Ok(this.data); }
class ApiError<T> extends ApiResult<T> { final int statusCode; ApiError(this.statusCode); }
class NetworkError<T> extends ApiResult<T> {}          // no connection / timeout
class Unauthorized<T> extends ApiResult<T> {}          // token invalid → refresh
```
The UI never sees raw exceptions or status codes — it sees a typed result.

### 5. Timeouts & retry/backoff
- **Timeout:** a request that hangs must fail — mobile connections are slow. Apply a per-request connect timeout and a generous total timeout.
- **Retry with backoff:** only retry *idempotent* or retryable failures (network, 5xx, 429). Don't retry 4xx (client errors) or non-idempotent creates without an idempotency key (see [[Idempotency]]).

```dart
Future<http.Response> requestWithRetry(
    Future<http.Response> Function() send,
    {int maxRetries = 3}) async {
  var delay = 200;
  for (var attempt = 0; ; attempt++) {
    try {
      final r = await send().timeout(const Duration(seconds: 10));
      if (attempt < maxRetries && (r.statusCode >= 500 || r.statusCode == 429)) {
        await Future.delayed(Duration(milliseconds: delay));
        delay *= 2;                       // exponential backoff
        continue;
      }
      return r;
    } on TimeoutException catch (_) {
      if (attempt >= maxRetries) rethrow;
      await Future.delayed(Duration(milliseconds: delay));
      delay *= 2;
    }
  }
}
```

## Example
In the chat app, sending a message goes through the repository. If online, it POSTs with the auth token; if offline, it's queued (see [[Offline-First Applications]]). A 401 triggers a token refresh and one retry. A 429 (rate limited) waits with backoff. A network timeout is reported as a `NetworkError` so the UI can keep the message in the outbox.

## Code Example
A small repository networking method:

```dart
class MessageApi {
  MessageApi(this._client, this._base, this._tokenProvider);
  final http.Client _client;
  final String _base;
  final String Function() _tokenProvider;

  Future<ApiResult<Message>> send(Message m) async {
    try {
      final resp = await _client.post(
        Uri.parse('$_base/messages'),
        headers: {'Authorization': 'Bearer ${_tokenProvider()}'},
        body: jsonEncode(m.toJson()),
      ).timeout(const Duration(seconds: 10));

      if (resp.statusCode == 401) return Unauthorized();
      if (resp.statusCode >= 200 && resp.statusCode < 300) {
        return Ok(Message.fromJson(jsonDecode(resp.body)));
      }
      return ApiError(resp.statusCode);
    } on TimeoutException {
      return NetworkError();
    } on SocketException {
      return NetworkError();
    }
  }
}
```

## Architecture Example
```mermaid
flowchart TB
    UI[State layer] --> R[Repository<br/>decides online vs offline]
    R --> API[API class<br/>typed methods per resource]
    API --> HC[HTTP client<br/>base URL, headers, timeout]
    HC --> SER[Interceptors<br/>auth token, retry, logging]
    SER --> S[Backend]
    API --> SZ[Serializer<br/>model ↔ JSON]
```

## Tradeoffs
| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Reliability | High with retry | exponential backoff on retryable errors |
| Complexity | Medium | timeouts, retry, token refresh, serialization |
| Battery/bandwidth | Wasted if naive | retries and polling cost battery |
| Backend load | Higher | retries can hammer servers — cap and backoff |
| Consistency | Depends | offline-first shifts write timing (see [[Client Synchronization]]) |

## Common Mistakes
- **Blocking the UI thread** — never do network on the main isolate; use `async`/`http`.
- **No timeout** — a hung request hangs the spinner forever.
- **Retrying non-idempotent requests** — duplicates on the server (use idempotency keys).
- **Retrying client errors (4xx)** — a 400 won't succeed on retry.
- **Swallowing all errors** — the UI shows nothing when the network fails.
- **Hardcoding/logging tokens** — leaks credentials.
- **Not handling 401 refresh** — sessions break silently after token expiry.
- **Parsing JSON ad hoc** — no typed models, typos break at runtime.

## When To Use
- Any client app that talks to a backend over HTTP — this is the standard layer.

## When NOT To Use
- Pure local apps with no backend.
- Real-time messaging *instead of* long-lived WebSockets for live streaming (but HTTP is still used for resync/history).

## Related Concepts
- [[Client Synchronization]] — HTTP pull/push layered over this networking stack.
- [[Offline-First Applications]] — the repository decides network vs. local, reusing these primitives.
- [[Authentication]] — tokens are attached here, and expiry is handled here.
- [[Idempotency]] — why retries need idempotency keys to avoid duplicates.
- [[State Management]] — network results are events that flow into controllers.

## Case Study
In the **offline-first chat client**, the networking layer is thin and careful. Every request carries a Bearer token with a one-time refresh on 401. Sending a message uses an **idempotency key** (a client-generated UUID) so a retry after a timeout can't create two messages — the server dedupes (see [[Client Synchronization]]). Reads use short timeouts and classify `NetworkError` so the repository falls back to the local sqlite cache instead of showing a spinner. Rate-limit (429) responses trigger backoff rather than a flood of retries. Because the client is offline-first, most writes don't even hit the network immediately — they're queued locally, making the networking layer a *sync* engine rather than a blocking call.

## Quiz
<details>
<summary>1. Why do we attach an idempotency key to a create request, and what does it do?</summary>
A retry after a timeout can be re-sent and cause a duplicate on the server. An idempotency key (a client-generated unique ID) lets the server recognize the retry as the same logical request and return the original result instead of creating a second resource.
</details>

<details>
<summary>2. Which failures should be retried with backoff, and which should not?</summary>
Retry network failures, timeouts, and retryable server errors (5xx, 429 rate-limit) with exponential backoff. Do not retry client errors (4xx) — they won't succeed on retry — and only retry idempotent requests without an idempotency key.
</details>

<details>
<summary>3. Why must the UI never see raw HTTP status codes or exceptions?</summary>
The UI should react to intent, not transport. A typed result (`Ok` / `ApiError` / `NetworkError` / `Unauthorized`) lets the repository and controllers decide behavior — show cache, queue offline, refresh token, retry — without each widget coupling to HTTP details. It keeps presentation code stable as the networking layer evolves.
</details>

> [!challenge] Senior Engineer Challenge
> Users on a flaky 3G network send messages and the app must not duplicate them on the server, must not block the UI, and must surface a clear error when truly failing. Design the send path: (a) how the idempotency key is generated and persisted so it survives app restart mid-request, (b) how you distinguish "network down, keep the message queued" from "server rejected it permanently," (c) the retry schedule (max attempts, backoff, jitter) so you don't hammer the server, and (d) how a 401 mid-flight (token expired during the request) is handled without losing the user's message. Where does the idempotency key live so retries from a *different* device or app relaunch are still safe?

---
> [!info] Next
> [[Local Persistence]] · Back to [[Software Architecture Roadmap]]
