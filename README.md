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
    WFP --> SCHED["RDP Office-Hours Schedule<br/>+ 24/7 Pre-Login Windows Service"]
    WFP --> TRAP["AI Probe Trap<br/>22 / 445 / 3306 / 11434..."]
    TRAP --> ESC["/24 Subnet Auto-Escalation"]
    WFP --> AUDIT["Deep Security Audit<br/>xp_cmdshell · Rogue Admin · Port 445"]
    GE --> ADMIN["Built-in Web Admin (:9090)<br/>+ 5-min Dynamic IP Sync"]
    ESC --> BAN["FirewallBanList.json"]
    AUDIT --> BAN
```

| Module | Flagship (`FirewallGuard.exe`) | Universal Server (`FirewallGuard_Server2012.exe`) |
|---|---|---|
| Runtime / RAM | Rust · < 10 MB | Zero-dependency native · ~15 MB |
| OS Support | Windows Server 2016–2025 / Win10–11 | Windows Server 2012 / 2012 R2 – 2025 |
| APNIC Geo-IP Whitelist | ✅ | ✅ |
| AI Probe Trap + `/24` Escalation | ✅ | ✅ |
| 24/7 Pre-Login Windows Service | ✅ (`FirewallGuardSvc`) | ✅ (`FirewallGuard2012Svc`) |
| RDP Office-Hours Schedule | ✅ | ✅ |
| Built-in Web Admin (`:9090`) | ✅ (QR Code + PIN + TOTP) | ✅ (Browser + PIN · LAN & Admin IP) |
| 5-min Dynamic IP Sync | ✅ | ✅ (in 24/7 Service Mode) |
| Deep Security Audit | ✅ | ✅ |
| Shared Config & License (`FW2-XXXX-XXXX`) | ✅ | ✅ |

---


## 📦 Installation & Quick Start

### System Requirements

| Component | Requirement |
|---|---|
| OS | Windows Server 2012 / 2012 R2 / 2016 / 2019 / 2022 / 2025, or Windows 10/11 (Pro/Enterprise) |
| Privileges | Local Administrator (required to modify Windows Firewall rules & install background service) |
| Network | Outbound HTTPS (APNIC Geo-IP sync & dynamic IP detection) |
| RAM | < 10 MB (Flagship) · ~15 MB (Server2012) |
| Runtime | None — **zero dependencies** (no .NET install, no VC++ redistributable) |

### Installation Steps
1. **Download** from [GitHub Releases v1.0.1](https://github.com/kelvinct/FirewallGuard/releases/tag/v1.0.1) or [Gumroad]((https://popsoft.gumroad.com/l/bhtju)):
   - **Flagship Edition:** [FirewallGuard.exe](https://github.com/kelvinct/FirewallGuard/releases/download/v1.0.1/FirewallGuard.exe) (~10.2 MB)
   - **Universal Server Edition:** [FirewallGuard_Server2012.exe](https://github.com/kelvinct/FirewallGuard/releases/download/v1.0.1/FirewallGuard_Server2012.exe) (~4.4 MB)
2. **Extract** to a permanent folder (e.g. `C:\FirewallGuard\`). Do **not** run from a temp/Downloads folder if installing the 24/7 Windows Service.
3. **Right-click → Run as Administrator:**
   - `FirewallGuard.exe` → **Flagship Edition** (Rust, <10 MB RAM, QR Web Admin, 5-min dynamic IP sync)
   - `FirewallGuard_Server2012.exe` → **Universal Server Edition** (Server 2012 → 2025, zero-dependency, 5-language UI)
4. **First launch** → the app displays your hardware fingerprint: `FW2-XXXX-XXXX`.
5. **Activate:** enter your license key (from your Gumroad/PayMe receipt) or use the **30-Day Full-Featured Free Trial**.
6. **Configure Geo-IP whitelist:** e.g. `HK,CN,TW,SG,JP,US` — downloads APNIC CIDR blocks and batches rules in groups of 500.
7. **Enable AI Probe Trap** (recommended): decoy ports `22, 23, 445, 1433, 3306, 6379, 11434` — any external scan is permanently banned on the first packet.
8. **Optional Enterprise Automation:**
   - **RDP Office-Hours Schedule:** Set open hours (e.g. `08:30` to `20:30`) and days (`Mon,Tue,Wed,Thu,Fri,Sat`) to automatically lock RDP outside business hours.
   - **24/7 Pre-Login Windows Service:** Click **Install & Start Service** so protection, dynamic IP syncing, and RDP schedules run 24/7 even before Windows login.
   - **Web Admin (`:9090`):** Enable Web Admin to manage bans and rules from your browser/phone over LAN/VPN **or directly from your Admin Whitelist public IP(s)**.

### 💡 First-Time Tips
- **DNS server IPs** and private/VPN ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) are auto-exempted from `/24` subnet bans to prevent self-lockout.
- **Keep Web Admin running 24/7:** Enable Web Admin first (so `WebAdmin.json` saves `"enabled": true`), then restart the Windows Service (`FirewallGuardSvc` / `FirewallGuard2012Svc`) so port `9090` stays active even when the desktop window is closed.
- **Moving to a new server?** Deactivate first: *Activate License → Deactivate & Transfer* → generates a `DEACT-...` signed receipt → redeem on the new machine for a free key reissue.

---
## 🌐 English

### Overview
**FirewallGuard Pro** is a commercial-grade Windows Defender Firewall manager and active intrusion defense utility built for Windows Server (2012–2025), cloud VPS, and DMZ hosts. It hooks directly into the Windows Filtering Platform (WFP) kernel engine—eliminating third-party driver overhead while blocking brute-force attacks, port scanners, and unauthorized countries at the packet level.

### Key Features
* **Dual-Engine Seamless Switching (1 License = Both Editions):**
  * **`FirewallGuard.exe` (Flagship Edition):** Built in Rust (<10 MB RAM), featuring a **Mobile QR Code Web Admin**, **24/7 Windows Service**, **RDP Office-Hours Schedule**, and **5-minute automatic dynamic broadband IP syncing**.
  * **`FirewallGuard_Server2012.exe` (Universal Server Edition):** Zero-dependency native engine engineered for legacy **Windows Server 2012 / 2012 R2** through **Server 2025**, also including **24/7 Windows Service**, **RDP Office-Hours Schedule**, and **Built-in Web Admin (`:9090`)**.
  * **100% Unified Config & Licensing:** Both editions share the same hardware fingerprint (`FW2-XXXX-XXXX`), license key (`license_v2.key`), `FirewallWhitelist.json`, `FirewallBanList.json`, and `WebAdmin.json`.
* **APNIC Official Geo-IP Whitelisting:** Automatically downloads IPv4 CIDR blocks by ISO country code (e.g., `HK,CN,TW,SG,JP,US`) and batches rules into groups of 500 for peak firewall performance.
* **AI Probe Trap & `/24` Subnet Auto-Escalation:**
  * **Decoy Port Trap:** Any external IP probing decoy ports (`22, 23, 445, 1433, 3306, 6379, 11434...`) is permanently banned on the first packet.
  * **`/24` Subnet Block:** Automatically escalates to a full `x.x.x.0/24` block when 2+ attackers originate from the same subnet (with built-in DNS, Admin IP, and LAN/VPN `10.x` / `172.16-31.x` / `192.168.x` safe-guards).
* **24/7 Pre-Login Windows Service & RDP Office-Hours Schedule:** Runs unattended before Windows login and automatically locks RDP ports outside configured business hours.
* **Web Admin Remote Access (`:9090`):** Automatically configures `Safe_Allow_WebAdmin` to allow both LAN/VPN ranges and your **Admin Whitelist public IP(s)** for direct remote browser access without VPN.
* **Deep Security Audit & Extensibility:** One-click hardening of SQL Server `xp_cmdshell`, detection of rogue local administrators against your Account Whitelist, unauthorized remote tools (`AnyDesk`/`TeamViewer`), Port 445 exposure, custom log regex scanning (`<HOST>`), and post-ban webhook/command triggers (`###IP###`).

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
  * **`FirewallGuard.exe`（旗艦版）：** 採用 Rust 開發（記憶體佔用 < 10 MB），內建 **手機掃碼 QR Web 管理後台**、**24/7 系統背景服務**、**RDP 工作時段排程** 與 **每 5 分鐘寬頻浮動 IP 自動同步**。
  * **`FirewallGuard_Server2012.exe`（通用伺服器版）：** 專為 **Windows Server 2012 / 2012 R2** 至 **Server 2025** 打造的零依賴原生版本，同樣完整支援 **24/7 系統背景服務**、**RDP 工作時段排程** 與 **內建 Web 管理後台 (`:9090`)**。
  * **設定與授權 100% 互通：** 兩個版本共用完全相同的機器碼、啟用金鑰、`FirewallWhitelist.json`、`FirewallBanList.json` 與 `WebAdmin.json`，隨時自由切換不遺失設定。
