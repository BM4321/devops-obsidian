---
title: "Docker Compose"
type: concept
stage: "11 - DevOps"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Docker]]"
  - "[[Backend Architecture]]"
related:
  - "[[Docker]]"
  - "[[Nginx]]"
  - "[[CI-CD]]"
  - "[[DevOps]]"
tags:
  - concept
  - devops
  - containers
---

# Docker Compose

> [!abstract] One-line summary
> Docker Compose defines and runs **multiple containers as one application** — app, database, cache, proxy — from a single YAML file, giving you a reproducible multi-service environment with one command.

## Definition
**Docker Compose** is a tool for defining and running **multi-container Docker applications**. You describe the whole stack — services, networks, volumes, environment, dependencies — in a `docker-compose.yml` file, then `docker compose up` starts everything together. It's the standard way to run a local development environment that mirrors production, and a stepping stone to orchestration.

Key concepts:
- **Service:** a container definition (image, ports, env, volumes, depends_on).
- **Network:** an isolated bridge network connecting services by name.
- **Volume:** persistent storage shared with containers.
- **Project:** the set of services defined in one compose file.

## Why It Exists
A real app is rarely one container. The chat app needs an API, Postgres, and Redis. Running them with raw `docker run` commands is error-prone and unreadable — you'd have to remember every flag, port, and volume. Compose solves this by making the **entire stack declarative and reproducible**:

- **One command to start/stop the whole app:** `docker compose up` / `down`.
- **Service discovery:** containers reach each other by service name over a shared network.
- **Reproducible dev environment:** every developer runs the identical stack.
- **Config in version control:** the stack definition is reviewed and versioned like code.
- **Parity with production:** the same compose file (or a close variant) can run on a VPS.

## Mental Model
**A restaurant's full kitchen setup written on one whiteboard.** Instead of remembering that the stove needs gas, the fridge needs power, and the prep station needs a cutting board, you write it all down once: "stove, fridge, prep station, connected by a pass-through counter, sharing a walk-in cooler." Anyone can walk in and set up the whole kitchen from the whiteboard. Compose is that whiteboard for your app's services — one file that describes every container, how they connect, and what they share.

## How It Works

### The compose file
```yaml
version: "3.9"

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://chat:chat@db:5432/chat
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - chatnet

  db:
    image: postgres:16
    environment:
      - POSTGRES_USER=chat
      - POSTGRES_PASSWORD=chat
      - POSTGRES_DB=chat
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U chat"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - chatnet

  redis:
    image: redis:7
    volumes:
      - redisdata:/data
    networks:
      - chatnet

volumes:
  pgdata:
  redisdata:

networks:
  chatnet:
```

### How the pieces fit
```mermaid
flowchart TB
    subgraph Compose[Project: chat]
        subgraph Net[Network: chatnet]
            API[api :8000]
            DB[db :5432]
            REDIS[redis :6379]
        end
        API -->|DATABASE_URL| DB
        API -->|REDIS_URL| REDIS
        Vol1[(pgdata volume)]
        Vol2[(redisdata volume)]
        DB --> Vol1
        REDIS --> Vol2
    end
    Host[Host :8000] --> API
```

- **Services** are the containers. `build: .` builds from the local Dockerfile; `image:` pulls a prebuilt image.
- **Networks** let services resolve each other by **service name** (`db`, `redis`) — no IPs to hardcode.
- **Volumes** persist data across container restarts.
- **depends_on** controls start order; with `condition: service_healthy` the API waits until the DB is actually ready, not just started.
- **Ports** publish container ports to the host (`8000:8000`).

## Example
Common commands:

```bash
# Build and start the whole stack in the background
docker compose up -d --build

# See running services
docker compose ps

# Stream logs from all services
docker compose logs -f

# Run a one-off command in a service
docker compose exec api pytest

# Stop everything (keeps volumes)
docker compose down

# Stop AND delete volumes (wipes data)
docker compose down -v
```

