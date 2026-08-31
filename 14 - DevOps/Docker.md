---
title: "Docker"
type: concept
stage: "11 - DevOps"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux Basics]]"
  - "[[Backend Architecture]]"
related:
  - "[[Docker Compose]]"
  - "[[Nginx]]"
  - "[[CI-CD]]"
  - "[[DevOps]]"
tags:
  - concept
  - devops
  - containers
---

# Docker

> [!abstract] One-line summary
> Docker packages an application **with its entire runtime** into a lightweight, isolated, portable unit (a container) so that it runs identically on any machine — solving "works on my machine" by making the machine part of the artifact.

## Definition
**Docker** is a containerization platform. A **container** is a standard unit of software that bundles code and all its dependencies (libraries, runtime, config, system tools) so the app runs the same everywhere. Containers are built from **images** — immutable, layered templates — and run as isolated processes on a shared host kernel.

Key terms:
- **Image:** a read-only, layered template (the "recipe" / "binary").
- **Container:** a running instance of an image (the "process").
- **Dockerfile:** the declarative recipe that builds an image.
- **Registry:** a store of images (Docker Hub, GHCR, ECR).
- **Docker Engine / daemon:** the runtime that builds and runs containers.

## Why It Exists
The core problem is **environment drift**: the app runs on your laptop but breaks in production because the OS, library versions, or config differ. Historically this was solved with "it works on my machine" and long setup docs. Docker solves it by **packaging the environment with the app**:

- **Reproducibility:** the same image runs identically on a laptop, a CI runner, and a server.
- **Isolation:** each container has its own filesystem, network, and process space.
- **Portability:** images run anywhere Docker runs — local, VPS, cloud, Kubernetes.
- **Consistency between dev and prod:** dev runs the same image prod runs.
- **Fast, repeatable deploys:** an image is a single immutable artifact you can version, sign, and roll back.

## Mental Model
**A shipping container.** Before standardized shipping containers, cargo was loaded piecemeal and every port handled it differently. A container standardizes the box: you pack your app and everything it needs inside, seal it, and it moves identically by truck, train, or ship. Docker is the same for software — the image is the sealed box, the container is the box in transit/use, and the registry is the port. The host kernel is the ship that carries many boxes, each isolated from the others.

## How It Works

### Images vs. Containers
```mermaid
flowchart LR
    DF[Dockerfile] -->|docker build| IMG[Image - read-only template]
    IMG -->|docker run| C1[Container 1]
    IMG -->|docker run| C2[Container 2]
    IMG -->|docker push| REG[Registry]
    REG -->|docker pull| IMG2[Image on another host]
    IMG2 -->|docker run| C3[Container 3]
```

- **Image** = immutable blueprint. Built once, stored, shared.
- **Container** = a running, writable instance. Multiple containers can run from one image; each gets a thin writable layer on top of the read-only image layers.

### Dockerfile Layers
A Dockerfile is a series of instructions; **each instruction creates a layer**. Layers are cached and reused, which is why instruction order matters:

```dockerfile
# Base image - the OS + runtime
FROM python:3.12-slim

# Set working directory
WORKDIR /app

# Copy dependency manifest FIRST (leverage layer cache)
COPY requirements.txt .

# Install dependencies (only rebuilds when requirements.txt changes)
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the app (rebuilds on every code change)
COPY . .

# Non-root user for security
RUN useradd -m appuser
USER appuser

# Expose the port
EXPOSE 8000

# Default command
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Layer caching:** Docker caches each layer. If `requirements.txt` hasn't changed, the `RUN pip install` layer is reused from cache — so dependency installs don't re-run on every code change. This is why you copy the manifest *before* the code.

### Networking
Containers are isolated but can communicate:
- **Bridge network (default):** containers on the same bridge can talk to each other by name; the host maps ports with `-p host:container`.
- **Host network:** container shares the host's network stack (no port mapping).
- **None:** no network.
- **Port publishing:** `-p 8080:8000` maps host port 8080 to container port 8000.

### Volumes
Containers are ephemeral — their writable layer disappears when the container is removed. **Volumes** persist data outside the container's lifecycle:

```bash
# Named volume - survives container removal
docker run -v chatdata:/var/lib/postgresql/data postgres

# Bind mount - host directory shared into the container (dev hot-reload)
docker run -v $(pwd):/app chat-api
```

## Example
The chat app backend as a container:

```bash
# Build the image from the Dockerfile
docker build -t chat-api:latest .

