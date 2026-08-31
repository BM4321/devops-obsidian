---
title: "Secrets Management"
type: concept
stage: "10 - Security"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Security Fundamentals]]"
  - "[[DevOps]]"
related:
  - "[[Encryption]]"
  - "[[Security Fundamentals]]"
  - "[[Password Hashing]]"
  - "[[Security]]"
tags:
  - concept
  - security
  - secrets
  - devops
---

# Secrets Management

> [!abstract] One-line summary
> Secrets (API keys, DB passwords, signing keys, tokens) must never live in code or repos — they belong in environment variables and, at scale, a dedicated **secret manager** with rotation, least privilege, and audit logging.

## Definition

**Secrets management** is the practice of controlling where secrets live, who/what can read them, how they're injected into running applications, how they're **rotated** (changed on a schedule or on breach), and how their access is **audited**. A **secret** is any piece of sensitive data whose disclosure grants unauthorized access: database passwords, API keys, OAuth client secrets, JWT signing keys, TLS private keys, encryption keys, service-account credentials.

Two core mechanisms:

- **Environment variables** — the minimal baseline: secrets passed to the process via the environment at deploy time, never committed to the repo.
- **Secret managers / vaults** — dedicated systems (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager, cloud KMS, SOPS) that store secrets encrypted at rest, serve them over authenticated APIs, support rotation, and log every access.

## Why It Exists

The classic catastrophe: a developer commits `.env` or a `config.json` with real credentials to a public (or even private) repo. The secret is then:
- readable by anyone with repo access,
- present in **git history forever** (even after "deleting" the file),
- copied to laptops, CI logs, and Docker images,
- **never rotated** because nobody tracks where it went.

Once a secret is committed and shared, it is **compromised** — you cannot un-leak it, you can only rotate it and hope. The pain before secrets management: leaked API keys billed thousands of dollars, exposed DB passwords let attackers dump databases, and nobody could answer "where is this key, and who has seen it?"

Secrets management makes secrets **injectable, revocable, rotatable, and auditable** — so a leak is a non-event (rotate it) instead of a catastrophe.

## Mental Model

A secret is like the **key to your house**. You would never post a copy of the key in the lobby (committed to a repo), or give the same key to every employee and every contractor forever (no rotation, no least privilege). Instead: you keep keys in a **key cabinet** (vault) that is itself locked, issue keys only to people who need them (least privilege), log who checked a key out and when (audit), and change the locks on a schedule or when a key goes missing (rotation). The app *borrows* the key at startup from the cabinet, not from a sticky note taped to the server.

## How It Works

```mermaid
sequenceDiagram
    participant CI as CI/CD
    participant SM as Secret Manager (Vault)
    participant App as Application
    participant Log as Audit Log
    App->>SM: 1. Authenticate (e.g., workload identity)
    SM->>Log: 2. log access: who, what secret, when
    SM-->>App: 3. secret value over TLS (inject to env / mount)
    App->>SM: 4. on rotation: fetch new value
    CI->>SM: 5. provision/rotate secret (admin)
```

### Principles

