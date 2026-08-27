---
title: "gRPC Concepts"
type: concept
stage: "5 - API Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[API Design]]"
  - "[[HTTP]]"
  - "[[Serialization]]"
related:
  - "[[API Design]]"
  - "[[REST]]"
  - "[[Event-Driven APIs]]"
  - "[[Message Queues]]"
tags:
  - concept
  - api
  - grpc
---

# gRPC Concepts

> [!abstract] One-line summary
> gRPC is a **high-performance, strongly typed RPC** framework that uses **Protocol Buffers** for the contract and **HTTP/2** for transport — enabling low-latency, bidirectional streaming calls that beat REST in service-to-service scenarios.

## Definition

gRPC is an open-source RPC (Remote Procedure Call) framework: you define your service in a **`.proto` file** (Protocol Buffers IDL), and gRPC generates client and server code in many languages. It uses **HTTP/2** as the transport, which gives **multiplexing** (many calls over one connection), **binary framing**, and **bidirectional streaming**. The contract is strongly typed and versioned via the `.proto` schema.

## Why It Exists

REST over HTTP/1.1 has costs for **internal, service-to-service, high-throughput** traffic: JSON is verbose and slow to parse, each request is a round trip, and streaming is awkward. gRPC solves: **efficient binary serialization** (Protocol Buffers are far smaller/faster than JSON), **strong typing** (a compiled contract, not ad-hoc shapes), **streaming** (unary, server-stream, client-stream, bidi), and **HTTP/2 multiplexing** (many concurrent calls over one connection, no head-of-line blocking at the HTTP level).

## Mental Model

REST is like sending a **letter** every time: you write JSON in a big envelope, mail it, and wait. gRPC is like a **walkie-talkie radio channel that's always open**: you define the exact words you'll say (the `.proto` contract), the channel carries many conversations at once (HTTP/2 multiplexing), and either side can start talking (bidirectional streaming). It's for when you control *both* ends and care about efficiency.

## How It Works

### 1. The contract — Protocol Buffers
Define the message and service in a `.proto`:

```proto
syntax = "proto3";

service ChatService {
  rpc SendMessage (SendMessageRequest) returns (Message);
  rpc StreamMessages (StreamRequest) returns (stream Message);   // server-streaming
  rpc Chat (stream ChatMessage) returns (stream ChatMessage);    // bidi streaming
}

message SendMessageRequest {
  string conversation_id = 1;
  string text = 2;
  string client_msg_id = 3;   // idempotency key
}

message Message {
  string id = 1;
  string text = 2;
  int64 ts = 3;
}
```

Compile it → you get typed client/server code. **Protocol Buffers** encode messages compactly (binary, field-numbered) — far smaller and faster to parse than JSON.

### 2. HTTP/2 transport
gRPC runs over HTTP/2, giving:
- **Multiplexing** — many RPCs over one connection.
- **Streaming** — unary, server-stream, client-stream, and **bidirectional** streaming.
- Binary framing, flow control.

### 3. Four RPC types
| Type | Description |
|------|-------------|
| Unary | One request, one response (like REST). |
| Server-streaming | One request, many responses (e.g. live message feed). |
| Client-streaming | Many requests, one response (e.g. upload). |
| Bidirectional streaming | Both sides send continuously (e.g. live chat). |

### 4. Codegen
`protoc` generates strongly typed clients/servers, eliminating manual serialization and most contract drift — a bug in a field name is a **compile error**, not a silent runtime miss.

```mermaid
flowchart LR
    Proto[.proto contract] --> Codegen[protoc codegen]
    Codegen --> Server[Server stubs]
    Codegen --> Client[Client stubs]
    Client -->|HTTP/2 multiplexed streaming| S[Server]
```

## Example

gRPC for the chat's **internal message delivery** service: a partner or microservice uses a unary `SendMessage` (idempotent via `client_msg_id`), and the real-time layer uses **bidirectional streaming** `Chat` for live messaging — the strong typing and streaming fit the domain.

## Code Example

**Python** — gRPC server using the generated `chat_pb2` / `chat_pb2_grpc`:

```python
import chat_pb2
import chat_pb2_grpc

class ChatService(chat_pb2_grpc.ChatServiceServicer):
    def SendMessage(self, request, context):
        # request.conversation_id, request.text, request.client_msg_id
        # idempotency: dedupe on request.client_msg_id
        return chat_pb2.Message(id="77", text=request.text, ts=1620000000)

    def Chat(self, request_iterator, context):
        for msg in request_iterator:          # bidirectional stream
            yield chat_pb2.Message(id="x", text=f"echo {msg.text}", ts=0)
```

**TypeScript** — generated client call:

```ts
import { ChatServiceClient } from "./chat_grpc_pb";

const client = new ChatServiceClient("chat.internal:50051", grpc.credentials.createInsecure());

const req = new SendMessageRequest();
req.setConversationId("42");
req.setText("hi");
req.setClientMsgId(uuid());

client.sendMessage(req, (err, msg) => {
  console.log(msg.getId(), msg.getText());
});
```

## Architecture Example

gRPC is typically the **internal service-to-service** fabric, while REST/WebSockets face the public clients:

