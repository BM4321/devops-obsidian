---
title: "Object Storage"
type: concept
stage: "12 - Cloud & Infrastructure"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Cloud Fundamentals]]"
  - "[[CDN]]"
  - "[[HTTP]]"
related:
  - "[[CDN]]"
  - "[[Managed Databases]]"
  - "[[Compute]]"
  - "[[Autoscaling]]"
tags:
  - concept
  - cloud
  - infrastructure
  - storage
---

# Object Storage

## Definition
**Object storage** is a storage model that stores data as **objects** (the data + metadata + a unique ID) in **buckets**, addressed over HTTP. The canonical example is **Amazon S3**. Unlike block storage (a raw disk attached to a server) or a database (structured, queryable), object storage is **flat, massively scalable, and cheap** — ideal for files, images, videos, backups, and static assets.

## Why It Exists
Traditional storage has limits: a **block volume** is tied to one server and has a size ceiling; a **database** is expensive and not meant for large binary blobs. Object storage solves this with **unlimited scale, high durability (11 nines), and low cost**, accessed via a simple HTTP API. It's the natural home for anything that is a **file** rather than a **row** — and it integrates with **CDNs** to serve that content fast and globally.

## Mental Model
Think of object storage as a **giant, flat, internet-accessible filing cabinet**:

- **Buckets** are the drawers (top-level containers, globally unique names).
- **Objects** are the files (data + metadata + a key/ID).
- There's **no folder hierarchy** — the "path" is just part of the object key (`avatars/user/123.png`).
- You access everything over **HTTP** (`GET/PUT/DELETE`), not a filesystem mount.
- It's **durable and cheap**, so you can store almost anything and forget about it.

## How It Works
```mermaid
flowchart LR
    App[Application] -->|PUT / GET / DELETE| API[S3-compatible API]
    API --> B[(Bucket)]
    B --> O1[Object: data + metadata + key]
    B --> O2[Object]
    B --> O3[Object]
    API --> Lifecycle[Lifecycle rules]
    Lifecycle --> Classes[Storage classes]
```
- **Buckets** hold objects; each object has a **key** (name), **data**, and **metadata** (content-type, custom tags).
- **HTTP API:** `PUT` to upload, `GET` to download, `DELETE` to remove. No filesystem mount.
- **Durability:** data is replicated across devices/AZs; S3 advertises 99.999999999% durability.
- **Lifecycle rules:** automatically transition objects between **storage classes** (hot → cold → archive) and expire/delete them.
- **CDN integration:** point a CDN at the bucket to serve objects from edge nodes near users.

### Storage classes (S3)
| Class | Use | Cost | Retrieval |
|-------|-----|------|-----------|
| **Standard** | Hot, frequently accessed | Higher | Instant |
| **Infrequent Access (IA)** | Rarely accessed but needed fast | Lower storage, retrieval fee | Instant |
| **Glacier / Archive** | Cold, long-term | Lowest | Minutes–hours |

## Example
The chat app stores **user avatars and uploaded images** in a bucket instead of on the app server's disk. The app uploads to the bucket, and the **CDN** serves the images to users from edge nodes. Old avatars are moved to a cheaper storage class after 90 days and deleted after a year via a lifecycle rule.

## Code Example
Upload and download with the AWS SDK (Python, boto3):
```python
import boto3

s3 = boto3.client("s3", endpoint_url=os.environ["S3_ENDPOINT"])

# Upload
s3.upload_file("avatar.png", "chat-assets", "avatars/user/123.png",
               ExtraArgs={"ContentType": "image/png"})

# Generate a public URL (or presigned URL for private objects)
url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": "chat-assets", "Key": "avatars/user/123.png"},
    ExpiresIn=3600,
)
```
A lifecycle rule (Terraform, see [[Terraform Concepts]]):
```hcl
resource "aws_s3_bucket_lifecycle_configuration" "chat" {
  bucket = aws_s3_bucket.chat.id
  rule {
    id     = "archive-old-avatars"
    status = "Enabled"
    transition {
      days          = 90
      storage_class = "GLACIER"
    }
    expiration { days = 365 }
  }
}
```

