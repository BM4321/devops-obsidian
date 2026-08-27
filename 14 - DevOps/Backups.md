---
title: "Backups"
type: concept
stage: "11 - DevOps"
difficulty: intermediate
status: learning
prerequisites:
  - "[[PostgreSQL]]"
  - "[[Docker]]"
  - "[[Disaster Recovery]]"
related:
  - "[[Disaster Recovery]]"
  - "[[Docker]]"
  - "[[PostgreSQL]]"
  - "[[DevOps]]"
tags:
  - concept
  - devops
  - backups
  - reliability
---

# Backups

> [!abstract] One-line summary
> Backups are **copies of your data kept separately from the original** so that when data is lost or corrupted, you can restore it — and the whole discipline is defined by **RPO** (how much data you can lose) and **RTO** (how fast you can recover).

## Definition
A **backup** is a copy of data that can be used to restore the original after data loss or corruption. The discipline covers:

- **What to back up:** databases, files, configuration, and the ability to rebuild the environment.
- **Backup types:** full, incremental, differential.
- **Retention:** how long to keep backups.
- **Restore testing:** proving the backups actually work.
- **The 3-2-1 rule:** 3 copies, 2 different media, 1 offsite.

Two metrics define the goal:
- **RPO (Recovery Point Objective):** the maximum acceptable data loss — how far back in time you can recover. Lower RPO = more frequent backups.
- **RTO (Recovery Time Objective):** the maximum acceptable downtime — how fast you must restore. Lower RTO = faster restore process.

## Why It Exists
Data is the most valuable asset of most systems, and it can be lost in many ways:

- **Hardware failure:** a disk dies.
- **Human error:** a `DELETE` without a `WHERE`, a dropped table, a bad migration.
- **Software bugs:** a bug corrupts data.
- **Malicious action:** ransomware, a disgruntled employee.
- **Disaster:** fire, flood, a datacenter outage.

Replication (see [[Replication]]) protects against *hardware failure* but **not** against human error, corruption, or ransomware — if a bad `DELETE` replicates, it deletes everywhere. Backups are the **last line of defense** against all of these. Without backups, data loss is permanent.

## Mental Model
**A fireproof safe with copies of your important documents, kept in a different building.** The safe is your backup. How often you update the copies is your RPO (if you copy daily, you can lose at most a day of changes). How fast you can get the copies back into use is your RTO. You keep copies in a different building (offsite) so a fire at your office doesn't destroy both the originals and the copies. And you periodically open the safe and check the copies are readable (restore testing) — because a backup you've never tested is a backup you don't have.

## How It Works

### Backup types
- **Full backup:** a complete copy of all data. Slow, large, but a complete restore point.
- **Incremental backup:** only the data changed since the *last backup* (full or incremental). Fast and small, but restore requires replaying the full + all incrementals in order.
- **Differential backup:** only the data changed since the *last full backup*. Larger than incremental but simpler to restore (full + last differential).

```mermaid
flowchart LR
    subgraph Full[Full backup - Sunday]
        F[All data]
    end
    subgraph Inc[Incrementals - Mon Tue Wed]
        I1[Mon delta]
        I2[Tue delta]
        I3[Wed delta]
    end
    F --> I1 --> I2 --> I3
    Restore[Restore = Full + all incrementals in order]
```

### What to back up
1. **Databases** — the source of truth (messages, users).
2. **Files** — uploads, static assets, user content.
3. **Configuration** — env vars, compose files, Nginx config, infra-as-code (these are often in git already).
4. **The ability to rebuild** — images, dependencies, so you can recreate the environment, not just the data.

### The 3-2-1 rule
- **3** copies of your data (original + 2 backups).
- **2** different media/types (e.g., disk + object storage).
- **1** copy offsite (different location/region).

## Example
Backing up the chat app's Postgres database with `pg_dump`:

```bash
# Full logical backup of the chat database
pg_dump -U chat -h localhost chat > chat_$(date +%F).sql

# Restore
psql -U chat -h localhost chat < chat_2026-08-25.sql
```

Automated nightly backup in a container:

```bash
# Run a backup container on a schedule
docker run --rm \
  -e PGPASSWORD=chat \
  -v /backups:/backups \
  postgres:16 \
  pg_dump -U chat -h db chat > /backups/chat_$(date +%F).sql
```

## Code Example
A backup script with rotation (keep 7 daily, 4 weekly):

```bash
#!/usr/bin/env bash
set -euo pipefail
BACKUP_DIR=/backups
DB=chat
DATE=$(date +%F)

# Full logical dump
pg_dump -U chat -h db $DB | gzip > "$BACKUP_DIR/$DB-$DATE.sql.gz"

# Copy offsite (e.g., to object storage)
rclone copy "$BACKUP_DIR/$DB-$DATE.sql.gz" remote:chat-backups/

# Retention: keep 7 daily backups
find "$BACKUP_DIR" -name "$DB-*.sql.gz" -mtime +7 -delete
```

