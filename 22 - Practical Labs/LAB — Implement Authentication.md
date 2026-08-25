---
title: "LAB — Implement Authentication"
type: lab
stage: "3 - Backend"
difficulty: medium
status: pending
prerequisites:
  - "[[Backend Engineering]]"
  - "[[Authentication]]"
  - "[[Password Hashing]]"
related:
  - "[[Authentication]]"
  - "[[Password Hashing]]"
  - "[[Sessions]]"
  - "[[JWT]]"
tags:
  - lab
  - backend
  - authentication
  - security
---

# LAB — Implement Authentication

> [!abstract] Objective
> Add real authentication to a FastAPI app: hash passwords correctly, issue and verify tokens, protect routes, and handle logout. You'll implement the two dominant approaches — session cookies and stateless JWTs — and understand the trade-offs, not just copy a library call.

## Prerequisites
- [[Backend Engineering]] — the app you're securing.
- [[Authentication]] — the concepts (identity, credentials, tokens).
- [[Password Hashing]] — why you never store plaintext.

## Goal
Build: a FastAPI app with user registration, login, password hashing, protected routes, and logout, supporting both session-cookie and JWT auth.

## Requirements
- [ ] Register a user with a hashed password (bcrypt/argon2).
- [ ] Login verifies the password and issues a credential.
- [ ] A protected route rejects unauthenticated requests with 401.
- [ ] A session-cookie flow with logout that invalidates the session.
- [ ] A JWT flow with expiry and signature verification.
- [ ] Never log or store plaintext passwords.

## Step-by-Step

### Step 1: Setup
```bash
mkdir auth && cd auth
python -m venv .venv && source .venv/bin/activate
pip install "fastapi[standard]" "passlib[bcrypt]" python-jose[cryptography]
```

### Step 2: Password hashing
```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(pw: str) -> str:
    return pwd_context.hash(pw)

def verify_password(pw: str, hashed: str) -> bool:
    return pwd_context.verify(pw, hashed)
```

### Step 3: User store and registration
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()
users: dict[str, str] = {}   # username -> hashed password

class Register(BaseModel):
    username: str
    password: str

@app.post("/register")
def register(body: Register):
    if body.username in users:
        raise HTTPException(400, "user exists")
    users[body.username] = hash_password(body.password)
    return {"ok": True}
```

### Step 4: Login with a session cookie
```python
import secrets
sessions: dict[str, str] = {}   # token -> username

@app.post("/login")
def login(body: Register):
    if body.username not in users or not verify_password(body.password, users[body.username]):
        raise HTTPException(401, "bad credentials")
    token = secrets.token_urlsafe(32)
    sessions[token] = body.username
    return {"token": token}
```

### Step 5: Protect a route
```python
from fastapi import Depends, Header

def require_auth(authorization: str = Header(...)):
    token = authorization.removeprefix("Bearer ")
    if token not in sessions:
        raise HTTPException(401, "not authenticated")
    return sessions[token]

@app.get("/me")
def me(user: str = Depends(require_auth)):
    return {"user": user}
```

### Step 6: Logout
```python
@app.post("/logout")
def logout(authorization: str = Header(...)):
    token = authorization.removeprefix("Bearer ")
    sessions.pop(token, None)
    return {"ok": True}
```

### Step 7: JWT variant
```python
from datetime import datetime, timedelta, timezone
from jose import jwt

SECRET = "change-me"
ALGO = "HS256"

def make_jwt(username: str) -> str:
    payload = {"sub": username, "exp": datetime.now(timezone.utc) + timedelta(hours=1)}
    return jwt.encode(payload, SECRET, algorithm=ALGO)

def verify_jwt(token: str) -> str:
    try:
        return jwt.decode(token, SECRET, algorithms=[ALGO])["sub"]
    except Exception:
        raise HTTPException(401, "invalid token")
```

## Deliverables
- A working register/login/protected-route/logout flow.
- Both a session-cookie and a JWT implementation.
- A short note on the trade-offs between the two.

## Verification
- [ ] `POST /register` creates a user; the stored value is a hash, not plaintext.
- [ ] `POST /login` with the right password returns a token.
- [ ] `GET /me` with a valid token returns the user.
- [ ] `GET /me` with no/invalid token returns 401.
- [ ] `POST /logout` invalidates the token; `/me` then returns 401.
- [ ] A JWT with a tampered signature is rejected.

## Stretch Goals
- Add refresh tokens with rotation.
- Add rate limiting on the login endpoint (see [[Rate Limiting]]).
- Store sessions in Redis so they survive a restart.

## Common Pitfalls
- Storing plaintext or unsalted hashes.
- Using a weak hash (MD5/SHA1) instead of bcrypt/argon2.
- Hardcoding secrets in source.
- Not checking token expiry.
- Returning 200 vs 401 inconsistently — leaks which usernames exist.

## Reflection Questions
- Why is bcrypt preferred over a fast hash like SHA-256?
- What are the trade-offs of sessions vs JWTs?
- How would you handle password reset securely?

---
> [!info] Related
> [[LAB — Build a REST API]] · [[LAB — Add Redis]] · [[Authentication]]
