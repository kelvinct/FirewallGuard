<div align="center">

# 🛡 FirewallGuard Pro
**Lightweight Geo-IP, AI Probe Trap & Anti-Bruteforce Windows Security Firewall Manager**  
**Windows 伺服器地區白名單、AI 探測主動誘捕與防暴力破解智能防火牆**

[![Platform](https://shields.io)](https://github.com)
[![Languages](https://shields.io)](https://github.com)
[![Trial](https://shields.io)](https://github.com)

### 👉 Direct Downloads (v1.0.1 — 30-Day Full Free Trial / 30 天全功能免費試用) 👈

| Edition / 版本 | Supported OS / 支援系統 | Download Link / 直接下載 |
| :--- | :--- | :--- |
| **🚀 Flagship Rust Edition**<br>旗艦原生版 (< 10 MB RAM · 繁/简/EN) | Windows 10, Windows 11,<br>**Windows Server 2016 / 2019 / 2022 / 2025** | [**Download FirewallGuard.exe**](https://github.com/kelvinct/FirewallGuard/releases/download/v1.0.1/FirewallGuard.exe) |
| **🌐 Universal 5-Language Edition**<br>五國語言通用版 (EN/繁/简/JP/KR) | **Windows Server 2012 / 2012 R2**,<br>Server 2016–2025 & Windows 10 / 11 | [**Download FirewallGuard_Server2012.exe**](https://github.com/kelvinct/FirewallGuard/releases/download/v1.0.1/FirewallGuard_Server2012.exe) |

*(Single standalone executables · No installation or external runtime required / 單一獨立執行檔 · 免安裝零依賴)*

</div>

---

## 📖 Overview / 產品簡介

**FirewallGuard Pro** is a blazing-fast, lightweight Windows security firewall manager engineered specifically for **Windows Server (2012–2025)**, **Cloud VPS**, and **Home/Office DMZ hosts**. It directly controls the Windows Defender Firewall kernel engine to block global port scanners, trap AI reconnaissance bots, restrict web access by country, and stop RDP brute-force attacks automatically.

**FirewallGuard Pro** 是一款專為 **Windows Server (2012–2025)**、**雲端 VPS** 及 **家用/公司 DMZ 主機** 打造的原生單一執行檔安全防護工具。直接調用 Windows 原生防火牆底層引擎，一鍵阻擋全球惡意掃描、主動誘捕 AI 探測機器人並防範 RDP 暴力破解。

---

## ✨ Key Features / 核心功能亮點

| Feature / 功能模組 | Description / 詳細說明 |
| :--- | :--- |
| **🤖 AI Probe Trap & Active Defense**<br>AI 探測主動誘捕與網段封鎖 | Configurable decoy trap ports (`22, 23, 445, 1433, 3306, 6379, 11434`, etc.) for zero-tolerance banning on first probe, plus automatic `/24` subnet escalation against rotating AI cloud botnets and built-in visual architecture flow diagram.<br>支援自訂高危誘捕連接埠（外部 IP 觸碰即刻永久封鎖），並針對 AI 雲端殭屍網路自動升級封鎖整個 `/24` 網段，內建視覺化運作架構圖解。 |
| **🌍 Country / Geo-IP Whitelisting**<br>國家與地區級別精準放行 | Automatically fetches the latest IPv4 CIDR blocks from APNIC for your chosen ISO country codes (`HK,TW,CN,SG,JP,KR,US`, etc.), batching them cleanly into high-performance Windows Firewall rules (500 CIDRs/rule). Only allowed regions can reach your Web ports.<br>自動從 APNIC 官方資料庫同步最新 IPv4 網段，支援自訂 ISO 國家代碼，自動分批建立高效能規則，僅允許指定地區存取您的 Web 服務。 |
| **🛡 Automated Brute-Force AutoBan & SQL Audit**<br>智能防暴力破解與 SQL 安全體檢 | Continuously monitors Windows Firewall DROP logs & failed RDP logins to ban attackers permanently, plus 1-click SQL Server instance audit to disable high-risk `xp_cmdshell`.<br>實時監控防火牆攔截日誌與登入失敗紀錄，自動永久封鎖惡意 IP，並提供一鍵檢測所有 SQL Server 實例及停用高危 `xp_cmdshell`。 |
| **🔄 Dynamic Broadband IP Auto-Sync**<br>寬頻浮動公網 IP 自動同步 (DMZ 救星) | Checks your ISP public IP every 5 minutes (Flagship Edition) or via 1-click fetch. Whenever your dynamic broadband IP changes, FirewallGuard automatically updates your Admin Whitelist and reloads firewall rules—preventing lockouts.<br>自動偵測寬頻商派發的最新公網 IP，一旦變動即自動更新白名單並重寫防火牆規則，斷線重連永不鎖死。 |
| **📱 Mobile QR PIN Web Admin**<br>手機相機掃碼遙距管理後台 | Built-in lightweight web dashboard (Flagship Edition) restricted strictly to Admin IPs and LAN/VPN subnets. Scan the on-screen QR code with your phone camera to auto-login and manage rules or unban IPs on the go.<br>內建輕量級網頁控制台（僅限管理白名單與 VPN 內網存取），手機相機掃描 QR Code 即可免打字登入管理。 |
| **👓 Large-Font 5-Language UI & Tooltips**<br>清晰大字體、五國語言與全介面懸停提示 | High-contrast large typography with interactive hover tooltips across all controls, supporting instant switching between **English**, **繁體中文**, **简体中文**, **日本語**, and **한국어**.<br>採用高對比大字體介面設計（50+ 友善不費眼力），全介面附帶滑鼠懸停提示氣泡，並支援 **繁體中文**、**简体中文**、**English**、**日本語** 與 **한국어** 即時切換。 |

---

## 💎 Pricing & Lifetime License Tiers / 買斷永久授權方案

All editions include **one-time payment (no monthly subscription)**, **hardware fingerprint binding** (shared across both editions), and **lifetime free updates**:

| License Tier / 授權方案 | Devices / 授權台數 | Price / 售價 (One-Time) | Best For / 適用對象 |
| :--- | :--- | :--- | :--- |
| **30-Day Free Trial** | 1 PC / Server | **Free / HK$0** | Full Pro features unlocked for 30 days / 完整 Pro 版全功能免費試用 30 天 |
| **Personal (`PRO1`)** | **1** Windows PC / Server | **HK$5,000** | Individual developers, VPS owners, home/office DMZ hosts / 個人站長、單台主機 |
| **Multi-Server (`PRO3`)** | **3** Windows PCs / Servers | **HK$11,800** | Production + Staging + Backup servers / 多台雲端 VPS 與業務主機 |
| **Enterprise (`ENTP`)** | **10** Windows PCs / Servers | **HK$26,800** | Corporate IT departments & system integrators / 中小企 IT 部門與系統整合商 |

---

## 🔑 How to Purchase & Activate / 購買與啟用步驟

1. **Download & Run / 下載執行**：Download [`FirewallGuard.exe`](https://github.com) (Windows 10/11 & Server 2016–2025) or [`FirewallGuard_Server2012.exe`](https://github.com) (Windows Server 2012–2025) and run as Administrator. Enjoy **30 days** of full-featured free trial.
2. **Select Tier & Scan QR / 選擇方案並掃碼付款**：Click **🔑 Activate (啟用授權)** in the top bar, choose `PRO1`, `PRO3`, or `ENTP`, and scan the built-in **PayMe** or **AlipayHK** QR code (click image to zoom; note your Machine ID and save the payment screenshot).
3. **Send Machine ID & Screenshot / 發送機器碼與截圖**：Click **💬 WhatsApp Receipt** (`+852 9860 0473`) or **📧 Email Request** (`kelvin.popsoft@gmail.com`) inside the app to send your Hardware Machine ID(s) (`FW2-XXXX-XXXX`) and payment screenshot.
4. **Activate Lifetime Access / 輸入金鑰永久解鎖**：Paste your `FWG2-...` license key(s) into the activation box to unlock lifetime protection.

---

## 💻 System Requirements / 系統需求

* **Flagship Rust Edition (`FirewallGuard.exe`)**：Windows 10, Windows 11, Windows Server 2016 / 2019 / 2022 / 2025 (64-bit)
* **Universal 5-Language Edition (`FirewallGuard_Server2012.exe`)**：Windows Server 2012 / 2012 R2, Server 2016 / 2019 / 2022 / 2025, Windows 10 / 11 (64-bit)
* **Permissions / 權限要求**：Administrator privileges required to manage Windows Defender Firewall rules.

---

## 📬 Support & Contact / 技術支援與聯繫

* **WhatsApp / 即時客服**：`+852 9860 0473`
* **Email / 客服信箱**：`kelvin.popsoft@gmail.com`
* **Developer / 開發團隊**：PopSoft Studio
