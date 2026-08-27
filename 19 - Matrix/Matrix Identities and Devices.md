---
title: "Matrix Identities and Devices"
type: concept
stage: "16 - Matrix"
difficulty: advanced
status: learning
prerequisites:
  - "[[Matrix Client-Server API]]"
  - "[[Matrix E2EE]]"
  - "[[Encryption]]"
related:
  - "[[Matrix E2EE]]"
  - "[[Matrix Client-Server API]]"
  - "[[Matrix Sync]]"
  - "[[Matrix]]"
  - "[[Encryption]]"
tags:
  - concept
  - matrix
  - identity
  - devices
  - security
---

# Matrix Identities and Devices

> [!abstract] One-line summary
> In Matrix, a **user identity** is a global ID (`@user:server`), but the unit of trust and encryption is the **device** — each device has its own key pair, and **cross-signing** lets a user's trusted devices vouch for new ones, so that end-to-end encryption can bind messages to a specific device and survive **device theft** or loss.

## Definition
Matrix separates **identity** from **device**:

- **User ID** — a global, permanent identifier: `@alice:example.org`. It identifies the account, not a specific device.
- **Device ID** — identifies a specific client/device of that user (e.g., `ABCDEFGH`). Each device has its own **ed25519 identity key** and **curve25519 encryption key**.
- **Access token** — a secret the client uses to authenticate to the homeserver; it is bound to a specific device.
- **Identity server** — an optional service that maps Matrix IDs to other identifiers (email, phone) for discovery and verification.
- **Cross-signing** — a mechanism where a user's trusted devices sign each other's keys, so a new device can be verified as belonging to the same user.

## Why It Exists
End-to-end encryption (see [[Matrix E2EE]]) requires that a message be encrypted to a *specific* recipient's *specific* device key. But users have many devices, and devices can be lost, stolen, or replaced. The design must answer:

- **Which device am I talking to?** Encryption is per-device, so we need device identities.
- **How do I trust a new device?** If Alice gets a new phone, how does Bob know it's really Alice's? This is the **TOFU (trust on first use)** problem.
- **What if a device is stolen?** The user must be able to revoke trust in a stolen device.

**Cross-signing** solves the trust problem: Alice's existing trusted devices sign her new device's key, and Bob can verify the chain. This is why device identity and cross-signing exist — to make E2EE usable and secure across multiple devices, and to recover from device theft.

## Mental Model
**Your user ID is your name; your devices are your keys.** You (the user) are `@alice:example.org`. Each of your devices — phone, laptop, desktop — is a separate keyring with its own keys. When you get a new phone, you prove it's really you by having your old devices "sign" the new phone's key (cross-signing). If a device is stolen, you revoke it — like changing the locks on one door without changing your name. Bob encrypts messages to the *specific device* he's verified, not to "Alice" in the abstract.

## How It Works

### User IDs and device IDs
- `@alice:example.org` — the user's global identity.
- Each login creates a **device** with a unique device ID and its own key pair.
- The **access token** is bound to that device; logging in on a new device creates a new device and a new token.

### Device keys
Each device has:
- An **ed25519 identity key** (signs things, proves identity).
- A **curve25519 encryption key** (used for E2EE key exchange).

These are published in the user's **device keys** so other users can encrypt to them.

### Identity servers
An **identity server** (separate from the homeserver) maps Matrix IDs to email/phone numbers, enabling discovery ("find my contacts") and verification. It is optional and does not see message content.

### Cross-signing
**Cross-signing** lets a user's trusted devices sign each other's keys:
1. The user has a **master key** (the root of trust).
2. The master key signs the user's **self-signing key** and **user-signing key**.
3. The self-signing key signs each of the user's device keys.
4. When Alice gets a new device, her existing trusted devices (via the master key) sign the new device's key.

Bob can then verify: "this new device's key is signed by Alice's master key, which I already trust" — so he knows it's really Alice's device. This is why cross-signing exists: **to establish trust in new devices without a central authority, and to recover from device theft.**

```mermaid
flowchart TB
    MK[Master key<br/>(root of trust)] --> SSK[Self-signing key]
    MK --> USK[User-signing key]
    SSK --> D1[Device key: phone]
    SSK --> D2[Device key: laptop]
    SSK --> D3[Device key: new phone<br/>(verified via cross-signing)]
    USK --> OTHER[Other users' master keys]
```

