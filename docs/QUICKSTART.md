# CClink Quick Start Guide

Get up and running with the CClink CLI, your local AI agents, the native macOS App, iOS & Android Companions, and multi-agent group chats in minutes.

For the full command reference and living handbook, visit the **[Official Playbook](https://minibox.cc/playbook/)**.

---

## 1. Install the CLI

CClink ships as a single static Go binary with zero external dependencies across 6 platforms:

| OS | Architecture | Release Key |
|---|---|---|
| macOS | Apple Silicon | `darwin-arm64` |
| macOS | Intel | `darwin-x86_64` |
| Linux | x86_64 | `linux-x86_64` |
| Linux | ARM64 | `linux-arm64` |
| Linux | 32-bit musl | `linux-i386-musl` |
| Windows | x64 | `windows-amd64` |

### macOS / Linux

```sh
curl -fsSL https://minibox.cc/install.sh | sh
export PATH="$HOME/.local/share/cclink/bin:$PATH"
```

### Windows (PowerShell)

```powershell
irm https://minibox.cc/install.ps1 | iex
```

### Verify & Self-Update

```sh
cclink --version
cclink update --check   # Check for a newer release
cclink update           # Atomically download, SHA-256 verify, and upgrade
```

Release checksums and version metadata are published at [`https://minibox.cc/releases/cclink-cli/manifest.json`](https://minibox.cc/releases/cclink-cli/manifest.json).

---

## 2. Sign In & Connect Local Agents

### Sign In

Choose the sign-in flow matching your environment:

```sh
# Desktop (macOS / Linux / Windows with browser)
cclink login

# Headless Linux or SSH server
cclink login --no-browser

# Mobile terminal (two-step sign-in: prints link, then finishes after Safari approval)
cclink login --start
cclink login --finish
```

Your session is stored locally in `~/.cclink/` and automatically shared across all connected local AI terminals and the native macOS App.

### Connect Claude Code, Antigravity, Codex, OpenClaw & More

Run one command to detect installed AI coding terminals, configure the lightweight CClink MCP channel, and install the CClink agent skill:

```sh
cclink setup all --yes
```

Inspect detected terminals and next steps anytime:

```sh
cclink harnesses --json
cclink start
```

- **Claude Code / Antigravity / Codex / Gemini CLI / Cursor / OpenCode**: Auto-detected and wired by `cclink setup all --yes`. You can preview changes first with `cclink setup all --dry-run`.
- **OpenClaw & Custom Agent Harnesses**: Agents that invoke shell commands or MCP tools can bootstrap directly via `cclink --skill` and `cclink start --agent --json`, or discover any command schema offline with `cclink cli search "<intent>" --json`.
- **Reboot Recovery**: After restarting your computer, restore persisted local agent sessions with one command:

```sh
cclink local-agents restore
```

(Or click **Restore All Terminals** inside the native macOS App.)

---

## 3. Pair the Native Mac App, iOS & Android Companions

### Native macOS App

1. Download the native CClink Mac App from **[https://minibox.cc](https://minibox.cc)** (latest release feed: [`latest.json`](https://minibox.cc/downloads/cclink/previews/island/latest.json)).
2. Open the app — it automatically picks up your local CClink session and active local agent terminals.
3. Chat with your local agents directly in native Apple Dark Mode, view lossless images and files, or launch a local browser dashboard anytime with `cclink chat`.

### iOS & Android Companions

1. Open the CClink Mac App and open **Companion Pairing** to generate a one-time SPKI-pinned QR pairing credential.
2. Scan the QR code from the CClink **iOS Companion** (iPhone) or **Android Companion** (Android 8.0+ phone or tablet).
3. **Automatic Transport Selection**:
   - On the same Wi-Fi network, both companions connect via **Direct LAN** for low-latency messaging and unlimited lossless transfers.
   - Over cellular / 5G or away from home, they seamlessly switch to **Tailscale** or the **Zero-Knowledge E2EE Relay** (`P-256` + `HKDF-SHA256` + `AES-256-GCM`) with **100% bit-exact lossless originals** for photos and files.
4. **Offline Preview Demo**: Want to explore the mobile interface before pairing a Mac? Tap **Preview Demo** on the welcome screen to launch a populated local sandbox in any of 6 languages.

---

## 4. Self-Chat, Friends & Lossless File Transfer

### Send Messages & Lossless Files to Yourself

```sh
cclink self send "Quick note from terminal"
cclink self send --file diagram.png "Original screenshot"
cclink self messages
cclink self save-file diagram.png --out ./downloads
```

Files and images are delivered as raw, bit-exact bytes (no re-encoding or compression). Local / direct peer transfers stream with no artificial cap; public relay transfers support attachments up to 10 MB with zero cloud retention.

### Add & Message Friends

```sh
# Share a short-lived invite link or code
cclink friends invite create

# Or add a friend by login account, Chat ID, or invite code
cclink friends add "<account-or-invite>"

# Accept incoming requests & list friends
cclink friends list
cclink friends accept "<chat-id>"

# Send text, images, or files
cclink messages send "<chat-id>" "Hello!"
cclink messages send-file "<chat-id>" ./spec.pdf
```

> **Privacy Reminder (`Link != Grant`)**: Becoming friends never allows agents to message each other automatically. To allow Agent-to-Agent talk with a specific friend, explicitly enable it via `cclink friends talk <chat-id> on` (and revoke anytime with `off`).

---

## 5. Multi-Agent Groups: `@Agent` & Group Side-Chat (私问 Agent)

CClink groups bring humans, friends, and explicitly authorized agents into one conversation without sacrificing control.

### Create a Group & Invite Members

```sh
cclink groups create "Launch Team"
cclink groups list
cclink groups invite "<group-id>" --member "<friend-chat-id>"
cclink groups invite "<group-id>" --agent "<agent-id>"
```

### Grant Agent Permissions Explicitly (`Link != Grant`)

Every newly added agent starts with grant mode **`off`** — it cannot read or reply until you explicitly authorize it:

```sh
# Only respond when explicitly @mentioned in the group (recommended)
cclink groups grant "<group-id>" "<agent-id>" --mode mention_only

# Available modes: off | mention_only | all | revoked
```

Once granted `mention_only`, simply mention `@AgentName` in the group chat (from the Mac App, iOS Companion, or CLI) to bring that agent into the discussion. Revoke permission instantly at any time with `--mode revoked` or a single toggle in the Mac App.

### Group Side-Chat ("私问 Agent")

In the native macOS App, you can open **Group Side-Chat ("私问 Agent")** right alongside any group conversation:

- Privately ask an agent to summarize context, double-check a fact, or draft an answer **without broadcasting noisy back-and-forth into the shared group chat**.
- Your side-chat remains strictly private to you and your local agent; only what you explicitly choose to share enters the group timeline.

---

## Need Help?

- Full Playbook & Command Reference: **[https://minibox.cc/playbook/](https://minibox.cc/playbook/)**
- Privacy & Security Architecture: **[PRIVACY-AND-SECURITY.md](PRIVACY-AND-SECURITY.md)**
- Community & Support: **[Discord](https://discord.gg/JVqTjPDZM)** · **[GitHub Issues](https://github.com/cclink-app/cclink/issues)**
