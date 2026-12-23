# Sync Obsidian Vaults Across Phone, Mac, Windows & iPad via Android WebDAV or S3 (Zero Subscription)

Want private, two-way Obsidian sync across macOS, Windows, Linux, iOS, and Android **without paying a monthly cloud sync fee**—and without storing your journal on someone else's servers?

NASDroid's built-in **WebDAV (`/dav/`)** and **S3 (`/s3/`)** endpoints pair cleanly with the open-source **Remotely Save** plugin. *(Bonus: once your vault lives on your phone NAS, you can also let Claude or Cursor search it locally via [NASDroid's MCP Server](mcp-claude-cursor-local-files.md).)*

---

## Option 1: WebDAV Sync (Simplest Setup)

### Step 1: Turn On WebDAV in NASDroid

1. Open **NASDroid → Share → WebDAV** and toggle it **On**.
2. Set a username and password under **Credentials** (keep anonymous access off).
3. Create a clean folder like `Obsidian` in your shared storage so vaults stay organized.
4. Note your endpoint:
   - **Same Wi-Fi (LAN):** `https://192.168.1.42:8443/dav/` (or `http://192.168.1.42:8080/dav/` if you disable LAN TLS inside trusted home Wi-Fi)
   - **Away from home (Trusted HTTPS):** `https://<your-remote-host>/dav/` via your [self-hosted `nas-relay-edge`](https://nasdroid.com/self-host) or official relay — zero self-signed certificate prompts on iOS!

### Step 2: Configure Remotely Save in Obsidian

On each device:

1. Go to **Obsidian → Settings → Community Plugins**, install and enable **Remotely Save**.
2. Configure:
   - **Remote Service:** `WebDAV`
   - **Server Address:** `https://<your-host>/dav/` (or your LAN URL)
   - **Username / Password:** your NASDroid WebDAV credentials
   - **Remote Base Directory:** `Obsidian` *(optional)*
3. Click **Check** to verify, then enable scheduled auto-sync (e.g. every 5 minutes + sync on startup).

### Handling Self-Signed LAN HTTPS Certificates (Especially on iOS)

iOS Obsidian strictly checks TLS certificates on `https://192.168.x.x:8443/dav/`. Pick whichever path fits best:

- **Easiest on iPhone/iPad:** Use your **HTTPS remote domain** (`https://<your-host>/dav/`), which presents a publicly trusted TLS certificate.
- **LAN HTTPS with local CA trust:** Copy the CA link under **NASDroid → Share → WebDAV → HTTPS Certificate** (`http://<phone-ip>:8080/api/ca.crt`, fingerprint verifiable in **Settings → About → Local CA**) and trust it on your Mac/Windows/iOS device.
- **LAN-only home Wi-Fi:** Toggle WebDAV TLS off for local-only `http://192.168.1.42:8080/dav/`, or allow self-signed certs where supported by the client.

---

## Option 2: S3-Compatible Sync (Great for Attachment-Heavy Vaults)

1. Open **NASDroid → Share → S3**, enable it, and create a bucket named `obsidian`.
2. In **Remotely Save → S3**:
   - **Endpoint:** `http://192.168.1.42:8080/s3/` (or `https://<your-host>/s3/`)
   - **Region:** `us-east-1`
   - **Access Key ID / Secret Access Key:** your NASDroid S3 credentials
   - **Bucket Name:** `obsidian`
   - **Force Path Style:** `Enabled` *(required)*

---

## Avoiding First-Sync Headaches

- Use the **exact same vault folder name** on every device before triggering the first sync.
- Run one manual sync from your primary machine first, confirm the Markdown files appear in NASDroid's Web Console, then connect your second device.
- Turn on **End-to-End Encryption (E2EE)** inside Remotely Save if you sync over untrusted public Wi-Fi.

---

### Related Playbooks

- [Connect Claude Desktop & Cursor to Your Local Obsidian Vault via MCP](mcp-claude-cursor-local-files.md)
- [How Not to Build a "Spicy Pillow": 24/7 Battery Safety & USB-C PD Hubs](spare-phone-nas-hardware-battery.md)
- **Download NASDroid (`v1.1.0`):** https://nasdroid.com/releases · **Self-Host Relay:** https://nasdroid.com/self-host · **Back to Hub:** [README](../../README.md)
