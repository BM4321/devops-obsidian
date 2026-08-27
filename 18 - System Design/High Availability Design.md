---
title: "High Availability Design"
type: concept
stage: "15 - System Design"
difficulty: advanced
status: learning
prerequisites:
  - "[[Replication]]"
  - "[[System Design Approach]]"
  - "[[Capacity Estimation]]"
related:
  - "[[Replication]]"
  - "[[System Design Approach]]"
  - "[[When Complexity Is Justified]]"
  - "[[Disaster Recovery]]"
  - "[[SLO SLA SLI]]"
tags:
  - concept
  - system-design
  - availability
  - reliability
---

# High Availability Design

> [!abstract] One-line summary
> **High availability (HA)** is a design posture in which **no single component failure causes a service outage** — achieved through redundancy (replicas across failure domains), fast detection, and automated failover — so the system meets its availability SLO (the "nines") even as individual pieces routinely die.

## Definition

High availability is the property that a system keeps serving its core function **despite the failure of individual components**, meeting a target uptime (e.g., 99.9% = ~8.7 hours/year of downtime). HA is *not* "never break" — it is "**when X breaks, the user doesn't notice or notices only a brief blip.**" It is achieved by removing **single points of failure (SPOFs)** through redundancy, by detecting failure fast, and by automating the switch to a healthy component (failover).

## Why It Exists

Components *will* fail — disks, processes, networks, entire availability zones (AZs), human deploys. The question isn't "if" but "when," and the cost of downtime is real: lost revenue, lost trust, lost data. HA exists because **a single box or single rack or single region is a guaranteed outage waiting to happen.** Redundancy + failover is how you turn "the server crashed" (catastrophic) into "a server crashed, traffic shifted, users barely noticed" (acceptable).

## Mental Model

**Two engines on a plane, with an autopilot that can switch.** A plane that flies with one engine has a single point of failure — if it dies, you're a glider. Two engines, each capable on its own, means one engine can die and you keep flying; the autopilot's *failover* is what detects the dead engine and increases the other without the pilot (user) noticing. High availability = **redundancy (the spare engine) + failover (the automatic switch) + detection (the warning light) + a failure domain (spare engines on *different* wings, not the same bolt).**

Two crucial nuances this model captures:
- Redundancy without *independent failure domains* is fake — two engines bolted to the same failing mount is still one failure point.
- Redundancy without *fast detection* and *failover* is just an expensive idle engine.

## How It Works

### The four ingredients

1. **Redundancy** — more than one instance of each critical component.
2. **Failure domains** — replicas that don't share the same fate (different AZs, racks, regions). If a failure takes out a whole domain, you need another domain.
3. **Detection** — health checks, timeouts, heartbeats that identify failure fast. A failure you can't detect can't be failed over.
4. **Failover** — the automated path that routes around the failed component (DNS change, LB rebalance, replica promotion).

### Layering redundancy

| Level | Redundancy mechanism |
|-------|----------------------|
| App servers | Multiple instances behind a **load balancer**; LB health-checks and drops the dead one. |
| Web/cache | **Redis replication** / multiple cache nodes; a cache miss just goes to the DB. |
| Database | **Replication** — a standby replica, promoted on primary failure (auto-failover). |
| Region/AZ | **Multi-AZ / multi-region** — replicas in physically distinct failure domains. |
| Whole system | **DR** — cross-region failover plan. See [[Disaster Recovery]]. |

### Failover modes

- **Active-passive (active/standby):** one instance serves; the standby takes over on failure. Simpler, wastes a box, failover has a gap.
- **Active-active:** all instances serve simultaneously; a request can go to any. No idle capacity, better load distribution, but harder consistency/state sharing.

### Availability math (the 9s)

| Uptime | Downtime/year | Downtime/day |
|--------|---------------|--------------|
| 99%    | ~3.65 days | ~14.4 min |
| 99.9%  | ~8.77 hours | ~86 s |
| 99.99% | ~52.6 min | ~8.6 s |
| 99.999%| ~5.3 min | ~0.86 s |

