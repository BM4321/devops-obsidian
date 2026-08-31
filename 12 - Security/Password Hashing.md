---
title: "Password Hashing"
type: concept
stage: "10 - Security"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[Encryption]]"
related:
  - "[[Encryption]]"
  - "[[Security Fundamentals]]"
  - "[[Secrets Management]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - passwords
  - hashing
---

# Password Hashing

> [!abstract] One-line summary
> Never store plaintext passwords: store only a **salted, slow** hash using a memory-hard KDF like **Argon2id** (or bcrypt), so that even if the database leaks, the passwords are computationally infeasible to recover.

## Definition

Password **hashing** is storing a one-way, computationally expensive transformation of a password so that the original cannot be recovered from the stored value. The essential properties:

- **One-way** — you cannot invert the hash to get the password.
- **Deterministic** — the same input (password + salt) yields the same output, so verification works by re-hashing the attempt and comparing.
- **Slow / memory-hard** — deliberately expensive to compute, so brute-forcing and offline dictionary/GPU attacks are expensive.
- **Salted** — a unique random value per user is mixed into the hash so identical passwords produce different hashes and precomputed rainbow tables are useless.

## Why It Exists

Data breaches happen; databases leak. If passwords are stored as plaintext, a single breach exposes every user's password **in the clear** — and since people reuse passwords, that leaks their accounts on *other* sites too. The pain before proper hashing: catastrophic credential dumps (Adobe, LinkedIn, etc.) where millions of recoverable passwords were reused to break into other services.

Even a **fast, unsalted hash** (MD5, SHA-256) is dangerous: GPUs can compute billions of hashes per second, so common passwords fall in minutes, and identical passwords share a hash (enabling pattern detection and rainbow tables). Slow, salted, memory-hard KDFs raise the cost of each guess by orders of magnitude, making even a leaked database practically unusable for most passwords.

## Mental Model

A hash is a **blender, not a safe**. A safe (encryption) has a key and can be *unlocked* to reveal the contents. A blender (hash) destroys the input irreversibly — you can never get the original back. To verify a password, you put the attempt through the *same* blender and check whether it produces the *same* purée (hash). "Slow and memory-hard" means the blender is deliberately **heavy and slow** so that an attacker trying billions of attempts per second gets bogged down; "salting" means each person's blender starts with a unique ingredient, so the same password never yields the same purée twice.

## How It Works

### Why encryption is NOT hashing for passwords

Encryption is **reversible** (given the key) — so if an attacker gets the key, they decrypt everything (the Adobe failure, see case study). Hashing is **irreversible** — even the server cannot recover the password. For password storage, you want a hash, not reversible encryption.

### The algorithm (Argon2id as the modern choice)

```mermaid
flowchart TD
    P[User chooses password: hunter2] --> S[Generate random salt]
    S --> KDF[Argon2id<br/>params: m=64MiB, t=3, p=4]
    P --> KDF
    KDF --> H[Store: $argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>]
```

