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

## Explain It Yourself
> Without looking at the note, explain: "Why is a keypair more secure than a password for server auth, and how does the private key never leave the client?" Then explain why you should disable password auth on a server.

## Common Wrong Mental Models
- **Wrong:** "The private key is sent to the server to authenticate."
  **Correct:** The private key **never leaves the client**. The server proves the client holds the key via a challenge-response (signing a challenge with the private key), which the server verifies with the public key.
- **Wrong:** "A password is as secure as a key."
  **Correct:** A keypair proves possession without transmitting a reusable secret; guessing it is infeasible (large entropy) vs brute-forcing a password.
- **Wrong:** "SSH is only for remote shells."
  **Correct:** SSH is a secure transport used for remote shells, file transfer (scp/sftp), port forwarding, and Git over SSH.
- **Wrong:** "Leaving password auth enabled is harmless."
  **Correct:** Password auth invites brute-force attacks. Disable it and use key-based auth (plus fail2ban) for a hardened server.

## Scenarios

### Scenario 1: "A server is being brute-forced"
**Situation:** Thousands of failed login attempts.

**Reasoning:** Password auth is enabled and exposed.

**What you'd do:** Disable password auth (`PasswordAuthentication no`), use key-based auth, and add fail2ban. See the Case Study above.

### Scenario 2: "I need to connect to a server without a password prompt"
**Situation:** Automated deploys need non-interactive SSH.

**Reasoning:** Key-based auth lets a client authenticate without a password.

**What you'd do:** Generate a keypair, add the public key to `~/.ssh/authorized_keys`, and use the private key for auth.

### Scenario 3: "A private key has too-open permissions"
**Situation:** SSH refuses the key (`Permissions too open`).

**Reasoning:** SSH enforces least privilege — a world-readable key is a risk.

**What you'd do:** `chmod 600 ~/.ssh/id_rsa` so only the owner can read it.

## Progressive Exercises
1. **Beginner:** Generate a keypair and connect to a server with it.
2. **Intermediate:** Disable password auth and verify key-only login works.
3. **Advanced:** Set up fail2ban and harden the SSH config.
4. **Engineering:** Design the SSH strategy for a fleet of servers: key management, disabling passwords, and automated access.

## Reasoning Quiz
<details>
<summary>1. Why is a private key more secure than a password for server auth?</summary>
A keypair proves possession without transmitting a reusable secret: the private key never leaves the client, and guessing it is infeasible (large entropy) vs brute-forcing a password.
</details>

<details>
<summary>2. How does the server verify the client without the private key leaving the client?</summary>
Via challenge-response: the server sends a challenge, the client signs it with the private key, and the server verifies the signature with the public key. The private key never leaves the client.
</details>

<details>
<summary>3. Why disable password auth on a server?</summary>
Password auth invites brute-force attacks. Key-based auth is stronger and non-interactive; disabling passwords (plus fail2ban) hardens the server.
</details>

<details>
<summary>4. Why does SSH refuse a private key with open permissions?</summary>
SSH enforces least privilege — a world-readable key is a risk. `chmod 600` so only the owner can read it.
</details>

## Quiz
<details>
<summary>Why is a private key more secure than a password for server auth?</summary>
A keypair proves possession without transmitting a reusable secret: the private key never leaves the client, and guessing it is infeasible (large entropy) vs. brute-forcing a password.
</details>

---
> [!info] Next
> [[Nginx]] · Back to [[Software Architecture Roadmap]]
