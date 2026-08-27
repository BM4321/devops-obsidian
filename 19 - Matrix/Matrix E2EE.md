---
title: "Matrix E2EE"
type: concept
stage: "16 - Matrix"
difficulty: advanced
status: learning
prerequisites:
  - "[[Encryption]]"
  - "[[Matrix Cryptography Concepts]]"
  - "[[Matrix Identities and Devices]]"
related:
  - "[[Matrix Cryptography Concepts]]"
  - "[[Matrix Identities and Devices]]"
  - "[[Matrix]]"
  - "[[Encryption]]"
tags:
  - concept
  - matrix
  - e2ee
  - encryption
  - security
---

# Matrix E2EE

> [!abstract] One-line summary
> Matrix provides **end-to-end encryption (E2EE)** so that only the intended recipients can read messages — even the homeservers relaying them cannot. It uses **Olm** (a Double Ratchet) for 1:1 conversations and **Megolm** (a shared, rotating session) for groups, with **forward secrecy** so that a compromised key can't decrypt past messages.

## Definition
End-to-end encryption in Matrix means message content is encrypted on the sender's device and decrypted only on the recipient's device. The homeservers that relay the messages see only ciphertext. Matrix uses two protocols:

- **Olm** — a Double Ratchet protocol for **1:1** conversations (one sender, one recipient).
- **Megolm** — a protocol for **group** conversations, where a shared session key is distributed to all members and rotated periodically.

