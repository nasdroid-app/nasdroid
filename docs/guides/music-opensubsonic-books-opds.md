# Turn Your Android Phone into a Personal Music (OpenSubsonic) & E-Book (OPDS 1.2) Server

NASDroid ships with built-in **OpenSubsonic** and **OPDS 1.2** servers, so a spare Android phone with a 256 GB SD card or USB-C SSD can host your entire lossless FLAC music library and EPUB/CBZ book collection—streamable from your daily phone, laptop, CarPlay, or Kindle/Boox e-ink reader with zero subscriptions.

---

## Part 1: Personal Lossless Music Server (OpenSubsonic)

### 1. Enable OpenSubsonic in NASDroid

1. Open **NASDroid → Share → OpenSubsonic** and toggle it **On**.
2. Set a username and password under **Credentials**.
3. Note your server URL:
   - **Home Wi-Fi (LAN):** `http://192.168.1.42:8080` (or `http://nasdroid.local:8080`)
   - **Away from home / CarPlay:** `https://<your-remote-host>` via HTTPS Relay or Tailscale *(no extra path suffix needed)*

### 2. Recommended OpenSubsonic Clients

| Client | Platform | Why People Pick It |
|---|---|---|
| **Symfonium** | Android · Android Auto | Gold-standard Android player, instant offline caching, lossless FLAC & ReplayGain |
| **Amperfy** | iOS · iPadOS · CarPlay | Free & open-source iOS client with native CarPlay controls and offline playlist downloads |
| **Feishin** | Windows · macOS · Linux | Clean, modern desktop client supporting Subsonic / OpenSubsonic |
| **Stream Music (音流)** | iOS · Android · Desktop | Popular cross-platform player with lyrics & clean CJK library indexing |

**Setup in any client:** Pick server type **Subsonic / OpenSubsonic**, paste `http://192.168.1.42:8080` (or `https://<your-remote-host>`), enter your username and password, and sync.

> **Road-trip tip:** Pre-cache favorite playlists over home Wi-Fi in Symfonium or Amperfy so playback never hiccups in tunnels or dead cell zones.

---

## Part 2: Wireless E-Book & Comic Catalog (OPDS 1.2)

Stop hunting for a Micro-USB cable just to sideload three EPUBs onto your e-reader.

### 1. Enable OPDS in NASDroid

1. Open **NASDroid → Share → OPDS** and toggle it **On**.
2. Copy your catalog URL:
   - **LAN:** `http://192.168.1.42:8080/opds`
   - **Remote:** `https://<your-remote-host>/opds`

### 2. Connect Your E-Reader App

- **KOReader (Kindle, Kobo, Onyx Boox, PocketBook, Android):**
  1. Top menu → **Search icon (magnifying glass)** → **OPDS catalog** → **`+`**.
  2. Paste `http://192.168.1.42:8080/opds` (add credentials if auth is enabled).
  3. *Bonus:* Add NASDroid's WebDAV (`/dav/`) under KOReader **Cloud Storage** to back up reading highlights and annotations back to your phone NAS.
- **Moon+ Reader (Android):**
  - Sidebar → **Net Library** → **Add New Catalog** → paste your `/opds` URL.
- **PocketBook Reader (Android & iOS):**
  - Sidebar → **Network Libraries** → **`+`** → paste your `/opds` URL.
- **Panels (iPhone & iPad Comics / CBZ / PDF):**
  - **Library** → **`+`** → **Connect to OPDS Server** → paste your `/opds` URL.

---

### Related Playbooks

- [Android SMB Without Root on Windows 10/11, macOS, Infuse, DLNA & Travel NAS](home-cinema-smb-webdav-dlna-pwa.md)
- [How Not to Build a "Spicy Pillow": 24/7 Battery Safety & USB-C PD Hubs](spare-phone-nas-hardware-battery.md)
- **Download NASDroid (`v1.1.0`):** https://nasdroid.com/releases · **Self-Host Relay:** https://nasdroid.com/self-host · **Back to Hub:** [README](../../README.md)
