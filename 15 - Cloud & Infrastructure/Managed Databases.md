---
title: "Managed Databases"
type: concept
stage: "12 - Cloud & Infrastructure"
difficulty: intermediate
status: learning
prerequisites:
  - "[[PostgreSQL]]"
  - "[[Backups]]"
  - "[[VPS Concepts]]"
related:
  - "[[Cloud Fundamentals]]"
  - "[[Compute]]"
  - "[[Object Storage]]"
  - "[[Autoscaling]]"
tags:
  - concept
  - cloud
  - infrastructure
  - database
---

# Managed Databases

## Definition
A **managed database** is a database service where the provider operates the database for you: provisioning, patching, backups, high availability (replication/failover), monitoring, and scaling are handled by the platform. You connect to it over the network and use it like a normal database, but you don't administer the server. Examples: AWS RDS, DigitalOcean Managed PostgreSQL, Neon, Supabase.

## Why It Exists
Self-hosting a database is a lot of ongoing work: you must patch the DBMS, take and **test** backups, set up replication for high availability, handle failover, monitor disk/memory, and manage upgrades. Get any of it wrong and you lose data or availability. A managed service **automates the boring, critical, error-prone parts** and gives you enterprise-grade reliability (automated backups, point-in-time recovery, multi-AZ failover) for a monthly fee — often cheaper than the engineering time to do it yourself.

## Mental Model
A managed database is like **hiring a dedicated DBA team** that you pay monthly instead of employing:

- They **patch** the DBMS, **back up** your data, **replicate** for HA, and **fail over** automatically.
- You get a **connection string** and a dashboard; you never SSH into the database server.
- You **trade control** (no root, limited config) for **reduced operational burden** and **reliability**.
- The provider is responsible for the **server**; you are still responsible for your **schema, queries, and data model**.

## How It Works
```mermaid
flowchart TB
    App[Your application] -->|connection string| LB[Provider-managed endpoint]
    LB --> P[Primary DB]
    P -->|streaming replication| R1[Replica AZ 1]
    P -->|streaming replication| R2[Replica AZ 2]
    P --> B[Automated backups / PITR]
    subgraph Provider[Provider operates]
        LB
        P
        R1
        R2
        B
    end
```
- **Provisioning:** you pick a size and engine; the provider creates the instance.
- **Backups:** automated snapshots + WAL archiving enable **point-in-time recovery** (restore to any second).
- **HA:** a primary + replicas in different availability zones; on failure, the provider promotes a replica (failover) and updates the endpoint.
- **Patching:** the provider applies security patches (often in a maintenance window).
- **Scaling:** you can resize storage/CPU, often with minimal downtime.

## Example
The chat app moves its PostgreSQL from the VPS to a managed service:
- Automated **daily backups** with **point-in-time recovery** (no more cron + `pg_dump`).
- A **read replica** in another AZ for HA and to offload read traffic.
- **Automatic patching** — no more manual `apt upgrade` on the DB box.
- The team just connects via a connection string and focuses on schema and queries.

## Code Example
Connecting to a managed PostgreSQL (the only thing that changes is the connection string):
```python
import os
import psycopg

DATABASE_URL = os.environ["DATABASE_URL"]  # postgres://user:pass@host:5432/chat

with psycopg.connect(DATABASE_URL) as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT count(*) FROM messages")
        print(cur.fetchone())
```
Provisioning via Terraform (see [[Terraform Concepts]]):
```hcl
resource "digitalocean_database_cluster" "chat" {
  name       = "chat-db"
  engine     = "pg"
  version    = "16"
  size       = "db-s-2vcpu-4gb"
  region     = "fra1"
  node_count = 2  # primary + replica for HA
}
```

## Architecture Example
```mermaid
flowchart LR
    API[API instances] -->|writes| P[(Managed primary)]
    API -->|reads| R[(Read replica)]
    P -->|WAL| B[Automated backups + PITR]
    P -. failover .-> R
    subgraph Managed[Managed service]
        P
        R
        B
    end
```
Writes go to the primary; reads can go to a replica; backups and failover are automated. The team never touches the server.