- **Never commit secrets.** `.env` in `.gitignore`; scan CI for accidental secrets (`git-secrets`, trufflehog).
- **Inject at deploy/runtime**, not at build into an image that gets shared.
- **Least privilege** — each service reads only the secrets it needs (a service that reads messages doesn't need the DB superuser).
- **Rotation** — change secrets on a schedule and immediately on any suspected leak. Rotation should be scripted, not manual.
- **Encryption at rest** — the secret manager stores values encrypted.
- **Audit** — every read of a secret is logged so you can answer "who accessed the DB password and when?"
- **Separation of duties** — the admin who rotates keys is not the same as the app that uses them, ideally.

## Code Example

Reading a secret from the environment (never hardcoding):

```python
import os

# NEVER: hardcoded = "password123" in source.
DATABASE_URL = os.environ["DATABASE_URL"]      # injected by the platform / secret manager
JWT_SIGNING_KEY = os.environ["JWT_SIGNING_KEY"]
```

And fetching from a secret manager at startup with rotation support (conceptual):

```typescript
// vault.js — fetch and cache, re-fetch on rotation
import vault from "node-vault";

const client = vault({ endpoint: process.env.VAULT_ADDR, token: process.env.VAULT_TOKEN });

async function getDbPassword(): Promise<string> {
  // Least privilege: this role can read only this path.
  const { data } = await client.read("secret/data/app/db");
  return data.data.password;
}
```

## Architecture Example

```mermaid
flowchart LR
    subgraph Platform
        SM[Secret Manager<br/>encrypted at rest]
    end
    API[API service] --> SM
    Worker[Worker service] --> SM
    DB[(Database)]
    API -->|reads DB secret (least-priv role)| SM
    Worker -->|reads only worker keys| SM
    CI[CI/CD] -->|provision / rotate| SM
    SM -->|audit all reads| LOG[(Audit log)]
```

Each service reads only its own secrets; rotation happens centrally; every read is audited.

## Tradeoffs

- **Advantage:** secrets are revocable, rotatable, audited, least-privileged; a leaked secret is rotated, not catastrophic; removes secrets from git history and images.
- **Disadvantage:** operational overhead (a new system to run), a dependency (vault outage can block deploys — mitigate with caching), and some latency/complexity at startup.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low-Medium | Managed services cheap; self-hosted Vault needs ops. |
| Complexity | Medium | Auth, paths/policies, rotation scripts. |
| Performance | Low impact | Fetch at startup; cache values. |
| Scalability | High | Scales fine; mostly a fetch-on-boot pattern. |
| Reliability | Medium | Vault is a dependency; cache + retry mitigates. |
| Security | High | Central, encrypted, audited. |
| Operational burden | Medium | Rotation, policies, key management. |
| Dev experience | Medium | Env vars trivial; vault adds ceremony. |

## Common Mistakes

- **Committing `.env`/secrets to the repo**, then thinking deleting the file fixes it — it's in git history; **you must rotate**.
- Using the **same secret for everything** (one DB password everywhere) — least privilege violation.
- **Never rotating** — even "private" secrets expire in usefulness; rotate on schedule and on any leak.
- Hardcoding secrets in **code, Docker images, CI config, or logs**.
- **Wide-open secret access** — every service/developer can read every secret.
- Storing secrets in **plaintext config files** on the server or in object storage.
- Treating secrets as **build-time** (baked into images) instead of **runtime** (injected at deploy).
- No **audit log** — you can't respond to an incident you can't see.

## When To Use

- For **any secret**: DB passwords, API keys, signing keys, TLS private keys, OAuth client secrets.
- At minimum with **env vars** from the start; adopt a **secret manager** when you have multiple services, shared infrastructure, rotation needs, or compliance requirements.
- Whenever a secret might be shared across many deploy targets or needs central rotation.

## When NOT To Use

- A full secret-manager vault is overkill for a **single local prototype** — env vars suffice, but still never commit real secrets.
- Don't use a slow KDF-style hash or vault for things that are *public* by design (public keys are not secrets).
- Don't put low-entropy human passwords (which are hashed via [[Password Hashing]], not stored as secrets) into a secret manager — different concern.

## Related Concepts

- [[Encryption]]
- [[Password Hashing]]
- [[Security Fundamentals]]
- [[DevOps]]
- [[Security]]

## Case Study

**The 2019 Capital One breach.** A misconfigured **web application firewall (WAF)** role had over-broad permissions that let an external attacker assume a role and read an S3 bucket of stored data. This is a *least-privilege and secrets-management* failure in the cloud identity sense: a single service account had far more permission than it needed, with no rotation and no least privilege, so one misconfiguration exposed terabytes. The lesson generalizes to secrets: **grant the minimum, rotate, and audit**. Had the WAF role been least-privileged and its credentials rotatable/audited, the blast radius would have been tiny.

## Explain It Yourself
> Without looking at the note, explain: "What is a secret, and why must secrets never be committed to the repository?" Then explain the difference between environment variables, a secrets manager, and encryption at rest.

## Common Wrong Mental Models
- **Wrong:** "Committing a secret is fine if I remove it later."
  **Correct:** Once committed, the secret is in **history and all clones** — removing it later doesn't un-leak it. You must rotate/revoke it. See [[Git/Recovery/Reset, Restore, Revert]] and [[Git/Collaboration/Push]].
- **Wrong:** "Environment variables are a secure way to store secrets."
  **Correct:** Env vars are better than hardcoding, but they're visible to anyone with process access and can leak into logs. For production, use a **secrets manager** with access control and rotation.
- **Wrong:** "Encryption at rest is enough."
  **Correct:** Encryption protects data at rest, but the *key* is itself a secret that must be managed. Secrets management is about controlling access and rotation, not just encryption.
- **Wrong:** "Secrets management is only about passwords."
  **Correct:** It covers API keys, DB credentials, tokens, private keys, and any sensitive value — anything that grants access.

## Scenarios

### Scenario 1: "A secret was committed to the repo"
**Situation:** An API key is in a commit.

**Reasoning:** It's in history and all clones; removing it doesn't un-leak it.

**What you'd do:** **Rotate/revoke** the secret immediately. If it's pushed, revert + rotate; optionally scrub history with filter-repo (with coordination).

### Scenario 2: "Secrets are hardcoded in the app"
**Situation:** DB credentials in source code.

**Reasoning:** Anyone with repo access has the credentials.

**What you'd do:** Move secrets to environment variables or a secrets manager; never hardcode.

### Scenario 3: "I need to rotate a secret"
**Situation:** A credential must be rotated.

**Reasoning:** Rotation requires a secrets manager or a coordinated process.

**What you'd do:** Use a secrets manager with rotation; ensure the app reads secrets at runtime, not baked into the image.

## Progressive Exercises
1. **Beginner:** Identify all secrets in a sample app and move them to env vars.
2. **Intermediate:** Set up a secrets manager and have the app read secrets at runtime.
3. **Advanced:** Simulate a committed-secret incident and execute the rotation + (optionally) history scrub.
4. **Engineering:** Design the secrets management strategy for a chat app: what's a secret, where it lives, access control, and rotation.

## Reasoning Quiz
<details>
<summary>1. Why is committing a secret dangerous even if you remove it later?</summary>
It's in history and all clones. Removing it later doesn't un-leak it — you must rotate/revoke the secret.
</details>

<details>
<summary>2. Why aren't environment variables a complete secrets solution?</summary>
They're better than hardcoding, but visible to anyone with process access and can leak into logs. Production needs a secrets manager with access control and rotation.
</details>

<details>
<summary>3. Why is encryption at rest not enough for secrets?</summary>
The encryption key is itself a secret that must be managed. Secrets management is about controlling access and rotation, not just encryption.
</details>

<details>
<summary>4. What counts as a secret?</summary>
API keys, DB credentials, tokens, private keys, and any sensitive value that grants access — not just passwords.
</details>

## Quiz

<details>
<summary>1. What counts as a secret, and why is committing one to a repo catastrophic even after you "delete" it?</summary>

API keys, DB passwords, signing keys, TLS private keys, tokens. Deleting the file doesn't help because it remains in **git history** — it's irreversibly leaked; the only correct response is **rotation**.
</details>

<details>
<summary>2. What is the difference between env vars and a secret manager?</summary>

Env vars are the minimal baseline — secrets passed to the process at deploy time, not committed. A secret manager additionally provides encrypted-at-rest storage, central injection, rotation, least-privilege policies, and audit logging.
</details>

<details>
<summary>3. What does least privilege mean for secrets, and give an example?</summary>

Each service reads only the secrets it needs. Example: a message-reader service can read the read-only DB credential and nothing else — it cannot read the admin or payment-service secrets.
</details>

<details>
<summary>4. Why is rotation important, and when should you rotate?</summary>

So a leaked or aging secret loses its value. Rotate on a schedule and immediately on any suspected leak or personnel change. Manual rotation is error-prone; script it.
</details>

<details>
<summary>5. What is "separation of duties" in secret management?</summary>

The person/role that administers and rotates secrets is distinct from the applications that consume them, so a compromise of one does not grant both creation and use of credentials.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> A contractor who left the company last week had commit access to your private repo and, before leaving, cloned the entire `.env` with production database credentials and the JWT signing key. You cannot be sure what they did with it. Design the immediate and longer-term response: what do you rotate first, in what order, and what is the blast radius of each if you wait? What permanent guardrails prevent this class of incident (secret in repo, long-lived static credential, departing-contractor access) from recurring?
>
> <details><summary>Reference approach</summary>
> Immediate: **rotate the JWT signing key first** (it forges auth — highest, most immediate risk; coordinate to avoid mass logout by issuing new tokens), then the **database credentials**, then any **API keys** the contractor could have read. Order by blast radius × time-to-exploit. Remove the contractor's access everywhere immediately (SSO/IdP, repo, secrets, cloud IAM). Longer-term guardrails: (1) **scan git history/CI** for committed secrets and force rotation of any found; (2) move secrets to a **secret manager** with least-privilege policies so no single cloneable `.env` exists; (3) replace long-lived static credentials with **short-lived, automatically-rotated** credentials and **workload identity**; (4) enforce **repo access reviews** and least-privilege on departure; (5) enable **audit logging** so the contractor's reads are known. The root fixes are structural: don't centralize secrets in a clonable file, and make credentials short-lived and revocable.
> </details>

---
> [!info] Next
> [[Encryption]] · Back to [[Software Architecture Roadmap]]