## Architecture Example
```mermaid
flowchart LR
    U[User] -->|GET image| CDN[CDN edge]
    CDN -->|cache miss| B[(Object storage bucket)]
    App[API] -->|PUT upload| B
    B -->|lifecycle| C[Archive class]
    CDN -->|serves cached| U
```
Users fetch images from the **CDN** (fast, global). On a cache miss, the CDN pulls from the **bucket**. The app uploads directly to the bucket. Lifecycle rules archive old objects to save cost.

## Tradeoffs
| Criterion | Object storage | Block storage | Database |
|-----------|---------------|---------------|----------|
| Access | HTTP API | Filesystem mount | SQL/query |
| Scale | Unlimited | Tied to one server | Sharded |
| Cost | Very low | Medium | High |
| Query | None (by key) | None | Rich |
| Best for | Files, static assets, backups | OS/DB disks | Structured data |
| Consistency | Strong (S3) | Strong | Strong |

## Common Mistakes
- **Storing files on the app server's disk** instead of object storage → lost on redeploy, can't scale horizontally.
- **Using a database for large blobs** → expensive, slow, bloats the DB.
- **Serving static assets without a CDN** → slow global access, hot-spotted origin.
- **No lifecycle rules** → paying Standard prices for cold data forever.
- **Public buckets with sensitive data** → data exposure. Use private buckets + presigned URLs.
- **Ignoring egress costs** — downloading from object storage costs money; a CDN reduces origin egress.

## When To Use
- **Static assets** (images, CSS/JS, videos) served to users.
- **User uploads** (avatars, attachments, documents).
- **Backups and archives** (cheap, durable, with lifecycle rules).
- **Data lakes** — large datasets for analytics.

## When NOT To Use
- **Structured, queryable data** → use a database.
- **Low-latency random access** to a mounted filesystem → use block storage.
- **Frequently updated small values** → a database or cache is better.
- **Data that must be private and rarely accessed** → still fine, but use presigned URLs, not public buckets.

## Related Concepts
- [[CDN]] — serves object storage content from the edge.
- [[Managed Databases]] — for structured data; object storage is for files.
- [[Compute]] — where your app runs and calls object storage.
- [[Backups]] — object storage is a great backup target.

## Case Study
The chat app's avatars and uploaded images used to live on the VPS disk — lost on redeploy and impossible to scale. The team moved them to an **object storage bucket**: the API uploads directly, the **CDN** serves them globally, and a **lifecycle rule** archives avatars older than 90 days to a cheaper class and deletes them after a year. The app server became **stateless** (no local files), which unlocked **horizontal autoscaling**. The lesson: offload files to object storage + CDN, keep the app stateless, and let lifecycle rules control cost.

## Quiz
<details>
<summary>1. How is object storage different from a database or block storage?</summary>
Object storage stores files as objects (data + metadata + key) in buckets, accessed over HTTP, with unlimited scale and very low cost. A database stores structured, queryable data; block storage is a raw disk mounted to one server. Object storage is for files, not rows or mounted filesystems.
</details>

<details>
<summary>2. Why does object storage integrate well with a CDN?</summary>
A CDN can cache and serve objects from edge nodes near users, so static assets load fast globally and the origin (bucket) only handles cache misses. This reduces latency and cuts egress costs from the bucket.
</details>

<details>
<summary>3. What are lifecycle rules and why do they matter?</summary>
Lifecycle rules automatically transition objects between storage classes (hot → cold → archive) and expire/delete them after a set time. They matter because they let you store cold data cheaply and avoid paying Standard prices forever for data you rarely access.
</details>

## Senior Engineer Challenge
> [!challenge] Senior Challenge
> Your chat app lets users upload large video files. You're storing them in a database as blobs and the DB is bloating and slow. Design the storage architecture for uploads, serving, and cost control, including how you'd handle large uploads and private content.

<details>
<summary>Reference approach</summary>
Move videos to **object storage**, not the DB. For large uploads, use **presigned URLs** so the client uploads directly to the bucket (bypassing your API and avoiding timeouts) and **multipart uploads** for reliability. Store only the object key + metadata in the database. For **private content**, keep the bucket private and issue short-lived **presigned GET URLs** so only authorized users can download. Serve public content through a **CDN** to cut latency and egress. Use **lifecycle rules** to move old videos to cheaper storage classes and expire them. The senior answer: object storage for the bytes, the DB for the metadata, presigned URLs for auth, a CDN for delivery, and lifecycle rules for cost.
</details>

---
> [!info] Next
> [[Autoscaling]] · Back to [[Software Architecture Roadmap]]