## Example
Alice has a phone and a laptop, both trusted. She buys a new phone. On first login, the new phone generates a device key. Alice's existing devices (via her master key) **cross-sign** the new phone's key. Bob, who already trusts Alice's master key, sees the new device is signed by it and accepts it as genuinely Alice's. Later, Alice's old phone is stolen. She **revokes** that device; Bob's client stops trusting it and won't encrypt to it.

## Code Example
In `matrix-js-sdk`, you can inspect and manage devices and cross-signing:

```typescript
import { createClient } from "matrix-js-sdk";

const client = createClient({ baseUrl, userId, accessToken });

// List the user's devices
const devices = await client.getDevices();
console.log("Devices:", devices.map((d) => d.device_id));

// Check cross-signing status
const crossSigning = client.getCrossSigningId();
console.log("Master key ID:", crossSigning);

// Verify a session (in a real client this is a user-facing flow)
// client.checkDeviceVerification(userId, deviceId);
```

The SDK exposes device management and cross-signing so a client can show "is this device verified?" to the user.

## Architecture Example
Identity and device trust form the foundation for E2EE. The homeserver authenticates the *user* (access token); cross-signing authenticates *devices* to other users; E2EE encrypts to verified device keys.

```mermaid
flowchart LR
    U[User: @alice:example.org] -->|access token| HS[Homeserver]
    U -->|device keys| D1[Device: phone]
    U -->|device keys| D2[Device: laptop]
    D1 <-->|cross-sign| D2
    D1 -->|encrypt to device key| B[Bob's device]
    IS[Identity server] -.maps email/phone to Matrix ID.-> U
```

## Tradeoffs
- **Advantage:** Per-device encryption; cross-signing enables trust without a central authority; device theft can be handled by revocation; multi-device support.
- **Disadvantage:** Key management is complex; TOFU means first contact is unverified; losing all trusted devices (and the master key) can lock you out; identity servers add a component.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low-Medium | Key management |
| Complexity | Medium-High | Cross-signing, device trust |
| Performance | Low | No runtime cost |
| Scalability | High | Per-device, distributed |
| Reliability | Medium | Key loss can lock out |
| Security | High | Per-device E2EE |
| Operational burden | Medium | Key backup/management |
| Dev experience | Medium | SDKs help but complex |

## Common Mistakes
- **Confusing user ID with device.** Encryption is per-device, not per-user.
- **Ignoring TOFU.** The first time you see a device, you don't know it's genuine until verified.
- **Not handling device loss.** Without cross-signing/backup, losing a device can mean losing access to encrypted history.
- **Forgetting to revoke stolen devices.** A revoked device must no longer be trusted.
- **Assuming the identity server sees content.** It only maps identifiers; it doesn't see messages.

## When To Use
- You need **per-device end-to-end encryption**.
- You need **multi-device** support with trust.
- You need to **recover from device theft or loss**.

## When NOT To Use
- You don't need **E2EE** — then device identity is less critical.
- You have a **single device** per user — device trust is simpler.

## Related Concepts
- [[Matrix E2EE]]
- [[Matrix Client-Server API]]
- [[Matrix Sync]]
- [[Matrix]]
- [[Encryption]]

## Case Study
**Element's device verification** is the canonical example. When two users first chat, Element shows a "verify session" prompt; users compare emoji or scan a QR code to establish trust. Once trusted, cross-signing lets new devices be verified automatically. If a user loses a device, they can revoke it and use a **recovery key** (backed-up master key) to restore access — demonstrating the full identity/device/cross-signing lifecycle.

## Quiz
<details>
<summary>1. What is the difference between a user ID and a device ID?</summary>

A **user ID** (`@alice:example.org`) is the user's global, permanent identity. A **device ID** identifies a specific client/device of that user, and each device has its own key pair. Encryption is **per-device**, not per-user.
</details>

<details>
<summary>2. Why does cross-signing exist?</summary>

**Cross-signing** lets a user's trusted devices sign each other's keys, so a new device can be verified as genuinely belonging to the user — without a central authority. It solves the **TOFU** problem and enables **recovery from device theft or loss**.
</details>

<details>
<summary>3. What is the role of an identity server?</summary>

An **identity server** maps Matrix IDs to other identifiers (email, phone) for discovery and verification. It is optional and does **not** see message content.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> A user has 4 devices, all cross-signed. Their laptop is stolen. Design the recovery and security response: how do you revoke the stolen device so other users stop encrypting to it, how do you ensure the thief can't read past messages, and how do you handle the case where the user also lost their recovery key (master key backup)? What is the tradeoff between security (revoking everything) and usability (keeping access)? Think before reading further.

---
> [!info] Next
> [[Matrix E2EE]] · Back to [[Software Architecture Roadmap]]
