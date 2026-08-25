---
title: "LAB — Build a REST API"
type: lab
stage: "4 - API Design"
difficulty: medium
status: pending
prerequisites:
  - "[[Backend Engineering]]"
  - "[[REST]]"
  - "[[HTTP]]"
  - "[[API Design]]"
related:
  - "[[REST]]"
  - "[[API Design]]"
  - "[[Rate Limiting]]"
  - "[[HTTP]]"
tags:
  - lab
  - api
  - rest
  - backend
---

# LAB — Build a REST API

> [!abstract] Objective
> Design and build a clean, consistent REST API in FastAPI: resource modeling, correct HTTP verbs and status codes, validation, pagination, and error handling. You'll demonstrate you understand API design principles, not just that you can return JSON from a route.

## Prerequisites
- [[Backend Engineering]] — the app layer.
- [[REST]] — the resource model and verbs.
- [[HTTP]] — status codes and semantics.
- [[API Design]] — naming, versioning, pagination.

## Goal
Build: a REST API for a simple resource (e.g. notes or tasks) with full CRUD, validation, pagination, filtering, and consistent error responses.

## Requirements
- [ ] Resource modeled with a clear schema (id, fields, timestamps).
- [ ] CRUD endpoints with correct verbs and status codes (200/201/204/404/400).
- [ ] Request validation via Pydantic.
- [ ] Consistent error response shape.
- [ ] Pagination (limit/offset or cursor).
- [ ] Filtering and sorting.
- [ ] OpenAPI docs generated automatically.

## Step-by-Step

### Step 1: Setup
```bash
mkdir rest-api && cd rest-api
python -m venv .venv && source .venv/bin/activate
pip install "fastapi[standard]"
```

### Step 2: Model and schemas
```python
from fastapi import FastAPI, HTTPException, Query
from pydantic import BaseModel, Field
from datetime import datetime, timezone
import uuid

app = FastAPI()

class NoteIn(BaseModel):
    title: str = Field(min_length=1, max_length=200)
    body: str = ""

class Note(NoteIn):
    id: str
    created_at: datetime

notes: dict[str, Note] = {}
```

### Step 3: Create and read
```python
@app.post("/notes", status_code=201)
def create(note: NoteIn):
    n = Note(id=str(uuid.uuid4()), created_at=datetime.now(timezone.utc), **note.model_dump())
    notes[n.id] = n
    return n

@app.get("/notes/{note_id}")
def get(note_id: str):
    if note_id not in notes:
        raise HTTPException(404, "note not found")
    return notes[note_id]
```

### Step 4: Update and delete
```python
@app.put("/notes/{note_id}")
def update(note_id: str, note: NoteIn):
    if note_id not in notes:
        raise HTTPException(404, "note not found")
    notes[note_id] = Note(id=note_id, created_at=notes[note_id].created_at, **note.model_dump())
    return notes[note_id]

@app.delete("/notes/{note_id}", status_code=204)
def delete(note_id: str):
    if note_id not in notes:
        raise HTTPException(404, "note not found")
    del notes[note_id]
```

### Step 5: List with pagination and filtering
```python
@app.get("/notes")
def list_notes(
    limit: int = Query(20, ge=1, le=100),
    offset: int = Query(0, ge=0),
    q: str | None = None,
):
    items = list(notes.values())
    if q:
        items = [n for n in items if q.lower() in n.title.lower()]
    return {"items": items[offset:offset+limit], "total": len(items), "limit": limit, "offset": offset}
```

### Step 6: Consistent errors
Add a global exception handler so every error has the same shape:
```python
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError

@app.exception_handler(RequestValidationError)
async def validation_handler(request, exc):
    return JSONResponse(status_code=422, content={"error": "validation_failed", "details": exc.errors()})
```

## Deliverables
- A working CRUD API with validation, pagination, filtering, and consistent errors.
- OpenAPI docs at `/docs`.
- A short note on your status-code and error conventions.

## Verification
- [ ] `POST /notes` returns 201 with the created note.
- [ ] `GET /notes/{id}` returns 200; a missing id returns 404.
- [ ] `PUT /notes/{id}` updates; `DELETE` returns 204.
- [ ] Invalid input returns 422 with a consistent error shape.
- [ ] Pagination returns the requested slice and a total.
- [ ] `/docs` renders the full API.

## Stretch Goals
- Add versioning (`/v1/notes`).
- Add rate limiting (see [[Rate Limiting]]).
- Add ETags or conditional requests for caching.

## Common Pitfalls
- Wrong status codes (200 for create, 200 for delete).
- Inconsistent error shapes across endpoints.
- No pagination — unbounded responses.
- Exposing internal IDs or stack traces in errors.
- Not validating input — trusting the client.

## Reflection Questions
- When would you use 204 vs 200 on delete?
- How do you decide between limit/offset and cursor pagination?
- What makes an API "consistent"?

---
> [!info] Related
> [[LAB — Implement Authentication]] · [[LAB — Load Test an API]] · [[REST]]