* **APNIC 官方地區 Geo-IP 白名單：** 一鍵下載指定國家／地區（如 `HK,CN,TW,SG,JP,US`）最新 IPv4 網段，每 500 條網段自動分批建立規則，確保防火牆零延遲高效能。
* **AI 探測主動誘捕與 `/24` 網段封鎖：**
  * **高危埠主動誘捕：** 外部掃描器只要觸碰誘捕埠（`22, 23, 445, 1433, 3306, 6379, 11434...`）即刻零容忍永久封鎖。
  * **`/24` 網段自動升級：** 同一個 `x.x.x.0/24` 網段出現 2 個或以上攻擊 IP 時自動封鎖整個 `/24` 網段（內建 DNS 伺服器、管理員白名單及內網／VPN 網段防誤封保護）。
* **24/7 開機免登入系統服務 & RDP 工作時段自動排程：** 伺服器重開機未登入桌面依然 24 小時全自動守護，並在非辦公時段自動鎖死遠端桌面連接埠。
* **Web 管理後台 (`:9090`) 支援白名單公網 IP 直連：** `Safe_Allow_WebAdmin` 規則自動放行內網／VPN 網段以及您的「管理白名單公網 IP」，無需 VPN 亦可遠端管理。
* **系統深度安全審計：** 一鍵檢測並停用 SQL Server 高危 `xp_cmdshell`、比對安全帳戶白名單排查異常管理員、掃描潛伏遠控木馬與 445 埠曝露，並支援自訂日誌正規掃描 (`<HOST>`) 與封禁後觸發命令 (`###IP###`)。
* **自助離線授權遷移：** 更換伺服器或重裝系統前，點擊「註銷並遷移授權」即可產生簽章憑證 (`DEACT-...`)，免費換發新機金鑰。

