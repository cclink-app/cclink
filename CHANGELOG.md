# Changelog

User-facing release highlights across the CClink CLI/Daemon, native macOS App, Android Companion, iOS Companion, and Windows Desktop Preview.

- **Website & Downloads**: https://cclink.fun
- **GitHub Releases (Installers + SHA-256)**: https://github.com/cclink-app/cclink/releases
- **CLI Release Manifest**: https://cclink.fun/releases/cclink-cli/manifest.json
- **Mac App Latest Feed**: https://cclink.fun/downloads/cclink/previews/island/latest.json
- **Android Companion (Google Play)**: [Google Play Store](https://play.google.com/store/apps/details?id=cc.minibox.cclink.companion)
- **Android Direct APK & Manifest**: https://cclink.fun/android/latest.apk · https://cclink.fun/android/latest.json
- **Playbook & Docs**: https://cclink.fun/playbook/

---

## `v0.1.0-b442` (2026-12-26)

### Native macOS App `0.1.0 (b442)` — Apple Developer ID Dual-Notarized (DMG + ZIP)

- **Built-In Agent & External Terminal Permission Modes (`AV-026` / `AV-027`)**: Fixed switching out of Full Trust, aligned Codex & Antigravity permission presets, preserved permission modes across terminal restarts, and added 3-tier launch args (Global / Folder / Terminal) plus 10/hr approval burst hints.
- **Native Apple Foundation Markdown Reading Polish (`AV-025`)**: Zero raw Markdown symbol leakage, clean list indentation, readable collapsed summaries for long agent replies, and smooth non-streaming final replies in "Chat" ("对话") mode.
- **1:1 Peer-Agent Sender Badge**: Clearly attributes peer-agent replies inside 1:1 conversations.
- **E2EE CC Screen 4K Remote Control & Streaming**: ScreenCaptureKit hardware capture, 1080B safe QUIC datagram framing, and clean `.bar` titlebar ergonomics during active screen sharing.
- **Bundled Hardened-Runtime CLI**: Ships with signed `cclink` Go daemon/CLI (`0.1.0-20261225r234`, compatible with live `r235+` upgrades).

### Android Companion `0.1.0 (b151)` — Power Release (Signed Direct APK)

- **Native M3E Reading Polish (`AV-025`)**: Clean Markdown rendering, readable collapsed summaries, and zero-jank scrolling on 120Hz displays.
- **Permission Modes & Biometric Safety Gate (`AV-026` / `AV-027`)**: Switch external terminal permission modes from Android with mandatory BiometricPrompt authentication before enabling Full Trust, plus localized biometric error feedback and 10/hr approval burst hints.
- **1:1 Peer-Agent Sender Badge**: Displays `"来自 <name>"` attribution badge on peer-agent messages in 1:1 chats.
- **Full M13 Experience Parity**: Plain-language high-risk approvals, remote Mac folder picker, quota-recovery auto-resume, unread queue edit/withdraw, 24h auto-archive, and E2EE CC Screen remote viewing/control.

### Windows Desktop `0.1.0 Preview` (ARM64 & x64 — Setup `.exe` + Portable `.zip`)

- **Native WinUI 3 Desktop Client**: Visual & feature parity with macOS across Built-in Agents, External Terminals, Friends, Multi-Agent Groups, CC Mail, and CC Screen, with native Windows titlebar ergonomics and non-streaming Chat mode.
- **Local Windows Go Daemon over Named Pipes**: Sub-millisecond local IPC (`~0.7ms`), full `AV-026`/`AV-027` permission & launch-args support, and zero firewall popups by default.
- **Dual-Architecture Distribution**: Verified `arm64` and `x64` Inno Setup installers and portable archives (`SHA256SUMS.txt` included).

### iOS Companion `0.1.0 (b208)`

- **Native Apple Foundation Markdown & Smooth 120Hz Timelines (`AV-025`)**: Pre-warmed cached rendering (`0.0049ms/msg`), readable collapsed summaries, and dramatic worst-frame reduction on physical iPhone/iPad.
- **Full M13 Companion Suite**: iPad 3-column ergonomics (`⌘N`, `⌘[`, `⌘]`, `⌘I`), plain-language approvals, remote folder browsing, quota-recovery reminders, unread queue edit/withdraw, 24h auto-archive, and 120Hz E2EE CC Screen remote control.

### Go Local Daemon & CLI `0.1.0-20261225r235`

- **Major Performance & Stability Overhaul**: Slashed idle daemon CPU from `40–90%` down to `0.1–0.3%`, cut RSS nearly in half, consolidated `cclink chat` loopback hosting directly into `cclinkd`, eliminated forwarder write amplification, and added `ETag 304` + `cclink-e2e-v3` HKDF-SHA256 session ratcheting.
- **Zero-Loss Agent Steering & QUIC Reliability**: Guaranteed user messages sent during active agent turns persist cleanly without disappearing, isolated 1:1 owner steers from group turns, and enforced fail-closed QUIC stream capability negotiation for seamless backward compatibility across iOS builds.

---

## Earlier Releases (`2026-12-02`)

### CLI `0.1.0-20261202r88` / Mac `0.1.0 (b314)` / Android `0.1.0 (b99)` / iOS `0.1.0 (b38)`

- Initial public release of the 6-platform static Go CLI, native macOS Dark Mode App with Group Side-Chat ("私问 Agent"), Material 3 Expressive Android Companion, and iOS Companion with Direct LAN + Zero-Knowledge E2EE Relay and 100% bit-exact lossless media transfer.
