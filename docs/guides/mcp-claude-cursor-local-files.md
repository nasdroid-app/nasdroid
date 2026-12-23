# Connect Claude Desktop, Cursor & Windsurf to Local Phone Files via MCP (Zero Cloud Uploads)

Want Claude, Cursor, or Windsurf to search your local notes, scanned receipts, PDFs, or voice memos **straight on your phone** without uploading personal documents to Google Drive or a third-party RAG cloud?

NASDroid includes a native **Model Context Protocol (MCP) Server** built into its Rust core — supporting **Streamable HTTP**, **OAuth 2.1 + PKCE auto-discovery**, scoped **Bearer tokens**, and server-enforced private folder exclusions.

---

## 1. Enable the MCP Server & Exclude Private Folders First

In the NASDroid Android app (or Web Console):

1. Open **Share → MCP Server** and toggle it **On**.
2. **Set Excluded Folders First (Important):** Add any directories an AI model should never touch (e.g. `DCIM/Private`, `Passwords`, `Tax`). Isolation is enforced inside the Rust server itself — excluded paths cannot be listed, searched, or read by any MCP client.
3. Choose how your AI client will reach `/mcp`:
   - **Home Wi-Fi (LAN):** `http://192.168.1.42:8080/mcp` (or `http://nasdroid.local:8080/mcp`)
   - **Away From Home / Cloud AI Connectors (HTTPS):** Enable **HTTPS Relay remote access** (via your [self-hosted Apache-2.0 `nas-relay-edge`](https://nasdroid.com/self-host) or official relay), or connect over **Tailscale / WireGuard / IPv6**, which exposes `https://<your-host>/mcp`. *(Note: direct WebRTC P2P in `nas-p2p` only proxies `/api/*` for the browser Web Console — non-browser MCP clients use LAN, VPN, or HTTPS Relay.)*

---

## 2. Connect Your AI Client

### Option A: Claude Custom Connectors / OAuth 2.1 Clients (Zero Static Keys)

For remote MCP clients supporting **Streamable HTTP + OAuth 2.1 + PKCE** over HTTPS, just enter your remote URL:

```text
https://<your-host>/mcp
```

NASDroid automatically serves OAuth discovery metadata and opens a local approval screen where you pick the scope (**Read-only** vs **Read/Write**) and approve the connection. Revoke anytime in one tap under **Authorized Clients**.

### Option B: Cursor & Windsurf (Native HTTP URL + Bearer Token)

1. In NASDroid → **Share → MCP Server → Authorized Clients**, create a **Read-only** (or Read/Write) Bearer token.
2. Add this to `.cursor/mcp.json` (Cursor) or `mcp_config.json` (Windsurf):

```json
{
  "mcpServers": {
    "nasdroid": {
      "url": "http://192.168.1.42:8080/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_NASDROID_MCP_TOKEN"
      }
    }
  }
}
```

*(Using remote HTTPS? Swap the URL to `https://<your-host>/mcp` — standard port 443, no `:8443` suffix.)*

### Option C: Claude Desktop Over Plain LAN HTTP (Without Remote HTTPS)

`claude_desktop_config.json` expects a local stdio `command` rather than a bare HTTP URL. Bridge it cleanly to your LAN phone NAS with `mcp-remote`:

```json
{
  "mcpServers": {
    "nasdroid": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "http://192.168.1.42:8080/mcp",
        "--allow-http",
        "--header",
        "Authorization: Bearer YOUR_NASDROID_MCP_TOKEN"
      ]
    }
  }
}
```

---

## 3. What Works Really Well Once Connected

Because NASDroid runs **on-device filename & full-text indexing**, **offline EN/ZH/JA/KO OCR**, and **offline audio transcription**, your AI client can query content that isn't even plain text:

- *"Search `/Receipts/2026` for scanned photos or PDFs mentioning travel expenses and build a CSV summary."*
- *"Read my meeting voice-note transcripts in `/Meetings/December` and pull out the action items."*
- *"Compare my local Markdown notes on Nginx vs Caddy reverse proxies."*

---

## Security Hygiene

- Start with a **Read-only** token unless you actively want the AI creating or organizing files.
- Put sensitive paths in the **MCP Exclusion List** — exclusions apply globally across every issued token.
- Audit or revoke tokens anytime under **Share → MCP Server → Authorized Clients**.

---

### Related Playbooks

- [Sync Obsidian Vaults via Android WebDAV or S3 (Great Pair With MCP!)](obsidian-webdav-s3-sync.md)
- [How Not to Build a "Spicy Pillow": 24/7 Battery Safety & USB-C PD Hubs](spare-phone-nas-hardware-battery.md)
- **Security & Privacy Boundaries:** https://nasdroid.com/security · **Download (`v1.1.0`):** https://nasdroid.com/releases · **Back to Hub:** [README](../../README.md)
