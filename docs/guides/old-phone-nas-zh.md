# 闲置旧安卓手机免 Root 改造 24/7 私有 NAS 实战指南

抽屉里闲置的旧安卓机（Pixel、三星、小米、一加、索尼等，需 **Android 8.0+ 64 位 `arm64-v8a`**）本来就是一台极其省电的静音微主机：待机功耗只有 **1–2W**、无风扇 0 噪音、自带电池相当于内置 UPS，也不用折腾 Root 或 Termux 命令行。

这篇实战指南把改造旧手机 NAS 最关键的 **8 个真实场景与避坑点**一次讲透，配置都能直接复制。

---

## 一、24 小时插电会电池鼓包吗？外接硬盘怎么同时充电？

电池鼓包的真正元凶不是“插着电”，而是**高温 + 长期卡在 100% 满电浮充**。按优先级选你手机支持的方案：

1. **硬件旁路供电（最稳）**：索尼 Xperia（H.S. 电量控制）、部分游戏机支持绕过电池直接供电。
2. **系统自带 80% 充电上限（最推荐）**：
   - **Pixel（Android 15 QPR1+）**：设置 → 电池 → 充电优化 → 限制为 80%
   - **三星（One UI 5–7）**：设置 → 电池 → 电池保护 → 最高（80%）
   - **小米 / HyperOS、一加 / ColorOS**：设置 → 电池 → 80% 电池保护
3. **老机型没有充电上限**：十几块买个支持定时的 Wi-Fi 智能插座，每天早晚各通电 1.5 小时，让电量循环在 35%–80%。
4. **散热**：摘掉厚硅胶壳，平放在开放桌面或金属支架上，别塞封闭抽屉里。

### 外接硬盘 + 同时充电

- 用带 **PD 供电口（USB-C PD Passthrough）** 的 Type-C 扩展坞，PD 口接 30W+ 充电头，USB-A 口接外接硬盘。
- **优先接固态硬盘（SSD）**，比 2.5 寸机械盘省电且不会因启动电流拉低而掉盘；分区格式选 **exFAT**（Windows / macOS / Android 全兼容，支持 4GB 以上大电影）。
- 带 **千兆网口（常见 RTL8153 芯片）** 的扩展坞在 Android 9+ 基本免驱即插即用，局域网传大文件更稳。

