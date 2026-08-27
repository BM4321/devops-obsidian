---
title: "Encryption"
type: concept
stage: "10 - Security"
difficulty: advanced
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[TLS]]"
related:
  - "[[Security Fundamentals]]"
  - "[[TLS]]"
  - "[[Password Hashing]]"
  - "[[Secrets Management]]"
  - "[[Matrix E2EE]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - encryption
  - cryptography
---

# Encryption

> [!abstract] One-line summary
> Encryption is reversible scrambling of data using keys to provide confidentiality — **symmetric** (one shared key, e.g., AES, fast) or **asymmetric** (public/private key pair, e.g., RSA/ECC) — applied to data **in transit** (TLS) and **at rest** (disks, databases), with careful key management and, for messaging, **end-to-end encryption (E2EE)**.

## Definition

Encryption converts **plaintext** into **ciphertext** using an algorithm and a **key**, such that only holders of the right key can reverse it (decrypt). It provides **confidentiality** (and, combined with signing/MACs, integrity). Two fundamental categories:

- **Symmetric** — the **same key** encrypts and decrypts. Fast, used for bulk data. Example: **AES**.
- **Asymmetric** — a **key pair** (public + private). What the public key encrypts, only the private key decrypts (and vice versa). Slower; used for key exchange, signatures, and small data. Examples: **RSA**, **ECC** (elliptic-curve crypto, used in modern TLS).

The distinction **confidentiality vs integrity**: encryption hides content; **authentication** (MACs/signatures) proves it wasn't tampered with. Modern ciphers (AES-GCM) do both together (authenticated encryption).

## Why It Exists

Without encryption, anything that travels over a network or sits on a disk can be read by whoever can intercept or access it: Wi-Fi sniffers, compromised routers, a rogue cloud admin, a lost laptop. The pain before encryption: passwords and messages transmitted in plaintext were trivially captured; a stolen hard drive exposed every file; no way to guarantee a message was only readable by its intended recipient.

Encryption makes data confidential against adversaries who can see the channel or the storage medium — provided the **keys stay secret and are managed well**. The hard part is almost never the math; it's **key management** (where keys live, who has them, rotation).

## Mental Model

Encryption is a **lockbox with a key**. Symmetric crypto is a lockbox where the **same key** locks and unlocks it — fast and simple, but you must securely share that one key with the recipient. Asymmetric crypto is a lockbox with **two keys**: a public key that anyone can use to *lock* (encrypt) a box that only the matching *private* key can unlock — no need to share the unlocking key. **TLS** uses the public/private pair to securely agree on a shared symmetric session key, then uses fast symmetric encryption for the actual data. **E2EE** ensures the *intermediate servers* never hold the key that unlocks the message — only the endpoints do.

## How It Works

### Symmetric (AES)

```mermaid
flowchart LR
    P[Plaintext] --> E[Encrypt with shared key]
    E --> C[Ciphertext]
    C --> D[Decrypt with same key]
    D --> P2[Plaintext]
```