### 授權方案與首發優惠（輸入 `LAUNCH30` 享 7 折）
* **30 天全功能免費試用**
* **1YR（一年期單機授權）：** HK$2,000 / 年 ｜ **PRO1（單機永久版）：** HK$10,000 ｜ **PRO3（三機永久版）：** HK$15,000 ｜ **ENTP（企業十機版）：** HK$26,800
* **線上刷卡 / Apple Pay / PayPal 購買：** [前往 Gumroad 商店](https://popsoft.gumroad.com/l/bhtju)（結帳輸入優惠碼 **`LAUNCH30`** 立享 7 折）
* **香港 PayMe / AlipayHK / 技術支援：** WhatsApp `+852 9860 0473` · Email `kelvin.popsoft@gmail.com`

---

## 🇨🇳 简体中文

### 产品简介
**FirewallGuard Pro** 是专为 Windows Server (2012–2025)、云端 VPS 及 DMZ 主机打造的轻量级商业防火墙与主动防御工具。直接驱动 Windows 内核防火墙，无第三方驱动负担，在数据包层拦截暴力破解与端口扫描。

### 核心功能
* **双引擎无缝切换（一套授权通用两个版本）：** 包含 Rust 旗舰版 `FirewallGuard.exe`（<10 MB 内存、手机 QR 扫码 Web 后台、5 分钟动态 IP 同步）与零依赖 `FirewallGuard_Server2012.exe`（兼容 Server 2012–2025），共用 `FirewallWhitelist.json`、`FirewallBanList.json` 与 `WebAdmin.json`，均支持 **24/7 系统后台服务**、**RDP 工作时段排程** 与 **Web 管理后台 (`:9090`)**。
* **APNIC 地区 Geo-IP 白名单：** 自动同步指定国家/地区（如 `CN,HK,TW,SG,JP,US`）IPv4 网段，每 500 条自动分批写入防火墙。
* **AI 探测主动诱捕 & `/24` 网段升级封禁：** 探测高危诱捕端口（`22, 445, 3306, 11434...`）即刻永久封禁；同 `/24` 网段出现 2 个以上攻击 IP 自动封禁整段（内置 DNS 与管理员白名单防误封保护）。
* **24/7 开机免登录后台服务 & RDP 工作时段排程：** 无人值守全天候防护，非办公时段自动锁定远程桌面端口；Web 后台 (`:9090`) 支持内网/VPN 及管理员白名单公网 IP 远程直连。
* **深度安全审计 & 离线授权迁移：** 一键禁用 SQL Server `xp_cmdshell`、排查异常管理员与 445 端口暴露；换机前生成签名凭证 (`DEACT-...`) 免费换发新机密钥。
* **授权方案（首发 7 折码 `LAUNCH30`）：** 1YR HK$2,000/年 | PRO1 HK$10,000 | PRO3 HK$15,000 | ENTP HK$26,800 · [Gumroad 在线购买](https://popsoft.gumroad.com/l/bhtju) · WhatsApp `+852 9860 0473`

---

## 🇯🇵 日本語

### 製品概要
**FirewallGuard Pro** は、Windows Server (2012–2025) およびクラウド VPS 向けの軽量・高性能ファイアウォール＆能動防御ツールです。Windows カーネルファイアウォールを直接制御し、ブルートフォース攻撃やポートスキャンをパケットレベルで遮断します。

### 主な機能
* **デュアルエンジン対応（1ライセンスで両エディション利用可能）：** Rust 製フラッグシップ版 `FirewallGuard.exe`（メモリ <10MB、スマホ QR Web 管理画面）と、`FirewallGuard_Server2012.exe`（Server 2012–2025 完全対応）が設定ファイルとライセンスを100%共有。両エディションとも **24/7 Windows バックグラウンドサービス**、**RDP 営業時間スケジュール**、**内蔵 Web 管理画面 (`:9090`)**、**5分ごとの動的IP自動同期** を搭載しています。
* **APNIC 国別 Geo-IP ホワイトリスト & AI プローブトラップ：** 許可する国コード（例：`JP,HK,TW,SG,US`）の最新 IPv4 CIDR を500件単位で適用。おとりポート（`22, 445, 3306, 11434...`）アクセスを即座に永久遮断し、同一 `/24` から2つ以上の攻撃IP検知でサブネット全体を自動遮断します。
* **詳細セキュリティ監査 & オフラインライセンス移行：** SQL Server `xp_cmdshell` 無効化、隠し管理者・ポート445監査。サーバー移行時は署名トークン (`DEACT-...`) で無料再発行可能。
* **ライセンス（30%OFF コード `LAUNCH30`）：** 1YR (1年) HK$2,000 / PRO1 (永久1台) HK$10,000 / PRO3 (3台) HK$15,000 / ENTP (10台) HK$26,800 · [Gumroad 購入ページ](https://popsoft.gumroad.com/l/bhtju)

---

## 🇰🇷 한국어

### 제품 개요
**FirewallGuard Pro**는 Windows Server (2012–2025) 및 클라우드 VPS를 위한 초경량 상용 방화벽 및 능동 침입 방어 솔루션입니다. Windows 커널 방화벽을 직접 제어하여 무차별 대입 공격과 포트 스캔을 패킷 수준에서 차단합니다.

### 주요 기능
* **듀얼 엔진 완벽 호환 (1개 라이선스로 두 버전 모두 사용):** Rust 플래그십 에디션 `FirewallGuard.exe`(<10MB 메모리, 모바일 QR 웹 관리)와 `FirewallGuard_Server2012.exe`(Server 2012–2025 지원)가 설정 및 라이선스 파일을 100% 공유하며, 두 버전 모두 **24/7 Windows 백그라운드 서비스**, **RDP 업무시간 스케줄**, **내장 웹 관리 콘솔 (`:9090`)**, **5분마다 유동 IP 자동 동기화**를 지원합니다.
* **APNIC 국가별 Geo-IP 화이트리스트 & AI 탐지 트랩：** 허용할 국가 코드(예: `KR,HK,TW,SG,JP,US`)의 최신 IPv4 대역을 500개 단위로 적용하며, 트랩 포트(`22, 445, 3306, 11434...`) 스캔 즉시 영구 차단 및 동일 `/24` 서브넷 자동 차단을 수행합니다.
* **시스템 심층 보안 감사 & 오프라인 라이선스 이전：** SQL Server `xp_cmdshell` 차단, 비인가 관리자 및 445 포트 점검. 서버 이전 시 서명된 토큰(`DEACT-...`)으로 무료 재발급 지원.
* **라이선스 (30% 할인 코드 `LAUNCH30`):** 1YR (1년) HK$2,000 | PRO1 (영구1대) HK$10,000 | PRO3 (3대) HK$15,000 | ENTP (10대) HK$26,800 · [Gumroad 온라인 구매](https://popsoft.gumroad.com/l/bhtju)

---

## 🚑 Emergency Anti-Lockout Command
**EN** · **緊急防鎖死恢復指令** · **紧急防锁死恢复指令** · **緊急ロック解除コマンド** · **긴급 잠금 해제 명령**

If you ever lock yourself out of Remote Desktop (RDP), open your cloud provider's VNC console or local Administrator Command Prompt and run:
```cmd
netsh advfirewall set allprofiles firewallpolicy allowinbound,allowoutbound
```

---

## 📜 License & Copyright

© 2026 **PopSoft Studio**. All rights reserved.

**FirewallGuard Pro** is commercial software. Redistribution, resale, reverse engineering, or removal of this attribution is prohibited without prior written permission from PopSoft Studio. License keys are bound to a single hardware fingerprint (`FW2-XXXX-XXXX`) and may be transferred via the official `DEACT-...` offline deactivation flow only.

For licensing inquiries: `kelvin.popsoft@gmail.com`