# Run it, publishing port 8000, with a named volume for data
docker run -d --name chat-api -p 8000:8000 -v chatdata:/data chat-api:latest

# See running containers
docker ps

# Inspect logs
docker logs -f chat-api

# Stop and remove
docker stop chat-api && docker rm chat-api
```

## Code Example
A multi-stage Dockerfile for a compiled app (smaller final image):

```dockerfile
# Stage 1: build
FROM node:20 AS build
WORKDIR /app
COPY package*.json .
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: runtime - only the built output, no toolchain
FROM nginx:alpine AS runtime
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Multi-stage builds keep the final image small by discarding build tools after compilation.

## Architecture Example
The chat app stack as containers on one host:

```mermaid
flowchart TB
    subgraph Host[Single VPS / Host]
        subgraph Net[Bridge Network: chatnet]
            App[chat-api container :8000]
            DB[postgres container :5432]
            Redis[redis container :6379]
        end
        App --> DB
        App --> Redis
    end
    Internet[Internet] -->|:80 / :443| Nginx[Nginx on host]
    Nginx -->|proxy_pass| App
    Vol[(named volumes: pgdata, redisdata)]
    DB --> Vol
    Redis --> Vol
```

## Tradeoffs
- **Isolation vs. security:** containers share the host kernel; a kernel exploit can escape a container. VMs give stronger isolation at higher cost.
- **Portability vs. orchestration:** a single container is easy; many containers need orchestration (Compose, then Kubernetes).
- **Image size vs. speed:** smaller images (slim, multi-stage) are faster to pull but may lack debugging tools.
- **Statefulness:** containers are great for stateless apps; stateful data (DBs) must live in volumes and is harder to manage.
- **Abstraction cost:** adds a layer of indirection; debugging inside a container is harder than on a bare process.

## Common Mistakes
- **Putting `COPY . .` before `COPY requirements.txt`** — destroys layer caching, making every build slow.
- **Running as root** inside the container — a security risk if the container is compromised.
- **Storing secrets in the image** (env vars baked in) — they're visible in the image history.
- **Using `latest` tags** — non-reproducible; always tag with a specific version or commit SHA.
- **Not using volumes for stateful data** — data is lost when the container is removed.
- **One container per concern** — don't run the DB and the app in one container; use separate containers (see [[Docker Compose]]).
- **Ignoring image size** — huge images slow deploys and waste disk.

## When To Use
- Any application you want to run identically across dev, CI, and prod.
- Microservices or multi-process apps that need isolation.
- When you need fast, reproducible deploys and easy rollback (image = immutable artifact).
- Local development with a consistent environment for every teammate.

## When NOT To Use
- A single trivial script — the overhead isn't worth it.
- When you need strong security isolation from the host (use a VM).
- GUI/desktop apps with heavy host integration.
- When your team has no Linux/Docker experience and no need for portability yet.

## Related Concepts
- [[Docker Compose]] — orchestrating multiple containers locally.
- [[Nginx]] — the reverse proxy that fronts containers.
- [[CI-CD]] — building and testing images in a pipeline.
- [[Deployment Strategies]] — rolling out new images safely.
- [[DevOps]] — the culture containers enable.

## Case Study
The chat app's backend is a FastAPI service. Its Dockerfile uses `python:3.12-slim`, copies `requirements.txt` first to leverage layer caching, installs deps, then copies the app. Postgres and Redis run as separate containers with named volumes so message and session data survive container restarts. The app connects to them by service name over a shared bridge network. In CI, the same image is built and tested; in production, the identical image is deployed — so the code that passed tests is byte-for-byte the code that runs in prod.

## Explain It Yourself
> Without looking at the note, explain: "What is the difference between an image and a container, and why does Dockerfile layer caching speed up builds?" Then explain why a container is lighter than a VM.

## Common Wrong Mental Models
- **Wrong:** "A container is a lightweight VM."
  **Correct:** A container is a **process** with isolated namespaces/cgroups, sharing the host kernel. A VM runs its own full guest OS. Containers start in seconds and are denser per host; VMs are heavier but more isolated.
- **Wrong:** "An image and a container are the same thing."
  **Correct:** An image is an immutable, read-only, layered template (the blueprint). A container is a running, writable instance of an image. Many containers can run from one image.
- **Wrong:** "Dockerfile instruction order doesn't matter."
  **Correct:** Each instruction creates a cached layer. Copying `requirements.txt` before the app code means the expensive `pip install` layer only rebuilds when dependencies change — not on every code edit.