## Code Example
A compose file that adds Nginx as a reverse proxy in front of the API:

```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - api
    networks:
      - chatnet

  api:
    build: .
    expose:
      - "8000"   # internal only, not published to host
    networks:
      - chatnet
```

Note `expose` (internal) vs `ports` (published to host): Nginx reaches the API on the internal network; only Nginx is exposed to the outside.

## Architecture Example
The full chat app dev stack:

```mermaid
flowchart LR
    Dev[Developer] -->|docker compose up| Compose
    subgraph Compose[Compose Project]
        Nginx[Nginx :80]
        API[API :8000]
        DB[(Postgres)]
        Redis[(Redis)]
        Nginx --> API
        API --> DB
        API --> Redis
    end
    Compose -->|same images| Prod[Production VPS]
```

## Tradeoffs
- **Local-first, not production orchestration:** Compose runs on one host; it doesn't do autoscaling, rolling updates across a cluster, or self-healing. That's Kubernetes' job (usually later).
- **Single host:** all services share one machine; no horizontal scaling or multi-node scheduling.
- **No built-in high availability:** if the host dies, the stack dies.
- **Simplicity vs. power:** Compose is deliberately simple; you trade orchestration features for ease.
- **`depends_on` is not a guarantee:** it controls start order, not readiness — you need healthchecks for real readiness.

## Common Mistakes
- **Using `depends_on` without healthchecks** — the API starts before the DB is ready and crashes on connection.
- **Hardcoding IPs instead of using service names** — breaks when the network changes.
- **Not using volumes for DB data** — `docker compose down -v` wipes everything, or data is lost on container removal.
- **Publishing every service to the host** — only the proxy/app should be public; the DB should be internal.
- **Committing secrets in `environment:`** — use `.env` files or a secrets mechanism, not plaintext in the committed file.
- **Forgetting `--build`** — `up` reuses stale images; changes to the Dockerfile don't apply.
- **Jumping to Kubernetes too early** — Compose is enough for a single host; k8s adds huge complexity.

## When To Use
- Local development of a multi-service app (app + DB + cache + proxy).
- Running the full stack on a single VPS in production.
- Reproducible environments for CI and teammates.
- As a stepping stone before Kubernetes when you outgrow one host.

## When NOT To Use
- A single container — plain `docker run` is simpler.
- Multi-node, autoscaling, or high-availability production — use Kubernetes or a managed platform.
- When you need per-service scaling or cluster scheduling.
- When the team needs orchestration features (rolling updates, self-healing, service discovery across hosts).

## Related Concepts
- [[Docker]] — the container runtime Compose orchestrates.
- [[Nginx]] — the reverse proxy you front the stack with.
- [[CI-CD]] — building and testing the compose stack in a pipeline.
- [[Deployment Strategies]] — how you roll out new versions of the stack.
- [[DevOps]] — the practice of reproducible environments.

## Case Study
The chat app's `docker-compose.yml` defines four services: `api` (built from the Dockerfile), `db` (Postgres 16 with a named volume and a `pg_isready` healthcheck), `redis` (with a data volume), and `nginx` (reverse proxy on port 80). Developers run `docker compose up -d --build` and get the entire stack. The API connects to `db` and `redis` by service name over the `chatnet` network. In production, the same compose file runs on a VPS, with Nginx terminating TLS. When the team outgrows one host, they'll move to Kubernetes — but Compose carries them through the entire single-host phase.

## Explain It Yourself
> Without looking at the note, explain: "What are services, networks, and volumes in Docker Compose, and how do they let one YAML file describe a whole app?" Then explain why `depends_on` alone doesn't wait for a service to be ready.

## Common Wrong Mental Models
- **Wrong:** "`depends_on` waits for a service to be ready."
  **Correct:** It only controls the **start order** of containers. Without a healthcheck, the API may start before Postgres is accepting connections and crash. Use a healthcheck + `condition: service_healthy`.
