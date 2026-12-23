<div align="center">
  <h1>NASDroid — 把吃灰旧安卓手机变成 1.5W 静音私有 NAS</h1>
  <p><strong>免 Root · 免 Termux · 零账号 · 9 大原生 Rust 协议 · 本地 AI MCP · WebRTC P2P 直连</strong></p>
  <p>
    <a href="https://nasdroid.com/zh/"><strong>中文官网</strong></a> ·
    <a href="https://nasdroid.com/zh/releases"><strong>版本与 SHA-256 校验 (v1.1.0)</strong></a> ·
    <a href="https://nasdroid.com/zh/security"><strong>5 分钟抓包自检</strong></a> ·
    <a href="https://nasdroid.com/zh/self-host"><strong>自建中继指南</strong></a> ·
    <a href="README.md"><strong>English</strong></a>
  </p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://nasdroid.com/assets/screenshots/web-files-dark.webp" />
    <img alt="NASDroid 网页管理台实拍 — 在电脑浏览器管理旧手机 NAS 文件与影音" src="https://nasdroid.com/assets/screenshots/web-files-light.webp" width="840" />
  </picture>
</p>

> **先避个同名坑：** 如果你在找已归档的 TrueNAS 安卓远程客户端 [`boswelja/NASdroid`](https://github.com/boswelja/NASdroid)，那是另一个项目。**NASDroid (`nasdroid.com`) 是把你的安卓手机直接变成 NAS 服务端本身**（内置原生 Rust 多协议存储引擎）。

---

## 你抽屉里的旧手机，本来就是一台自带 UPS 的 1.5W 静音微主机

那台吃灰的旧 Pixel、三星、小米或索尼，自带高速 UFS 闪存、Wi-Fi、Type-C、**0 噪音无风扇**、**待机功耗仅 1–2W（一年电费约 10 块钱）**，还自带一块天然不断电电池 UPS。

以前拿旧手机改 NAS，动辄要解锁、Root、折腾 Termux 杀后台、拼凑五六个残缺 App。**NASDroid 直接把整套多协议 Rust 存储引擎编译进一个普通安卓安装包里**（`Android 8.0+ 64位 arm64-v8a`）——装好选个目录（或用 PD 扩展坞接块移动 SSD），点一下「启动」，60 秒全端挂载。

| 对比项 | 旧手机 + **NASDroid** | 入门两盘位成品 NAS + 硬盘 | 旧手机 + Termux 自己折腾 |
|---|---|---|---|
| **硬件投入** | **¥0**（抽屉里现成的） | ¥2,500 – ¥4,000 | ¥0 |
| **待机功耗与噪音** | **1–2 W · 0 dBA（无风扇静音）** | 15–28 W · 机械盘/风扇嗡嗡响 | 1–3 W · 0 dBA |
| **停电保护（UPS）** | **内置电池扛 6–12 小时** | 另买 UPS（+¥400 以上） | 内置电池 |
| **上手耗时** | **60 秒（单 APK 免 Root）** | 45 分钟起步 | 折腾一整天 + 各种杀后台 |
| **开箱内置协议** | **9 大协议**（SMB / WebDAV / S3 / SFTP / FTPS / DLNA / OpenSubsonic / OPDS / **AI MCP**）+ PWA | SMB / WebDAV / DLNA（无原生 MCP） | 全看哪个进程没被系统杀掉 |
| **多盘 RAID 冗余 / 40TB 阵列** | **不支持**（单机或单块 USB 硬盘，重要资料用 Restic 备份） | **支持**（RAID 1 / SHR / ZFS） | 不支持 |

### 架构一眼看懂

```text
┌─────────────────────────────────────────────────────────────────────────┐
│  旧安卓手机（Android 8.0+ arm64-v8a · 免 Root · ~1.5W 待机 · 零账号）   │
│                                                                         │
│  [手机内置闪存 / TF 卡 / Type-C PD 外接固态硬盘]                        │
│         │                                                               │
│  [嵌入式 Rust 核心：VFS + 本地全文索引 + 中英日韩离线 OCR + 离线语音]   │
│    ├── :8080 / :8443  网页管理台 PWA · WebDAV (/dav/) · S3 (/s3/)       │
│    │                  AI MCP Server (/mcp) · OpenSubsonic 音乐          │
│    │                  OPDS 1.2 书库 (/opds) · DLNA 电视投播             │
│    └── :4450 SMB 2.1  ·  :2222 SFTP  ·  :2121 FTP/FTPS                  │
└─────────┬──────────────────┬───────────────────────┬────────────────────┘
          │ 1. 家庭局域网    │ 2. 浏览器直连         │ 3. 外网 HTTPS 全协议
          ▼（0 外网流量）    ▼（不走中继服务器流量） ▼（零平台绑定）
   访达 / Windows /       WebRTC DataChannel     Tailscale / IPv6 / 或
   Infuse / KOReader /    DTLS/SCTP 端到端直传   自建开源 nas-relay-edge
   Claude / Restic        （`crates/nas-p2p`）   （~4 MB Apache-2.0 单文件）
```

---

## 什么时候**不该**用 NASDroid？（反向劝退）

- **不适合用 NASDroid：** 如果你要存 40TB 电影建 ZFS/RAID 多盘冗余、跑万兆剪辑盘，或者跑一堆 Docker `*arr` + Jellyfin 硬件转码，老老实实买台小主机或成品多盘位 NAS 更合适。
- **非常适合用 NASDroid：** 你想零硬件成本搞一台 24 小时静音的个人服务器——用来 **Obsidian 免费多端同步**、让 **Claude / Cursor 通过 MCP 直接读本地文档**、给客厅电视/Infuse 播电影、用 **音流 / CarPlay 听私人无损曲库**、给 **Kindle/文石墨水屏推书**、用 **Restic 自动加密备份笔记本**，甚至出门揣兜里当**差旅影音库 & 微单相机热点回传盘**。

---

## 下载与校验（`v1.1.0` · Android 8.0+ 64 位 `arm64-v8a`）

两个版本的底层 Rust NAS 引擎、隐私边界（`android:allowBackup="false"`、仅 13 项可审计权限、**0 Firebase / 广告 / 统计 SDK**）完全一致，唯一区别在端侧 AI 运行时：

| 版本 | 体积 | 适合谁 |
|---|---|---|
| **独立离线版 APK** *(推荐手动安装)* | **26.9 MB** | **零 Google Play 依赖**，全安卓 8.0+ 64 位机型（含无 GMS 手机、LineageOS / GrapheneOS、老旧闲置机）开箱即用；内置离线中英日韩 OCR，支持按需手动下载离线语音转文字模型。 |
| **标准版 APK (ML Kit)** | **15.9 MB** | 带谷歌服务的设备可选，复用系统 ML Kit 识别能力，安装包更小。 |

- **中文官方版本页与下载：** **[nasdroid.com/zh/releases](https://nasdroid.com/zh/releases)**
- **GitHub 更新记录：** **[Releases (`v1.1.0`)](https://github.com/nasdroid-app/nasdroid/releases)**

<details>
<summary><strong>核对 <code>v1.1.0</code> SHA-256 校验值</strong></summary>

```text
0626d299ba800f327b269ab86ceb8d004a019b12abf2862bc688cb15d8f89510  nasdroid-v1.1.0-offline.apk
c9a0b57e6afca1291da0bcec10675a85f6922f389e04920c835f7c69e635dcf5  nasdroid-v1.1.0-standard.apk
```

完整校验清单：[`https://downloads.nasdroid.com/sha256sums.txt`](https://downloads.nasdroid.com/sha256sums.txt)
</details>

---

## 内置 9 大标准协议（+ 网页管理台 PWA）

| 协议 / 服务 | 默认局域网地址 | 典型用法 | 常用客户端 |
|---|---|---|---|
| **网页管理台 & PWA** | `http://<IP>:8080` / `https://<IP>:8443` | 浏览器扫码传文件、看片、读 PDF/EPUB/Markdown；iPhone/iPad 添加到主屏幕像 App 一样用 | Chrome、Safari、Edge |
| **SMB 2.1** | `smb://<IP>:4450/NASDroid` | 局域网高速挂盘、播 4K 原盘电影 | macOS 访达（`⌘K`）、Windows（一行命令桥接 445）、Infuse、Kodi |
| **WebDAV (HTTP/HTTPS)** | `https://<IP>:8443/dav/` | Obsidian 免费多端同步、外网挂载磁盘 | Obsidian（Remotely Save）、macOS 访达、RaiDrive、Infuse |
| **AI MCP Server** | `http://<IP>:8080/mcp`（外网 `/mcp`） | 让 Claude / Cursor 直接检索手机资料，不用传网盘；支持隐私目录排除与只读令牌 | Claude Desktop、Cursor、Windsurf 等 MCP 客户端 |
| **S3 兼容接口** | `http://<IP>:8080/s3/` | 电脑加密增量备份、CLI 同步 | Restic、rclone、Duplicati |
| **SFTP** | `sftp://<用户>@<IP>:2222/` | 加密文件传输与脚本同步 | Cyberduck、Termius、WinSCP、FileZilla |
| **FTP / FTPS** | `ftpes://<IP>:2121/` | 索尼/佳能微单无线传图（连手机热点户外也能传） | 相机无线 FTP、FileZilla |
| **DLNA / UPnP** | 同 Wi-Fi 自动发现（`/dlna/device.xml`） | 客厅智能电视、盒子免登录直接播 | 智能电视、Kodi、VLC |
| **OpenSubsonic** | `http://<IP>:8080` | 私人无损 FLAC 音乐库 + 车载/离线缓存 | 音流、Symfonium、Amperfy（iOS/CarPlay）、Feishin |
| **OPDS 1.2** | `http://<IP>:8080/opds` | 墨水屏和平板无线逛书库、下 EPUB/漫画 | 静读天下、KOReader（Kindle/文石）、PocketBook、Panels |

---

## 实战玩法指南

- **[闲置旧安卓手机免 Root 改造 24/7 私有 NAS 实战指南（中文全篇）](docs/guides/old-phone-nas-zh.md)** — 电池防鼓包、PD 扩展坞外接硬盘、Windows 445 端口桥接、Obsidian 同步、音流/KOReader、Claude MCP、Restic 备份与相机户外传图一篇全搞定。
- [各品牌手机 24/7 后台保活与电池设置对照表](https://github.com/nasdroid-app/nas-relay-edge/blob/main/docs/device-compatibility.md)
- 英文专项指南：[Hardware & Battery](docs/guides/spare-phone-nas-hardware-battery.md) · [Claude/Cursor MCP](docs/guides/mcp-claude-cursor-local-files.md) · [Obsidian WebDAV/S3](docs/guides/obsidian-webdav-s3-sync.md) · [Windows/Mac/Infuse/PWA](docs/guides/home-cinema-smb-webdav-dlna-pwa.md) · [OpenSubsonic & OPDS](docs/guides/music-opensubsonic-books-opds.md) · [Restic/rclone/Camera FTP](docs/guides/backups-restic-rclone-s3-sftp.md)

---

## 开源边界与盈利模式（说透不藏着掖着）

| 仓库 | 范围 | 协议 / 模式 |
|---|---|---|
| [`nasdroid-app/nas-relay-edge`](https://github.com/nasdroid-app/nas-relay-edge) | 独立 TLS 1.3 反向隧道与 UDP STUN 中继（`nas-relay-edge`）、隧道协议（`nas-proto`）、Mesh 传输层（`nas-mesh`）、纯 Rust WebRTC DataChannel 代理（`nas-p2p`）、Docker/systemd/Caddy/Nginx 模板与保活矩阵 | **Apache-2.0 开源** |
| `nasdroid-app/nasdroid`（本仓库） | 官方版本与 SHA-256 校验、实战教程（`CC-BY-4.0`）、Bug 反馈与社区讨论 | **闭源 APK（本地核心永久免费 · 0 广告）** |

**为什么零账号无广告还能长期维护？** 全部 9 大本地协议、端侧搜索/OCR/语音转写、WebRTC P2P 点对点直连以及自建 `nas-relay-edge` 中继支持全部永久免费。可选付费的 Pro / 流量包**只用来覆盖官方托管中继服务器的带宽成本**——而且我们把同一套独立中继程序用 Apache-2.0 开源了，你随时可以在自己的 VPS 上 3 分钟自建，或者走 Tailscale / IPv6，永远不被任何平台绑架。

> **抓包自检小提示：** 默认仅有一项无状态版本清单检查（`GET /v1/updates/latest`），在 **设置 → 关于** 关闭后，用 RethinkDNS / NetGuard 抓包实测真正做到 **0 外网数据包**。详见 [5 分钟安全与抓包自检指南](https://nasdroid.com/zh/security)。

---

## 反馈与安全联系

- **提交 Bug 或建议：** [Issues](https://github.com/nasdroid-app/nasdroid/issues)
- **分享旧机改造方案与问答：** [Discussions](https://github.com/nasdroid-app/nasdroid/discussions)
- **支持邮箱：** `support@nasdroid.com` · **安全漏洞报告：** `security@nasdroid.com`（见 [SECURITY.md](SECURITY.md)）
