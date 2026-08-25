---
title: "LAB — Dockerize an Application"
type: lab
stage: "6 - DevOps"
difficulty: easy-medium
status: pending
prerequisites:
  - "[[Docker]]"
  - "[[Containers]]"
  - "[[Command Line]]"
  - "[[Backend Engineering]]"
related:
  - "[[Docker]]"
  - "[[Containers]]"
  - "[[Docker Compose]]"
  - "[[CI-CD]]"
tags:
  - lab
  - devops
  - docker
  - containers
---

# LAB — Dockerize an Application

> [!abstract] Objective
> Package a FastAPI app into a container: a multi-stage Dockerfile, a `.dockerignore`, and a Docker Compose file that runs the app with its dependencies. You'll learn to build small, reproducible images and run a full stack locally with one command.

## Prerequisites
- [[Docker]] — images, containers, layers.
- [[Containers]] — isolation and the runtime model.
- [[Command Line]] — driving the Docker CLI.
- [[Backend Engineering]] — the app you're packaging.

## Goal
Build: a multi-stage Dockerfile for a FastAPI app, a `.dockerignore`, and a `docker-compose.yml` that runs the app plus Redis and PostgreSQL.

## Requirements
- [ ] A multi-stage Dockerfile (build deps, then a slim runtime).
- [ ] A `.dockerignore` to keep the image small.
- [ ] The image runs the app with `uvicorn`.
- [ ] A `docker-compose.yml` with app, Redis, and PostgreSQL services.
- [ ] Health checks on the app.
- [ ] The image builds and runs locally.

## Step-by-Step

### Step 1: Create a `.dockerignore`
```dockerignore
.venv/
__pycache__/
*.pyc
.git/
.env
tests/
```

### Step 2: Multi-stage Dockerfile
```dockerfile
# build stage: install deps
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

# runtime stage: slim, no build tools
FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .
ENV PATH=/root/.local/bin:$PATH
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Step 3: Build and run
```bash
docker build -t myapp .
docker run -p 8000:8000 myapp
curl http://localhost:8000/
```

### Step 4: Docker Compose
Create `docker-compose.yml`:
```yaml
services:
  app:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - redis
      - db
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 10s
      retries: 5
  redis:
    image: redis:7
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
volumes:
  pgdata:
```

### Step 5: Run the stack
```bash
docker compose up --build
docker compose ps
```

### Step 6: Add a health endpoint
```python
from fastapi import FastAPI
app = FastAPI()

@app.get("/health")
def health():
    return {"status": "ok"}
```

## Deliverables
- A multi-stage Dockerfile and `.dockerignore`.
- A `docker-compose.yml` running app + Redis + PostgreSQL.
- A working health check.
- A short note on why the image is small.

## Verification
- [ ] `docker build -t myapp .` succeeds.
- [ ] `docker run -p 8000:8000 myapp` serves the app.
- [ ] `docker compose up --build` starts all three services.
- [ ] `docker compose ps` shows healthy services.
- [ ] The image is reasonably small (no build tools in the runtime stage).

## Stretch Goals
- Add a non-root user to the runtime stage.
- Add a `docker-compose.prod.yml` override.
- Push the image to a registry and pull it elsewhere.

## Common Pitfalls
- Copying `.venv/` or `.git/` into the image — huge and slow.
- One-stage builds — build tools bloat the runtime image.
- Running as root in the container.
- No health check — orchestration can't tell if the app is up.
- Hardcoding secrets in the image.

## Reflection Questions
- Why use a multi-stage build?
- What's the difference between an image and a container?
- How does Docker Compose differ from running containers individually?

---
> [!info] Related
> [[LAB — Deploy to a VPS]] · [[LAB — Set Up the Toolchain]] · [[Docker]]
