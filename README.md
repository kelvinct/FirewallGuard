# 🛡️ FirewallGuard Pro (v1.0.1)
**Enterprise Windows Geo-IP Firewall, AI Probe Trap & Deep Security Auditor**  
*Developed by PopSoft Studio — Lightweight (<10 MB RAM) · Zero-Dependency · Dual-Engine Architecture*

[![Platform](https://img.shields.io/badge/Platform-Windows%20Server%202012--2025-blue)](https://github.com/kelvinct/FirewallGuard)
[![Edition](https://img.shields.io/badge/Edition-Dual--Engine-orange)](https://github.com/kelvinct/FirewallGuard)
[![Version](https://img.shields.io/badge/Version-1.0.1-brightgreen)](https://github.com/kelvinct/FirewallGuard/releases/tag/v1.0.1)
[![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20%E7%B9%81%E4%B8%AD%20%7C%20%E7%AE%80%E4%B8%AD%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E%20%7C%20%ED%95%9C%EA%B5%AD%EC%96%B4-green)](https://github.com/kelvinct/FirewallGuard)
[![License](https://img.shields.io/badge/License-Commercial-red)](https://popsoft.gumroad.com/l/bhtju)

[English](#-english) | [繁體中文](#-繁體中文) | [简体中文](#-简体中文) | [日本語](#-日本語) | [한국어](#-한국어) | [Architecture](#-architecture--feature-matrix) | [Installation](#-installation--quick-start) | [Emergency](#-emergency-anti-lockout-command)

---

## 🧭 Architecture & Feature Matrix

```mermaid
flowchart LR
    Internet([Internet / Attackers]) --> WFP["Windows Filtering Platform (WFP)"]
    WFP --> GE["Geo-IP Whitelist<br/>APNIC CIDR · 500 rules/batch"]
    WFP --> TRAP["AI Probe Trap<br/>22 / 445 / 3306 / 11434..."]
    TRAP --> ESC["/24 Subnet Auto-Escalation"]
    WFP --> AUDIT["Deep Security Audit<br/>xp_cmdshell · Rogue Admin · Port 445"]
    GE --> ADMIN["Flagship QR Web Admin<br/>+ 5-min Dynamic IP Sync"]
    ESC --> BAN["FirewallBanList.json"]
    AUDIT --> BAN
```

| Module | Flagship (`FirewallGuard.exe`) | Universal Server (`FirewallGuard_Server2012.exe`) |
|---|---|---|
| Runtime / RAM | Rust · < 10 MB | Zero-dependency native · ~15 MB |
| OS Support | Windows Server 2016–2025 / Win10–11 | Windows Server 2012 / 2012 R2 – 2025 |
| APNIC Geo-IP Whitelist | ✅ | ✅ |
| AI Probe Trap + `/24` Escalation | ✅ | ✅ |
| Mobile QR Web Admin (`:9090`) | ✅ | — |
| 5-min Dynamic IP Sync | ✅ | — |
| Deep Security Audit | ✅ | ✅ |
| Shared Config & License (`FW2-XXXX-XXXX`) | ✅ | ✅ |

---

## 📦 Installation & Quick Start

### System Requirements
| Component | Requirement |
|---|---|
| OS | Windows Server 2012 / 2012 R2 / 2016 / 2019 / 2022 / 2025, or Windows 10/11 (Pro/Enterprise) |
| Privileges | Local Administrator (required to modify Windows Firewall rules) |
| Network | Outbound HTTPS (APNIC Geo-IP sync & license validation) |
| RAM | < 10 MB (Flagship) · ~15 MB (Server2012) |
| Runtime | None — **zero dependencies** (no .NET, no VC++ redistributable) |

### Installation Steps
1. **Download** from [GitHub Releases v1.0.1](https://github.com/kelvinct/FirewallGuard/releases/tag/v1.0.1) or [Gumroad](https://popsoft.gumroad.com/l/bhtju):
   - **Flagship Edition:** [FirewallGuard.exe](https://github.com/kelvinct/FirewallGuard/releases/download/v1.0.1/FirewallGuard.exe) (10.2 MB)
   - **Universal Server Edition:** [FirewallGuard_Server2012.exe](https://github.com/kelvinct/FirewallGuard/releases/download/v1.0.1/FirewallGuard_Server2012.exe) (4.34 MB)
2. **Extract** to a permanent folder (e.g. `C:\FirewallGuard\`). Do **not** run from a temp/Downloads folder.
3. **Right-click → Run as Administrator:**
   - `FirewallGuard.exe` → **Flagship Edition** (Rust, <10 MB RAM, QR Web Admin, dynamic IP sync)
   - `FirewallGuard_Server2012.exe` → **Universal Server Edition** (Server 2012 → 2025, zero-dependency)
4. **First launch** → the app displays your hardware fingerprint: `FW2-XXXX-XXXX`.
5. **Activate:** enter your `license_v2.key` (from your Gumroad receipt) or click **Start 30-Day Free Trial**.
6. **Configure Geo-IP whitelist:** e.g. `HK,CN,TW,SG,JP,US` — downloads APNIC CIDR blocks and batches rules in groups of 500.
7. **Enable AI Probe Trap** (recommended): decoy ports `22, 23, 445, 1433, 3306, 6379, 11434` — any external scan is permanently banned on the first packet.
8. **Add Admin IP & LAN/VPN subnets** to the safe-guard whitelist (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) to prevent self-lockout.
9. **(Flagship only)** Scan the QR code shown in the app to open the Web Admin at `http://LAN-IP:9090/?pin=...`.

### 💡 First-Time Tips
- **DNS server IPs** are auto-exempted from `/24` subnet bans — verify your DNS is reachable after first enable.
- **Enabling rules causes a brief firewall reload** (2–5 seconds) — avoid running during active RDP sessions if possible.
- **Moving to a new server?** Deactivate first: *Settings → Deactivate & Transfer License* → generates a `DEACT-...` signed token → redeem on the new machine for a free key reissue.

---

## 🌐 English

### Overview
**FirewallGuard Pro** is a commercial-grade Windows Defender Firewall manager and active intrusion defense utility built for Windows Server (2012–2025), cloud VPS, and DMZ hosts. It hooks directly into the Windows Filtering Platform (WFP) kernel engine—eliminating third-party driver overhead while blocking brute-force attacks, port scanners, and unauthorized countries at the packet level.

### Key Features
* **Dual-Engine Seamless Switching (1 License = Both Editions):**
  * **`FirewallGuard.exe` (Flagship Edition):** Built in Rust (<10 MB RAM), featuring a **Mobile QR Code Web Admin** (`http://LAN-IP:9090/?pin=...`) and **5-minute automatic dynamic broadband IP syncing**.
  * **`FirewallGuard_Server2012.exe` (Universal Server Edition):** Zero-dependency native engine engineered for legacy **Windows Server 2012 / 2012 R2** through **Server 2025**.
  * **100% Unified Config & Licensing:** Both editions share the same hardware fingerprint (`FW2-XXXX-XXXX`), license key (`license_v2.key`), `FirewallWhitelist.json`, and `FirewallBanList.json`.
* **APNIC Official Geo-IP Whitelisting:** Automatically downloads IPv4 CIDR blocks by ISO country code (e.g., `HK,CN,TW,SG,JP,US`) and batches rules into groups of 500 for peak firewall performance.
* **AI Probe Trap & `/24` Subnet Auto-Escalation:**
  * **Decoy Port Trap:** Any external IP probing decoy ports (`22, 23, 445, 1433, 3306, 6379, 11434...`) is permanently banned on the first packet.
  * **`/24` Subnet Block:** Automatically escalates to a full `x.x.x.0/24` block when 2+ attackers originate from the same subnet (with built-in DNS, Admin IP, and LAN/VPN `10.x` / `172.16-31.x` / `192.168.x` safe-guards).
* **Deep Security Audit & Extensibility:** One-click hardening of SQL Server `xp_cmdshell`, detection of rogue local administrators against your Account Whitelist, unauthorized remote tools (`AnyDesk`/`TeamViewer`), Port 445 exposure, custom log regex scanning (`<HOST>`), and post-ban webhook/command triggers (`###IP###`).
* **VPN Split Tunneling Ready:** Automatically preserves private/VPN subnets (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) and supports dynamic public IP syncing when using VPN split tunneling.

### Licensing & Launch Offer (30% OFF: `LAUNCH30`)
Includes a **30-Day Full-Featured Free Trial** and self-service **Offline License Deactivation & Transfer (`DEACT-...`)**:
* **1YR (1-Year License, 1 PC):** HK$2,000 / year
* **PRO1 (Lifetime License, 1 PC):** HK$10,000
* **PRO3 (Lifetime License, 3 PCs):** HK$15,000
* **ENTP (Enterprise Lifetime, 10 PCs):** HK$26,800
* **Global Online Checkout (Visa / Mastercard / Apple Pay / PayPal):** [Buy on Gumroad](https://popsoft.gumroad.com/l/bhtju) (Use promo code **`LAUNCH30`** for 30% OFF)
* **Direct Support (WhatsApp / Email):** `+852 9860 0473` · `kelvin.popsoft@gmail.com`

---

## 🇭🇰 繁體中文

### 產品簡介
**FirewallGuard Pro** 是專為 Windows Server (2012–2025)、雲端 VPS 及 DMZ 主機設計的輕量級商業防火牆與主動防禦系統。程式直接調用 Windows 核心防火牆引擎，不依賴任何第三方驅動程式，在封包層級精準攔截暴力破解、高危連接埠掃描與未授權國家連線。

### 核心亮點
* **雙引擎無縫切換（買一套授權＝同時擁有兩個版本）：**
  * **`FirewallGuard.exe`（旗艦版）：** 採用 Rust 開發（記憶體佔用 < 10 MB），內建 **手機掃碼 QR Web 管理後台** 與 **每 5 分鐘寬頻浮動 IP 自動同步**。
  * **`FirewallGuard_Server2012.exe`（通用伺服器版）：** 專為 **Windows Server 2012 / 2012 R2** 至 **Server 2025** 打造的零依賴原生版本。
  * **設定與授權 100% 互通：** 兩個版本共用完全相同的機器碼、啟用金鑰、`FirewallWhitelist.json` 與 `FirewallBanList.json`，隨時自由切換不遺失設定。
* **APNIC 官方地區 Geo-IP 白名單：** 一鍵下載指定國家／地區（如 `HK,CN,TW,SG,JP,US`）最新 IPv4 網段，每 500 條網段自動分批建立規則，確保防火牆零延遲高效能。
* **AI 探測主動誘捕與 `/24` 網段封鎖：**
  * **高危埠主動誘捕：** 外部掃描器只要觸碰誘捕埠（`22, 23, 445, 1433, 3306, 6379, 11434...`）即刻零容忍永久封鎖。
  * **`/24` 網段自動升級：** 同一個 `x.x.x.0/24` 網段出現 2 個或以上攻擊 IP 時自動封鎖整個 `/24` 網段（內建 DNS 伺服器、管理員白名單及內網／VPN 網段防誤封保護）。
* **系統深度安全審計：** 一鍵檢測並停用 SQL Server 高危 `xp_cmdshell`、比對安全帳戶白名單排查異常管理員、掃描潛伏遠控木馬與 445 埠曝露，並支援自訂日誌正規掃描 (`<HOST>`) 與封禁後觸發命令 (`###IP###`)。
* **VPN 分割通道支援：** 自動保留內網／VPN 網段 (`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`)，並支援 VPN 分割通道下的公網 IP 動態同步。
* **自助離線授權遷移：** 更換伺服器或重裝系統前，點擊「註銷並遷移授權」即可產生簽章憑證 (`DEACT-...`)，免費換發新機金鑰。

### 授權方案與首發優惠（輸入 `LAUNCH30` 享 7 折）
* **30 天全功能免費試用**
* **1YR（一年期單機授權）：** HK$2,000 / 年
* **PRO1（單機買斷永久版）：** HK$10,000
* **PRO3（三機買斷永久版）：** HK$15,000
* **ENTP（企業十機永久版）：** HK$26,800
* **線上刷卡 / Apple Pay / PayPal 購買：** [前往 Gumroad 商店](https://popsoft.gumroad.com/l/bhtju)（結帳輸入優惠碼 **`LAUNCH30`** 立享 7 折）
* **香港 PayMe / AlipayHK / 技術支援：** WhatsApp `+852 9860 0473` · Email `kelvin.popsoft@gmail.com`

---

## 🇨🇳 简体中文

### 产品简介
**FirewallGuard Pro** 是专为 Windows Server (2012–2025)、云端 VPS 及 DMZ 主机打造的轻量级商业防火墙与主动防御工具。直接驱动 Windows 内核防火墙，无第三方驱动负担，在数据包层拦截暴力破解与端口扫描。

### 核心功能
* **双引擎无缝切换（一套授权通用两个版本）：** 包含 Rust 旗舰版 `FirewallGuard.exe`（<10 MB 内存、手机 QR 扫码 Web 后台、5 分钟动态 IP 同步）与零依赖 `FirewallGuard_Server2012.exe`（兼容 Server 2012–2025），共用 `FirewallWhitelist.json` 与 `FirewallBanList.json`。
* **APNIC 地区 Geo-IP 白名单：** 自动同步指定国家/地区（如 `CN,HK,TW,SG,JP,US`）IPv4 网段，每 500 条自动分批写入防火墙。
* **AI 探测主动诱捕 & `/24` 网段升级封禁：** 探测高危诱捕端口（`22, 445, 3306, 11434...`）即刻永久封禁；同 `/24` 网段出现 2 个以上攻击 IP 自动封禁整段（内置 DNS 与管理员白名单防误封保护）。
* **深度安全审计：** 一键检测并禁用 SQL Server `xp_cmdshell`、排查异常管理员账户、潜伏远控木马与 445 端口暴露。
* **VPN 分割隧道支持：** 自动保留内网/VPN 网段（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`），并支持动态公网 IP 同步。
* **自助离线授权迁移：** 换机或重装前，点击「注销并迁移授权」即可生成签名凭证 (`DEACT-...`)，免费换发新机密钥。

### 授权方案（首发 7 折码 `LAUNCH30`）
* **30 天全功能免费试用**
* **1YR（一年期单机）：** HK$2,000 / 年
* **PRO1（单机买断永久版）：** HK$10,000
* **PRO3（三机买断永久版）：** HK$15,000
* **ENTP（企业十机永久版）：** HK$26,800
* **在线购买：** [Gumroad 商店](https://popsoft.gumroad.com/l/bhtju)（结账输入 **`LAUNCH30`** 享 7 折）
* **技术支持：** WhatsApp `+852 9860 0473`

---

## 🇯🇵 日本語

### 製品概要
**FirewallGuard Pro** は、Windows Server (2012–2025) およびクラウド VPS 向けの軽量・高性能ファイアウォール＆能動防御ツールです。Windows カーネルファイアウォールを直接制御し、ブルートフォース攻撃やポートスキャンをパケットレベルで遮断します。

### 主な機能
* **デュアルエンジン対応（1ライセンスで両エディション利用可能）：** Rust 製フラッグシップ版 `FirewallGuard.exe`（メモリ <10MB、スマホ QR Web 管理画面、5分ごとの動的IP自動同期）と、`FirewallGuard_Server2012.exe`（Server 2012–2025 完全対応）が設定ファイルとライセンスを共有します。
* **APNIC 国別 Geo-IP ホワイトリスト：** 許可する国コード（例：`JP,HK,TW,SG,US`）の最新 IPv4 CIDR を取得し、500件単位で高速バッチ適用します。
* **AI プローブトラップ & `/24` サブネット自動遮断：** おとりポート（`22, 445, 3306, 11434...`）へのアクセスを即座に永久遮断。同一 `/24` サブネットから2つ以上の攻撃IPを検知するとサブネット全体を自動遮断します（DNS・管理者IP誤遮断保護機能付き）。
* **詳細セキュリティ監査：** SQL Server `xp_cmdshell` の無効化、隠し管理者アカウント、不正リモートソフト、ポート 445 開放を一括診断します。
* **VPN スプリットトンネル対応：** プライベート/VPN サブネット（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）を自動保護し、動的パブリック IP 同期にも対応します。
* **オフラインライセンス移行：** サーバー移行・再インストール前に「ライセンスを無効化して移行」をクリックすると署名トークン (`DEACT-...`) が発行され、新しいマシンで無料再発行できます。

### ライセンス（30%OFF コード `LAUNCH30`）
* **30 日間 全機能無料トライアル**
* **1YR（1年間・1台）：** HK$2,000 / 年
* **PRO1（永久・1台）：** HK$10,000
* **PRO3（永久・3台）：** HK$15,000
* **ENTP（永久・10台）：** HK$26,800
* **オンライン購入：** [Gumroad 購入ページ](https://popsoft.gumroad.com/l/bhtju)（コード **`LAUNCH30`** で 30%OFF）

---

## 🇰🇷 한국어

### 제품 개요
**FirewallGuard Pro**는 Windows Server (2012–2025) 및 클라우드 VPS를 위한 초경량 상용 방화벽 및 능동 침입 방어 솔루션입니다. Windows 커널 방화벽을 직접 제어하여 무차별 대입 공격과 포트 스캔을 패킷 수준에서 차단합니다.

### 주요 기능
* **듀얼 엔진 완벽 호환 (1개 라이선스로 두 버전 모두 사용):** Rust 플래그십 에디션 `FirewallGuard.exe`(<10MB 메모리, 모바일 QR 웹 관리, 5분마다 유동 IP 자동 동기화)와 `FirewallGuard_Server2012.exe`(Server 2012–2025 지원)가 설정 및 라이선스 파일을 100% 공유합니다.
* **APNIC 국가별 Geo-IP 화이트리스트:** 허용할 국가 코드(예: `KR,HK,TW,SG,JP,US`)의 최신 IPv4 대역을 다운로드하여 500개 단위로 일괄 적용합니다.
* **AI 탐지 능동 트랩 & `/24` 서브넷 자동 차단:** 위험 트랩 포트(`22, 445, 3306, 11434...`) 스캔 시 즉시 영구 차단하며, 동일 `/24` 서브넷에서 2개 이상의 공격 IP가 감지되면 `/24` 대역 전체를 자동 차단합니다(DNS 및 관리자 IP 보호 내장).
* **시스템 심층 보안 감사:** SQL Server `xp_cmdshell` 차단, 비인가 로컬 관리자 계정, 숨겨진 원격 도구 및 445 포트 노출을 원클릭 점검합니다.
* **VPN 분할 터널링 지원:** 사설/VPN 서브넷(`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`)을 자동 보호하며 동적 공인 IP 동기화를 지원합니다.
* **오프라인 라이선스 이전:** 서버 이전/재설치 전에 "라이선스 비활성화 및 이전"을 클릭하면 서명된 토큰(`DEACT-...`)이 생성되며, 새 머신에서 무료로 재발급됩니다.

### 라이선스 (30% 할인 코드 `LAUNCH30`)
* **30일 무료 체험판 (모든 기능)**
* **1YR (1년, 1대):** HK$2,000 / 년
* **PRO1 (영구, 1대):** HK$10,000
* **PRO3 (영구, 3대):** HK$15,000
* **ENTP (영구, 10대):** HK$26,800
* **온라인 구매:** [Gumroad 온라인 구매](https://popsoft.gumroad.com/l/bhtju) (코드 **`LAUNCH30`** 입력 시 30% 할인)

---

## 🚑 Emergency Anti-Lockout Command
**EN** · **緊急防鎖死恢復指令** · **紧急防锁死恢复指令** · **緊急ロック解除コマンド** · **긴급 잠금 해제 명령**

If you ever lock yourself out of Remote Desktop (RDP), open your cloud provider's VNC console or local Administrator Command Prompt and run:
```cmd
netsh advfirewall set allprofiles firewallpolicy allowinbound,allowoutbound
```

---

## 📜 License & Copyright

© 2025 **PopSoft Studio**. All rights reserved.

**FirewallGuard Pro** is commercial software. Redistribution, resale, reverse engineering, or removal of this attribution is prohibited without prior written permission from PopSoft Studio. License keys are bound to a single hardware fingerprint (`FW2-XXXX-XXXX`) and may be transferred via the official `DEACT-...` offline deactivation flow only.

For licensing inquiries: `kelvin.popsoft@gmail.com`
