---
title: "Pagination"
type: concept
stage: "5 - API Design"
difficulty: intermediate
status: learning
prerequisites:
  - "[[API Design]]"
  - "[[REST]]"
  - "[[SQL]]"
  - "[[Indexes]]"
related:
  - "[[REST]]"
  - "[[API Design]]"
  - "[[Caching]]"
tags:
  - concept
  - api
---

# Pagination

> [!abstract] One-line summary
> Pagination is how an API returns a **large collection** in bounded slices — choosing between offset and cursor strategies that trade stability, efficiency at depth, and consistency under concurrent writes.

## Definition

Pagination splits a query result into pages so the client fetches only what it needs, in a bounded request size. It answers: "given this collection, return items *after the one I have*, ordered consistently." The two dominant strategies are **offset/limit** and **cursor (keyset/token)** pagination.

## Why It Exists

A channel with 50,000 messages can't (and shouldn't) return all at once: memory, bandwidth, client rendering, and latency all blow up. Even more important is **correctness and stability**: as messages are added while a client scrolls, naive pagination skips or duplicates rows. Pagination also exists because of **performance** — deep `OFFSET` scans become pathological, and offset-based listing is unstable under writes.

## Mental Model

- **Offset/limit** is like reading a book by *page number*: "give me page 20." If a page is inserted in the middle, every page number shifts, and you re-read old content (or miss new content).
- **Cursor** is like reading a book **by bookmark**: "start *after* this exact spot." You always continue from where you left off, so inserts/deletes don't shift your position — you just keep reading forward.

```mermaid
flowchart LR
    subgraph Offset
        O[GET /messages?offset=20&limit=10]
        O --> |"skips 20, unstable under writes"| O2[page 20..29]
    end
    subgraph Cursor
        C[GET /messages?cursor=TOKEN&limit=10]
        C -->|"after that exact row"| C2[next page]
    end
```

## How It Works

### Offset/limit
```
GET /messages?offset=0&limit=20   → rows 0..19
GET /messages?offset=20&limit=20  → rows 20..39
```
Implementation often `LIMIT n OFFSET o`. Problems:
1. **Deep-page cost** — to get offset 1,000,000 the DB must scan and discard 1M rows (O(n) per page; O(n²) to page through everything).
2. **Unstable** — a new message inserted at the top shifts all offsets; a client scrolling sees duplicates or misses rows.

### Cursor (keyset) pagination
- Server returns a token encoding "the position of the last item I gave you."
- Next request: `WHERE (ts, id) < (cursor_ts, cursor_id) ORDER BY ts DESC, id DESC LIMIT n`.
- Works well when ordered by a **unique, sortable key** — typically `(timestamp, id)` composite so ties don't cause misses.
- The cursor token can be opaque (server encodes/validates the position).

```sql
-- cursor approach: only n rows scanned
SELECT * FROM messages
WHERE conversation_id = $1
  AND (ts, id) < ($cursor_ts, $cursor_id)
ORDER BY ts DESC, id DESC
LIMIT 10;
```

```sql
-- offset approach: scans 1,000,010 rows to drop the first 1M
SELECT * FROM messages
WHERE conversation_id = $1
ORDER BY ts DESC, id DESC
LIMIT 10 OFFSET 1000000;
```

### Pitfalls
- **Ordering without a unique tiebreaker** → misses/duplicates on ties.
- **Cursor the client can tamper with** → validate or make opaque.
- **Non-stable sort key** (e.g. ordering by `text`) → non-deterministic paging.
- **Filtering after pagination** → filtering must happen in the query, not after slicing.

## Example

Chat app: reading messages in a channel, newest first.

```
GET /api/v1/conversations/42/messages?limit=20
→ { "items": [...newest 20...], "next_cursor": "eyJ0cyI6...", "has_more": true }

GET /api/v1/conversations/42/messages?cursor=eyJ0cyI6...&limit=20
→ older 20, etc.
```

The cursor encodes `(ts, id)` of the last returned message. As new messages arrive, they never shift the cursor position, so a user scrolling down sees no duplicates.

## Code Example

Python/FastAPI + cursor:

```python
import base64, json
from fastapi import FastAPI, Query
from typing import Optional

app = FastAPI()

def decode_cursor(c: Optional[str]):
    if not c:
        return (2**63, 0)
    return tuple(json.loads(base64.urlsafe_b64decode(c.encode())))

def encode_cursor(ts, mid):
    return base64.urlsafe_b64encode(
        json.dumps([ts, mid]).encode()).decode()

@app.get("/conversations/{cid}/messages")
def list_messages(cid: int, limit: int = Query(20, le=100),
                  cursor: Optional[str] = None):
    ts, mid = decode_cursor(cursor)
    rows = query(
        "SELECT ts, id, text FROM messages "
        "WHERE conversation_id=%s AND (ts,id)<(%s,%s) "
        "ORDER BY ts DESC, id DESC LIMIT %s",
        cid, ts, mid, limit + 1,
    )
    has_more = len(rows) > limit
    items = rows[:limit]
    next_cursor = encode_cursor(items[-1][0], items[-1][1]) if has_more else None
    return {"items": items, "next_cursor": next_cursor, "has_more": has_more}
```

TypeScript consumer loop:

```ts
async function fetchAllMessages(convId: string) {
  const out = [];
  let cursor;
  do {
    const res = await fetch(
      `/conversations/${convId}/messages?limit=50` +
        (cursor ? `&cursor=${cursor}` : "")
    ).then((r) => r.json());
    out.push(...res.items);
    cursor = res.next_cursor;
  } while (cursor);
  return out;
}
```

