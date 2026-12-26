# Security Policy

Security and privacy are foundational to CClink. We appreciate responsible reports from security researchers and community members.

---

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, Discord channels, or public social media posts.**

### Preferred Channel: GitHub Security Advisories

Submit a private report directly through GitHub Security Advisories:

- **Private Advisory Form**: https://github.com/cclink-app/cclink/security/advisories/new

### Alternate Contact (Private Triage Request)

If you cannot use GitHub Security Advisories, you may reach out to request a private security channel (without sharing exploit details publicly):

- **Discord**: https://discord.gg/JVqTjPDZM
- **X (Twitter)**: https://x.com/dxiaolong

---

## What to Include in Your Report

To help us reproduce and remediate the issue quickly, please include:

1. **Affected Component**: CLI, macOS App, Windows Desktop, iOS/Android Companion, or public edge (`cclink.fun`).
2. **Exact Version & Platform**: Output of `cclink --version` or the App build number, plus OS version.
3. **Clear Reproduction Steps**: Minimal steps or proof-of-concept demonstrating the issue.
4. **Impact Assessment**: What security boundary is affected (e.g., E2EE confidentiality, `Link != Grant` enforcement, local session isolation, binary integrity).
5. **Scrubbed Diagnostics Only**: Never include real session tokens, private keys, personal credentials, or unredacted private conversations.

---

## Disclosure & Response Process

- We aim to acknowledge receipt of valid security reports within **72 hours**.
- We will investigate, keep you updated on remediation progress, and coordinate a responsible disclosure timeline once a fix is released.
- Please act in good faith: avoid accessing other users' data, degrading public service availability (DoS/volumetric testing), or conducting social engineering against community members.

For details on CClink's security model, local-first storage, E2EE companion relay, and `Link != Grant` architecture, see [docs/PRIVACY-AND-SECURITY.md](docs/PRIVACY-AND-SECURITY.md).