> [!important] "Each 9 is 10× harder"
> Going from 99.9% to 99.99% is roughly 10× the effort — you must remove *more* SPOFs and detect/failover *faster*. HA design is a negotiation with cost: you don't aim for 5 nines unless the business truly needs it, because each extra 9 is expensive. Availability is a **tradeoff** (cost vs. acceptable downtime), not a brute-force target. See [[SLO SLA SLI]].

### Zero-downtime deploys

Availability isn't only about failures — **deploying** must not take the system down. Techniques:
- **Rolling deploy** — update one instance at a time, keeping others serving.
- **Blue/green** — run new version (green) alongside old (blue); switch traffic wholesale, roll back by switching back.
- **Canary** — route a small % to the new version, then ramp if healthy.
- **Feature flags** — ship code off, turn features on gradually, toggle off instantly if bad.

These are covered deeper under [[Deployment Strategies]].

## Example

**Single instance (bad):** one app server + one database on one machine, one IP. Disk dies → total outage. Deploy → downtime. Traffic spike → capacity capped at one box.

**HA version:**
- App: 3 instances behind a load balancer with health checks; any instance can die.
- DB: PostgreSQL **primary + a hot standby replica with automated failover** (e.g., Patroni) in a *different AZ*.
- Cache: Redis with replicas; cache failure degrades to DB (graceful), DB still served.
- All instances are **stateless** so any can handle any request.

```mermaid
flowchart TB
    LB[Load balancer + health checks]
    LB --> A1[App A]
    LB --> A2[App A]
    LB --> A3[App A]
    A1 & A2 & A3 --> R[(Redis cache)]
    A1 & A2 & A3 --> PG[(PostgreSQL)]
    PG -. sync replication .-> PG2[(Standby replica, other AZ)]
    R -. replication .-> R2[(Redis replica)]
```

## Architecture Example

```mermaid
flowchart TB
    subgraph AZ-A
        LB[LB]
        A1[App]
        PG[PG Primary]
    end
    subgraph AZ-B
        A2[App]
        PG2[PG Standby]
    end
    LB --> A1
    LB --> A2
    A1 --> PG
    A2 --> PG
    PG -. sync .-> PG2
```

Failure domain = **AZ**. If AZ-A's PG primary dies, the standby in AZ-B is **promoted** and traffic routes there; the app in AZ-B still serves. No single box and no single AZ is a SPOF.

## Tradeoffs

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Higher | Redundancy = more instances, more license/cloud spend. |
| Complexity | Higher | Replication, failover logic, monitoring, runbooks. |
| Reliability | Much higher | Removal of SPOFs is the whole point. |
| Latency | Slightly higher | Sync replication to a distant standby adds write latency. |
| Consistency | Risk | Failover can lose recent writes (async) or trade availability. |
| Operations | Higher | Health checks, failover testing, deploy orchestration. |
| Data risk | Lower | Replicas protect against box loss (not logical corruption — see [[Backups]]). |

> [!important] Availability ≠ durability
> Replicas protect against **hardware/zone loss**, not **accidental deletion or corruption** (a bug that deletes rows replicates the bug to the replica too). For the latter you still need **backups + point-in-time recovery** ([[Backups]]/[[Disaster Recovery]]). HA keeps you up; backups keep you *correct after a mistake*.

## Common Mistakes

- **Redundant, but in one failure domain** — two servers in the same rack/AZ; the failure takes both. Redundancy without *separation* is cosmetic.
- **No health checks / no failover automation** — the replica exists but the switch is manual and takes 40 minutes; users experience an outage anyway.
- **Failing over the data path but not the state** — promoting a DB replica that isn't current (async lag) → data loss or split-brain (two writers).
- **Confusing HA with backups** — no backup = a storage misstep that survives failover destroys everything.
- **Chasing unearned nines** — paying for 5 nines when the business needs 3. Availability is a negotiation, not a contest.
- **Forgetting deploys** — a "HA" system that's down every deploy still misses its SLO. HA includes safe deployment.

## When To Use

