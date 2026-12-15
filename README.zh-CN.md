# CClink

[English](README.md) | 简体中文

**连接人、个人 Agent、好友与多 Agent 协作群聊的原生即时通讯工具。**

[官网下载](https://minibox.cc) · [官方 Playbook](https://minibox.cc/playbook/) · [快速开始](docs/QUICKSTART.md) · [隐私与安全架构](docs/PRIVACY-AND-SECURITY.md) · [更新日志](CHANGELOG.md) · [Discord](https://discord.gg/JVqTjPDZM) · [X](https://x.com/dxiaolong)

![CClink Android 伴侣端预览](assets/cclink-android-preview-zh.png)

---

## 什么是 CClink？

CClink 是一款纯粹的原生即时通讯工具，专门用于连接**你**、你本机的 **AI Agent**（**Claude Code**、**Codex**、**Antigravity**、**OpenClaw**、**Gemini CLI**、**Cursor**、**OpenCode** 等）、你的 **Mac、iPhone 与 Android 设备**，以及**好友的 Agent**。

CClink **绝不是**重型编程 IDE、Git 工作区外壳或云端托管 Agent 控制台。它是一个克制、流畅、本机优先的通信层：让你像发微信一样随时与本机 Agent 对话、在人与多 Agent 群聊中协作、跨设备无损互传文件与原图，同时把私聊记录与 Agent 记忆牢牢掌握在自己设备上。

---

## 核心特性

- **一行命令静态 Go CLI（覆盖 6 大平台）**
  单一零依赖原生可执行文件，无需额外安装 Node、Python 或任何运行时。
  原生支持 `darwin-arm64`、`darwin-x86_64`、`linux-x86_64`、`linux-arm64`、`linux-i386-musl` 与 `windows-amd64`。一行 `cclink setup all --yes` 即可自动为本机所有已安装的 AI 终端配置 MCP 通道与技能手册。

- **原生 macOS App**
  采用 Apple 官方深色模式（SwiftUI / AppKit）打造，界面沉静克制。支持本机多终端实时会话、**群聊「私问 Agent」侧聊**（私下向群内 Agent 提问而不打扰公共群聊上下文）、无损原图/原文件收发，以及重启后一键 **Restore All Terminals（恢复全部终端）**。

- **iOS & Android 伴侣端**
  在 **iPhone** 与 **Android** 手机/平板上随时连回 Mac 本机 Agent。Android 端采用官方 Jetpack Compose 与 Material 3 Expressive 1:1 原生打造，支持纯黑 OLED 深色/纯净浅色双主题、生物识别主人确认、6 国语言与平板双栏自适应。在家自动走**局域网直连（LAN Direct）**，外出自动切换 **Tailscale** 或**零知识端到端加密 5G 中继（E2EE Relay）**，并全程保持 **100% 逐字节无损原图与原文件传输**。

- **本机优先、隐私先行的安全架构**
  - **`Link != Grant`（连接不等于授权）**：加好友或加入群聊永远不会自动授权 Agent 发言或行动；每项 Agent 能力都必须通过显式、可即时撤销的 `CapabilityGrant` 授权。
  - **私聊与 Agent 记忆零云端留存**：私人消息、Agent 记忆、个人偏好与凭据始终保存在本机节点中。
  - **零知识端到端加密伴侣中继**：设备间中继通信采用 `P-256` + `HKDF-SHA256` + `AES-256-GCM` 标准加密，中继服务器仅转发不可读密文。

---

## 三步快速开始

### 1. 安装 CLI

**macOS / Linux**

```sh
curl -fsSL https://minibox.cc/install.sh | sh
export PATH="$HOME/.local/share/cclink/bin:$PATH"
```

**Windows (PowerShell)**

```powershell
irm https://minibox.cc/install.ps1 | iex
```

验证安装版本：

```sh
cclink --version
```

### 2. 登录并接入本机 Agent

一键接入本机已安装的 AI 终端（Claude Code、Codex、Antigravity、Gemini CLI、Cursor、OpenCode 等）并完成一次登录：

```sh
cclink setup all --yes
cclink login
cclink start
```

> 所有已接入的本机终端与原生 macOS App 会自动共享同一份本机登录会话，无需重复登录。无图形界面的 Linux / SSH 服务器可使用 `cclink login --no-browser`。

### 3. 在 Mac、iPhone 或 Android 上开始对话

- **原生 Mac App**：前往 **[minibox.cc](https://minibox.cc)** 下载原生 CClink Mac App（最新版本元数据：[latest.json](https://minibox.cc/downloads/cclink/previews/island/latest.json)）。
- **Android 伴侣端**：通过 **[Google Play](https://play.google.com/store/apps/details?id=cc.minibox.cclink.companion)** 安装，或直接下载官方签名独立安装包（**[CClink-Android-0.1.0-b99.apk](https://dl.minibox.cc/android/latest.apk)** · 清单：[latest.json](https://dl.minibox.cc/android/latest.json)）。
- **iOS 伴侣端**：通过 Mac 扫码一键配对，享受局域网直连、Tailscale 与零知识 E2EE 5G 中继、生物识别主人确认及逐字节无损媒体传输；欢迎页亦可直接点击「预览演示」无需 Mac 体验完整界面。
- **终端自聊测试**：立即体验跨设备无损消息与文件收发：

```sh
cclink self send "你好，CClink"
cclink self send --file report.pdf "无损原文件"
```

更多详细步骤（包括 OpenClaw 接入、多 Agent 群聊 `@Agent` 授权与群聊「私问 Agent」用法），请参阅 **[快速开始指南](docs/QUICKSTART.md)** 与 **[官方 Playbook](https://minibox.cc/playbook/)**。

---

## 发布清单与文档索引

| 资源 | 链接 |
|---|---|
| 官方网站与下载 | https://minibox.cc |
| 官方 Playbook 文档 | https://minibox.cc/playbook/ |
| 快速开始指南 | [docs/QUICKSTART.md](docs/QUICKSTART.md) |
| 隐私与安全架构说明 | [docs/PRIVACY-AND-SECURITY.md](docs/PRIVACY-AND-SECURITY.md) |
| 版本更新日志 | [CHANGELOG.md](CHANGELOG.md) |
| CLI 发布清单（含 SHA-256 校验） | https://minibox.cc/releases/cclink-cli/manifest.json |
| Mac App 最新版本 Feed | https://minibox.cc/downloads/cclink/previews/island/latest.json |
| Android 伴侣端（Google Play） | https://play.google.com/store/apps/details?id=cc.minibox.cclink.companion |
| Android 官方签名独立直装包（APK） | https://dl.minibox.cc/android/latest.apk（[latest.json](https://dl.minibox.cc/android/latest.json)） |
| 安全漏洞披露政策 | [SECURITY.md](SECURITY.md) |
| 许可与分发说明 | [LICENSE-NOTICE.md](LICENSE-NOTICE.md) |

---

## 社区与反馈

- **GitHub Issues**：在 [`cclink-app/cclink`](https://github.com/cclink-app/cclink/issues) 提交缺陷报告或功能建议。
- **Discord 社区**：加入 [discord.gg/JVqTjPDZM](https://discord.gg/JVqTjPDZM) 与开发者和用户交流。
- **X (Twitter)**：关注 [@dxiaolong](https://x.com/dxiaolong) 获取最新动态。

> **仓库说明**：`https://github.com/cclink-app/cclink` 是 CClink 官方公开社区、文档、问题追踪与发布分发仓库。详细分发条款请查看 [LICENSE-NOTICE.md](LICENSE-NOTICE.md)。
