# NASDroid

**Turn any Android phone into a local-first personal NAS & home media hub.**

Zero accounts. Zero subscriptions for local features. Zero cloud lock-in.

- **Website:** https://nasdroid.com
- **Security & 5-Minute Self-Audit:** https://nasdroid.com/security
- **Self-Host Relay Guide:** https://nasdroid.com/self-host
- **Community:** https://nasdroid.com/community
- **Google Play:** https://play.google.com/store/apps/details?id=com.nasdroid

---

## What is NASDroid?

NASDroid turns a spare (or daily) Android device into an always-ready personal file server, photo library, media hub, and AI-accessible local drive on your home network—with optional encrypted remote access via WebRTC P2P or a self-hosted relay.

### Key Capabilities

- **9 Standard Protocols Built In:** SMB 2.1, WebDAV (HTTP/HTTPS), S3-compatible API, SFTP, FTP/FTPS, DLNA/UPnP, OpenSubsonic, OPDS 1.2, and MCP (Streamable HTTP + OAuth 2.1).
- **Web Console & Installable PWA:** Browse, search, upload, batch-ZIP, and preview photos, videos, PDF, EPUB, Markdown, and code from any desktop, tablet, or phone browser—and add it directly to your Home Screen.
- **Instant Local Search:** On-device filename & metadata indexing with fast full-text queries (no cloud indexing, no uploads).
- **Encrypted Remote Access & Zero Lock-In:** Direct WebRTC P2P data transfers, LAN / IPv6 / Tailscale / WireGuard support, or your own unlimited open-source relay ([`nasdroid-app/nas-relay-edge`](https://github.com/nasdroid-app/nas-relay-edge)).
- **Local-First & Verifiable Privacy:** Zero user accounts, zero analytics/ads SDKs, and full auditability via our [Security & Self-Audit Guide](https://nasdroid.com/security).

---

## About This Repository

This repository is the public home for **NASDroid**:

- **[Releases](https://github.com/nasdroid-app/nasdroid/releases):** Signed APK releases and changelogs
- **[Issues](https://github.com/nasdroid-app/nasdroid/issues):** Bug reports, protocol compatibility feedback, and feature requests
- **[Discussions](https://github.com/nasdroid-app/nasdroid/discussions):** Spare-phone NAS setups, client playbooks, and Q&A

### Open-Source Boundary

| Repository | Scope | License |
|---|---|---|
| [`nasdroid-app/nas-relay-edge`](https://github.com/nasdroid-app/nas-relay-edge) | Standalone TLS 1.3 reverse-tunnel & STUN relay server (`nas-relay-edge`), wire protocol (`nas-proto`), mesh transport (`nas-mesh`), Docker/systemd/reverse-proxy templates, device compatibility matrix & client playbooks | **Apache-2.0 (Open Source)** |
| `nasdroid-app/nasdroid` (this repo) | Public releases, issue tracker, roadmap & community hub for the NASDroid Android app (app source remains closed source; local-first core is free with zero accounts/ads) | Public Hub |

---

## Support & Security

- General support: **support@nasdroid.com**
- Security disclosures: See [SECURITY.md](SECURITY.md) or email **security@nasdroid.com**