## Tradeoffs
| Criterion | Self-hosted | Managed |
|-----------|-------------|---------|
| Control | Full (root, any config) | Limited (no root, restricted settings) |
| Operational burden | High (backups, patching, HA, monitoring) | Low (automated) |
| Reliability | Your responsibility | Provider SLA + automated HA |
| Cost (small) | Lower (just the VM) | Higher (service fee) |
| Cost (large) | Lower at scale | Higher at scale |
| Vendor lock-in | Low | Medium (engine-specific features, egress) |
| Learning value | High | Low |

## Common Mistakes
- **Assuming "managed" means "no responsibility"** — you still own schema, queries, indexes, and capacity planning.
- **Not testing restores** — a backup you never restore is a hope, not a plan.
- **Ignoring connection pooling** — managed DBs have connection limits; use a pooler.
- **Choosing managed for a tiny app** — a single VPS with PostgreSQL may be cheaper and simpler.
- **Not sizing for the workload** — a small managed instance can be slower than a well-tuned self-hosted one.

## When To Use
- You want **automated backups, HA, and patching** without doing it yourself.
- You have a **small team** and can't afford a dedicated DBA.
- Your app's **reliability matters** and you want a provider SLA.
- You want to **focus on the app**, not database administration.

## When NOT To Use
- A **single low-traffic app** where one VPS is cheaper and simpler.
- You need **deep customization** (custom extensions, kernel tuning, exotic config) that the provider restricts.
- **Regulatory/air-gapped** environments that forbid third-party hosting.
- At **very large scale**, where the managed premium and lock-in outweigh the convenience.

## Related Concepts
- [[PostgreSQL]] — the engine you're running.
- [[Backups]] — what managed services automate (and what you must still test).
- [[Cloud Fundamentals]] — where managed DBs fit in the service model.
- [[Compute]] — the DB often runs on a managed VM underneath.
- [[Autoscaling]] — scaling the app, not the DB.

## Case Study
The chat app's `messages` table is the source of truth. On the VPS, the team ran PostgreSQL themselves: nightly `pg_dump`, manual patching, and a single point of failure. Moving to a **managed PostgreSQL** gave them automated backups with **point-in-time recovery**, a **read replica** for report queries, and **automatic failover** — all without hiring a DBA. The tradeoff: they lost root access and pay a premium, but the reliability and saved engineering time are worth it. They still own the schema, indexes, and query tuning.

## Quiz
<details>
<summary>1. What does a managed database automate that you'd otherwise do yourself?</summary>
Provisioning, patching, automated backups (with point-in-time recovery), high availability via replication and automatic failover, monitoring, and scaling. You still own the schema, queries, indexes, and capacity planning.
</details>

<details>
<summary>2. What is the main tradeoff of a managed database?</summary>
You trade control (no root, restricted configuration, some vendor lock-in) and a higher cost for reduced operational burden and enterprise-grade reliability. At very large scale, the premium and lock-in can outweigh the convenience.
</details>

<details>
<summary>3. Why must you still test restores even with a managed database?</summary>
A backup you never restore is a hope, not a plan. Managed services automate taking backups, but you must verify you can actually restore to a working state within your recovery-time objective — otherwise a real disaster may reveal a broken backup or a restore process you don't understand.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app's managed PostgreSQL bill is growing fast and you're hitting connection limits. You're considering (a) a bigger managed instance, (b) a read replica, (c) connection pooling, and (d) moving to self-hosted. Analyze the tradeoffs and recommend a path.

<details>
<summary>Reference approach</summary>
First, **measure** — is the problem connections, CPU, storage, or I/O? Connection limits are usually solved with **connection pooling** (PgBouncer) at low cost, not a bigger instance. If reads dominate, a **read replica** offloads them and adds HA. Only if the primary is genuinely write/CPU-bound do you **scale up** the managed instance. **Self-hosting** is the last resort: it saves money at scale but reintroduces backups, patching, HA, and failover — real engineering cost and risk. The senior answer is to fix the actual bottleneck (pooling/replica) before paying for more, and to keep the managed service unless the premium is clearly unjustified by your scale and you have the ops capacity to self-host reliably.
</details>

---
> [!info] Next
> [[Object Storage]] · Back to [[Software Architecture Roadmap]]
