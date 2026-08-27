---
title: "Disaster Recovery"
type: concept
stage: "11 - DevOps"
difficulty: advanced
status: learning
prerequisites:
  - "[[Backups]]"
  - "[[Replication]]"
  - "[[Deployment Strategies]]"
related:
  - "[[Backups]]"
  - "[[Replication]]"
  - "[[Deployment Strategies]]"
  - "[[DevOps]]"
tags:
  - concept
  - devops
  - disaster-recovery
  - reliability
---

# Disaster Recovery

> [!abstract] One-line summary
> Disaster Recovery (DR) is the **plan and practice for restoring a system after a major failure** — defined by RPO and RTO, exercised through failover and recovery drills — so that even a catastrophic event doesn't mean permanent data loss or indefinite downtime.

## Definition
**Disaster Recovery (DR)** is the set of policies, tools, and procedures for recovering a system after a **disaster** — a large-scale failure that takes down more than a single component: a datacenter outage, a region failure, a ransomware attack, a fire, a major cloud provider incident. It's the *bigger* sibling of [[Backups]]: backups restore *data*; DR restores the *entire service*.

Key concepts:
- **RPO (Recovery Point Objective):** max acceptable data loss.
- **RTO (Recovery Time Objective):** max acceptable downtime.
- **Failover:** switching from the primary site to a standby site.
- **Failback:** returning to the primary after it's restored.
- **Recovery drills:** rehearsing the plan so it actually works.

## Why It Exists
A single server can fail (handled by replication and backups), but a **disaster** takes out the whole environment — and the failure modes are different:

- **Region/datacenter outage:** the entire primary site is unreachable.
- **Ransomware:** data is encrypted everywhere it's reachable.
- **Corruption that propagates:** a bad migration or bug corrupts data across replicas.
- **Human/process failure:** a misconfig takes down the whole stack.

Without a DR plan, a disaster means **prolonged downtime and permanent data loss** — and you discover your plan (or lack of one) exactly when you can't afford to. DR exists to make recovery **planned, tested, and fast** rather than improvised under pressure.

## Mental Model
**A fire escape plan for a building.** You don't wait for a fire to figure out the exits — you have a plan, marked routes, a meeting point, and you practice fire drills. DR is the same: you define what "recovered" means (RPO/RTO), you have a standby site (the fire escape), you know who does what, and you **drill** it regularly so that when a real disaster hits, everyone executes the plan calmly instead of improvising. A plan you've never practiced is a plan that will fail.

## How It Works

### Failure modes and responses
```mermaid
flowchart TB
    Disaster[Disaster] --> Detect[Detect / alert]
    Detect --> Decide[Decide: failover?]
    Decide -->|yes| Failover[Failover to standby]
    Failover --> Verify[Verify service healthy]
    Verify --> Restore[Restore primary / failback]
    Decide -->|no| Contain[Contain / mitigate]
```

### DR strategies (by RTO/RPO)
- **Backup & restore:** restore from backups to a new environment. Cheapest, but highest RTO (hours) and RPO (depends on backup frequency).
- **Pilot light:** a minimal standby (data replicated, compute off). Start compute on failover. Medium RTO.
- **Warm standby:** a scaled-down but running copy. Faster failover, higher cost.
- **Multi-site active/active:** both sites serve traffic. Lowest RTO/RPO, highest cost and complexity.

```mermaid
flowchart LR
    subgraph Primary[Primary region]
        App1[App]
        DB1[(Postgres primary)]
    end
    subgraph Standby[Standby region]
        App2[App - warm]
        DB2[(Postgres replica)]
    end
    DB1 -->|async replication| DB2
    DNS[DNS / LB] --> Primary
    DNS -.->|failover| Standby
```

### RPO/RTO tradeoff
Lower RPO (less data loss) and lower RTO (faster recovery) both cost more — more replication, more running standby infrastructure, more automation. You choose targets based on the business cost of data loss and downtime.

## Example
A DR plan for the chat app:

- **RPO:** 5 minutes (async replication + WAL archiving).
- **RTO:** 30 minutes (warm standby in a second region).
- **Failure mode:** primary region outage.
- **Response:** DNS/load balancer fails over to the standby region; standby app + replica promote to primary; verify health; run in standby until primary is restored; failback.

## Code Example
A failover script (conceptual):

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. Promote the standby database replica to primary
ssh standby "docker exec db pg_ctl promote"

# 2. Point the load balancer / DNS at the standby region
./update-dns.sh --region standby

# 3. Verify the service is healthy
curl -f https://chat.example.com/healthz

