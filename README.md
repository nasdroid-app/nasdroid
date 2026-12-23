<div align="center">
  <h1>NASDroid — Turn Any Android Phone into a Private NAS Server</h1>
  <p><strong>No root · No Termux · Zero accounts · 9 native Rust protocols · Local AI MCP Server · WebRTC P2P</strong></p>
  <p>
    <a href="https://nasdroid.com"><strong>Website</strong></a> ·
    <a href="https://nasdroid.com/releases"><strong>Download &amp; SHA-256 (v1.1.0)</strong></a> ·
    <a href="https://nasdroid.com/security"><strong>5-Min Packet Audit</strong></a> ·
    <a href="https://nasdroid.com/self-host"><strong>Self-Host Relay</strong></a> ·
    <a href="README.zh-CN.md"><strong>简体中文</strong></a>
  </p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://nasdroid.com/assets/screenshots/web-files-dark.webp" />
    <img alt="NASDroid Web Console — manage files, stream video, and browse photos stored on an unrooted Android phone NAS" src="https://nasdroid.com/assets/screenshots/web-files-light.webp" width="840" />
  </picture>
</p>

> **Disambiguation:** Looking for [`boswelja/NASdroid`](https://github.com/boswelja/NASdroid) (the archived Android remote-control client for TrueNAS)? Different project — **NASDroid (`nasdroid.com`)** runs *on the Android phone itself* as a standalone Rust NAS server.

---

## Your Drawer Phone Is Already a Silent, Fanless Micro-Server (With a Built-In UPS)

That old Pixel, Galaxy, Xiaomi, or Xperia collecting dust in your drawer has fast UFS flash storage, Wi-Fi 6, USB-C, **0 dBA fanless silence**, minimal idle power draw, and a built-in battery that rides out short power outages.

Normally, turning an unrooted phone into a real home server means fighting Termux phantom-process killers, wrestling with wake-locks, and gluing five brittle apps together. **NASDroid compiles a full multi-protocol Rust storage engine into one normal Android APK** (`Android 8.0+ arm64-v8a`) — pick a folder (or plug in a USB-C SSD via a PD hub), tap **Start**, and mount it everywhere in 60 seconds.

| | Spare Phone + **NASDroid** | Entry 2-Bay NAS + Drives | Spare Phone + Termux DIY |
|---|---|---|---|
| **Upfront hardware cost** | **$0** (already in your drawer) | $350 – $550 | $0 |
| **Idle power & noise** | **Low idle (~1–2 W screen-off, phone only) · 0 dBA** | 15–28 W · 25–32 dBA hum | Low idle · 0 dBA |
| **Power-outage UPS** | **Built-in battery (6–12 hrs)** | Costs +$100 external UPS | Built-in battery |
| **Setup time** | **60 seconds (1 APK, no root)** | 45+ minutes | Half a weekend + wake-lock pain |
| **Built-in protocols** | **9** (SMB, WebDAV, S3, SFTP, FTPS, DLNA, OpenSubsonic, OPDS, **AI MCP**) + PWA | SMB, WebDAV, SFTP, DLNA (no native MCP) | Whatever daemons survive Android OOM |
| **RAID parity / 40 TB arrays** | **No** (single phone / USB SSD — back up via Restic) | **Yes** (RAID 1 / SHR / ZFS) | No |

### Architecture at a Glance

```text
┌─────────────────────────────────────────────────────────────────────────┐
│  Android Phone (Android 8.0+ arm64-v8a · NO ROOT · Silent · 0 accounts) │
│                                                                         │
│  [Internal Flash / SD Card / USB-C PD External SSD]                     │
│         │                                                               │
│  [Embedded Rust Core: VFS + Local FTS + Offline CJK OCR + Offline ASR]  │
│    ├── :8080 / :8443  Web Console PWA · WebDAV (/dav/) · S3 (/s3/)      │
│    │                  Model Context Protocol (/mcp) · OpenSubsonic      │
│    │                  OPDS 1.2 (/opds) · DLNA/UPnP (/dlna/device.xml)   │
│    └── :4450 SMB 2.1  ·  :2222 SFTP  ·  :2121 FTP/FTPS                  │
└─────────┬──────────────────┬───────────────────────┬────────────────────┘
          │ 1. Home LAN      │ 2. Browser Direct     │ 3. Anywhere HTTPS
          ▼ (0 WAN bytes)    ▼ (0 relay data bytes)  ▼ (Zero lock-in)
   Finder / Explorer /    WebRTC DataChannel     Tailscale / IPv6 / OR
   Infuse / KOReader /    DTLS/SCTP "nas-data"   Self-Hosted nas-relay-edge
   Claude / Restic        (`crates/nas-p2p`)     (~4 MB Apache-2.0 Rust bin)
```

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://nasdroid.com/assets/screenshots/android-drive-dark.webp" />
    <img alt="NASDroid Android app — storage and folder management" src="https://nasdroid.com/assets/screenshots/android-drive-light.webp" width="260" />
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://nasdroid.com/assets/screenshots/android-share-dark.webp" />
    <img alt="NASDroid Android app — 9 built-in NAS protocols" src="https://nasdroid.com/assets/screenshots/android-share-light.webp" width="260" />
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://nasdroid.com/assets/screenshots/pwa-files-dark.webp" />
    <img alt="NASDroid installable PWA on iPhone and iPad" src="https://nasdroid.com/assets/screenshots/pwa-files-light.webp" width="260" />
  </picture>
</p>

---

## When to Use (and When NOT to Use) NASDroid

- **Do NOT use NASDroid** if you need 40 TB of ZFS/RAID-Z2 parity, 10GbE video-editing scratch disks, or a 20-container Docker `*arr` / Jellyfin GPU-transcoding homelab — buy a dedicated mini-PC or multi-bay NAS for that.
- **DO use NASDroid** when you want an always-on, silent, low-power personal server for **private Obsidian sync**, **Claude/Cursor local MCP document search**, **Infuse/Smart TV movie streaming**, **CarPlay lossless FLAC (OpenSubsonic)**, **Kindle/Boox wireless e-books (OPDS)**, **encrypted laptop Restic backups**, or a **pocket travel / camera-dump NAS** using hardware you already own.

---

## Download & Verify (`v1.1.0` · Android 8.0+ `arm64-v8a`)

Both builds share the exact same Rust NAS engine, security boundaries (`android:allowBackup="false"`, 13 auditable manifest permissions, **0 Firebase / Crashlytics / Analytics SDKs**), and Web Console — the only difference is the on-device AI runtime:

| Edition | Size | Best For |
|---|---|---|
| **Standalone Offline APK** *(recommended for sideloading)* | **26.9 MB** | Works on any `arm64-v8a` Android 8.0+ phone with **zero Google Play Services** (including LineageOS / GrapheneOS / older spare phones). Bundles offline EN/ZH/JA/KO OCR + optional on-demand offline speech-to-text models. |
| **Standard APK (ML Kit)** | **15.9 MB** | Smaller base install for Google Play Services devices using ML Kit OCR & system speech recognition. |

- **Official Releases & Direct Downloads:** **[nasdroid.com/releases](https://nasdroid.com/releases)**
- **GitHub Changelog & Checksums:** **[Releases (`v1.1.0`)](https://github.com/nasdroid-app/nasdroid/releases)**

<details>
<summary><strong>Verify <code>v1.1.0</code> SHA-256 checksums locally</strong></summary>

```text
0626d299ba800f327b269ab86ceb8d004a019b12abf2862bc688cb15d8f89510  nasdroid-v1.1.0-offline.apk
c9a0b57e6afca1291da0bcec10675a85f6922f389e04920c835f7c69e635dcf5  nasdroid-v1.1.0-standard.apk
```

Full signed checksum manifest: [`https://downloads.nasdroid.com/sha256sums.txt`](https://downloads.nasdroid.com/sha256sums.txt)
</details>

---

## 9 Built-In Standard Protocols (+ Web Console PWA)

Every protocol runs natively inside NASDroid's embedded Rust core on unprivileged ports (no root required):

| Protocol | Default LAN Endpoint | What People Actually Use It For | Popular Clients |
|---|---|---|---|
| **Web Console & PWA** | `http://<ip>:8080` / `https://<ip>:8443` | Browse, upload, stream video/photos, read PDF/EPUB/Markdown, install as iOS/Android app | Chrome, Safari (`Add to Home Screen`), Edge |
| **SMB 2.1** | `smb://<ip>:4450/NASDroid` | Fast LAN network drive & 4K local playback | macOS Finder (`⌘K`), Windows Explorer (`netsh` bridge), Infuse, Kodi |
| **WebDAV (HTTP/HTTPS)** | `https://<ip>:8443/dav/` | Cross-platform folder sync & remote mounting | Obsidian (Remotely Save), macOS Finder, RaiDrive, Infuse |
| **Model Context Protocol (MCP)** | `http://<ip>:8080/mcp` (remote: `https://<host>/mcp`) | Let AI assistants search & read private local docs with folder exclusions & scoped tokens | Claude Desktop, Cursor, Windsurf, OAuth 2.1 / Bearer MCP clients |
| **S3-Compatible API** | `http://<ip>:8080/s3/` | Encrypted incremental backups & CLI syncing (`force_path_style`) | Restic, rclone, Duplicati, Obsidian |
| **SFTP** | `sftp://<user>@<ip>:2222/` | Encrypted file transfer & scripted sync | Cyberduck, Termius, WinSCP, FileZilla |
| **FTP / FTPS** | `ftpes://<ip>:2121/` | Wireless field camera photo dump & legacy devices | Sony/Canon Wireless FTP, FileZilla, Transmit |
| **DLNA / UPnP** | Auto-discovered on Wi-Fi (`/dlna/device.xml`) | Direct movie & photo playback on living-room TVs | Smart TVs, Apple TV, VLC, Kodi |
| **OpenSubsonic** | `http://<ip>:8080` | Personal lossless FLAC music streaming + offline car cache | Symfonium, Amperfy (iOS/CarPlay), Feishin, Stream Music |
| **OPDS 1.2** | `http://<ip>:8080/opds` | Wireless e-book & comic catalog for e-ink readers | KOReader (Kindle/Boox), Moon+ Reader, PocketBook, Panels |

---

## Practical Setup Playbooks (No Fluff, Copy-Paste Ready)

Real step-by-step setups covering the hardware and OS gotchas most guides gloss over:

1. **[How Not to Build a "Spicy Pillow": 24/7 Battery Safety, USB-C PD Hubs & External SSDs](docs/guides/spare-phone-nas-hardware-battery.md)** — Preventing battery swelling, 80% charge caps / hardware bypass power, PD passthrough hubs, and `exFAT` SSD tips.
2. **[Connect Claude Desktop, Cursor & Windsurf to Local Phone Files via MCP](docs/guides/mcp-claude-cursor-local-files.md)** — OAuth 2.1 HTTPS Connectors, Cursor native JSON, Claude Desktop LAN `mcp-remote` bridge, and strict Rust-level folder exclusions.
3. **[Sync Obsidian Vaults via Android WebDAV or S3 (Zero Subscription)](docs/guides/obsidian-webdav-s3-sync.md)** — Two-way sync across Mac, Windows, iOS, and Android via Remotely Save + handling LAN HTTPS CA certs.
4. **[Android SMB Without Root on Windows 10/11 (`:4450` Bridge), macOS, Infuse, DLNA & Travel NAS](docs/guides/home-cinema-smb-webdav-dlna-pwa.md)** — Exact 1-line Windows `netsh interface portproxy` fix, macOS `⌘K`, 4K Infuse/Kodi, iPhone PWA, and hotel/flight hotspot mode.
5. **[Personal Lossless Music & E-Ink Book Server (OpenSubsonic & OPDS 1.2)](docs/guides/music-opensubsonic-books-opds.md)** — Symfonium, Amperfy (CarPlay), Feishin, KOReader, and Moon+ Reader.
6. **[Encrypted Laptop Backups & Field Camera Backpack Dump (Restic, rclone, S3, SFTP, FTPS)](docs/guides/backups-restic-rclone-s3-sftp.md)** — Copy-pasteable `restic` / `rclone.conf` setups + dumping Sony/Canon RAW shots over phone hotspot FTPS with zero laptop.
7. **[Android 24/7 Keep-Alive & Battery Compatibility Matrix](https://github.com/nasdroid-app/nas-relay-edge/blob/main/docs/device-compatibility.md)** — Brand-by-brand settings for Pixel, Samsung, Xiaomi, OnePlus/OPPO, Sony Xperia, and LineageOS/GrapheneOS.
8. **[闲置旧安卓手机免 Root 改造 24/7 私有 NAS 实战指南（简体中文）](docs/guides/old-phone-nas-zh.md)** — 电池防鼓包、PD 扩展坞外接硬盘、Windows 445 桥接、Obsidian/音流/KOReader/Claude MCP 全流程。

---

## Frequently Asked Questions

<details>
<summary><strong>Won't leaving an old phone plugged in 24/7 turn it into a spicy pillow? How do I charge and plug in an SSD together?</strong></summary>

Heat + staying pinned at 100% voltage is what puffs batteries. Use your phone's built-in **80% charge limit** (Pixel Android 15+, Samsung One UI, Xiaomi, OnePlus) or **bypass charging** (Sony Xperia H.S. Power Control); on older phones without one, a $10 timer smart plug cycling power twice a day solves it. For external storage, use a **USB-C PD passthrough hub** with a 30W+ charger and an `exFAT` SSD (skip unpowered spinning 2.5" HDDs). See the [full hardware & battery playbook](docs/guides/spare-phone-nas-hardware-battery.md).
</details>

<details>
<summary><strong>Why does SMB run on port 4450 instead of 445? Can Windows Explorer still mount it?</strong></summary>

Android blocks unrooted apps from binding ports below `1024`, so NASDroid binds SMB 2.1 on `4450`. **macOS Finder**, **Infuse**, **Kodi**, and **Linux** support `:4450` natively (`smb://192.168.1.x:4450/NASDroid`). On **Windows**, Explorer is hardcoded to `445`, so either use **RaiDrive (WebDAV `/dav/`)** or run one `netsh interface portproxy` command once in an elevated PowerShell to mount `\\127.0.0.1\NASDroid`. Copy-paste steps in the [Windows/macOS mounting playbook](docs/guides/home-cinema-smb-webdav-dlna-pwa.md).
</details>

<details>
<summary><strong>How do I verify NASDroid is not secretly uploading my files or phoning home?</strong></summary>

Don't trust words—capture the packets yourself. Follow our **[5-Minute Security & Packet Audit Guide](https://nasdroid.com/security)** with RethinkDNS, NetGuard, or PCAPdroid. NASDroid has zero telemetry, zero ads, and zero analytics SDKs; toggle off the optional stateless release-manifest check (`GET /v1/updates/latest`) in **Settings → About** and literally **0 packets** ever touch the WAN—even with your router's internet cable unplugged, all local protocols, OCR, and offline audio transcription keep running.
</details>

<details>
<summary><strong>Why is the Android app closed source, and how is NASDroid funded?</strong></summary>

See the full breakdown directly below — short answer: all 9 local NAS protocols, on-device AI (OCR/speech), direct WebRTC P2P, and self-hosted `nas-relay-edge` support are permanently free with zero accounts and zero ads. Optional paid Pro / traffic packs exist solely to pay for managed Official Cloud Relay server bandwidth, and we open-sourced the exact standalone relay server under Apache-2.0 so you never have to rely on or pay for our servers.
</details>

---

## Transparent Open-Source Boundary & How This Is Funded

| Repository | Scope | License / Model |
|---|---|---|
| [`nasdroid-app/nas-relay-edge`](https://github.com/nasdroid-app/nas-relay-edge) | Standalone TLS 1.3 reverse-tunnel & UDP STUN relay (`nas-relay-edge`), wire protocol (`nas-proto`), mesh transport (`nas-mesh`), pure-Rust WebRTC DataChannel proxy (`nas-p2p`), Docker/systemd/Caddy/Nginx templates & Android keep-alive matrix | **Apache-2.0 (Open Source)** |
| `nasdroid-app/nasdroid` (this repo) | Official `v1.1.0` APK release notes & SHA-256 checksums, setup playbooks (`CC-BY-4.0`), issue tracker & community discussions | **Proprietary APK (Free Local Core, 0 Ads)** |

**Zero lock-in promise:** The entire remote transport layer—both the encrypted reverse-tunnel relay (`nas-relay-edge`) and direct peer-to-peer WebRTC DataChannel engine (`nas-p2p`)—is auditable and buildable from source under Apache-2.0. You can run unlimited remote access on any $4 VPS in 3 minutes, or use Tailscale / WireGuard / IPv6, without paying a cent.

---

## Community, Bug Reports & Security

- **[Report a Bug or Request a Feature](https://github.com/nasdroid-app/nasdroid/issues)**
- **[Discussions & Spare-Phone Builds](https://github.com/nasdroid-app/nasdroid/discussions)**
- **General Support:** `support@nasdroid.com`
- **Security Disclosures:** See [SECURITY.md](SECURITY.md) or email `security@nasdroid.com`
