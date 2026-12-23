# Encrypted Laptop Backups & Field Camera Backpack Dump (Restic, rclone, S3, SFTP, FTPS)

Because NASDroid exposes standard **S3 (`/s3/`)**, **SFTP (`:2222`)**, and **FTP/FTPS (`:2121`)** servers natively on your phone (and any attached USB-C SSD), you can run battle-tested encrypted backups and zero-laptop field camera dumps without proprietary sync agents.

---

## 1. Encrypted Incremental Laptop Backups With Restic (via S3)

Restic encrypts every chunk client-side before it leaves your laptop, deduplicates across snapshots, and verifies integrity.

1. In **NASDroid → Share → S3**, toggle S3 on, set your credentials, and create a bucket named `backups`.
2. On your Mac, Linux, or Windows terminal, initialize the repo once:

```bash
export AWS_ACCESS_KEY_ID=nas
export AWS_SECRET_ACCESS_KEY=your-s3-secret
export RESTIC_REPOSITORY=s3:http://192.168.1.42:8080/s3/backups

restic init
```

3. Run encrypted incremental backups anytime (or automate via `cron` / `launchd` / Task Scheduler):

```bash
restic backup ~/Documents ~/Pictures
restic snapshots
```

*(Backing up away from home? Replace `http://192.168.1.42:8080/s3/backups` with `https://<your-remote-host>/s3/backups` via your [self-hosted `nas-relay-edge`](https://nasdroid.com/self-host) or Tailscale.)*

---

## 2. Fast Directory Sync With rclone (S3 or SFTP)

### rclone over S3

Add this remote to `~/.config/rclone/rclone.conf`:

```ini
[nasdroid]
type = s3
provider = Other
access_key_id = nas
secret_access_key = your-s3-secret
endpoint = http://192.168.1.42:8080/s3/
region = us-east-1
force_path_style = true
```

Verify and sync:

```bash
rclone lsd nasdroid:
rclone sync ~/Projects nasdroid:backups/Projects --progress
```

> **Required setting:** Keep `force_path_style = true` — NASDroid routes buckets using path-style URLs (`/s3/<bucket>/<key>`).

### rclone / Cyberduck / FileZilla over SFTP

Enable **Share → SFTP** in NASDroid (default port **`2222`**):

```text
sftp://<username>@192.168.1.42:2222/
```

Works cleanly with **rclone**, **Cyberduck**, **Termius**, **WinSCP**, and **FileZilla**.

---

## 3. Zero-Laptop Field Camera Dump (Sony / Canon / Nikon → Phone Hotspot → 2 TB USB-C SSD)

Shooting on location and don't want to haul a laptop just to back up SD cards? Put a spare phone + pocket USB-C SSD in your camera bag, turn on the phone's **Wi-Fi Hotspot**, and let your mirrorless camera stream RAW/JPEG shots straight onto the SSD over FTPS while you shoot:

1. Enable **Share → FTP / FTPS** in NASDroid (default port **`2121`**).
2. Set a username/password and point your share to your phone or USB-C SSD folder (e.g. `Photos/CameraDump`).
3. On your camera's **Network → FTP Transfer Settings**:
   - **Wi-Fi:** Connect to your home router (studio) or directly to your phone's **Wi-Fi Hotspot** (field)
   - **Host:** your phone's IP (`192.168.1.42` on LAN, or the hotspot gateway IP shown in NASDroid)
   - **Port:** `2121`
   - **Mode:** Passive (`PASV`), Explicit TLS (`FTPES`) if supported, or plain FTP on your private hotspot
4. Snap a test frame and inspect it live in NASDroid's gallery.

---

### Related Playbooks

- [How Not to Build a "Spicy Pillow": 24/7 Battery Safety & USB-C PD Hubs](spare-phone-nas-hardware-battery.md)
- [Android SMB Without Root on Windows 10/11, macOS, Infuse, DLNA & Travel NAS](home-cinema-smb-webdav-dlna-pwa.md)
- **Download NASDroid (`v1.1.0`):** https://nasdroid.com/releases · **Back to Hub:** [README](../../README.md)