- **Wrong:** "Baking secrets into the image is fine."
  **Correct:** Secrets in an image end up in image history and every pull. Pass them at runtime via env vars or a secrets manager.

## Scenarios

### Scenario 1: "The image is huge and builds are slow"
**Situation:** A 1.2 GB image, 6-minute builds.

**Reasoning:** The toolchain is baked in and layer caching is poor.

**What you'd do:** Use a **multi-stage build** (build in a full image, copy only runtime artifacts into a slim base) and order instructions to maximize caching. See the Senior Challenge above.

### Scenario 2: "The container runs as root"
**Situation:** The app runs as root in the container.

**Reasoning:** A compromised process has root privileges in the container (and risks escaping).

**What you'd do:** Add `RUN useradd -m appuser` and `USER appuser` so the process runs unprivileged.

### Scenario 3: "The DB password is baked into the image"
**Situation:** A secret is in the image.

**Reasoning:** It's in image history and every pull.

**What you'd do:** Pass secrets at runtime via env vars or a secrets manager; never bake them in.

## Progressive Exercises
1. **Beginner:** Write a Dockerfile for a simple app; build and run it.
2. **Intermediate:** Add multi-stage build and layer caching; measure the size/time improvement.
3. **Advanced:** Run the container as a non-root user and move secrets to runtime.
4. **Engineering:** Design the Docker strategy for a chat app: multi-stage build, non-root, secrets at runtime, and identical image in CI and prod.

## Reasoning Quiz
<details>
<summary>1. What's the difference between an image and a container?</summary>
An image is an immutable, read-only, layered template (blueprint). A container is a running, writable instance of an image. Many containers run from one image; each gets a thin writable layer over shared read-only layers.
</details>

<details>
<summary>2. Why does layer caching speed up builds, and how do you maximize it?</summary>
Each Dockerfile instruction creates a cached layer; if inputs haven't changed, Docker reuses it. Copy requirements.txt before app code so the expensive pip install layer only rebuilds when dependencies change.
</details>

<details>
<summary>3. Why is a container lighter than a VM?</summary>
A container shares the host kernel (isolating via namespaces/cgroups), so it needs no separate guest OS — faster to start, smaller, denser per host. A VM runs its own full kernel.
</details>

<details>
<summary>4. Why must secrets not be baked into an image?</summary>
They end up in image history and every pull. Pass them at runtime via env vars or a secrets manager.
</details>

## Quiz
<details>
<summary>Answer</summary>
An image is an immutable, read-only, layered template (the blueprint). A container is a running, writable instance of an image. You can run many containers from one image; each gets a thin writable layer on top of the shared read-only layers. Images are built once and shared; containers are ephemeral.
</details>

<details>
<summary>Answer</summary>
Each Dockerfile instruction creates a layer, and Docker caches layers. If a layer's inputs haven't changed, Docker reuses the cached layer instead of re-running the instruction. Copying `requirements.txt` before the app code means the expensive `pip install` layer only rebuilds when dependencies change, not on every code edit — dramatically speeding up builds.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app's Docker image is 1.2 GB, builds take 6 minutes, and every deploy pulls the whole thing. The image also runs as root and bakes the database password into an env var. Redesign the Dockerfile to (1) shrink the image dramatically, (2) speed up builds via layer caching, (3) run as a non-root user, and (4) keep secrets out of the image. Explain the tradeoffs of each change.

<details>
<summary>Answer</summary>
(1) Use a multi-stage build: build/compile in a full image, then copy only the runtime artifacts into a slim base (e.g., `python:3.12-slim` or `alpine`), discarding the toolchain — this can cut the image from 1.2 GB to tens of MB. (2) Order instructions to maximize cache: copy `requirements.txt` first, `RUN pip install`, then `COPY . .` last, so dependency layers are cached and only the app layer rebuilds on code changes. (3) Add `RUN useradd -m appuser` and `USER appuser` before the final `CMD` so the process runs unprivileged. (4) Never bake secrets into the image — pass them at runtime via environment variables or a secrets manager, and use `--no-cache`/build args carefully so they don't end up in image history. Tradeoffs: multi-stage adds build complexity; slim images lack debugging tools; non-root can break apps that need to write to certain paths (fix with volumes/permissions); runtime secrets mean you must manage them at deploy time rather than in the image.
</details>

## Further Reading
- Docker official docs — *Dockerfile best practices*.
- *Docker Deep Dive* (Nigel Poulton).
- OCI image spec — the open standard Docker images follow.

---
> [!info] Next
> [[Docker Compose]] · Back to [[Software Architecture Roadmap]]