- **Wrong:** "Compose is only for development."
  **Correct:** Compose is a legitimate single-host deployment tool — the same file can run on a VPS in production. It's Kubernetes that's for multi-host orchestration.
- **Wrong:** "Containers reach each other by IP."
  **Correct:** On a Compose network, services reach each other by **service name** (built-in DNS), not hardcoded IPs.
- **Wrong:** "Container data persists by default."
  **Correct:** Container filesystems are ephemeral. Use **named volumes** for persistent data (DB, Redis) so it survives container restarts.

## Scenarios

### Scenario 1: "The API crashes on startup because the DB isn't ready"
**Situation:** The API starts before Postgres accepts connections.

**Reasoning:** `depends_on` only orders startup; it doesn't wait for readiness.

**What you'd do:** Add a `healthcheck` to the DB and use `condition: service_healthy` on the API's dependency. See the Quiz above.

### Scenario 2: "Data is lost when the container restarts"
**Situation:** DB data disappears on restart.

**Reasoning:** No named volume — the container filesystem is ephemeral.

**What you'd do:** Mount a **named volume** for the DB/Redis data so it persists across restarts.

### Scenario 3: "The app can't reach the database"
**Situation:** Connection refused between services.

**Reasoning:** Wrong network or wrong hostname.

**What you'd do:** Put both services on the same Compose network and connect by **service name** (e.g., `db`), not IP.

## Progressive Exercises
1. **Beginner:** Write a compose file for a single service; run it.
2. **Intermediate:** Add a DB + API with a shared network and a named volume.
3. **Advanced:** Add a healthcheck and `condition: service_healthy` so the API waits for the DB.
4. **Engineering:** Design the compose file for a chat app (api, db, redis, nginx) and decide when to move to Kubernetes.

## Reasoning Quiz
<details>
<summary>1. What are services, networks, and volumes in Compose?</summary>
A service is a container definition (image, ports, env, volumes). A network is an isolated bridge letting services reach each other by service name. A volume is persistent storage shared with containers. Together they describe a whole multi-container app in one YAML file.
</details>

<details>
<summary>2. Why doesn't depends_on wait for a service to be ready?</summary>
It only controls start order. Without a healthcheck, the API may start before Postgres is accepting connections and crash. Add a healthcheck + condition: service_healthy.
</details>

<details>
<summary>3. Why do you need a named volume for a database?</summary>
Container filesystems are ephemeral — data is lost on restart. A named volume persists the data across container restarts.
</details>

<details>
<summary>4. When is Compose appropriate vs Kubernetes?</summary>
Compose is a legitimate single-host deployment tool (dev and small prod). Kubernetes is for multi-host orchestration, scaling, and resilience. Move to K8s when you outgrow one host.
</details>

## Explain It Yourself
> Without looking at the note, explain: "What are services, networks, and volumes in Docker Compose, and why does one YAML file describe a whole multi-container app?" Then explain why `depends_on` alone isn't enough to wait for a service to be ready.

## Common Wrong Mental Models
- **Wrong:** "`depends_on` waits for a service to be ready."
  **Correct:** `depends_on` only controls the *order* containers start; it doesn't wait for readiness. Without a healthcheck, the API may start before Postgres accepts connections and crash.
- **Wrong:** "Compose is only for development."
  **Correct:** Compose is a legitimate single-host deployment tool — it carries a small app through the entire single-host phase before you need Kubernetes.
- **Wrong:** "Containers reach each other by IP."
  **Correct:** On a Compose network, services reach each other by **service name** (DNS), not hardcoded IPs — which change on recreate.
- **Wrong:** "Container data persists by default."
  **Correct:** Container filesystems are ephemeral. Use **named volumes** for persistent data (DB, Redis) so it survives container restarts.

## Scenarios

### Scenario 1: "The API crashes on startup because the DB isn't ready"
**Situation:** `depends_on: db` but the API fails.

**Reasoning:** `depends_on` only orders startup; it doesn't wait for readiness.

**What you'd do:** Add a `healthcheck` to the DB and use `condition: service_healthy` so the API waits until Postgres is actually ready. See the Quiz above.

