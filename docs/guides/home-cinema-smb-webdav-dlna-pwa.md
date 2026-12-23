# Android SMB Without Root on Windows 10/11, macOS Finder, Infuse, DLNA & Travel NAS

How to mount your unrooted Android phone NAS as a native drive on **Windows** and **macOS**, stream 4K movies to **Infuse / Kodi / Smart TVs**, install the **iPhone/iPad PWA**, and turn a pocket phone + USB-C SSD into a **zero-internet hotel/flight travel NAS**.

---

## 1. macOS Finder (SMB 2.1 or WebDAV — Native, Zero Extra Apps)

macOS supports custom SMB ports out of the box:

1. Press **`⌘K`** in Finder (*Go → Connect to Server*).
2. Paste the address shown in NASDroid:
   - **SMB 2.1 (fastest on LAN):** `smb://nasdroid.local:4450/NASDroid` or `smb://192.168.1.42:4450/NASDroid`
   - **WebDAV (LAN or Remote HTTPS):** `https://192.168.1.42:8443/dav/` or `https://<your-host>/dav/`
3. Click **Connect** and sign in (or choose **Guest** if LAN No-Auth is enabled).

---

## 2. Android SMB Server Without Root on Windows 10/11 (Port 4450 → 445 Bridge)

Android forbids non-root apps from binding privileged ports below `1024`, so NASDroid listens for SMB 2.1 on port **`4450`**. Windows File Explorer only talks to port `445` — which is why most unrooted Android SMB apps mysteriously fail on Windows. Here are the two clean fixes:

### Method A: One-Time Port Bridge for Native Explorer SMB (Fastest LAN Speed)

Open **PowerShell as Administrator** and run this single line once (replace `192.168.1.42` with your phone's LAN IP):

```powershell
netsh interface portproxy add v4tov4 listenport=445 listenaddress=127.0.0.1 connectport=4450 connectaddress=192.168.1.42
```

Then open File Explorer and navigate to:

```text
\\127.0.0.1\NASDroid
```

Right-click the share to **Map network drive** (`Z:`).  
*(To remove the bridge later: `netsh interface portproxy delete v4tov4 listenport=445 listenaddress=127.0.0.1`.)*

### Method B: RaiDrive via WebDAV (Zero Command Line, Works Remotely Too)

1. Open **RaiDrive → Add → NAS → WebDAV**.
2. Enter your phone IP & port (`192.168.1.42`, port `8443` for HTTPS or `8080` for HTTP — or your remote domain on port `443`), set **Path** to `/dav/`, and enter your credentials.
3. Click **Connect** — it appears immediately as a normal Windows drive letter.

---

## 3. Infuse (iPhone / iPad / Apple TV) & Kodi (TV / Box / PC)

### Infuse via SMB 2.1 (Best for 4K Direct Play on Home Wi-Fi)

1. Open **Infuse → Settings → Add Files → Add SMB**.
2. Enter your phone's IP (`192.168.1.42`) and credentials.
3. Expand **Advanced**, change **Port** from `445` to **`4450`**, and set **Share** to `NASDroid`.

### Infuse via WebDAV (Streams Away From Home Too)

1. Open **Infuse → Settings → Add Files → Add WebDAV (HTTPS)**.
2. Set **Address** to `<your-remote-host>` (port `443`) or your LAN IP (port `8443`), and set **Path** to `/dav/`.

### Kodi (Android TV / Box / PC)

1. Go to **Videos → Files → Add Videos → Browse → Add network location**.
2. Pick **Windows network (SMB)**, enter your phone IP, port **`4450`**, share `NASDroid`, and credentials.

---

## 4. Smart TVs via DLNA / UPnP (Zero Login)

1. Enable **Share → DLNA** in NASDroid.
2. Open your Smart TV or Apple TV (VLC) media player on the same Wi-Fi — **NASDroid** appears automatically via SSDP ready to stream movies, photos, and music.

---

## 5. iPhone & iPad App-Like PWA + Pocket "Hotel / Flight Travel NAS"

1. Scan NASDroid's Web Console QR code in **Safari** on iPhone/iPad.
2. Tap **Share → Add to Home Screen** for a full-screen file manager, photo timeline, HLS video player, and EPUB/PDF reader (works on LAN or over direct **WebRTC P2P** remotely).

> **Underrated trick — Pocket Travel NAS (0 Internet Needed):** Going on a long flight, road trip, or hotel stay with terrible Wi-Fi? Turn on your Android phone's **Wi-Fi Hotspot** (mobile data off!), plug in a 1 TB USB-C SSD full of movies, and let 3 iPads or laptops connect to the hotspot and stream directly over Safari PWA, Infuse SMB `:4450`, or DLNA with zero internet and zero router.

---

### Related Playbooks

- [How Not to Build a "Spicy Pillow": 24/7 Battery Safety & USB-C PD Hubs](spare-phone-nas-hardware-battery.md)
- [Personal Lossless Music & E-Ink Book Server (OpenSubsonic & OPDS 1.2)](music-opensubsonic-books-opds.md)
- [Encrypted Laptop Backups & Field Camera Dump (Restic, rclone, S3, SFTP, FTPS)](backups-restic-rclone-s3-sftp.md)
- **Download NASDroid (`v1.1.0`):** https://nasdroid.com/releases · **Back to Hub:** [README](../../README.md)