## Architecture Example

Pagination lives on the read path and must use the **index** that makes it fast:

```mermaid
flowchart LR
    Client --> API[API node]
    API -->|"cursor → (ts,id)"| Q["SQL: WHERE (ts,id)<(c) ORDER BY ts DESC,id DESC LIMIT n"]
    Q --> Idx[(Composite Index: conversation_id, ts, id)]
    Idx --> DB[(PostgreSQL)]
```

The composite index `(conversation_id, ts, id)` is what makes cursor paging O(page) instead of O(offset).

## Tradeoffs

| Criterion | Offset | Cursor |
|-----------|--------|--------|
| Deep-page speed | Bad (O(n)) | Good (O(page)) |
| Stability under concurrent writes | Poor (shifts) | Good |
| Jump to "page 50" | Easy (offset=1000) | Awkward (needs full walk) |
| Random access to position | Yes | No (only forward) |
| Ordering flexibility | Any sort key | Needs stable unique key |
| Complexity | Trivial | More code, opaque token |

| Criterion | Assessment | Notes |
|-----------|-----------|-------|
| Cost | Low | Index + small code |
| Complexity | Medium | Cursor encode/decode |
| Performance | High | O(page) for cursor |
| Scalability | High | Deep pages don't degrade |
| Reliability | High | Stable under writes |
| Security | Medium | Validate/tamper-proof cursor |
| Operational burden | Low | One index + endpoint |
| Dev experience | Medium | Client loop vs simple offset |

## Common Mistakes

- **`OFFSET` for deep pagination** → O(n) scans; the classic "channel grows, scrolling slows" bug.
- **Ordering by a non-unique key** → ties cause missed/duplicated rows.
- **Exposing tamperable cursor values** → encode/opaque + validate.
- **Filtering *after* pagination** → items "missing" that should have matched.
- **Cursor the client can game** (fetching into the future) → DoS.
- **Not returning `has_more`/`next_cursor`** → clients can't page reliably.
- **Ordering by a value that changes** (e.g. "last activity") → instability.

## When To Use

- **Offset/limit:** small collections, admin dashboards, or where random page access is needed.
- **Cursor/keyset:** large, ever-growing, append-heavy collections (messages, feeds, events) with a natural sort key — chat message history is textbook.

## When NOT To Use

- Offset for **huge, concurrent, append-heavy** data (messages) — use cursor.
- Cursor when you need **jump-to-page-N** for an admin report — offset is more ergonomic.
- Pagination at all when the client truly needs the whole set under a threshold (but cap it).

## Related Concepts
[[REST]] · [[API Design]] · [[Indexes]] · [[SQL]] · [[Caching]] · [[Query Optimization]]

## Case Study

The chat app's message list is the canonical cursor-pagination case. V1 used `?offset=0&limit=20`. As the "general" channel grew to ~300k messages, scrolling to the top took seconds (offsets re-scan). Worse, when a user was mid-scroll and a new message arrived, the offset shifted and they saw a duplicate of the message above.

The fix: `GET /conversations/{id}/messages?cursor=TOKEN&limit=20` ordered by `(ts, id) DESC`, backed by a composite index `(conversation_id, ts, id)`. Scrolling became stable (no duplicates even as messages arrive), deep history loads in constant per-page time, and the token is a signed/opaque blob so clients can't fabricate positions. Both backward and forward pagination use the same cursor model.

## Quiz

<details>
<summary>1. Why does deep `OFFSET` pagination get slower and slower?</summary>
To reach row N the database must **scan and discard N rows** before returning the page — O(N) per page, O(N²) to walk everything. Cursor (keyset) uses the index to start *at* the position, O(page) each time.

</details>

<details>
<summary>2. A new message arrives while a user scrolls the chat down. What happens with offset pagination? With cursor?</summary>
With offset, the new message shifts every subsequent page → the user may see a **duplicate or miss** a message. With cursor, the position is anchored to the last-seen `(ts,id)`, so new arrivals never shift the client's position — no duplicates.

</details>

<details>
<summary>3. You order messages by `ts` only. Why might pagination miss messages?</summary>
`ts` is rarely unique — several messages can share the same timestamp. Without a **unique tie-breaker** (like `id` in `(ts, id)`), the cursor "after this ts" can land in the middle of a tie group, **skipping rows**. Use a composite, unique ordering key.

</details>

<details>
<summary>4. When is offset pagination a reasonable choice despite its flaws?</summary>
For small, bounded collections or **admin/dashboard** views where you want "jump to page N" and the dataset is modest. When the set is large or append-heavy (like chat history), cursor is required.

</details>

<details>
<summary>5. Why should the cursor token be opaque and validated rather than a raw number?</summary>
A raw/visible position lets clients **tamper** (skip ahead, fabricate positions) and can expose internal data. An opaque, signed/encoded token is validated server-side, so tampering is detected and the position can't be misused.

</details>

## Senior Engineer Challenge

> [!challenge] Senior Challenge
> The product wants **bidirectional scrolling**: users must be able to scroll *up* to load older messages *and* *down* to load newer ones, all while live messages stream in via [[WebSockets API]] and get inserted at the top.
> Design the cursor scheme that supports both directions, and specify how the client merges live-arriving messages with paged results without duplicates. Consider: two cursors (before/after) vs a single anchor; how a newly inserted message interacts with a "down" cursor; when to refetch vs insert-locally; and how the composite index `(conversation_id, ts, id)` serves both directions. Write the contract and the reasoning.

---
> [!info] Next
> [[Idempotency]] · Back to [[Software Architecture Roadmap]]
