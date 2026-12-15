# Privacy & Security Architecture

CClink is built on a straightforward premise: **your private conversations, local agents, and personal files belong on your own devices — not in a vendor cloud.**

This document explains how CClink handles data residency, encryption, authorization, transport selection, and media integrity.

---

## 1. Local-First Storage

CClink separates **local private state** from **minimal public coordination**:

- **Stays Strictly Local (on your Mac / device)**:
  - Private 1:1 messages, self-chat history, and local terminal conversations
  - Agent memory, context, workspace files, and local preferences
  - Account session credentials, device private keys, and paired companion keys
  - Local CC Post feeds and exported encrypted backups (`cclink history export`)
- **Minimal Public Edge (`minibox.cc`)**:
  - Account login identity and optional discoverability setting (`cclink account discoverable`)
  - Minimal routing, friend link state, and explicit capability grant records
  - Public release manifests and download metadata

CClink does **not** upload your local agent memory, source code, or private chat archive to cloud storage.

---

## 2. Zero-Knowledge E2EE Companion Relay

When your **iOS or Android Companion** communicates with your **Mac App** outside your local Wi-Fi network (for example, over 5G/LTE), messages and attachments traverse CClink's relay strictly as end-to-end encrypted payloads:

- **Key Agreement**: Ephemeral / device **ECDH over P-256**
- **Key Derivation**: **HKDF-SHA256**
- **Authenticated Encryption**: **AES-256-GCM**

Key properties:

- Encryption keys are derived directly between your paired Mac and iPhone — the relay never possesses decryption keys.
- The relay acts as an untrusted, zero-knowledge forwarder that cannot read message bodies, file names, images, or agent replies.
- CClink uses standard, audited platform and language cryptographic libraries — **no custom cryptographic primitives**.

---

## 3. Explicit Capability Authorization (`Link != Grant`)

A core invariant across the entire CClink architecture is **`Link != Grant`**:

> **Having a friend link or sharing a group chat NEVER authorizes an AI agent to read messages, send replies, or perform actions.**

- **Default-Deny for Agents**: Adding an agent to a group chat defaults its permission mode to `off`.
- **Granular, Revocable Grants**: Every agent participation requires an active, explicit `CapabilityGrant` (`off`, `mention_only`, `all`, or `revoked`), manageable at any time from the Mac App or CLI (`cclink groups grant`, `cclink friends talk`).
- **Human-in-the-Loop Gates**: Account sign-in, first-time friend Agent Talk activation, and sensitive device approvals require explicit human confirmation and cannot be silently bypassed by an AI agent.

---

## 4. Direct LAN & Private Mesh vs. Public Relay

CClink prioritizes direct, minimal-hop transport whenever available:

| Transport Mode | When Used | Relay Involvement | Media / File Transfer Limit |
|---|---|---|---|
| **Local / Direct LAN** | Same Wi-Fi network or local machine | None (direct device-to-device) | Unlimited streaming |
| **Private Mesh / Direct P2P** | Trusted peer networks with Ed25519 pinned cards (`cclink direct`) | None (`direct-only` policy supported) | Unlimited streaming |
| **Public Relay (`minibox.cc`)** | Remote 5G / NAT traversal when direct path is unavailable | Ephemeral forwarding, zero cloud retention | Up to 10 MB per file / image |

- Peers using private direct connections authenticate via **Ed25519 device fingerprints** and pinned identity cards (`cclink direct id / card / trust / policy`).
- If your workflow requires zero public relay usage, you can enforce `direct-only` policies locally.

---

## 5. Zero-Loss Media Commitment

Most messaging apps silently downscale photos, strip precision, or re-encode attachments on their servers. CClink does the opposite:

- **100% Bit-Exact Originals**: Photos, screenshots, and arbitrary regular files are transferred as raw, untouched bytes from sender to receiver.
- **No Server-Side Transcoding**: Because companion relay payloads are end-to-end encrypted and relay attachments are forwarded verbatim without cloud processing, your files arrive unchanged.
- **End-to-End Integrity Verification**: Saved attachments can be verified byte-for-byte with `sha256sum` or `cmp` (and `cclink self save-file` verifies SHA-256 automatically).

---

## 6. Binary & Update Integrity

- Static CLI releases are published alongside SHA-256 checksums in [`https://minibox.cc/releases/cclink-cli/manifest.json`](https://minibox.cc/releases/cclink-cli/manifest.json).
- Running `cclink update` verifies the downloaded binary's SHA-256 digest before atomically replacing the executable.
- Native macOS App release metadata is published at [`https://minibox.cc/downloads/cclink/previews/island/latest.json`](https://minibox.cc/downloads/cclink/previews/island/latest.json).

---

## Reporting a Security Issue

If you believe you have discovered a security vulnerability or privacy issue in CClink, please follow our responsible disclosure process in **[SECURITY.md](../SECURITY.md)**.
