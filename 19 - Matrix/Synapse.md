---
title: "Synapse"
type: concept
stage: "16 - Matrix"
difficulty: advanced
status: learning
prerequisites:
  - "[[Matrix]]"
  - "[[Matrix Architecture]]"
  - "[[Matrix Federation]]"
  - "[[Docker]]"
related:
  - "[[Matrix]]"
  - "[[Matrix Federation]]"
  - "[[Matrix SDKs]]"
  - "[[Matrix E2EE]]"
tags:
  - concept
  - matrix
  - synapse
  - homeserver
  - deployment
---

# Synapse

> [!abstract] One-line summary
> **Synapse** is the reference **Python homeserver** for Matrix: it stores rooms and events, authenticates users, serves the Client-Server API, and federates with other homeservers — the most mature way to run your own Matrix server, though it's heavier than lighter alternatives like Dendrite or Conduit.

## Definition
Synapse is the reference implementation of a Matrix **homeserver**, written in Python. It implements the full Matrix spec: it stores user accounts, rooms, and event DAGs; authenticates clients; serves the Client-Server API; and federates with other homeservers over the Server-Server API. It is the most widely deployed and feature-complete homeserver, and the one the Matrix Foundation runs for `matrix.org`.

## Why It Exists
To use Matrix, someone must run a homeserver. Synapse exists as the **reference implementation** — the canonical, spec-complete server that:
- **Defines the baseline** for what a homeserver should do.
- **Is battle-tested** in production (it runs `matrix.org`).
- **Supports the full feature set** (E2EE, federation, push, etc.).

It exists because Matrix is a protocol, not a product: you need a concrete server to run it. Synapse is that server, and it's the natural choice when you want a proven, spec-complete homeserver rather than a minimal or experimental one.

## Mental Model
**Synapse is like the reference mail server for the Matrix "email" protocol.** Just as you'd run Postfix to be your own mail server, you run Synapse to be your own Matrix homeserver. It's the "official" implementation — not the lightest, but the most complete and best-tested. If you want to be part of the Matrix network on your own terms, Synapse is the default starting point.

## How It Works
Synapse is a Python application (Twisted-based) that:
1. **Stores data** in PostgreSQL (or SQLite for small setups): users, rooms, event DAGs, state.
2. **Serves the Client-Server API** on port 8008 (HTTP) — clients sync, send, and manage rooms.
3. **Serves the Server-Server API** on port 8448 (HTTPS) — federates with other homeservers.
4. **Authenticates users** (password, SSO) and issues access tokens.
5. **Handles E2EE** key management and federation signing.

It's configured via `homeserver.yaml` and run as a service (or container). It's designed to scale horizontally (multiple workers) for large deployments.

```mermaid
flowchart LR
    C[Client] -->|CS API :8008| SYN[Synapse]
    SYN -->|SS API :8448| OTHER[Other homeservers]
    SYN --> DB[(PostgreSQL)]
    SYN --> MEDIA[(Media store)]
```

## Example
You run Synapse on a VPS. You register `@alice:example.org`. Alice's client connects to `https://example.org:8448` (well, the client uses the CS API). When Alice joins a room with users on other servers, Synapse federates with them over the SS API. Alice's messages are stored in Synapse's PostgreSQL database and replicated to the other servers' homeservers.

## Code Example
The simplest way to run Synapse is Docker:

```bash
# Generate a config
docker run -it --rm -v synapse-data:/data \
  -e SYNAPSE_SERVER_NAME=example.org \
  -e SYNAPSE_REPORT_STATS=yes \
  matrixdotorg/synapse:latest generate

# Run the homeserver
docker run -d --name synapse -p 8008:8008 -p 8448:8448 \
  -v synapse-data:/data matrixdotorg/synapse:latest

# Register a user
docker exec synapse register_new_matrix_user \
  -u alice -p secret -c /data/homeserver.yaml http://localhost:8008
```

For production, you'd add PostgreSQL, a reverse proxy (Nginx) for TLS, and possibly multiple Synapse workers.

## Architecture Example
Synapse is the server side of the Matrix architecture. It's one node in the federated mesh.

```mermaid
flowchart TB
    subgraph YourDeployment[Your homeserver]
        C[Client] -->|CS API| SYN[Synapse]
        SYN --> DB[(PostgreSQL)]
        SYN --> MEDIA[(Media)]
        NGINX[Nginx + TLS] --> SYN
    end
    SYN <-->|SS API / federation| OTHER[Other homeservers]
```

## Tradeoffs
- **Advantage:** Spec-complete, battle-tested, runs `matrix.org`; full feature set (E2EE, federation, push); large community; scales with workers.
- **Disadvantage:** **Heavy** — high memory/CPU footprint; Python/Twisted; more complex to operate than lighter servers; overkill for small single-user setups.

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Medium | Needs decent RAM/CPU |
| Complexity | Medium-High | Config + PostgreSQL + TLS |
| Performance | Medium | Heavier than Dendrite/Conduit |
| Scalability | High | Horizontal workers |
| Reliability | High | Mature, battle-tested |
| Security | High | Full E2EE support |
| Operational burden | Medium-High | More moving parts |
| Dev experience | Medium | Standard Python service |

## Common Mistakes
- **Using SQLite in production.** Use PostgreSQL for real deployments.
- **Forgetting TLS on the federation port (8448).** Federation requires HTTPS.
- **Running without a reverse proxy.** Nginx in front of Synapse is standard.
- **Choosing Synapse for a tiny single-user setup.** Dendrite or Conduit are lighter.
- **Ignoring worker scaling.** Large deployments need multiple workers.

## When To Use
- You want a **proven, spec-complete** homeserver.
- You need **full federation and E2EE** support.
- You're running a **production** Matrix deployment.
- You want the **reference implementation** the ecosystem targets.

## When NOT To Use
- You have a **tiny, single-user** setup — a lighter server (Dendrite, Conduit) is better.
- You're **resource-constrained** — Synapse is heavy.
- You want a **minimal** homeserver to learn from — a lighter implementation is clearer.

## Related Concepts
- [[Matrix]]
- [[Matrix Federation]]
- [[Matrix SDKs]]
- [[Matrix E2EE]]

## Case Study
**matrix.org** runs Synapse at scale, federated with thousands of other homeservers. It's the reference deployment that proves Synapse can handle a large, busy, federated server. The Matrix Foundation's choice of Synapse as its own server is the strongest endorsement of the reference implementation's maturity and capability.

## Quiz
<details>
<summary>1. What is Synapse?</summary>

Synapse is the **reference Python homeserver** for Matrix. It stores rooms and events, authenticates users, serves the Client-Server API, and federates with other homeservers over the Server-Server API.
</details>

<details>
<summary>2. What are the two main ports Synapse serves?</summary>

The **Client-Server API** on port **8008** (HTTP) and the **Server-Server API** (federation) on port **8448** (HTTPS).
</details>

<details>
<summary>3. When would you choose a lighter homeserver over Synapse?</summary>

For a **tiny, single-user, or resource-constrained** setup, a lighter server like **Dendrite or Conduit** is better. Synapse is heavy but spec-complete and battle-tested, so it's the choice for production and full-featured deployments.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> You're deploying Synapse for a company with 5,000 users and heavy federation. Design the production architecture: how do you scale Synapse (single instance vs multiple workers), what database and media storage do you use, how do you front it with Nginx and TLS, and how do you monitor federation health and E2EE key management? What are the top three operational risks and your mitigations? Think before reading further.

---
> [!info] Next
> [[Matrix SDKs]] · Back to [[Software Architecture Roadmap]]