## Architecture Example
The chat app's backup topology:

```mermaid
flowchart TB
    DB[(Postgres)] -->|nightly pg_dump| Local[Local disk backup]
    DB -->|WAL archiving| WAL[WAL archive]
    Local -->|rclone| Offsite[Offsite object storage]
    WAL --> Offsite
    Files[User uploads] -->|sync| Offsite
    Config[compose / nginx / env] -->|in git| Git[Git repo]
```

## Tradeoffs
- **RPO vs. cost:** more frequent backups = less data loss but more storage and load.
- **RTO vs. complexity:** faster restore (e.g., point-in-time recovery) needs more infrastructure (WAL archiving).
- **Full vs. incremental:** full backups are simple to restore but slow/large; incrementals are fast/small but complex to restore.
- **Storage cost:** keeping many backups costs money; you trade retention for cost.
- **Backup load:** backups consume I/O and can slow the production DB.

## Common Mistakes
- **Never testing restores** — a backup that can't be restored is worthless.
- **Backing up to the same disk** — a disk failure destroys both data and backup.
- **No offsite copy** — a fire/ransomware wipes everything.
- **Ignoring RPO** — backing up weekly when you can't afford to lose a week of data.
- **Not backing up config/rebuild ability** — you can restore data but can't rebuild the environment.
- **No retention policy** — backups grow forever, or get deleted too early.
- **Backing up the DB while it's inconsistent** — need consistent snapshots or proper dump flags.

## When To Use
- Any system with data you can't afford to lose — which is almost every production system.
- Databases, user files, and configuration.
- When you need to recover from human error, corruption, or ransomware.

## When NOT To Use
- Throwaway data with no value.
- When the cost of backups exceeds the value of the data (rare, but true for some ephemeral data).

## Related Concepts
- [[Disaster Recovery]] — the broader plan backups support.
- [[Replication]] — protects against hardware failure; backups protect against everything else.
- [[PostgreSQL]] — the DB being backed up.
- [[Docker]] — running backup jobs as containers.
- [[DevOps]] — the recovery half of "ship and recover."

## Case Study
The chat app's Postgres database is backed up nightly with `pg_dump`, compressed, and copied offsite to object storage via `rclone`. WAL archiving enables point-in-time recovery, giving a low RPO (minutes) rather than a day. User uploads are synced to the same offsite storage. The compose and Nginx configs live in git, so the environment is rebuildable. A monthly restore drill restores the backup to a scratch database and verifies message counts — proving the backups work. The 3-2-1 rule is met: original + local backup + offsite copy.

## Quiz
<details>
<summary>Answer</summary>
RPO (Recovery Point Objective) is the maximum acceptable data loss — how far back in time you can recover, determined by backup frequency. RTO (Recovery Time Objective) is the maximum acceptable downtime — how fast you must restore. Lower RPO needs more frequent backups; lower RTO needs a faster restore process.
</details>

<details>
<summary>Answer</summary>
Replication protects against hardware failure by keeping live copies, but if a bad `DELETE` or a corruption replicates, it destroys all copies. Backups are a separate, point-in-time copy that survives human error, corruption, and ransomware. The 3-2-1 rule: 3 copies, 2 different media, 1 offsite — so no single failure or disaster destroys all copies.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app's Postgres is backed up nightly with `pg_dump`, but you just discovered: (1) the backups are stored on the same server as the database; (2) you've never tested a restore; (3) a nightly dump means you can lose up to 24 hours of messages; (4) the backup script silently fails when the disk is full. Design a backup strategy that fixes all four, and define the RPO and RTO you're targeting. Explain the tradeoffs.

<details>
<summary>Answer</summary>
(1) Copy backups offsite (object storage) so a server failure doesn't destroy both data and backups — meeting the 3-2-1 rule. (2) Add a scheduled restore drill that restores the latest backup to a scratch database and verifies data integrity, so you know restores work. (3) Lower RPO by adding WAL archiving for point-in-time recovery (recover to any minute) instead of relying on nightly dumps alone. (4) Make the backup script fail loudly: use `set -euo pipefail`, check exit codes, alert on failure, and monitor disk space. Target RPO: minutes (via WAL) or at most the nightly dump; RTO: minutes-to-hours depending on restore speed. Tradeoffs: WAL archiving adds storage and complexity; offsite copies add cost and transfer time; restore drills take time but are essential.
</details>

## Further Reading
- PostgreSQL docs — *Backup and Restore*.
- *Site Reliability Engineering* (Google) — backup and recovery chapters.
- 3-2-1 backup rule — industry standard guidance.

---
> [!info] Next
> [[Disaster Recovery]] · Back to [[Software Architecture Roadmap]]
