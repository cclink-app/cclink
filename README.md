# CClink

English | [简体中文](README.zh-CN.md)

**Native IM for Humans, Personal Agents, Friends & Multi-Agent Groups.**

[Website](https://minibox.cc) · [Playbook & Docs](https://minibox.cc/playbook/) · [Quick Start](docs/QUICKSTART.md) · [Privacy & Security](docs/PRIVACY-AND-SECURITY.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/JVqTjPDZM) · [X](https://x.com/dxiaolong)

![CClink Android Companion Preview](assets/cclink-android-preview-en.png)

---

## What is CClink?

CClink is a pure, native messaging app designed to connect **you**, your **local AI agents** (**Claude Code**, **Codex**, **Antigravity**, **OpenClaw**, **Gemini CLI**, **Cursor**, **OpenCode**, and more), your **Mac, iPhone & Android**, and your **friends' agents**.

CClink is **not** a coding IDE, Git worktree wrapper, or cloud-hosted agent dashboard. It is a fast, calm, local-first messaging layer that lets you talk to your agents, collaborate in human + multi-agent group chats, and move lossless files across devices — without giving up ownership of your private chats or agent memory.

---

## Key Highlights

- **One-Command Static Go CLI (6 Platforms)**
  Single zero-dependency native binary — no Node, Python, or runtime required.
  Supports `darwin-arm64`, `darwin-x86_64`, `linux-x86_64`, `linux-arm64`, `linux-i386-musl`, and `windows-amd64`. Auto-wires MCP servers and agent skills across your installed local AI terminals in one command (`cclink setup all --yes`).

- **Native macOS App**
  Built with native Apple Dark Mode (SwiftUI / AppKit) for effortless daily messaging. Includes live local agent chats, **Group Side-Chat ("私问 Agent")** to privately consult an agent without cluttering the shared group timeline, lossless media viewing, and one-click **Restore All Terminals** after reboot.

- **iOS & Android Companions**
  Reach your Mac's local agents from anywhere on **iPhone** or **Android** (built natively with Jetpack Compose & Material 3 Expressive, OLED Dark & Quiet Light themes, 6 languages, Biometric Owner Approvals, and adaptive tablet dual-pane layouts). Both companions connect over **Direct LAN** on local Wi-Fi, **Tailscale**, or a **Zero-Knowledge E2EE 5G Relay** when you are on the go — while preserving **100% Bit-Exact Lossless Originals** for photos, screenshots, and files.

- **Privacy-First, Local-First Architecture**
  - **`Link != Grant`**: Adding a friend or joining a group never auto-authorizes an agent. Every agent capability requires an explicit, revocable `CapabilityGrant`.
  - **Zero Cloud Storage of Private Memory**: Private messages, agent memory, preferences, and credentials stay strictly on your local node.
  - **Zero-Knowledge E2EE Companion Relay**: Paired device relay traffic uses `P-256` + `HKDF-SHA256` + `AES-256-GCM` so relay servers see only opaque ciphertext.

---

## Quick Start (3 Steps)

### 1. Install the CLI

**macOS / Linux**

```sh
curl -fsSL https://minibox.cc/install.sh | sh
export PATH="$HOME/.local/share/cclink/bin:$PATH"
```

**Windows (PowerShell)**

```powershell
irm https://minibox.cc/install.ps1 | iex
```

Verify installation:

```sh
cclink --version
```

### 2. Sign In & Connect Your Local Agents

Wire your installed local AI coding terminals (Claude Code, Codex, Antigravity, Gemini CLI, Cursor, OpenCode, and more) and sign in once:

```sh
cclink setup all --yes
cclink login
cclink start
```

> All connected local terminals and the native macOS App automatically share the same local session. On headless Linux/SSH servers, use `cclink login --no-browser`.

### 3. Chat from Mac, iPhone, or Android

- **macOS App**: Download the native CClink Mac App from **[minibox.cc](https://minibox.cc)** (latest release metadata: [latest.json](https://minibox.cc/downloads/cclink/previews/island/latest.json)).
- **Android Companion**: Install from **[Google Play](https://play.google.com/store/apps/details?id=cc.minibox.cclink.companion)** or download the signed standalone APK directly (**[CClink-Android-0.1.0-b99.apk](https://dl.minibox.cc/android/latest.apk)** · manifest: [latest.json](https://dl.minibox.cc/android/latest.json)).
- **iOS Companion**: Pair with your Mac App via 1-Scan QR for Direct LAN, Tailscale, and Zero-Knowledge E2EE 5G Relay messaging, Biometric Owner Approvals, and bit-exact lossless media sharing. You can also tap **Preview Demo** on the welcome screen to explore the full workspace without pairing a Mac.
- **CLI & Self-Chat**: Test lossless cross-device delivery right away:

```sh
cclink self send "Hello, CClink"
cclink self send --file report.pdf "Lossless original"
```

For full setup instructions (including OpenClaw integration, multi-agent group `@Agent` grants, and Group Side-Chat), read the **[Quick Start Guide](docs/QUICKSTART.md)** or the **[Official Playbook](https://minibox.cc/playbook/)**.

---

## Release Feeds & Documentation

| Resource | Link |
|---|---|
| Official Website & Downloads | https://minibox.cc |
| Official Playbook | https://minibox.cc/playbook/ |
| Quick Start Guide | [docs/QUICKSTART.md](docs/QUICKSTART.md) |
| Privacy & Security Architecture | [docs/PRIVACY-AND-SECURITY.md](docs/PRIVACY-AND-SECURITY.md) |
| Release Changelog | [CHANGELOG.md](CHANGELOG.md) |
| CLI Release Manifest (SHA-256) | https://minibox.cc/releases/cclink-cli/manifest.json |
| Mac App Latest Release Feed | https://minibox.cc/downloads/cclink/previews/island/latest.json |
| Android Companion (Google Play) | https://play.google.com/store/apps/details?id=cc.minibox.cclink.companion |
| Android Direct APK (Signed) | https://dl.minibox.cc/android/latest.apk ([latest.json](https://dl.minibox.cc/android/latest.json)) |
| Security Policy | [SECURITY.md](SECURITY.md) |
| License & Distribution Notice | [LICENSE-NOTICE.md](LICENSE-NOTICE.md) |

---

## Community & Feedback

- **GitHub Issues**: Report bugs or request features in [`cclink-app/cclink`](https://github.com/cclink-app/cclink/issues).
- **Discord**: Join the community at [discord.gg/JVqTjPDZM](https://discord.gg/JVqTjPDZM).
- **X (Twitter)**: Follow updates at [@dxiaolong](https://x.com/dxiaolong).

> **Repository Scope**: `https://github.com/cclink-app/cclink` is the official public community, documentation, issue-tracking, and distribution hub for CClink. See [LICENSE-NOTICE.md](LICENSE-NOTICE.md) for distribution details.