- Any system with a non-trivial availability requirement (SLO) and real users.
- Stateless services — nearly free to make redundant (multiple instances + LB).
- Stateful services (DBs, queues) — add replication/failover once they matter.
- Multi-AZ / multi-region when the SLO demands more than a single zone can promise.

## When NOT To Use

- **Prototypes / throwaway code** — HA adds cost and complexity for a system that can tolerate downtime.
- Single-user local tools — no SLO, no redundancy needed.
- When the availability SLO genuinely is "best-effort" and a few minutes of downtime is acceptable — spend elsewhere.

## Related Concepts

[[Replication]] · [[Disaster Recovery]] · [[SLO SLA SLI]] · [[Deployment Strategies]] · [[System Design Approach]] · [[When Complexity Is Justified]]

## Case Study

Every HA-inclusive system in this stage uses the same pattern. In [[Ride-Sharing System Design]], driver matching and geolocation must survive a zone failure — the driver-location service runs multi-AZ so a lost AZ doesn't strand riders. In [[Payment System Design]], the database must *never* lose a commit — so it uses a replicated durable store **plus** idempotency keys, because HA alone can't prevent a double-charge from a retried request. The lesson from [[Chat System Design]] (which cross-references [[Capstone Project]]): message history lives in a replicated, multi-AZ DB so a node loss doesn't lose conversation history — but *presence* (who's online) degrades gracefully when Redis dies rather than blocking messages.

## Quiz

<details>
<summary>1. You put your database primary in one AWS availability zone and its standby replica in the *same* zone. You call it HA. Is it?</summary>
**No.** The replica is redundant but shares a **failure domain** with the primary. If the zone goes down (network, power, mass hardware), *both* primary and standby die together — you have replication without HA. The replica must be in a *different* failure domain (different AZ/region) for it to be true HA.
</details>

<details>
<summary>2. HA uses replication. Why does HA still require backups?</summary>
Replication copies the *same* data to another node — it protects against hardware loss but **not against logical errors** (a buggy migration, accidental `DELETE` without `WHERE`, corruption). Those errors replicate to the replica too. Backups (and point-in-time recovery) protect against *that* class of mistake. HA keeps you up; backups keep you correct — they are complementary, not redundant.
</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> The business wants **99.99%** availability for a payment system. The team says "just add two more AZs and a hot standby." Produce the *non-obvious* list of what else 99.99% forces you to design for: failures that 99.9% design silently tolerates, the deploy/change problem, the failover *test* problem, and the interaction between availability and durability under a partial failure. Then state the one decision that would make you push back on the 99.99% target.

<details>
<summary>Reference reasoning</summary>
99.99% (~52 min/yr) forces more than more boxes: (1) **failover automation that's tested** — you can't reach 4-nines with a manual failover runbook that takes 5 min; the switch must be automated and *drilled*. (2) **Zero-downtime deploys** — a routine deploy that blips is not affordable at 52 min/yr, so you need blue-green/canary. (3) **Detection speed** — health checks must catch failure in seconds, not minutes; a slow detector eats your whole budget. (4) **Two-tier vs. two-tier**: a payment ledger needs durability *during* failover — if the primary dies before the standby caught up (async lag), a forced promotion loses accepted commits, which is worse than downtime for a payment system. So you need *sync replication* for the committed-writes durability, trading availability for durability. The pushback: at 99.99% your margin is 52 min/year — ask *which* 52 minutes the business can lose, because a geographically correlated event (region loss, network partition) will breach it no matter what, and a single-AZ-pair honestly can't claim 4 nines. If the business truly needs it, it must buy multi-region + sync-replicated DR + automated failover + full deploy pipeline — and likely budget more than it planned.
</details>

## Further Reading

- **Kleppmann, *DDIA* ch. 5 — Replication** — why: the honest mechanics of failover, lag, and the availability/durability trade.
- **AWS Well-Architected Reliability pillar** — why: the operational, real-world practice of reliability in the cloud.

---
> [!info] Next
> [[Matrix Architecture]] · Back to [[Software Architecture Roadmap]]
