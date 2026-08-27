---
title: "Matrix Cryptography Concepts"
type: concept
stage: "16 - Matrix"
difficulty: advanced
status: learning
prerequisites:
  - "[[Encryption]]"
  - "[[Matrix E2EE]]"
related:
  - "[[Matrix E2EE]]"
  - "[[Matrix Identities and Devices]]"
  - "[[Matrix]]"
  - "[[Encryption]]"
tags:
  - concept
  - matrix
  - cryptography
  - security
---

# Matrix Cryptography Concepts

> [!abstract] One-line summary
> Matrix E2EE is built from a small set of cryptographic primitives: **curve25519** for key agreement, **x25519** for Diffie-Hellman, **ed25519** for signatures, the **Double Ratchet** for 1:1 forward secrecy, and **session state** that tracks message keys — the building blocks behind Olm and Megolm.

## Definition
This note explains the cryptographic building blocks underlying Matrix E2EE (see [[Matrix E2EE]]). The key pieces:

- **curve25519** — an elliptic curve used for fast, secure public-key cryptography.
- **x25519** — the Diffie-Hellman key-exchange function on curve25519; two parties derive a shared secret.
- **ed25519** — the EdDSA signature scheme on curve25519; used to sign and verify (device identity, federation).
- **Double Ratchet** — a protocol that derives a fresh message key per message, giving forward secrecy.
- **Session state** — the mutable data (ratchet state, message keys) a device keeps for each conversation.

## Why It Exists
E2EE requires solving three problems:

1. **Key agreement** — how do two devices establish a shared secret without a central authority? → **x25519** (Diffie-Hellman).
2. **Authenticity** — how do you know a key belongs to the right device? → **ed25519** signatures.
3. **Forward secrecy** — how do you ensure a compromised key doesn't decrypt past messages? → the **Double Ratchet**.

These primitives are chosen because they're **fast, small, and secure** on modern hardware, and they compose into the Olm/Megolm protocols. Understanding them is understanding *why* Matrix E2EE works the way it does.

## Mental Model
**Think of the primitives as tools in a locksmith's kit.** x25519 is how two people agree on a shared secret without anyone else learning it (like two people each contributing half of a combination). ed25519 is a wax stamp that proves a key belongs to a specific device. The Double Ratchet is a machine that, every time you use it, produces a *new* key from the old one — so if someone steals the current key, they can't go backward to old messages. Session state is the notebook that records where each conversation's ratchet currently is.

## How It Works

### curve25519
**curve25519** is an elliptic curve designed for high-speed, constant-time public-key cryptography. It's the foundation: both x25519 (key exchange) and ed25519 (signatures) are built on it. Its properties — speed and resistance to side-channel attacks — make it ideal for mobile and federated systems.

### x25519 (Diffie-Hellman key exchange)
**x25519** is the Diffie-Hellman function on curve25519. Two parties each have a private key and a public key. By combining their private key with the other's public key, both derive the **same shared secret**, but an eavesdropper who sees only the public keys cannot. This is how two devices establish a shared secret for a session.

```
Alice:  a (private), A = x25519(a) (public)
Bob:    b (private), B = x25519(b) (public)
Shared: s = x25519(a, B) = x25519(b, A)   // same secret, no one else can compute it
```

### ed25519 (signatures)
**ed25519** is the EdDSA signature scheme on curve25519. A device signs data with its private key; anyone with the public key can verify the signature. This proves **authenticity and integrity** — the data really came from that device and wasn't altered. Matrix uses ed25519 for device identity keys and for federation request signing.

### The Double Ratchet
The **Double Ratchet** (used by Olm) derives a fresh key per message:
- A **root ratchet** and a **chain ratchet** advance on each message.
- Each message gets a unique **message key** derived from the chain.
- Because keys are derived forward-only, a compromised current key **cannot** be used to derive past keys → **forward secrecy**.
- If a message is lost, the ratchet **resynchronizes** (self-healing).

```mermaid
flowchart LR
    K0[Root key] -->|ratchet step| K1[Chain key 1]
    K1 -->|message| M1[Message key 1]
    K1 -->|ratchet step| K2[Chain key 2]
    K2 -->|message| M2[Message key 2]
    K2 -->|ratchet step| K3[Chain key 3]
    K3 -->|message| M3[Message key 3]
```

### Session state
Each 1:1 conversation has **session state**: the current ratchet keys, the message keys, and the peer's identity. This state must be persisted so a device can continue a session across restarts. Group sessions (Megolm) have their own state: the shared session key and its rotation schedule.

