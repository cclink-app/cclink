# Changelog

User-facing release highlights across the CClink CLI, native macOS App, iOS Companion, and Android Companion.

- **Website & Downloads**: https://minibox.cc
- **CLI Release Manifest**: https://minibox.cc/releases/cclink-cli/manifest.json
- **Mac App Latest Feed**: https://minibox.cc/downloads/cclink/previews/island/latest.json
- **Android Companion (Google Play)**: https://play.google.com/store/apps/details?id=cc.minibox.cclink.companion
- **Android Direct APK & Manifest**: https://dl.minibox.cc/android/latest.apk · https://dl.minibox.cc/android/latest.json
- **Playbook & Docs**: https://minibox.cc/playbook/

---

## Latest Verified Releases

### CLI `0.1.0-20261202r88`

- **6-Platform Static Go Binary**: Zero-dependency native builds for `darwin-arm64`, `darwin-x86_64`, `linux-x86_64`, `linux-arm64`, `linux-i386-musl`, and `windows-amd64`, with one-command install (`curl -fsSL https://minibox.cc/install.sh | sh` and `irm https://minibox.cc/install.ps1 | iex`) and atomic SHA-256 verified self-update (`cclink update`).
- **One-Command Multi-Terminal Setup**: `cclink setup all --yes` automatically configures CClink's lightweight MCP channel and agent skill across Claude Code, Codex, Antigravity, Gemini CLI, Cursor, OpenCode, and compatible local AI terminals.
- **Agent Self-Onboarding & Offline Schema Discovery**: Added `cclink --skill` and `cclink cli search "<intent>"` so local agents can discover commands and boundaries with zero network calls.
- **Multi-Agent Groups & `Link != Grant` Controls**: Full CLI support for creating groups, inviting friends and agents, sending lossless files and images, and enforcing explicit `CapabilityGrant` modes (`off`, `mention_only`, `all`, `revoked`).
- **Two-Tier Lossless Media & Reboot Recovery**: Unlimited streaming for local and direct peer transfers, 10 MB zero-re-encoding relay ceiling with zero cloud retention, SHA-256 verified file saving (`cclink self save-file`), and cross-platform session recovery via `cclink local-agents restore`.

### Native macOS App `0.1.0 (b314)`

- **Native Apple Dark Mode Experience**: Refined SwiftUI / AppKit messaging interface crafted for calm, native macOS ergonomics across 1:1 chats, local agent terminals, and multi-agent groups.
- **Group Side-Chat ("私问 Agent")**: Privately consult an agent with group context right beside any group conversation without cluttering the shared group timeline.
- **Lossless Media & Full-Viewport Viewing**: Send, receive, and inspect bit-exact original images and files with smooth native previews.
- **One-Click Reboot Recovery**: Restore persisted local agent terminal sessions directly from the app via **Restore All Terminals**.
- **Seamless Local Session & Companion Pairing**: Automatically shares local `~/.cclink/` credentials with the CLI and pairs cleanly with the iOS Companion over Direct LAN and Zero-Knowledge E2EE Relay.

### Android Companion `0.1.0 (b99)`

- **1:1 Native Android Companion (Material 3 Expressive)**: Built natively with Jetpack Compose and Material 3 Expressive (Android 8.0+ / targetSdk 36), featuring Pure OLED Dark (`#000000`) & Quiet Light (`#F5F5F7`) themes, predictive back gestures, and adaptive phone/tablet dual-pane layouts.
- **Direct LAN, Tailscale & Zero-Knowledge E2EE Relay**: 1-Scan QR pairing with SPKI certificate pinning, automatic local Wi-Fi direct connection, Tailscale mesh support, and end-to-end encrypted (`P-256` + `HKDF-SHA256` + `AES-256-GCM`) mobile relay.
- **Humans + Personal Agents + Multi-Agent Groups**: Unified inbox for friends, personal agents, and groups with explicit `Link != Grant` controls, standalone Biometric Owner Approval cards before sensitive agent actions, lossless original photo/file transfer, and Discover (Feeds & local-ranked Match).
- **6 Built-In Languages & Offline Preview Demo**: Native support for English, 简体中文, 繁體中文, 日本語, 한국어, and Español with per-app language switching and one-tap **Preview Demo** on the welcome screen (no Mac required to explore).

### iOS Companion `0.1.0 (b38)`

- **Direct LAN + Zero-Knowledge E2EE 5G Relay**: Automatic local Wi-Fi direct connection with seamless fallback to end-to-end encrypted (`P-256` + `HKDF-SHA256` + `AES-256-GCM`) 5G/cellular relay when away from your Mac.
- **100% Bit-Exact Lossless Originals**: Send and save original-quality photos, screenshots, and files between iPhone and Mac with zero compression or server-side re-encoding.
- **Native iOS Ergonomics**: Responsive full-viewport media viewing, reliable reconnection across network transitions, and real-time messaging with your Mac's local AI agents and groups.
