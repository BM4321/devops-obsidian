---
title: "Deployment Strategies"
type: concept
stage: "11 - DevOps"
difficulty: advanced
status: learning
prerequisites:
  - "[[Nginx]]"
  - "[[CI-CD]]"
  - "[[Docker]]"
related:
  - "[[CI-CD]]"
  - "[[Nginx]]"
  - "[[Docker]]"
  - "[[Disaster Recovery]]"
  - "[[DevOps]]"
tags:
  - concept
  - devops
  - deployment
---

# Deployment Strategies

> [!abstract] One-line summary
> Deployment strategies control **how a new version replaces the old one** — trading off speed, risk, cost, and rollback speed — so you can ship changes with **zero downtime** and a fast, safe way back.

## Definition
A **deployment strategy** is the method by which a new version of software is rolled out to production. The core goals are **zero downtime** (users never see an outage) and **fast, safe rollback** (if the new version is bad, you revert quickly). The main strategies:

- **Recreate:** stop the old version, start the new one (downtime).
- **Rolling:** replace instances one-by-one.
- **Blue/green:** run old and new side-by-side, switch traffic at once.
- **Canary:** release to a small subset of users first, then expand.
- **Feature flags:** ship code behind a toggle, control exposure at runtime.

## Why It Exists
A naive deploy (stop old, start new) causes **downtime** and makes **rollback slow and risky**. As releases become frequent (the whole point of [[CI-CD]]), you need a way to ship that:

- **Never takes the service down** — users keep working through the deploy.
- **Limits blast radius** — if the new version is broken, only a few users are affected.
- **Rolls back instantly** — reverting is a switch, not a re-deploy.
- **Gives confidence** — you can verify the new version before exposing everyone.

Deployment strategies exist to make **change safe and reversible**, which is what makes frequent shipping possible.

## Mental Model
**Changing the tires on a moving car.** You can't just stop the car (recreate = downtime). Instead you change one tire at a time while the car keeps moving (rolling). Or you build a second identical car, drive everyone onto it, then scrap the old one (blue/green). Or you let a few test drivers try the new car first, and only if they're happy do you let everyone drive it (canary). Or you install a new engine but keep it switched off until you're ready to flip a lever (feature flags). The goal is always: the car never stops, and you can always put the old engine back.

## How It Works

### Recreate
```mermaid
flowchart LR
    A[Old running] -->|stop| B[Down] -->|start| C[New running]
```
Simplest, but has downtime. Fine for batch jobs or when downtime is acceptable.

### Rolling
```mermaid
flowchart LR
    subgraph LB[Load Balancer]
        N[Nginx]
    end
    N --> V1[Old v1]
    N --> V2[Old v1]
    N --> V3[Old v1]
    N --> V4[New v2]
    N --> V5[New v2]
```
Replace instances one at a time. No downtime, but old and new run together briefly; rollback is a reverse rolling update.

### Blue/Green
```mermaid
flowchart TB
    N[Nginx / LB] -->|switch| Blue[Blue: v1]
    N -->|switch| Green[Green: v2]
```
Run two full environments. Deploy to the idle one (green), test it, then switch traffic. Rollback = switch back. Zero downtime, but double the infrastructure cost.

### Canary
```mermaid
flowchart LR
    N[Nginx / LB] -->|95%| Old[Old v1]
    N -->|5%| New[New v2]
```
Send a small % of traffic to the new version, monitor, then gradually increase to 100%. Limits blast radius; needs good observability and traffic routing.

### Feature flags
Ship code behind a runtime toggle. The code is deployed but inactive; you flip the flag to expose it. Rollback = flip the flag off. Decouples deploy from release.

## Example
Blue/green for the chat app behind Nginx:

```nginx
upstream chat_api {
    server 127.0.0.1:8001;   # blue (current)
    # server 127.0.0.1:8002; # green (staged)
}
```

Deploy flow:
1. Deploy v2 to the green port (8002), run smoke tests against it.
2. Edit the `upstream` to point at green, reload Nginx (`nginx -s reload`).
3. Traffic now hits v2. If it fails, reload pointing back at blue.

## Code Example
A canary deploy script (conceptual):

```bash
#!/usr/bin/env bash
# Deploy v2 to 5% of traffic, then ramp up
docker compose up -d api-v2
# Nginx upstream: api-v2 weight=5, api-v1 weight=95
nginx -s reload
sleep 300   # observe metrics/errors
# Ramp to 50%
sed -i 's/weight=5/weight=50/' nginx.conf
nginx -s reload
sleep 300
# Full switch
sed -i 's/weight=50/weight=100/' nginx.conf
nginx -s reload
```

## Architecture Example
Blue/green with Nginx and two app containers:

```mermaid
flowchart TB
    Internet --> N[Nginx]
    N -->|active| Blue[Blue: chat-api v1 :8001]
    N -.->|staged| Green[Green: chat-api v2 :8002]
    Blue --> DB[(Postgres)]
    Green --> DB
    Blue --> Redis[(Redis)]
    Green --> Redis
```

