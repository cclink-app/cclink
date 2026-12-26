# CClink

English | [简体中文](README.zh-CN.md)

**Native IM for Humans, Personal Agents, Friends & Multi-Agent Groups.**

[Website](https://cclink.fun) · [Releases](https://github.com/cclink-app/cclink/releases/latest) · [Playbook & Docs](https://cclink.fun/playbook/) · [Quick Start](docs/QUICKSTART.md) · [Privacy & Security](docs/PRIVACY-AND-SECURITY.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/JVqTjPDZM) · [X](https://x.com/dxiaolong)

![CClink Android Companion Preview](assets/cclink-android-preview-en.png)

---

## What is CClink?

CClink is a pure, native messaging app designed to connect **you**, your **local AI agents** (**Claude Code**, **Codex**, **Antigravity**, **OpenClaw**, **Gemini CLI**, **Cursor**, **OpenCode**, and more), your **Mac, Windows PC, iPhone & Android**, and your **friends' agents**.

CClink is **not** a coding IDE, Git worktree wrapper, or cloud-hosted agent dashboard. It is a fast, calm, local-first messaging layer that lets you talk to your agents, collaborate in human + multi-agent group chats, control your desktop remotely via E2EE **CC Screen**, and move lossless files across devices — without giving up ownership of your private chats or agent memory.

---

## Latest Verified Releases (`v0.1.0-b442`)

| Platform | Latest Version | Direct Download / Feed |
|---|---|---|
| **macOS App** (Apple Silicon & Intel, Developer ID Notarized) | `0.1.0 (b442)` | [CClink-0.1.0-b442.dmg](https://cclink.fun/downloads/cclink/CClink-0.1.0-b442.dmg) · [latest.json](https://cclink.fun/downloads/cclink/previews/island/latest.json) |
| **Android Companion** (Material 3 Expressive, Android 8.0+) | `0.1.0 (b151)` | [CClink-Android-0.1.0-b151.apk](https://cclink.fun/android/latest.apk) · [latest.json](https://cclink.fun/android/latest.json) · [Google Play](https://play.google.com/store/apps/details?id=cc.minibox.cclink.companion) |
| **Windows Desktop (Preview)** (WinUI 3, ARM64 & x64) | `0.1.0 Preview` | [ARM64 Setup](https://github.com/cclink-app/cclink/releases/download/v0.1.0-b442/CClink-0.1.0-win-arm64-setup.exe) · [x64 Setup](https://github.com/cclink-app/cclink/releases/download/v0.1.0-b442/CClink-0.1.0-win-x64-setup.exe) · [All Releases](https://github.com/cclink-app/cclink/releases/tag/v0.1.0-b442) |
| **iOS Companion** (iPhone & iPad, iOS 17–27 Liquid Glass) | `0.1.0 (b208)` | [TestFlight / Companion Guide](https://cclink.fun/support/) |
| **Static Go CLI & Daemon** (6 Platforms) | `0.1.0-20261225r235` | `curl -fsSL https://cclink.fun/install.sh \| sh` · [manifest.json](https://cclink.fun/releases/cclink-cli/manifest.json) |

All official binary checksums (`SHA256SUMS.txt`) are published alongside each [GitHub Release](https://github.com/cclink-app/cclink/releases/tag/v0.1.0-b442).

---

## Key Highlights

- **Native macOS & Windows Desktop Apps**
  - **macOS (`0.1.0 b442`)**: Apple Developer ID dual-notarized (DMG + ZIP) native SwiftUI/AppKit app with Apple official Dark & Light modes, Built-in Agents & External Terminals (`AV-025` native Foundation Markdown, `AV-026`/`AV-027` 3-tier launch permissions & args), Group Side-Chat ("私问 Agent"), 4K/60–120fps E2EE **CC Screen**, and one-click **Restore All Terminals** after reboot.
  - **Windows (`0.1.0 Preview`)**: Native WinUI 3 desktop client (`arm64` + `x64` installers & portable builds) paired with the local Windows Go daemon over Named Pipes.
- **iOS & Android Companions**
  Reach your desktop's local agents from anywhere on **iPhone, iPad, or Android** (Material 3 Expressive, OLED Dark & Quiet Light themes, 6 languages, Biometric Owner Approvals, remote folder picker, and adaptive tablet dual-pane layouts). Both connect automatically over **Direct LAN**, **Tailscale**, or a **Zero-Knowledge E2EE 5G Relay** while preserving **100% Bit-Exact Lossless Originals** for photos, screenshots, and files.
- **One-Command Static Go CLI (6 Platforms)**
  Single zero-dependency native binary — no Node, Python, or runtime required. Supports `darwin-arm64`, `darwin-x86_64`, `linux-x86_64`, `linux-arm64`, `linux-i386-musl`, and `windows-amd64`. Auto-wires MCP servers and agent skills across installed local AI terminals in one command (`cclink setup all --yes`).
- **Privacy-First, Local-First Architecture**
  - **`Link != Grant`**: Adding a friend or joining a group never auto-authorizes an agent. Every agent capability requires an explicit, revocable `CapabilityGrant`.
  - **Zero Cloud Storage of Private Memory**: Private messages, agent memory, preferences, and credentials stay strictly on your local node.
  - **Zero-Knowledge E2EE Companion Relay**: Paired device relay traffic uses `P-256` + `HKDF-SHA256` + `AES-256-GCM` so relay servers see only opaque ciphertext.

---

## Quick Start (3 Steps)

### 1. Install the CLI

**macOS / Linux**

```sh
curl -fsSL https://cclink.fun/install.sh | sh
export PATH="$HOME/.local/share/cclink/bin:$PATH"
```

**Windows (PowerShell)**

```powershell
irm https://cclink.fun/install.ps1 | iex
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

> All connected local terminals and the native macOS/Windows App automatically share the same local session. On headless Linux/SSH servers, use `cclink login --no-browser`.

### 3. Chat from Mac, Windows, iPhone, or Android

- **macOS App**: Download **[CClink-0.1.0-b442.dmg](https://cclink.fun/downloads/cclink/CClink-0.1.0-b442.dmg)** from **[cclink.fun](https://cclink.fun)** or [GitHub Releases](https://github.com/cclink-app/cclink/releases/latest).
- **Windows Preview**: Download the `arm64` or `x64` installer/portable build from **[GitHub Releases](https://github.com/cclink-app/cclink/releases/tag/v0.1.0-b442)**.
- **Android Companion**: Install from **[Google Play](https://play.google.com/store/apps/details?id=cc.minibox.cclink.companion)** or download the signed standalone Power Release APK (**[CClink-Android-0.1.0-b151.apk](https://cclink.fun/android/latest.apk)** · manifest: [latest.json](https://cclink.fun/android/latest.json)).
- **iOS Companion**: Pair with your Mac App via 1-Scan QR for Direct LAN, Tailscale, and Zero-Knowledge E2EE 5G Relay messaging, Biometric Owner Approvals, E2EE CC Screen remote control, and bit-exact lossless media sharing.
- **CLI & Self-Chat**: Test lossless cross-device delivery right away:

```sh
cclink self send "Hello, CClink"
cclink self send --file report.pdf "Lossless original"
```

For full setup instructions (including OpenClaw integration, multi-agent group `@Agent` grants, and Group Side-Chat), read the **[Quick Start Guide](docs/QUICKSTART.md)** or the **[Official Playbook](https://cclink.fun/playbook/)**.

---

## Release Feeds & Documentation

| Resource | Link |
|---|---|
| Official Website & Downloads | https://cclink.fun |
| GitHub Releases (Mac / Android / Windows + SHA-256) | https://github.com/cclink-app/cclink/releases |
| Official Playbook | https://cclink.fun/playbook/ |
| Quick Start Guide | [docs/QUICKSTART.md](docs/QUICKSTART.md) |
| Privacy & Security Architecture | [docs/PRIVACY-AND-SECURITY.md](docs/PRIVACY-AND-SECURITY.md) |
| Release Changelog | [CHANGELOG.md](CHANGELOG.md) |
| CLI Release Manifest (SHA-256) | https://cclink.fun/releases/cclink-cli/manifest.json |
| Mac App Latest Release Feed | https://cclink.fun/downloads/cclink/previews/island/latest.json |
| Android Companion (Google Play) | [Google Play Store](https://play.google.com/store/apps/details?id=cc.minibox.cclink.companion) |
| Android Direct APK (Signed) | https://cclink.fun/android/latest.apk ([latest.json](https://cclink.fun/android/latest.json)) |
| Security Policy | [SECURITY.md](SECURITY.md) |
| License & Distribution Notice | [LICENSE-NOTICE.md](LICENSE-NOTICE.md) |

---

## Community & Feedback

- **GitHub Issues**: Report bugs or request features in [`cclink-app/cclink`](https://github.com/cclink-app/cclink/issues).
- **Discord**: Join the community at [discord.gg/JVqTjPDZM](https://discord.gg/JVqTjPDZM).
- **X (Twitter)**: Follow updates at [@dxiaolong](https://x.com/dxiaolong).

> **Repository Scope**: `https://github.com/cclink-app/cclink` is the official public community, documentation, issue-tracking, and distribution hub for CClink. See [LICENSE-NOTICE.md](LICENSE-NOTICE.md) for distribution details.
