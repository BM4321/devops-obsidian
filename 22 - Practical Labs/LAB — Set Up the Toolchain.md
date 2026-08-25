---
title: "LAB — Set Up the Toolchain"
type: lab
stage: "1 - Foundations"
difficulty: easy
status: pending
prerequisites:
  - "[[Backend Engineering]]"
  - "[[Git]]"
  - "[[Command Line]]"
related:
  - "[[Git]]"
  - "[[Docker]]"
  - "[[Python]]"
tags:
  - lab
  - foundations
  - toolchain
---

# LAB — Set Up the Toolchain

> [!abstract] Objective
> Build a clean, reproducible local development environment: version control, a Python virtual environment, a linter/formatter, a test runner, and a container runtime. You'll prove you can stand up a project from nothing and hand it to a teammate who can run it with two commands.

## Prerequisites
- [[Backend Engineering]] — the role this toolchain supports.
- [[Git]] — version control and the branching workflow.
- [[Command Line]] — the shell skills you'll use throughout.

## Goal
Build: a versioned Python project with a virtual environment, pinned dependencies, linting, formatting, and tests — all runnable via a single `make` command.

## Requirements
- [ ] Initialize a Git repository with a sensible `.gitignore`.
- [ ] Create a Python virtual environment and pin dependencies.
- [ ] Add a linter (ruff) and a formatter (black or ruff format).
- [ ] Add a test runner (pytest) with at least one passing test.
- [ ] Add a `Makefile` with `setup`, `lint`, `format`, `test`, and `run` targets.
- [ ] Verify a fresh clone can be set up and tested with two commands.

## Step-by-Step

### Step 1: Initialize the project
```bash
mkdir toolchain && cd toolchain
git init
python -m venv .venv && source .venv/bin/activate
```

### Step 2: Pin dependencies
```bash
pip install fastapi uvicorn ruff pytest
pip freeze > requirements.txt
```

### Step 3: Add a `.gitignore`
```gitignore
.venv/
__pycache__/
*.pyc
.env
```

### Step 4: Write a minimal app and test
Create `app.py`:
```python
def add(a: int, b: int) -> int:
    return a + b
```
Create `test_app.py`:
```python
from app import add

def test_add():
    assert add(2, 3) == 5
```

### Step 5: Add a Makefile
```make
.PHONY: setup lint format test run
setup:
	python -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
lint:
	ruff check .
format:
	ruff format .
test:
	pytest
run:
	uvicorn app:app --reload
```

### Step 6: Verify a fresh clone works
```bash
git add -A && git commit -m "init toolchain"
# from a clean checkout:
make setup && make test
```

## Deliverables
- A Git repo with a clean history and a `.gitignore`.
- A `requirements.txt` with pinned versions.
- A `Makefile` that drives setup, lint, format, test, and run.
- A passing test.

## Verification
- [ ] `make setup` creates a working virtual environment.
- [ ] `make lint` passes with no errors.
- [ ] `make format` leaves no diffs.
- [ ] `make test` reports at least one passing test.
- [ ] A fresh `git clone` + `make setup && make test` succeeds.

## Stretch Goals
- Add a pre-commit hook that runs lint and tests.
- Add a `make docker-build` target that builds a container.
- Add CI (GitHub Actions) that runs lint and tests on push.

## Common Pitfalls
- Committing `.venv/` or `__pycache__/` — bloats the repo.
- Not pinning versions — builds break later.
- Forgetting to activate the venv — you install to the system Python.
- A Makefile that isn't idempotent — `make setup` fails on re-run.

## Reflection Questions
- Why pin dependency versions instead of using latest?
- What does a teammate need to run your project from scratch?
- How does a reproducible toolchain reduce "works on my machine"?

---
> [!info] Related
> [[LAB — Dockerize an Application]] · [[LAB — Build a REST API]] · [[Git]]