## Tradeoffs
| Strategy | Downtime | Rollback speed | Infra cost | Risk exposure |
|---|---|---|---|---|
| Recreate | Yes | Slow (redeploy) | Low | Full |
| Rolling | No | Medium (reverse) | Low | Partial, brief |
| Blue/Green | No | Instant (switch) | High (2x) | Full at switch |
| Canary | No | Fast (cut traffic) | Medium | Small subset |
| Feature flags | No | Instant (toggle) | Low | Controlled |

- **Blue/green:** instant rollback but double the cost; the switch moment is all-or-nothing.
- **Canary:** smallest blast radius but needs traffic routing + strong observability; slower full rollout.
- **Rolling:** cheap and simple but old/new coexist and rollback is a reverse update.
- **Feature flags:** powerful but add code complexity and flag debt; flags must be cleaned up.

## Common Mistakes
- **No rollback plan** — deploying without knowing how to revert.
- **Blue/green with shared mutable state** — if both versions write to the same DB schema, the old version may break against the new schema.
- **Canary without observability** — you can't tell the canary is failing without metrics.
- **Skipping smoke tests before the switch** — the new version is broken and you only find out after full exposure.
- **Feature flags left in forever** — flag debt and dead code.
- **Not testing the rollback path** — the rollback itself is broken when you need it.

## When To Use
- **Blue/green:** when you want instant rollback and can afford double infrastructure.
- **Canary:** when you want to limit blast radius and have good observability.
- **Rolling:** when you want simplicity and low cost with no downtime.
- **Feature flags:** when you want to decouple deploy from release, or do gradual/experimental rollouts.

## When NOT To Use
- **Blue/green:** when you can't afford 2x infrastructure, or when schema changes make old/new incompatible.
- **Canary:** when you lack the observability to detect canary failures.
- **Recreate:** when you need zero downtime (only for batch jobs or acceptable-downtime systems).
- **Feature flags:** when the flag logic would add more complexity than the benefit, or for trivial changes.

## Related Concepts
- [[CI-CD]] — the pipeline that triggers deployments.
- [[Nginx]] — the load balancer that switches traffic.
- [[Docker]] — the immutable images being deployed.
- [[Disaster Recovery]] — the broader recovery story.
- [[DevOps]] — the practice of safe, frequent shipping.

## Case Study
The chat app uses **blue/green** behind Nginx. Two app containers run on ports 8001 (blue) and 8002 (green). On a release, CI/CD deploys the new image to green, runs smoke tests against it, then reloads Nginx's `upstream` to point at green. If health checks fail, Nginx is reloaded back to blue — an instant rollback. Because both versions share the same Postgres and Redis, the team must ensure schema changes are backward-compatible (additive migrations) so the old version keeps working during the switch. This gives zero-downtime releases and instant rollback at the cost of running two app instances.

## Quiz
<details>
<summary>Answer</summary>
Blue/green runs two full environments (blue = current, green = new). You deploy to green, test it, then switch all traffic to green at once. Rollback is switching back to blue. It gives zero downtime and instant rollback but costs 2x infrastructure. Canary sends a small percentage of traffic to the new version, monitors it, then gradually ramps to 100% — smaller blast radius but needs observability and traffic routing.
</details>

<details>
<summary>Answer</summary>
The main risk is shared mutable state: if the new version changes the database schema, the old version (still running during blue/green) may break against the new schema. The fix is backward-compatible (additive) migrations so both versions work, or coordinating the schema change with the switch. Otherwise the "instant rollback" is unsafe because rolling back to the old code against the new schema fails.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app uses blue/green, but a recent release changed the Postgres schema, and when you rolled back to blue, the old version crashed against the new schema — your "instant rollback" was broken. Also, the switch moment exposed all users to the new version at once, and a bug affected everyone before you noticed. Redesign the deployment to (1) make rollback safe across schema changes and (2) limit the blast radius of a bad release. Explain the tradeoffs.

<details>
<summary>Answer</summary>
(1) Make schema changes backward-compatible: use additive, expand-and-contract migrations — add new columns/tables first, deploy code that works with both old and new, then remove old columns in a later release. This keeps blue and green both functional so rollback is safe. Alternatively, version the API and keep old versions serving during the transition. (2) Switch from pure blue/green to a **canary** rollout: send 5–10% of traffic to the new version, monitor error rates and latency, and only ramp to 100% when healthy. This limits blast radius. Tradeoffs: additive migrations add a migration-release cycle and temporary schema cruft; canary needs observability and traffic routing and makes full rollout slower than a single switch. Combined, you get safe rollback and controlled exposure at the cost of more process and tooling.
</details>

## Further Reading
- *Continuous Delivery* (Humble & Farley) — deployment patterns.
- Martin Fowler — *BlueGreenDeployment* and *FeatureToggle*.
- Kubernetes docs — *Deployment strategies* (rolling, recreate, blue/green, canary).

---
> [!info] Next
> [[Backups]] · Back to [[Software Architecture Roadmap]]