Both provide **confidentiality** (only recipients read) and **forward secrecy** (compromising a key doesn't reveal past messages).

## Why It Exists
A federated, decentralized network is the *worst* case for privacy: messages pass through homeservers run by many different, mutually-untrusting organizations. If messages were plaintext, any homeserver operator could read them. E2EE exists to ensure that **the servers are just dumb relays** — they can't read the content, even though they route it.

The design challenge is that E2EE must work:
- **Per-device** (each device has its own keys — see [[Matrix Identities and Devices]]).
- **For groups** (many recipients, many devices).
- **With forward secrecy** (a stolen key shouldn't decrypt history).
- **Offline** (recipients may be offline when a message is sent).

Olm and Megolm are the answers: Olm for the pairwise case, Megolm for the group case where per-recipient encryption would be too expensive.

## Mental Model
**E2EE is like sending a sealed box with a lock that only the recipient's key can open.** The courier (homeserver) carries the box but can't open it. For a 1:1 chat, you use a lock that only that one person's device can open (Olm). For a group chat, you put a *shared* key in a box that each member can open, and you change the shared key regularly so that if one is stolen, only recent messages are at risk (Megolm). The "changing the key regularly" part is **forward secrecy**.

## How It Works

### Olm (1:1) — the Double Ratchet
For a 1:1 conversation, Matrix uses **Olm**, a Double Ratchet protocol (see [[Matrix Cryptography Concepts]]). Each message advances a **ratchet**, deriving a new message key from the previous one. This gives **forward secrecy**: even if a current key is compromised, past message keys can't be derived. The ratchet also provides **self-healing**: if a message is lost, the ratchet resynchronizes.

### Megolm (group) — shared session
For groups, encrypting each message to every member's device individually (Olm) would be O(members × devices) per message — too expensive. Instead, Megolm uses a **shared session key**:
1. The sender creates a Megolm session with a session key.
2. The session key is distributed to each member's device **encrypted with Olm** (1:1).
3. All members use the shared session key to encrypt/decrypt group messages.
4. The session key is **rotated** periodically (and on membership changes) for forward secrecy.

This is why groups use a shared session: **it makes group encryption O(1) per message instead of O(members)**, at the cost of weaker forward secrecy (mitigated by rotation).

### Key sharing and device-to-device sessions
When Alice sends a group message, she encrypts it with the Megolm session key. Each recipient's device decrypts it with its copy of the session key. The session key itself was delivered to each device over a **1:1 Olm session** between Alice's device and that device. So the architecture is: **Megolm for the group, Olm for distributing the Megolm key.**

```mermaid
sequenceDiagram
    participant A as Alice's device
    participant B as Bob's device
    participant C as Carol's device
    A->>A: create Megolm session (shared key K)
    A->>B: Olm-encrypt K to Bob's device
    A->>C: Olm-encrypt K to Carol's device
    A->>B: Megolm-encrypt message with K
    A->>C: Megolm-encrypt message with K
    B->>B: decrypt K (Olm), then decrypt message (Megolm)
    C->>C: decrypt K (Olm), then decrypt message (Megolm)
```

### Forward secrecy
- **Olm** gives forward secrecy per-message via the ratchet.
- **Megolm** gives forward secrecy by **rotating** the session key. If a session key is compromised, only messages in that session window are at risk; past sessions are safe.

## Example
Alice, Bob, and Carol are in a group. Alice sends "hello". Her device creates/uses a Megolm session, encrypts "hello" with the session key, and sends the ciphertext to the homeserver, which relays it to Bob and Carol's homeservers. Bob's device decrypts it using its copy of the session key (which Alice's device sent earlier over an Olm session). The homeservers only ever see ciphertext. When the session rotates, a new key is distributed, so a stolen old key can't decrypt new messages.

## Code Example
In `matrix-js-sdk`, E2EE is largely automatic once enabled:

```typescript
import { createClient } from "matrix-js-sdk";

const client = createClient({
  baseUrl,
  userId,
  accessToken,
  deviceId: "ABCDEFGH",
  // E2EE requires a crypto store
  cryptoStore: new MemoryCryptoStore(),
});

// Enable E2EE for a room
await client.setRoomEncryption(roomId, { algorithm: "m.megolm.v1.aes-sha2" });

// Send an encrypted message — the SDK encrypts it automatically
await client.sendTextMessage(roomId, "hello, this is encrypted");

// Listen for decrypted events
client.on("Event.decrypted", (event) => {
  console.log("Decrypted:", event.getContent().body);
});

await client.startClient();
```

The SDK handles Olm/Megolm, key distribution, and decryption transparently.

## Architecture Example
E2EE sits on top of the federation/transport layer. The homeservers relay ciphertext; only the devices hold the keys.

```mermaid
flowchart LR
    A[Alice's device] -->|ciphertext| HS1[Homeserver A]
    HS1 -->|ciphertext| HS2[Homeserver B]
    HS2 -->|ciphertext| B[Bob's device]
    A -.Olm: distribute Megolm key.-> B
    A -.Olm: distribute Megolm key.-> C[Carol's device]
    B -.decrypt with Megolm key.-> B
    C -.decrypt with Megolm key.-> C
```

## Tradeoffs
- **Advantage:** Servers can't read content; forward secrecy; works across federation; per-device security.
- **Disadvantage:** Key management is complex; TOFU for first contact; group forward secrecy is weaker (mitigated by rotation); losing keys can lock you out; E2EE adds latency and complexity.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low-Medium | Crypto overhead |
| Complexity | High | Olm, Megolm, key distribution |
| Performance | Medium | Crypto + key management |
| Scalability | Medium | Group key rotation |
| Reliability | Medium | Key loss can lock out |
| Security | High | E2EE + forward secrecy |
| Operational burden | Medium | Key backup/management |
| Dev experience | Medium | SDKs help but complex |

## Common Mistakes
- **Assuming servers can't see metadata.** E2EE hides content, not who talks to whom.
- **Forgetting TOFU.** First contact is unverified until you verify the device.
- **Ignoring key backup.** Losing all devices/keys can lock you out of history.
- **Thinking group E2EE has the same forward secrecy as 1:1.** Megolm is weaker; rotation mitigates it.
- **Assuming E2EE is on by default everywhere.** It must be enabled and keys managed.

## When To Use
- You need **confidentiality** against the servers relaying your messages.
- You need **forward secrecy**.
- You're building a **privacy-sensitive** communication app.

## When NOT To Use
- You don't need **content confidentiality** from your own servers.
- You can't handle the **key management** complexity.
- You need to **scan/audit** message content server-side (E2EE prevents this).

## Related Concepts
- [[Matrix Cryptography Concepts]]
- [[Matrix Identities and Devices]]
- [[Matrix]]
- [[Encryption]]

## Case Study
**Element's E2EE** is the reference implementation. When two users chat, Element establishes an Olm session; for groups it uses Megolm with periodic key rotation. Users verify devices via emoji/QR (cross-signing). The design's success is that a federated network of untrusted homeservers can carry private conversations that no server operator can read — the core privacy promise of Matrix.

## Quiz
<details>
<summary>1. Why does Matrix use two protocols, Olm and Megolm?</summary>

**Olm** (Double Ratchet) is for **1:1** conversations — one sender, one recipient, strong forward secrecy. **Megolm** is for **groups**: it uses a **shared session key** so encryption is O(1) per message instead of O(members), at the cost of weaker forward secrecy (mitigated by rotation).
</details>

<details>
<summary>2. How is the Megolm session key distributed to group members?</summary>

The sender creates a Megolm session key and distributes it to each member's device **encrypted over a 1:1 Olm session**. Members then use the shared Megolm key to encrypt/decrypt group messages.
</details>

<details>
<summary>3. What is forward secrecy and how does each protocol provide it?</summary>

**Forward secrecy** means a compromised key can't decrypt past messages. **Olm** provides it per-message via the ratchet. **Megolm** provides it by **rotating** the session key, so a compromised key only exposes the current session window.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A group room has 10,000 members. Every time the session rotates, the sender must distribute a new Megolm key to every member's device over Olm — that's 10,000+ Olm messages per rotation. Design a more scalable key-distribution strategy: how do you reduce the fan-out, how do you handle members who are offline during rotation, and how do you balance forward secrecy against the cost of rotation? Consider a hierarchical or delegated distribution model. Think before reading further.

---
> [!info] Next
> [[Matrix Cryptography Concepts]] · Back to [[Software Architecture Roadmap]]
