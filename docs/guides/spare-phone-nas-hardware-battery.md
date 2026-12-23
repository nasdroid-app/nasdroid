# How Not to Build a "Spicy Pillow": Repurposing an Old Android Phone as a 24/7 NAS

Post any "old phone as a home server" build on Reddit or HN and the #1 comment in under 30 seconds is guaranteed to be: **`r/spicypillows` — won't leaving it plugged in 24/7 puff the battery?**

Fair question. An old `arm64-v8a` Android phone (Android 8.0+) makes a surprisingly capable, silent, low-power micro-server with a built-in UPS — *if* you handle power, USB storage, and Android's background killer properly. Here is what actually works long-term.

---

## 1. Preventing Battery Swelling (24/7 Power Setup)

Lithium-ion cells don't swell simply because a cable is plugged in — they swell from **staying pinned at 100% voltage (~4.35V) while warm for months**. Fix both voltage and heat:

1. **Hardware Bypass Charging (Best):**
   - **Sony Xperia** (*H.S. Power Control*) and select **ASUS / Samsung** phones power the motherboard straight from USB-C without trickling the battery.
2. **Built-In 80% Charge Limit (Great):**
   - **Google Pixel** (Android 15 QPR1+): *Settings → Battery → Charging optimization → Limit to 80%*
   - **Samsung (One UI 5–7):** *Settings → Battery → Battery protection → Maximum (80%)*
   - **Xiaomi / HyperOS & OnePlus / ColorOS:** *Settings → Battery → Charging limit / 80% protection*
3. **Smart Plug Schedule (For Older Phones Without a Cap):**
   - Put a $10 Wi-Fi smart plug on the charger and schedule two ~90-minute charging windows per day so the battery cycles gently between ~35% and ~80%.
4. **Ditch the Case & Keep Airflow Open:**
   - Remove thick rubber/silicone cases and never stuff the phone in an enclosed drawer. Lay it on an open desk or an aluminum phone stand so passive heat escapes cleanly.

---

## 2. Connecting an External SSD/HDD While Charging (USB-C PD Hub)

NASDroid reads external USB storage without root, but a plain OTG adapter eats your only USB-C port.

- **Use a USB-C hub with Power Delivery (PD) passthrough** (`USB-C PD IN` + `USB-A 3.0` + optional `Gigabit Ethernet`).
- **Pick an external SSD over a spinning 2.5" HDD.** Portable NVMe/SATA SSDs draw ~2–3W and run rock-solid on a 30W+ PD brick. Spinning 2.5" HDDs spike current on spin-up and will randomly drop off unless the hub has dedicated external power.
- **Format as `exFAT`:** Works natively across Android, Windows, and macOS with files larger than 4 GB (unlike FAT32).
- **Bonus — Wired Gigabit Ethernet:** Most USB-C hubs using a Realtek `RTL8153` Ethernet chip work plug-and-play on Android 9+, eliminating Wi-Fi jitter on large SMB/Restic transfers.

---

## 3. Stopping Android From Killing Background Services

OEM battery managers love murdering idle server apps overnight. Do these 4 steps once:

1. Set NASDroid battery mode to **Unrestricted** (*App Info → Battery → Unrestricted*).
2. On **Samsung**, add NASDroid to **Never sleeping apps**.
3. On **Xiaomi / OnePlus / OPPO**, enable **Autostart / Allow background activity** and lock the NASDroid card in Recent Apps.
4. Reserve a **static DHCP lease** for your phone on your router (e.g. `192.168.1.42`) so SMB/WebDAV mounts never break after a router reboot — or use mDNS (`nasdroid.local`).

Full brand-by-brand table: **[Android 24/7 Keep-Alive & Battery Compatibility Matrix](https://github.com/nasdroid-app/nas-relay-edge/blob/main/docs/device-compatibility.md)**.

---

## 4. Storage Safety Reality Check

A single phone (or single external USB SSD) is a **convenient personal micro-server**, not a RAID-Z2 array. Keep a second copy of irreplaceable family photos or tax records (3-2-1 rule) — you can automate encrypted snapshots out of your phone using [Restic / rclone](backups-restic-rclone-s3-sftp.md).

---

### Related Playbooks

- [Android SMB Without Root on Windows 10/11 (`:4450` Bridge), macOS Finder, Infuse & Travel NAS](home-cinema-smb-webdav-dlna-pwa.md)
- [Connect Claude Desktop, Cursor & Windsurf to Local Phone Files via MCP](mcp-claude-cursor-local-files.md)
- [Encrypted Laptop Backups & Field Camera Dump (Restic, rclone, S3, SFTP, FTPS)](backups-restic-rclone-s3-sftp.md)
- **Download NASDroid (`v1.1.0`, Android 8.0+ `arm64-v8a`):** https://nasdroid.com/releases · **Back to Hub:** [README](../../README.md)