- **Salt:** a random ~16-byte value, unique per user, stored alongside the hash. Prevents rainbow tables and identical-hash detection.
- **Parameters:** memory (m), iterations/time (t), parallelism (p). Argon2id is **memory-hard**, making it resistant to GPU/ASIC cracking (fast GPUs can't easily parallelize memory-heavy work).
- **Output format** encodes the parameters so verification uses the same settings that created the hash.
- **Verify:** re-run Argon2id with the stored salt+params on the attempted password and compare in **constant time** (avoids timing side channels).

### Work factor

The "cost" (iterations/memory) should be chosen so hashing takes ~100–300ms on the server's hardware. High enough to be expensive for attackers, low enough to not kill login latency under load.

## Code Example

Hashing and verifying with **bcrypt** (TypeScript):

```typescript
import bcrypt from "bcrypt";

const ROUNDS = 12; // work factor — tune for ~100-300ms on your hardware

async function createUser(email: string, password: string) {
  // bcrypt internally generates a random salt per call
  const hash = await bcrypt.hash(password, ROUNDS);
  await db.user.create({ data: { email, passwordHash: hash } });
}

async function verifyLogin(email: string, password: string): Promise<boolean> {
  const user = await db.user.findUnique({ where: { email } });
  if (!user) return false;
  // bcrypt.compare reads salt+params from the stored hash; constant-time compare
  return bcrypt.compare(password, user.passwordHash);
}
```

And **Argon2id** (Python, `argon2-cffi`):

```python
from argon2 import PasswordHasher

ph = PasswordHasher(time_cost=3, memory_cost=65536, parallelism=4)  # 64 MiB

# Hash — stores params + salt + hash in the returned string
hash_str = ph.hash("hunter2")

# Verify
try:
    ph.verify(hash_str, "attempted_password")
    ok = True
except Exception:
    ok = False
```

## Architecture Example

```mermaid
flowchart LR
    User -->|password over TLS| API
    API -->|Argon2id verify| DB[(users table<br/>password_hash)]
    API -->|log in OK| Session[Issue session / token]
```

Password never stored in plaintext anywhere. It crosses the wire only over TLS; the API computes the hash on the server side (never hash client-side only). Only the hash reaches the database.

## Tradeoffs

- **Advantage:** a database leak does not leak recoverable passwords; salted/slow hashing resists GPU, rainbow, and dictionary attacks; industry-standard and easy with libraries.
- **Disadvantage:** cost is a CPU/memory per login (work factor); no way to recover a forgotten password (by design — you reset, not recover); users must be migrated when you raise the work factor.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Just CPU time at login/registration. |
| Complexity | Low | Use a well-audited library, not your own crypto. |
| Performance | Medium | ~100-300ms per hash is deliberate. |
| Scalability | Medium | CPU cost scales with login rate; cache where safe. |
| Reliability | High | Deterministic verification. |
| Security | High | Correct KDF + salt is the standard. |
| Operational burden | Low | Pick params, raise on rehash/migration. |
| Dev experience | High | `hash()` and `verify()` calls. |

## Common Mistakes

- **Storing plaintext or reversible encryption** (Adobe's 3DES disaster) instead of a one-way hash.
- Using a **fast general-purpose hash** (MD5/SHA-256) — GPU-crackable in minutes.
- **No salt / shared salt** — enables rainbow tables and reveals identical passwords.
- **Client-side-only hashing** — the hash becomes the password (pass-the-hash); always hash server-side.
- **No work factor / too low** — cheap for attackers.
- **Reinventing the wheel** — writing your own hash scheme instead of using bcrypt/Argon2id/scrypt from a library.
- Comparing hashes with `==` (non-constant-time) — timing side channel; use the library's constant-time compare.
- **Limiting password length/character sets unnecessarily** — encourages weak, crackable passwords; prefer length-based policy and hash whatever comes in.

## When To Use

- For **every stored user password**, always, without exception.
- When you need to authenticate with a secret the user remembers (login/password).

## When NOT To Use

- **Never** store plaintext or a reversible encryption of passwords.
- If you can avoid storing passwords at all (e.g., delegate to an identity provider / [[OpenID Connect]]), that's even better — you reduce your breach surface. When you must own credentials, hash them.
- Don't use password hashing for **access tokens or secrets** — those are random high-entropy values and should be hashed with a *fast* hash or just stored securely (see [[Secrets Management]]); slow KDFs are for low-entropy human passwords.

## Related Concepts

- [[Encryption]]
- [[Secrets Management]]
- [[Security Fundamentals]]
- [[Security]]

## Case Study

**2016 LinkedIn breach.** ~117 million email/password pairs leaked. LinkedIn had stored passwords as **unsalted SHA-1** — a fast hash with no salt. Because it was fast, attackers cracked a large fraction offline on GPUs; because it was unsalted, identical passwords produced identical hashes, and precomputed lookup data made recovery trivial. Contrast the modern practice: Argon2id with per-user salt and a ~100-300ms cost. The same leaked *hash database* today would be dramatically harder to crack — most passwords would require an infeasible amount of GPU time per guess, and no rainbow table would apply because of the salt. This is precisely why password hashing is a "how" that matters as much as "whether."

## Explain It Yourself
> Without looking at the note, explain: "Why must passwords use a slow, salted hash (bcrypt/argon2) instead of a fast hash like SHA-256?" Then explain what a salt does and why per-user salt matters.

## Common Wrong Mental Models
- **Wrong:** "Any hash is fine for passwords."
  **Correct:** Fast hashes (SHA-256) let attackers brute-force millions of guesses/sec and are vulnerable to rainbow tables. Use a **slow, salted** KDF (bcrypt/argon2) so each guess is expensive and unique per user.
- **Wrong:** "A salt is a secret."
  **Correct:** A salt is **not secret** — it's a per-user random value stored with the hash. Its job is to make each user's hash unique, defeating rainbow tables and identical-password correlation. It doesn't need to be hidden.
- **Wrong:** "Encryption is a good way to store passwords."
  **Correct:** Encryption is reversible (with a key). If the key is stolen, plaintext is recovered. Hashing is one-way — the right choice for verification.
- **Wrong:** "Hashing choice is an implementation detail."
  **Correct:** It's a security boundary. A bad choice turns a DB leak into a mass account compromise.

## Scenarios

### Scenario 1: "A DB leak exposed all password hashes"
**Situation:** Passwords stored as unsalted SHA-256; attackers cracked most.

**Reasoning:** Fast, unsalted hashes are brute-forceable and rainbow-table vulnerable.

**What you'd do:** Migrate to bcrypt/argon2 with per-user salts, force password reset, add MFA, and login rate limiting.

### Scenario 2: "Two users with the same password have the same hash"
**Situation:** Identical hashes reveal identical passwords.

**Reasoning:** No per-user salt.

**What you'd do:** Add a unique random salt per user so identical passwords produce different hashes.

### Scenario 3: "I need to verify a login"
**Situation:** Check a submitted password.

**Reasoning:** You can't reverse the hash; you recompute it with the stored salt and compare.

**What you'd do:** Use the KDF's verify function (e.g., bcrypt.checkpw) with the stored salt/hash. Never compare plaintext.

## Progressive Exercises
1. **Beginner:** Hash a password with bcrypt and verify it.
2. **Intermediate:** Demonstrate why per-user salt matters (two users, same password, different hashes).
3. **Advanced:** Reproduce the unsalted-hash failure and migrate to salted slow hashing.
4. **Engineering:** Design the password storage for a chat app: bcrypt/argon2, per-user salt, and login rate limiting.

## Reasoning Quiz
<details>
<summary>1. Why is a slow, salted hash required instead of a fast hash like SHA-256?</summary>
Fast hashes let attackers brute-force millions of guesses/sec and are vulnerable to rainbow tables. A slow, salted hash makes each guess expensive and unique per user.
</details>

<details>
<summary>2. What does a salt do, and why is it not a secret?</summary>
It's a per-user random value stored with the hash, making each user's hash unique — defeating rainbow tables and identical-password correlation. It doesn't need to be hidden; its job is uniqueness, not secrecy.
</details>

<details>
<summary>3. Why is encryption wrong for passwords?</summary>
Encryption is reversible with a key — if the key is stolen, plaintext is recovered. Hashing is one-way, the correct choice for verification.
</details>

<details>
<summary>4. Why is hashing choice a security boundary?</summary>
A bad choice (fast, unsalted) turns a DB leak into a mass account compromise. A slow, salted hash makes the leak much less damaging.
</details>

## Quiz

<details>
<summary>1. Why must passwords be hashed and not encrypted for storage?</summary>

Encryption is reversible (given the key) — if the key leaks, everything decrypts. Hashing is one-way and irreversible, so even the server can't recover the plaintext; an attacker who obtains the hashes still cannot get the passwords.
</details>

<details>
<summary>2. What problem does salting solve, and what is a rainbow table?</summary>

Salting makes each user's hash unique even for identical passwords, defeating precomputed lookup tables (rainbow tables) and hiding which users share a password. A rainbow table is a precomputed map of many passwords to their (unsalted) hashes, letting an attacker reverse hashes instantly.
</details>

<details>
<summary>3. Why use a deliberately slow/memory-hard KDF (Argon2id) instead of SHA-256?</summary>

SHA-256 is a fast hash optimized for speed, so GPUs/ASICs compute billions/sec and brute-force common passwords quickly. A memory-hard KDF like Argon2id costs ~100-300ms and lots of memory per attempt, making offline guessing orders of magnitude more expensive.
</details>

<details>
<summary>4. What is a "work factor" and how do you choose it?</summary>

It's the cost parameter (iterations and/or memory) controlling how hard hashing is. Choose it so a single hash takes ~100-300ms on your server hardware: expensive for attackers but acceptable login latency.
</details>

<details>
<summary>5. Why should you hash server-side, and what is pass-the-hash?</summary>

Hashing client-side makes the hash the effective credential — an attacker can replay the hash without knowing the password ("pass-the-hash"). Always hash server-side over TLS so the password (or its hash) is never the live credential an attacker can use directly.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> You inherit a legacy chat app storing passwords as **unsalted SHA-256**. You must migrate to Argon2id **without locking users out and without ever seeing their plaintext passwords**. Design the migration. How do you detect users who still have weak hashes on login, upgrade them invisibly, and eventually phase out the old hashes? Consider the work factor you'd choose and how you'd handle the login path during migration.
>
> <details><summary>Reference approach</summary>
> **Lazy/rolling upgrade on login.** Keep both columns (`legacy_hash`, `argon2_hash`). At login: (1) if the user has an Argon2 hash, verify it normally. (2) If only the legacy hash exists, verify against SHA-256, and on **successful verification** immediately re-hash the *plaintext the user just supplied* with Argon2id and store it, clearing the legacy hash — the user never notices, and you never stored plaintext (the plaintext existed only in memory during the request). For users who never log in again, they remain on the legacy hash — that's acceptable residual risk; you can also run an **active migration** only if you have a way to obtain passwords (you don't, so you don't). Choose Argon2id with ~64MiB memory, t=3, p=4 (~100-300ms). Add monitoring: track the fraction of logins still hitting legacy hashes to measure migration completion. Never store plaintext in a migration table.
> </details>

---
> [!info] Next
> [[Secrets Management]] · Back to [[Software Architecture Roadmap]]