### Scenario 2: "Data is lost when I restart the stack"
**Situation:** DB/Redis data disappears on `docker compose down`.

**Reasoning:** No named volume; container filesystem is ephemeral.

**What you'd do:** Add named volumes for `db` and `redis` so data persists.

### Scenario 3: "The app can't reach the database"
**Situation:** Connection refused to the DB.

**Reasoning:** Wrong hostname — the app should use the **service name** (`db`), not `localhost` or an IP.

**What you'd do:** Connect by service name over the Compose network.

## Progressive Exercises
1. **Beginner:** Write a `docker-compose.yml` for an app + DB + Redis; bring it up.
2. **Intermediate:** Add a healthcheck and `condition: service_healthy`; verify the API waits for the DB.
3. **Advanced:** Add named volumes and verify data persists across restarts.
4. **Engineering:** Design the Compose setup for a chat app (api, db, redis, nginx) and decide when to move to Kubernetes.

## Reasoning Quiz
<details>
<summary>1. What are services, networks, and volumes in Compose?</summary>
A service is a container definition (image, ports, env, volumes). A network is an isolated bridge letting services reach each other by service name. A volume is persistent storage shared with containers. Together one YAML describes the whole multi-container app.
</details>

<details>
<summary>2. Why is depends_on not enough to wait for readiness?</summary>
It only controls start order, not readiness. Without a healthcheck, the API may start before Postgres accepts connections and crash. Add a healthcheck and `condition: service_healthy`.
</details>

<details>
<summary>3. Why do services reach each other by name, not IP?</summary>
IPs change on container recreate. Compose provides DNS on the network, so services use stable service names (e.g., `db`).
</details>

<details>
<summary>4. Why are named volumes needed for databases?</summary>
Container filesystems are ephemeral — data is lost on restart. Named volumes persist data across container restarts and recreates.
</details>

## Quiz
<details>
<summary>Answer</summary>
A service is a container definition (image, ports, env, volumes). A network is an isolated bridge that lets services reach each other by service name. A volume is persistent storage shared with containers. Together they let one YAML file describe the whole multi-container app.
</details>

<details>
<summary>Answer</summary>
`depends_on` only controls the order in which containers start; it doesn't wait for a service to be *ready*. Without a healthcheck, the API may start before Postgres is accepting connections and crash. Adding a `healthcheck` and using `condition: service_healthy` makes the API wait until the DB is actually ready.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app's compose stack works locally, but in production the API sometimes crashes at startup because Postgres isn't ready, and a `docker compose down -v` by a teammate wiped the entire message history. Also, the database password is committed in plaintext in `docker-compose.yml`. Redesign the compose file to (1) guarantee the API waits for a ready DB, (2) protect data from accidental volume deletion, and (3) keep secrets out of the committed file. Explain the tradeoffs.

<details>
<summary>Answer</summary>
(1) Add a `healthcheck` to the `db` service (e.g., `pg_isready`) and set `depends_on: db: condition: service_healthy` on the API so it waits for readiness, not just startup. (2) Protect data by using named volumes (which survive `down` unless `-v` is used), documenting that `down -v` is destructive, and — for real protection — ensuring backups exist (see [[Backups]]); you can also restrict who can run destructive commands. (3) Keep secrets out of the committed file by using a `.env` file (gitignored) referenced via `${POSTGRES_PASSWORD}`, or a secrets manager injected at runtime; never commit plaintext credentials. Tradeoffs: healthchecks add a small startup delay; named volumes still get wiped by `down -v` (so backups are the real safety net); `.env` files move the secret out of the repo but you must manage them per environment.
</details>

## Further Reading
- Docker Compose official docs — *Compose file reference*.
- Docker docs — *Networking in Compose*.
- *Docker Deep Dive* (Nigel Poulton) — Compose chapter.

---
> [!info] Next
> [[Nginx]] · Back to [[Software Architecture Roadmap]]