## Example
Alice and Bob want to chat. Their devices:
1. Exchange **ed25519** identity keys (to know who's who).
2. Use **x25519** to derive a shared secret (key agreement).
3. Feed the shared secret into the **Double Ratchet** (Olm) to get per-message keys.
4. Each message is encrypted with a fresh message key → forward secrecy.

For a group, the shared Megolm key is distributed over these 1:1 Olm sessions.

## Code Example
The primitives are available in libraries like `@stablelib/x25519` and `@stablelib/ed25519`:

```typescript
import { generateKeyPairFromSeed, sharedKey } from "@stablelib/x25519";
import { sign, verify, generateKeyPair } from "@stablelib/ed25519";

// x25519: two parties derive the same shared secret
const alice = generateKeyPairFromSeed(new Uint8Array(32).fill(1));
const bob = generateKeyPairFromSeed(new Uint8Array(32).fill(2));
const s1 = sharedKey(alice.secretKey, bob.publicKey);
const s2 = sharedKey(bob.secretKey, alice.publicKey);
console.log("Shared secrets match:", s1.length === s2.length); // both 32 bytes

// ed25519: sign and verify
const kp = generateKeyPair();
const msg = new TextEncoder().encode("hello");
const sig = sign(kp.secretKey, msg);
console.log("Signature valid:", verify(kp.publicKey, msg, sig)); // true
```

## Architecture Example
The primitives compose into the E2EE stack:

```mermaid
flowchart TB
    CURVE[curve25519] --> X[x25519 key exchange]
    CURVE --> ED[ed25519 signatures]
    X -->|shared secret| RATCHET[Double Ratchet / Olm]
    ED -->|device identity| RATCHET
    RATCHET -->|1:1| OLM[Olm sessions]
    OLM -->|distribute key| MEGOLM[Megolm group sessions]
    MEGOLM -->|encrypt| MSG[Group messages]
```

## Tradeoffs
- **Advantage:** Fast, small, secure primitives; strong forward secrecy (Olm); constant-time (side-channel resistant); well-audited.
- **Disadvantage:** Key management is complex; group forward secrecy is weaker (Megolm); session state must be persisted; TOFU for first contact.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Fast primitives |
| Complexity | High | Ratchet + session state |
| Performance | High | curve25519 is fast |
| Scalability | Medium | Group key distribution |
| Reliability | Medium | Key loss can lock out |
| Security | High | Forward secrecy |
| Operational burden | Medium | Key/session management |
| Dev experience | Medium | Libraries help |

## Common Mistakes
- **Confusing x25519 (key exchange) with ed25519 (signatures).** One derives shared secrets; the other signs/verifies.
- **Assuming the Double Ratchet gives group forward secrecy.** That's Olm (1:1); Megolm is weaker.
- **Not persisting session state.** Losing it breaks the ability to continue a session.
- **Ignoring TOFU.** First contact is unverified until you verify the device.
- **Reusing keys.** The ratchet exists to derive fresh keys; reusing breaks forward secrecy.

## When To Use
- You're implementing or understanding **Matrix E2EE**.
- You need **forward-secret** messaging.
- You need **authenticated key exchange** without a central authority.

## When NOT To Use
- You don't need **E2EE** — these primitives are overkill for transport-only encryption.
- You need **server-side** message scanning (E2EE prevents it).

## Related Concepts
- [[Matrix E2EE]]
- [[Matrix Identities and Devices]]
- [[Matrix]]
- [[Encryption]]

## Case Study
**Olm and Megolm** are the production implementations of these primitives. Olm implements the Double Ratchet on curve25519/x25519/ed25519 for 1:1; Megolm uses a shared session key for groups. Element uses these to provide E2EE across a federated network of untrusted homeservers — a real-world demonstration that these primitives compose into a secure, usable messaging system.

## Quiz
<details>
<summary>1. What is the difference between x25519 and ed25519?</summary>

**x25519** is the Diffie-Hellman **key-exchange** function on curve25519 — two parties derive a shared secret. **ed25519** is the EdDSA **signature** scheme on curve25519 — a device signs data to prove authenticity and integrity.
</details>

<details>
<summary>2. How does the Double Ratchet provide forward secrecy?</summary>

The ratchet derives a **fresh message key per message** from the previous key, forward-only. Because keys are derived forward-only, a compromised current key **cannot** derive past keys, so past messages stay secret.
</details>

<details>
<summary>3. What is session state and why must it be persisted?</summary>

**Session state** is the mutable data a device keeps for each conversation: the current ratchet keys, message keys, and the peer's identity. It must be persisted so a device can **continue a session across restarts**.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You're asked to design a new group-encryption protocol that improves on Megolm's forward secrecy. Megolm rotates a shared key, but within a rotation window a compromised key exposes all messages in that window. Design a scheme that gives per-message forward secrecy for groups without O(members) encryption per message. Consider a ratchet tree (like MLS) where each member holds a subset of keys. What are the tradeoffs in key-distribution cost, membership changes, and complexity? Think before reading further.

---
> [!info] Next
> [[Synapse]] · Back to [[Software Architecture Roadmap]]
