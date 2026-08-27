---
title: "SSH"
type: concept
stage: "11 - DevOps"
difficulty: intermediate
status: learning
prerequisites:
  - "[[Linux Basics]]"
  - "[[TLS]]"
related:
  - "[[VPS Concepts]]"
tags:
  - concept
---

# SSH (Secure Shell)

## Definition
The standard protocol for securely accessing and administering remote servers over an encrypted channel, using key-based or password authentication.

## Why It Exists
Administering servers requires remote shell access. SSH provides encrypted, authenticated, remote login — replacing insecure protocols like Telnet that sent passwords in plaintext.

## How It Works
- **Asymmetric keys:** a keypair — the *public* key is installed on the server, the *private* key stays on the client.
- On connection, the server verifies the client's possession of the private key (or password).
- Traffic is encrypted; MITM prevented by host key verification.
- Port 22 by default.

```bash
# Generate a keypair
ssh-keygen -t ed25519

# Install the public key on the server
ssh-copy-id user@server

# Connect
ssh user@server
```

## Common Mistakes
- Leaving password auth enabled when you have keys.
- **Exposing the private key** or committing it to a repo.
- Wrong permissions on `~/.ssh` (should be 600/700).

## When To Use
Every remote server interaction, file transfer (`scp`/`rsync`), tunneling, and Git.

## Related Concepts
[[Linux Basics]] · [[TLS]] · [[VPS Concepts]] · [[Secrets Management]]

## Quiz
<details>
<summary>Why is a private key more secure than a password for server auth?</summary>
A keypair proves possession without transmitting a reusable secret: the private key never leaves the client, and guessing it is infeasible (large entropy) vs. brute-forcing a password.
</details>

---
> [!info] Next
> [[Nginx]] · Back to [[Software Architecture Roadmap]]