```mermaid
flowchart LR
    Mobile[Public clients]
    Mobile -->|REST / WebSockets| GW[Public gateway]
    GW -->|gRPC (internal)| SVC1[Chat API service]
    SVC1 -->|gRPC| Auth[Auth service]
    SVC1 -->|gRPC streaming| WS[Presence service]
    SVC1 --> DB[(DB)]
```

Public boundary = REST/WS for interop; internal = gRPC for performance and typing.

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Tooling + codegen |
| Complexity | Medium | Proto + build integration |
| Performance | High | Compact, HTTP/2 streaming |
| Scalability | High | Multiplexing, efficient |
| Reliability | Medium-High | Typed contract catches errors |
| Security | Medium | TLS + auth over gRPC |
| Operational burden | Medium | Proto versioning |
| Dev experience | Medium-High | Strong typing, but stricter |

- **vs REST:** gRPC is faster and typed but **harder for browsers** (no native gRPC; needs gRPC-Web/transcoding) and less human-readable/debuggable (binary).
- **Versioning:** protobufs support additive evolution (field numbers) but breaking changes need care.

## Common Mistakes

- **Using gRPC where the consumer is a browser/public** — browsers don't speak gRPC natively; REST/gRPC-Web is better.
- **No idempotency** in `SendMessage`-style methods → duplicates.
- **Binary blobs that can't be debugged by hand** — sacrifice observability; use transcoding where needed.
- **Ignoring proto field-number versioning rules** — you can add fields but must not reuse/rename numbers.
- **Treating gRPC as a silver bullet** — for low-traffic external APIs the overhead of codegen outweighs the gain.

## When To Use

- **Service-to-service** internal RPC with high throughput or streaming needs.
- Streaming needs (real-time feeds, live data) that don't fit request/response REST.
- Strongly typed, multi-language teams where a compiled contract prevents drift.
- Microservice backends communicating internally.

## When NOT To Use

- **Public/browser clients** — they need REST/JSON or gRPC-Web and interop.
- Simple CRUD for external consumers — REST is more universal, cacheable, debuggable.
- When you can't commit to the proto codegen build toolchain.

## Related Concepts
[[REST]] · [[API Design]] · [[Serialization]] · [[Event-Driven APIs]] · [[Message Queues]] · [[HTTP]]

## Case Study

The chat app kept **REST/WebSockets for the mobile clients** (universal interop, debuggable). But its **internal microservices** (message store, presence, auth, feed) talk to each other over **gRPC**: a `ChatService.SendMessage` unary call from the API to the message service (idempotent on `client_msg_id`), and **bidirectional streaming** between the presence and message services for real-time state. The result: internal payloads are ~10x smaller than JSON, typed contracts catch field mistakes at compile time, and HTTP/2 multiplexing keeps many concurrent internal calls on a handful of connections. Public clients never see gRPC; it stays behind the gateway.

## Quiz

<details>
<summary>1. What does Protocol Buffers give you that JSON doesn't, and what are the tradeoffs?</summary>
Protobuf gives **compactness** (smaller payloads) and **speed** (faster encode/parse), plus **strong typing** with codegen (contract errors are compile-time). Tradeoffs: it's **binary** (hard to debug with curl), needs a proto-toolchain, and isn't browser-native.

</details>

<summary>2. Name the four gRPC streaming types and give a chat example of each.</summary>
**Unary** — one request/response (e.g. send one message). **Server-streaming** — one request, many responses (e.g. subscribe to a live message feed). **Client-streaming** — many requests, one response (e.g. uploading a batch of messages). **Bidirectional streaming** — both sides continuously (e.g. a live chat session).

</details>

<details>
<summary>3. Why does gRPC benefit from HTTP/2 beyond REST over HTTP/1.1?</summary>
HTTP/2 gives **multiplexing** (many concurrent RPCs over one connection, no head-of-line blocking) and **bidirectional streaming**, plus efficient binary framing. HTTP/1.1 reuses connections poorly and has no streaming for this style — so gRPC's efficiency and streaming depend on HTTP/2.

</details>

<details>
<summary>5. You're building a public API for thousands of varied consumers. gRPC or REST?</summary>
**REST** (JSON over HTTP) — public consumers are in browsers/wide tooling, need debuggability, and can't assume a proto toolchain. Reserve gRPC for **internal, high-throughput service-to-service** calls where you control both ends.

</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A team proposes replacing your entire public chat REST + WebSocket API with **gRPC using gRPC-Web** to get "one transport, streaming everywhere."
> Evaluate this decisively: which parts of the chat API genuinely benefit from gRPC streaming and typing, and which are better off as REST/WebSockets for public consumers? Identify the browser-NAT, proto-toolchain, load-balancer (HTTP/2 end-to-end vs gRPC-Web translation), and gateway considerations. Design a **hybrid**: the public boundary (REST for CRUD/history, WebSocket for live push), the internal services (gRPC streaming + unary), and where gRPC-Web might bridge the two. Justify each boundary with performance, debuggability, security, and operational tradeoffs. Write the reasoning, not just the endpoints.

---
> [!info] Next
> [[SOLID Principles]] · Back to [[Software Architecture Roadmap]]