- **AES** (Advanced Encryption Standard) is the workhorse symmetric cipher, typically AES-256. Modern usage is **authenticated**: AES-GCM produces a tag proving integrity too.
- The **shared key** must be distributed securely (that's where asymmetric/TLS comes in).

### Asymmetric (RSA / ECC)

```mermaid
flowchart LR
    Bob[Bob public key] --> E[Encrypt message]
    E --> C[Ciphertext]
    C --> D[Decrypt with Bob private key]
    D --> P[Plaintext]
```

- RSA and ECC use public/private key pairs. ECC gives equivalent security with much smaller keys (faster).
- Also used for **signatures** (private key signs, public key verifies) and **key exchange**.

### TLS — combining both

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (cipher suites)
    S-->>C: ServerHello + certificate (public key)
    C->>C: verify cert (trust chain)
    C->>S: key exchange → agree on shared session key (asymmetric)
    C->>C: derive symmetric session key
    S->>S: derive same symmetric session key
    Note over C,S: Now all data encrypted with fast symmetric AES session key
```

### At-rest vs in-transit

- **In transit** — data moving between systems; protected by **TLS** (HTTPS) and mTLS.
- **At rest** — data on disk/object storage/database; protected by disk encryption, DB encryption, or field-level encryption with keys from a KMS.

### End-to-End Encryption (E2EE)

**E2EE** means only the communicating endpoints can read a message — **intermediate servers hold only ciphertext and never the keys**. It typically uses asymmetric key exchange + symmetric session keys (see [[Matrix E2EE]]). This is fundamental for a secure chat app.

## Code Example

Symmetric encryption with AES-GCM (Python):

```python
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = os.urandom(32)                    # AES-256 key — keep in a KMS, never in code
aesgcm = AESGCM(key)

nonce = os.urandom(12)                  # unique nonce per encryption
plaintext = b"hello from the chat app"

ciphertext = aesgcm.encrypt(nonce, plaintext, b"associated_data")  # authenticated: integrity too
# ciphertext includes the tag; a tampered ciphertext fails to decrypt (integrity protected)

decrypted = aesgcm.decrypt(nonce, ciphertext, b"associated_data")
assert decrypted == plaintext
```

## Architecture Example

```mermaid
flowchart LR
    Client -->|TLS: in-transit encryption| LB[Load Balancer]
    LB --> API[API]
    API -->|at-rest: DB encryption + TLS| DB[(Database<br/>encrypted at rest)]
    API -->|keys from KMS| KMS[Key Management Service]
    Client <-->|E2EE: server sees only ciphertext| SVC[Message relay]
```

- **In transit:** TLS everywhere (Client↔LB, LB↔API, API↔DB).
- **At rest:** DB/disk encrypted with keys from a KMS.
- **E2EE:** for direct messages, the relay stores only ciphertext; keys live only at the endpoints ([[Matrix E2EE]]).

## Tradeoffs

- **Advantage:** confidentiality and integrity against interception/access; enables secure auth, TLS, E2EE messaging.
- **Disadvantage:** key management is hard and the real risk; adds latency/CPU; at-rest encryption does not protect while data is *in use*; if you lose the keys, you lose the data.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low-Medium | TLS and cloud KMS are cheap; self-managed crypto costly. |
| Complexity | Medium-High | Key lifecycle is the hard part. |
| Performance | Medium | TLS and at-rest add overhead; AES-GCM is fast, asymmetric slower. |
| Scalability | High | Symmetric/TLS scale well; key management needs care. |
| Reliability | Medium | Losing keys = losing data; key rotation must be safe. |
| Security | High | The basis of confidentiality/integrity. |
| Operational burden | Medium-High | Key rotation, KMS, certs. |
| Dev experience | Medium | Libraries make it easy; misuse (rolling your own) is dangerous. |

## Common Mistakes

- **Rolling your own crypto** — always use audited libraries (OpenSSL, `cryptography`, libsodium).
- Using **ECB mode** (leaks patterns), **no authentication** (CBC without HMAC → tampering), or **hardcoded/derived-from-password keys**.
- Confusing **encryption with authentication** — encryption alone doesn't prevent tampering; use authenticated encryption (AES-GCM).
- **Storing keys next to the data they protect** — defeats at-rest encryption; use a KMS.
- Encrypting in transit but **not at rest** (or vice versa) — both matter.
- Assuming at-rest encryption protects **in-use** data or application-layer data that the app itself can read (that's where E2EE/field-level matters).
- Not **rotating keys** or not handling rotation safely.
- Putting **E2EE on a message relay that also holds the keys** — that's not E2EE.

## When To Use

- **In transit:** every network boundary — HTTPS/TLS always.
- **At rest:** databases, disks, object storage, backups — always.
- **Field/end-to-end:** when the server should not be able to read plaintext (messaging, sensitive docs) — **E2EE** ([[Matrix E2EE]]).
- Key management via a **KMS/secret manager** ([[Secrets Management]]).

## When NOT To Use

- Don't use encryption where a **one-way hash** is needed (e.g., passwords → [[Password Hashing]], not encryption).
- Don't encrypt for **integrity alone** — use MACs/signatures; encryption is for confidentiality.
- Don't apply E2EE/field-level encryption when you need the server to **search/index/process** the data in plaintext — that's a real tradeoff (searchable encryption is hard).
- Don't use slow asymmetric crypto for bulk data — use it for key exchange, symmetric for the payload.

## Related Concepts

- [[TLS]]
- [[Password Hashing]]
- [[Secrets Management]]
- [[Matrix E2EE]]
- [[Security Fundamentals]]
- [[Security]]

## Case Study

**Chat app E2EE (the through-line).** For a privacy-focused chat app, server-side encryption is insufficient: the server (or a subpoena, or a compromised operator) could read the DB. The app implements **E2EE**: each user has a long-lived key pair; Alice and Bob exchange public keys, perform a **key exchange** to derive a shared symmetric session key, and every message is encrypted with that session key before being relayed. The relay server stores **only ciphertext and metadata** — it cannot read message content. New devices verify keys out-of-band (key fingerprints) to prevent MITM. See [[Matrix E2EE]] for the full protocol. This is the difference between "data protected at rest from external attackers" and "data the operator literally cannot read."

## Quiz

<details>
<summary>1. What is the difference between symmetric and asymmetric encryption, and when is each used?</summary>

Symmetric uses one shared key for both encrypt/decrypt (AES) — fast, for bulk data. Asymmetric uses a public/private key pair (RSA/ECC) — for key exchange, signatures, and small data. TLS uses asymmetric to agree on a shared symmetric session key, then symmetric for the payload.
</details>

<details>
<summary>2. Why is authenticated encryption (AES-GCM) better than encryption alone?</summary>

Encryption provides confidentiality only; AES-GCM also produces an authentication tag so tampering is detected (integrity). Encryption alone can be modified without detection.
</details>

<details>
<summary>3. What is the difference between encryption in transit and at rest, and do you need both?</summary>

In transit = data moving (TLS); at rest = data on disk/DB. Both are needed — in-transit protects while moving, at-rest protects the stored copy and backups.
</details>

<details>
<summary>4. What makes E2EE different from ordinary server-side encryption, and why does it matter for a chat app?</summary>

E2EE ensures only the endpoints hold the decryption keys; the server stores only ciphertext. Ordinary server-side encryption lets the server decrypt. E2EE matters for chat because it guarantees the operator cannot read messages.
</details>

<details>
<summary>5. Why is key management the hardest part of encryption, and what goes wrong?</summary>

If keys leak, encryption is worthless; if keys are lost, data is unrecoverable. Common failures: storing keys next to the data, no rotation, weak/derived keys, no separation. Use a KMS/secret manager with rotation and least privilege.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> You must add E2EE to a chat app that currently stores messages server-side in plaintext and already has group chat. Users want to keep search and server-side anti-abuse scanning on message *metadata*, but message *content* must be unreadable to the server. Design the E2EE key model for 1:1 and group messages, decide what the server can still see (metadata, size, timestamps, participants), and address the hardest problems: **group key distribution**, **new-device key management**, and **recovery when a user loses their device keys**. What do you accept trade-off-wise?
>
> <details><summary>Reference approach</summary>
> Use a **double ratchet / session-based key exchange** per pair (like Signal/Matrix). For 1:1: each user has a long-lived identity key + signed prekeys; perform a DH key exchange to derive a shared symmetric session key that ratchets forward on every message. For groups: a **group session key** encrypted to each member's keys and shared via the server (server sees ciphertext but not the key); rekey when members join/leave. **New device**: publish a signed device key; existing sessions re-establish; optionally encrypt messages to all active device keys. **Recovery**: offer an encrypted **recovery/backup key** the user stores offline, used to decrypt a key backup the server stores (server never holds the plaintext recovery key). Trade-offs accepted: no server-side content search (search is limited to metadata or local client indexing), anti-abuse must operate on metadata/behavior not content, and metadata (sender, timestamp, participants, size) remains visible to the server — a real privacy leak to acknowledge and minimize.
> </details>

---
> [!info] Next
> [[OWASP Top Ten]] · Back to [[Software Architecture Roadmap]]