> 各品牌防杀后台保活设置见：[Android 24/7 机型保活与电池对照表](https://github.com/nasdroid-app/nas-relay-edge/blob/main/docs/device-compatibility.md)

---

## 二、安装：免 Root、免谷歌三件套、断网可用

1. 前往 **[nasdroid.com/zh/releases](https://nasdroid.com/zh/releases)** 核对 `v1.1.0` SHA-256 校验值，下载 **独立离线版 APK（26.9 MB，零 GMS 依赖）**。
2. 装好后选择共享目录或外接 USB 存储，点一下「启动」。
3. 建议在路由器后台给旧手机绑定固定局域网 IP（例如 `192.168.1.42`），以后所有设备挂载永不漂移。

---

## 三、Windows / macOS 挂盘、Infuse 4K 看片与差旅热点 NAS

### 1. macOS 访达（原生态免装软件）
桌面按 **`⌘K`**，直接粘贴：
- **SMB 2.1（局域网最推荐）**：`smb://192.168.1.42:4450/NASDroid` 或 `smb://nasdroid.local:4450/NASDroid`
- **WebDAV**：`https://192.168.1.42:8443/dav/`

### 2. Windows 10 / 11 免 Root 挂载 SMB（4450 → 445 一行命令桥接）
安卓免 Root 应用不能监听 `1024` 以下的 `445` 端口，所以 SMB 跑在 **`4450`**；而 Windows 资源管理器写死了只连 `445`。两个办法任选：
- **方法 A（原汁原味 SMB 满速）**：以**管理员身份**打开 PowerShell 执行一次：
  ```powershell
  netsh interface portproxy add v4tov4 listenport=445 listenaddress=127.0.0.1 connectport=4450 connectaddress=192.168.1.42
  ```
  之后资源管理器直接输入 `\\127.0.0.1\NASDroid` 即可映射盘符。
- **方法 B（RaiDrive 走 WebDAV）**：添加 NAS → WebDAV，填手机 IP 与端口（`8443` 或 `8080`），路径填 `/dav/`，局域网和外网都能挂。

### 3. iPhone / iPad、Infuse 与客厅电视
- **iPhone / iPad 零装 App**：Safari 扫网页端二维码 → 分享 → **添加到主屏幕**，就是一个全屏 PWA 网盘。
- **Infuse / Kodi 播 4K**：添加 SMB 时在高级选项把端口改成 `4450`，或用 WebDAV（路径 `/dav/`）。
- **智能电视**：打开 App 里的 **DLNA**，电视自带播放器同 Wi-Fi 下自动发现直接播。
- **隐藏玩法（差旅 / 飞机零流量影音 NAS）**：出门开旧手机的**个人热点**（关掉蜂窝数据），接一块 1TB USB-C 固态硬盘，同行几台 iPad 和笔记本连上热点就能通过 PWA / Infuse / DLNA 顺滑看电影，全程零流量。

---

## 四、Obsidian 多端免费同步（WebDAV / S3 + Remotely Save）

不想每月交官方 Sync 费用、也不想把日记传第三方云盘：

1. 在 NASDroid 打开 **共享 → WebDAV**，设置账号密码。
2. 在各端 Obsidian 安装开源插件 **Remotely Save**，服务选 `WebDAV`：
   - **服务器地址**：局域网填 `https://192.168.1.42:8443/dav/`（或关闭局域网 TLS 用 `http://192.168.1.42:8080/dav/`）；出门外网用公网中继地址 `https://<你的域名>/dav/`（自带受信任证书，iOS 零报错）。
   - **局域网 HTTPS 证书**：如果要在 iOS/Mac 上信任局域网自签证书，在 **NASDroid → 共享 → WebDAV → HTTPS 证书** 复制 `http://<手机IP>:8080/api/ca.crt` 安装即可（指纹可在 **设置 → 关于 → 本地 CA** 核对）。
3. 附件特别多的库也可以用 **S3 模式**：Endpoint 填 `http://192.168.1.42:8080/s3/`，Region 填 `us-east-1`，务必勾选 **Force Path Style**。

---

## 五、私人无损音乐库（OpenSubsonic）与墨水屏书库（OPDS 1.2）

- **无损音乐（OpenSubsonic）**：打开 **共享 → OpenSubsonic**，在 **音流（Stream Music）**、**Symfonium**（Android）、**Amperfy**（iOS / CarPlay）或 **Feishin**（桌面）选 Subsonic / OpenSubsonic，地址直接填 `http://192.168.1.42:8080`（外网填 `https://<你的域名>`，无需额外路径），Wi-Fi 下预缓存歌单，开车/地铁零断流。
- **墨水屏无线推书（OPDS 1.2）**：打开 **共享 → OPDS**，在 **KOReader（Kindle / 文石 / Kobo）**、**静读天下**、**PocketBook** 或 iPad 漫画神器 **Panels** 添加书库地址 `http://192.168.1.42:8080/opds`，再也不用插线拷 EPUB/CBZ。

---

## 六、让 Claude / Cursor 通过 MCP 直读本地文档（免传云盘）

1. 在 NASDroid 打开 **共享 → MCP Server**，先把隐私目录加入**排除列表**（由 Rust 服务端底层强制隔离）。
2. 按你的客户端选对应接入方式：
   - **支持 OAuth 2.1 的远程连接器（Claude Custom Connectors 等）**：开启 HTTPS 中继（自建 `nas-relay-edge` 或官方中继）或走 Tailscale，直接填 `https://<你的域名>/mcp` 即可弹窗授权。（注：WebRTC P2P 仅用于网页端 `/api/*`，MCP 客户端走局域网、VPN 或 HTTPS 中继。）
   - **Cursor / Windsurf（局域网直连）**：在「已授权客户端」建一个只读 Bearer 令牌，写入 `.cursor/mcp.json`：
     ```json
     {
       "mcpServers": {
         "nasdroid": {
           "url": "http://192.168.1.42:8080/mcp",
           "headers": {
             "Authorization": "Bearer 你的只读令牌"
           }
         }
       }
     }
     ```
   - **Claude Desktop 局域网纯 HTTP 接入**：`claude_desktop_config.json` 本地配置需要用 `mcp-remote` 桥接：
     ```json
     {
       "mcpServers": {
         "nasdroid": {
           "command": "npx",
           "args": ["-y", "mcp-remote", "http://192.168.1.42:8080/mcp", "--allow-http", "--header", "Authorization: Bearer 你的只读令牌"]
         }
       }
     }
     ```

配合手机本地自带的离线中英日韩 OCR 与离线语音转文字，AI 可以直接帮你检索扫描件发票和会议录音。

---

## 七、Restic / rclone 加密备份 + 微单相机户外热点 FTP 回传

- **电脑加密增量备份（Restic → S3）**：打开 **共享 → S3** 并建好 `backups` 桶后，在终端运行：
  ```bash
  export AWS_ACCESS_KEY_ID=nas
  export AWS_SECRET_ACCESS_KEY=你的S3密钥
  export RESTIC_REPOSITORY=s3:http://192.168.1.42:8080/s3/backups
  restic init && restic backup ~/Documents ~/Pictures
  ```
- **rclone 镜像同步**：配置 `endpoint = http://192.168.1.42:8080/s3/`、`region = us-east-1`，务必加上 `force_path_style = true`；或直接连 SFTP（默认端口 `2222`）。
- **户外不带电脑给微单备份（FTP/FTPS `:2121`）**：包里揣一台旧手机 + 2TB Type-C 固态硬盘，开手机热点 + NASDroid FTP/FTPS（端口 `2121`，被动模式 PASV），索尼/佳能相机连上手机热点边拍边把 RAW 原片自动回传进固态硬盘。

---

## 八、5 分钟自证零外联 + 零绑定外网方案

别信任何口头隐私承诺：在 **设置 → 关于** 关闭可选的无状态版本清单检查（`GET /v1/updates/latest`），直接拔掉路由器外网线或打开 **RethinkDNS / NetGuard** 盯 5 分钟，实测 **0 外网数据包**（详见 [5 分钟安全与抓包自检指南](https://nasdroid.com/zh/security)）。

需要出门连回家里时，可用浏览器 **WebRTC P2P 直连**、家里公网 IPv6 / WireGuard / Tailscale，或用 Apache-2.0 开源的 [`nas-relay-edge`](https://github.com/nasdroid-app/nas-relay-edge) 在自己 VPS 上 3 分钟自建不限速私有中继。

---

- **中文官网：** https://nasdroid.com/zh/ · **版本与校验：** https://nasdroid.com/zh/releases · **返回中文主页：** [README.zh-CN.md](../../README.zh-CN.md)