# 4. Alert the team
./notify.sh "Failover to standby complete"
```

## Architecture Example
The chat app's DR topology:

```mermaid
flowchart TB
    Users[Users] --> DNS[DNS / Load Balancer]
    DNS -->|primary| P[Primary region]
    DNS -.->|failover| S[Standby region]
    subgraph P[Primary]
        PApp[App]
        PDB[(Postgres primary)]
        PDB -->|async repl + WAL| SDB
    end
    subgraph S[Standby - warm]
        SApp[App - warm]
        SDB[(Postgres replica)]
    end
    PDB -->|backups| Offsite[Offsite backups]
    SDB --> Offsite
```

## Tradeoffs
- **Cost vs. RTO/RPO:** lower RTO/RPO needs more standby infrastructure and replication — more money.
- **Complexity:** multi-site active/active is operationally complex; backup & restore is simple but slow.
- **Replication lag:** async replication means the standby may be slightly behind — a small RPO.
- **Failback risk:** failing back to the restored primary is itself risky and must be tested.
- **Testing cost:** recovery drills take time and can disrupt production if not done carefully.

## Common Mistakes
- **No DR plan at all** — improvising during a disaster.
- **Untested plan** — a plan that's never been drilled will fail in practice.
- **Ignoring RPO/RTO** — you don't know what "recovered" means or whether you can meet it.
- **Relying only on backups** — backups restore data but not the running service fast enough.
- **Async replication without monitoring lag** — the standby is further behind than you think.
- **No failback plan** — you fail over but can't safely return to the primary.
- **Not testing the restore/failover path** — the same mistake as untested backups, at a bigger scale.

## When To Use
- Any production system where downtime or data loss has a real business cost.
- When you've defined RPO/RTO targets and need to meet them.
- When a single region/datacenter failure would be unacceptable.

## When NOT To Use
- A prototype or non-critical system where downtime is acceptable.
- When the cost of DR infrastructure exceeds the cost of the downtime it prevents.

## Related Concepts
- [[Backups]] — the data-restore foundation DR builds on.
- [[Replication]] — keeps a standby copy for failover.
- [[Deployment Strategies]] — how you roll out changes; DR is how you recover from disasters.
- [[DevOps]] — the recovery half of "ship and recover."

## Case Study
The chat app runs in a primary region with a **warm standby** in a second region. Postgres replicates asynchronously to the standby, and WAL archiving to offsite storage gives a low RPO. The standby runs a scaled-down app instance. The DR plan targets RPO of 5 minutes and RTO of 30 minutes. On a simulated region outage, a drill promotes the standby replica, switches DNS to the standby region, verifies health, and documents the failback procedure. The drill is run quarterly so the team can execute it under pressure. Because the plan is tested, a real disaster is a known, rehearsed procedure rather than an emergency.

## Quiz
<details>
<summary>Answer</summary>
RPO (Recovery Point Objective) is the maximum acceptable data loss — how far back in time you recover, set by replication/backup frequency. RTO (Recovery Time Objective) is the maximum acceptable downtime — how fast you must restore the service. Lower RPO/RTO cost more (more replication, more standby infrastructure, more automation). You set them based on the business cost of data loss and downtime.
</details>

<details>
<summary>Answer</summary>
Backups restore *data* to a point in time but have high RTO (you must rebuild the environment). DR restores the *entire service* fast, using a standby site and failover. Replication keeps a live standby copy for failover but doesn't protect against corruption/ransomware that propagates. A complete DR plan combines backups (for data recovery) with replication/standby (for fast failover) and tested procedures.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app has nightly backups but no DR plan. A ransomware attack encrypts the primary database and its replicas, and you discover your backups are on the same server and untested. You're asked to design a DR plan. Define concrete RPO and RTO targets, choose a DR strategy that meets them, and specify the failover, failback, and drill procedures. Explain the tradeoffs and why backups alone were insufficient.

<details>
<summary>Answer</summary>
Backups alone were insufficient because they had high RTO (rebuild the environment) and were on the same server (destroyed by the same attack). Design: target RPO of minutes and RTO of 30–60 minutes. Strategy: warm standby in a second region with async Postgres replication plus offsite, immutable backups (object storage with versioning/retention) that ransomware can't reach. Failover: promote the standby replica, switch DNS/LB to the standby, verify health. Failback: after the primary is rebuilt and restored from clean backups, replicate back and switch. Drills: run quarterly failover/failback exercises and restore drills to prove RPO/RTO. Tradeoffs: warm standby costs money and has replication lag (small RPO); offsite immutable backups add cost but are essential against ransomware; drills take time but are the only way to know the plan works.
</details>

## Further Reading
- *Site Reliability Engineering* (Google) — disaster planning chapters.
- AWS Well-Architected — *Reliability Pillar* (DR strategies).
- NIST — *Contingency Planning Guide* (SP 800-34).

---
> [!info] Next
> [[Cloud Fundamentals]] · Back to [[Software Architecture Roadmap]]
