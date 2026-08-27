---
title: "Serialization"
type: concept
stage: "9 - APIs"
difficulty: intermediate
status: learning
prerequisites:
  - "[[HTTP]]"
related:
  - "[[gRPC Concepts]]"
  - "[[API Design]]"
tags:
  - concept
---

# Serialization

## Definition
The conversion of in-memory data structures (objects, structs) into a byte stream for transmission or storage, and the inverse (deserialization). Examples: JSON, XML, Protocol Buffers.

## Why It Exists
Programs hold data as objects; networks and disks handle bytes. Serialization is the contract between them. The format you choose affects payload size, speed, schema evolution, and tooling.

## Mental Model
Packing a suitcase: you decide how to fold the clothes (data) so they fit the suitcase (bytes) and can be unpacked at the other end without losing anything or misidentifying items.

## How It Works
- **Text (JSON/XML):** human-readable, self-describing, slower, larger.
- **Binary (Protobuf, MessagePack):** compact, fast, needs a schema, not human-readable.
- Tradeoffs: readability vs size/speed; schema evolution (adding fields without breaking).

## Tradeoffs
| Aspect | JSON | Protocol Buffers |
|--------|------|------------------|
| Readable | Yes | No |
| Size | Larger | Compact |
| Speed | Slower | Faster |
| Schema | Optional | Required (.proto) |
| Tooling | Universal | Codegen needed |

## Common Mistakes
- Forgetting backward-compatible field evolution (removing a field breaks old clients).
- Serializing whole object graphs (cycles, huge payloads).
- Not versioning the schema.

## When To Use
- JSON for most REST APIs (human-readable, ubiquitous).
- Protobuf/binary for high-performance internal RPC (see [[gRPC Concepts]]).

## Related Concepts
[[gRPC Concepts]] · [[API Design]] · [[HTTP]]

## Quiz
<details>
<summary>Why is a binary format like Protobuf faster but harder to debug?</summary>
It's compact and skipable by the parser (fast), but the bytes aren't readable — you can't eyeball them, need tooling to inspect, and need the .proto schema to decode.
</details>

---
> [!info] Next
> [[REST]] · Back to [[Software Architecture Roadmap]]
