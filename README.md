<div align="center">

# 🛡 FirewallGuard Pro
**Lightweight Geo-IP, AI Probe Trap, Deep Breach Audit & Anti-Bruteforce Windows Security Firewall Manager**  
**Windows 伺服器地區白名單、AI 探測主動誘捕、深度入侵安全審計與防暴力破解智能防火牆**  
**Windows サーバー地域ホワイトリスト・AIプローブトラップ・詳細侵入監査・総当たり攻撃防御ファイアウォール**  
**Windows 서버 국가별 화이트리스트 · AI 탐지 트랩 · 심층 보안 감사 · 무차별 대입 공격 방어 스마트 방화벽**

[![Platform](https://shields.io)](https://github.com)
[![Languages](https://shields.io)](https://github.com)
[![Trial](https://shields.io)](https://github.com)

### 👉 Direct Downloads (30-Day Full Free Trial / 30 天全功能免費試用 / 30日間無料試用 / 30일 무료 체험) 👈

| Edition / 版本 / エディション / 에디션 | Supported OS / 支援系統 / 対応OS / 지원 OS | Download Link / 直接下載 / ダウンロード / 다운로드 |
| :--- | :--- | :--- |
| **🚀 Flagship Rust Edition**<br>旗艦原生版 · 旗舰原生版<br>フラッグシップ版 · 플래그십 에디션<br>*(< 10 MB RAM · EN/繁/简/JP/KR)* | Windows 10, Windows 11,<br>**Windows Server 2016 / 2019 / 2022 / 2025** | [**Download FirewallGuard.exe**](https://github.com/kelvinct/FirewallGuard/releases/download/v1.0.1/FirewallGuard.exe) |
| **🌐 Universal Server Edition**<br>通用伺服器版 · 通用服务器版<br>ユニバーサル版 · 유니버설 서버 에디션<br>*(EN/繁/简/JP/KR)* | **Windows Server 2012 / 2012 R2**,<br>Server 2016–2025 & Windows 10 / 11 | [**Download FirewallGuard_Server2012.exe**](https://github.com/kelvinct/FirewallGuard/releases/download/v1.0.1/FirewallGuard_Server2012.exe) |

*(Single standalone executables · Auto UAC elevation · No installation required)*  
*(單一獨立執行檔 · 自動管理員提權 · 免安裝零依賴 / 単一実行ファイル・自動管理者昇格・インストール不要 / 단일 실행 파일 · 자동 관리자 권한 상승 · 설치 불필요)*

</div>

---

## 📖 Overview / 產品簡介 / 製品概要 / 제품 개요

* **English:** **FirewallGuard Pro** is a blazing-fast, lightweight Windows security firewall manager and breach-auditing suite engineered specifically for **Windows Server (2012–2025)**, **Cloud VPS**, and **Home/Office DMZ hosts**. It directly controls the Windows Defender Firewall kernel engine to block global port scanners, trap AI reconnaissance bots, restrict web access by country, audit system backdoors, and stop RDP brute-force attacks automatically.
* **繁體中文 / 简体中文：** **FirewallGuard Pro** 是一款專為 **Windows Server (2012–2025)**、**雲端 VPS** 及 **家用/公司 DMZ 主機** 打造的原生單一執行檔安全防護與深度審計工具。直接調用 Windows 原生防火牆底層引擎，一鍵阻擋全球惡意掃描、主動誘捕 AI 探測機器人、排查系統入侵後門並防範 RDP 暴力破解。
* **日本語：** **FirewallGuard Pro** は、**Windows Server (2012–2025)**、**クラウドVPS**、および **オフィス/自宅のDMZサーバー** 向けに設計された超軽量・高速なセキュリティファイアウォール管理＆詳細侵入監査ツールです。Windows Defender ファイアウォールのカーネルエンジンを直接制御し、世界中のポートスキャナーやAI偵察ボットを自動遮断し、国別アクセス制限およびRDP総当たり攻撃の自動防御を実現します。
* **한국어：** **FirewallGuard Pro**는 **Windows Server (2012–2025)**, **클라우드 VPS** 및 **사무실/가정용 DMZ 호스트**를 위해 설계된 초경량 초고속 Windows 보안 방화벽 관리 및 심층 침해 감사 프로그램입니다. Windows Defender 방화벽 커널 엔진을 직접 제어하여 전 세계 포트 스캐너와 AI 정찰 봇을 능동적으로 유인·차단하고, 국가별 웹 접근 제한 및 RDP 무차별 대입 공격을 자동으로 방어합니다.

---

## ✨ Key Features / 核心功能亮點 / 主な機能 / 핵심 기능

| Feature / 功能模組 / 機能 / 기능 | Description / 詳細說明 / 説明 / 설명 |
| :--- | :--- |
| **🤖 AI Probe Trap & DNS Safe-Guard**<br>AI 探測主動誘捕與 DNS 防誤封保護<br>AIトラップ & DNS誤遮断保護<br>AI 탐지 트랩 및 DNS 오차단 보호 | * **EN:** Configurable decoy trap ports (`22, 23, 445, 1433, 3306, 6379, 11434`, etc.) for zero-tolerance banning on first probe, automatic `/24` subnet escalation with built-in **DNS Server & Admin Whitelist Safe-Guard**, visual architecture diagram, and a **3-second `● LIVE` pulse monitor**.<br>* **繁/简：** 支援自訂高危誘捕連接埠（外部 IP 觸碰即刻永久封鎖），針對 AI 雲端殭屍網路自動升級封鎖整個 `/24` 網段（**內建 DNS 伺服器與白名單防連坐保護**），內建運作架構圖解及 **3 秒 `● LIVE` 實時呼吸指示燈**。<br>* **JP:** おとりポート (`22, 23, 445, 1433, 3306, 6379, 11434` 等) へのアクセス検知で即座に永久遮断。**DNSサーバー＆ホワイトリスト保護機能付き** の `/24` サブネット自動遮断と **3秒ごとの `● LIVE` リアルタイム監視** を搭載。<br>* **KR:** 위험 포트(`22, 23, 445, 1433, 3306, 6379, 11434` 등) 스캔 감지 즉시 영구 차단. **DNS 서버 및 화이트리스트 보호 기능**이 내장된 `/24` 서브넷 자동 차단과 **3초 주기 `● LIVE` 실시간 감시 표시등**을 제공합니다. |
| **🔍 Deep Security Audit & Advanced Defense**<br>深度安全審計與進階防禦擴充<br>詳細セキュリティ監査 & 高度防御<br>심층 보안 감사 및 고급 방어 확장 | * **EN:** 1-click audit for SQL Server `xp_cmdshell` hardening, hidden local Administrators, suspicious scheduled tasks, rogue remote tools (`AnyDesk`/`TeamViewer` in `ProgramData`/`Public`), startup keys, and Port `445` exposure—plus **Allowed Accounts Whitelist**, **Post-Ban Webhook/Command (`###IP###`)**, and **Custom App Log Scanner (`<HOST>`)**.<br>* **繁/简：** 一鍵深度審計 SQL Server 高危 `xp_cmdshell`、隱藏本機管理員、異常排程、`ProgramData`/`Public` 潛伏遠控木馬與 `445` 埠曝露，並支援 **安全帳戶白名單**、**封禁後觸發命令 (`###IP###`)** 與 **自訂日誌掃描 (`<HOST>`)**。<br>* **JP:** SQL Server `xp_cmdshell` 無効化、隠し管理者、不審なタスク、不正リモートソフト、ポート `445` 開放を一括監査。**許可アカウント**、**遮断後実行コマンド (`###IP###`)**、**カスタムログスキャン (`<HOST>`)** にも対応。<br>* **KR:** SQL Server `xp_cmdshell` 차단, 숨겨진 관리자, 의심 예약 작업, 비표준 원격 도구 및 `445` 포트 노출을 원클릭 감사하며 **허용 계정 목록**, **차단 후 실행 명령(`###IP###`)**, **사용자 지정 로그 스캔(`<HOST>`)**을 지원합니다. |
| **🌍 Country / Geo-IP Whitelisting**<br>國家與地區級別精準放行<br>国・地域別ホワイトリスト制限<br>국가별 Geo-IP 화이트리스트 | * **EN:** Automatically fetches the latest IPv4 CIDR blocks from APNIC for your chosen ISO country codes (`HK,TW,CN,SG,JP,KR,US`, etc.), batching them cleanly into high-performance Windows Firewall rules (500 CIDRs/rule).<br>* **繁/简：** 自動從 APNIC 官方資料庫同步最新 IPv4 網段，支援自訂 ISO 國家代碼，自動分批建立高效能規則（每 500 網段一條規則），僅允許指定地區存取您的 Web 服務。<br>* **JP:** 指定したISO国コード（`JP,KR,HK,TW,CN,SG,US` 等）の最新IPv4 CIDRをAPNICから自動取得し、500 CIDR単位でバッチ処理して高速なファイアウォールルールを適用します。<br>* **KR:** 선택한 ISO 국가 코드(`KR,JP,HK,TW,CN,SG,US` 등)의 최신 IPv4 CIDR 대역을 APNIC에서 자동 동기화하여 500개 단위로 일괄 적용함으로써 허용된 국가만 웹 포트에 접근하도록 제한합니다. |
| **🔄 Dynamic Broadband IP Auto-Sync**<br>寬頻浮動公網 IP 自動同步 (DMZ 救星)<br>動的グローバルIP自動同期<br>유동 공인 IP 자동 동기화 | * **EN:** Checks your ISP public IP every 5 minutes (Flagship Edition) or via 1-click fetch. Whenever your dynamic broadband IP changes, FirewallGuard automatically updates your Admin Whitelist and reloads firewall rules—preventing lockouts.<br>* **繁/简：** 自動偵測寬頻商派發的最新公網 IP，一旦變動即自動更新白名單並重寫防火牆規則，斷線重連永不鎖死。<br>* **JP:** 5分ごとに現在のグローバルIPを自動確認（フラッグシップ版）し、動的IPが変更された場合は管理者ホワイトリストとルールを自動更新してロックアウトを防ぎます。<br>* **KR:** 5분마다 공인 IP 변경 여부를 자동 확인(플래그십 에디션)하여 유동 IP가 변경되면 관리자 화이트리스트와 방화벽 규칙을 자동으로 업데이트해 원격 접속 잠김을 방지합니다. |
| **📱 Mobile QR PIN Web Admin**<br>手機相機掃碼遙距管理後台<br>スマホQRコードWeb管理画面<br>모바일 QR 코드 원격 웹 관리 | * **EN:** Built-in lightweight web dashboard (Flagship Edition) restricted strictly to Admin IPs and LAN/VPN subnets. Scan the on-screen QR code with your phone camera to auto-login and manage rules or unban IPs on the go.<br>* **繁/简：** 內建輕量級網頁控制台（僅限管理白名單與 VPN 內網存取），手機相機掃描 QR Code 即可免打字登入管理。<br>* **JP:** 管理者IPおよびLAN/VPN内からのみアクセス可能な軽量Web管理画面を内蔵（フラッグシップ版）。スマホカメラでQRコードを読み取るだけで自動ログインし、外出先からルール管理やIP遮断解除が可能です。<br>* **KR:** 관리자 IP 및 LAN/VPN 내부망에서만 접근 가능한 경량 웹 대시보드를 내장(플래그십 에디션)하여 스마트폰 카메라로 QR 코드를 스캔하면 자동 로그인되어 언제 어디서나 규칙 관리 및 차단 해제가 가능합니다. |
| **👓 Large-Font 5-Language UI & Auto-Save**<br>清晰大字體、五國語言與自動記憶偏好<br>見やすい大文字・5言語対応・設定自動保存<br>선명한 큰 글씨 · 5개 국어 · 설정 자동 저장 | * **EN:** High-contrast large typography with interactive hover tooltips across all controls, supporting instant switching and persistent preference saving across **English**, **繁體中文**, **简体中文**, **日本語**, and **한국어**.<br>* **繁/简：** 採用高對比大字體介面設計（50+ 友善不費眼力），全介面附帶滑鼠懸停提示氣泡，雙版本皆支援 **繁體中文**、**简体中文**、**English**、**日本語** 與 **한국어** 即時切換並自動記住語言設定。<br>* **JP:** 視認性の高い大きなフォントとツールチップを採用し、**日本語**・**한국어**・**English**・**繁體中文**・**简体中文** の5言語をワンクリックで切り替え、選択言語を自動保存します。<br>* **KR:** 가독성이 뛰어난 큰 글꼴과 마우스 오버 툴팁을 제공하며, **한국어** · **日本語** · **English** · **繁體中文** · **简体中文** 5개 국어 즉시 전환 및 선택한 언어 설정을 자동으로 저장합니다. |

---

## 💎 Pricing & License Tiers / 商業授權方案 / ライセンス料金 / 라이선스 요금제

Choose between an affordable **1-Year Annual Plan** or **One-Time Lifetime Licenses** (with hardware fingerprint binding, offline expiry protection, and self-service license transfer):  
可選擇靈活的 **一年期單機授權** 或 **一次買斷永久授權**（綁定硬體指紋、支援離線換機遷移）：  
柔軟な **1年間ライセンス** または **買い切り永久ライセンス** からお選びいただけます（ハードウェア指紋認証・セルフサービス機器移行対応）：  
합리적인 **1년 연간 플랜** 또는 **영구 소장 라이선스** 중 선택할 수 있습니다 (하드웨어 지문 귀속 · 오프라인 만료 보호 · 셀프 기기 이전 지원):

| License Tier / 授權方案 / プラン / 요금제 | Devices / 授權台數 / 台数 / 대수 | Duration / 有效期 / 有効期間 / 유효 기간 | Price / 售價 / 価格 / 가격 (HKD) | Best For / 適用對象 / 推奨用途 / 추천 대상 |
| :--- | :--- | :--- | :--- | :--- |
| **Free Trial**<br>免費試用 · 無料試用 · 무료 체험 | 1 PC / Server | **30 Days** | **Free / HK$0** | Full Pro features unlocked for 30 days / 完整 Pro 版全功能免費試用 30 天 / 30日間全機能無料試用 / 30일 전체 기능 무료 체험 |
| **Annual Plan (`1YR`)**<br>一年期單機授權 · 1年間 · 1년권 | **1** Windows PC / Server | **1 Year (365 Days)** | **HK$2,000 / yr** | Flexible yearly budget & annual renewal / 靈活年度預算 / 柔軟な年間予算 / 합리적인 연간 예산 |
| **Personal Lifetime (`PRO1`)**<br>單機買斷永久版 · 永久1台 · 영구 1대 | **1** Windows PC / Server | **Lifetime (永久)** | **HK$10,000** | Single host with zero recurring fees / 單台主機一次買斷 / 1台買い切り永久版 / 단일 서버 영구 소장 |
| **Multi-Server Lifetime (`PRO3`)**<br>三機買斷永久版 · 永久3台 · 영구 3대 | **3** Windows PCs / Servers | **Lifetime (永久)** | **HK$15,000** | Production + Staging + Backup servers / 多台雲端 VPS 與業務主機 / 複数VPS・本番/検証サーバー / 다중 클라우드 VPS 및 업무 서버 |
| **Enterprise Lifetime (`ENTP`)**<br>企業十機買斷永久版 · 永久10台 · 영구 10대 | **10** Windows PCs / Servers | **Lifetime (永久)** | **HK$26,800** | Corporate IT departments & system integrators / 中小企 IT 部門與系統整合商 / 企業IT部門・SIer向け / 기업 IT 부서 및 시스템 통합업체 |

---

## 🔑 How to Purchase, Activate & Transfer / 購買、啟用與換機遷移 / 購入・認証・移行手順 / 구매 · 인증 및 기기 이전 방법

1. **Download & Run / 下載執行 / ダウンロード・実行 / 다운로드 및 실행**  
Download FirewallGuard.exe (Windows 10/11 & Server 2016–2025) or FirewallGuard_Server2012.exe (Windows Server 2012–2025) and double-click to launch with Admin rights. Enjoy 30 days of full-featured free trial.
2. Select Tier & Scan QR / 選擇方案並掃碼付款 / プラン選択・QR決済 / 요금제 선택 및 QR 결제
Click ★ Activate License (啟用授權 / ライセンス認証 / 라이선스 인증) in the top bar, choose 1YR, PRO1, PRO3, or ENTP, and scan the built-in PayMe or AlipayHK QR code (click image to zoom; note your Machine ID and save the payment screenshot).
3. Send Machine ID & Screenshot / 發送機器碼與截圖 / マシンID・決済画面送信 / 머신 ID 및 결제 캡처 전송
Click ● WhatsApp Receipt (+852 9860 0473) or ✉ Email Request (kelvin.popsoft@gmail.com) inside the app to send your selected plan, expiry date, Hardware Machine ID(s) (FW2-XXXX-XXXX), and payment screenshot.
4. Activate Access / 輸入金鑰解鎖 / キー入力・有効化 / 라이선스 키 입력 및 활성화
Paste your FWG3-1YR-... or FWG2-... license key(s) into the activation box to unlock your license.
5. Hardware Migration / 更換主機遷移 / サーバー交換時の移行 / 서버 교체 시 라이선스 이전
To move an active license to a new server, click 🔄 Deactivate & Transfer (註銷並遷移授權 / ライセンス解除・移行 / 라이선스 해제 및 이전) on the old PC to deactivate it and copy your signed Deactivation Receipt (DEACT-...), then send it with your new Machine ID via WhatsApp or Email for a free replacement key.

💻 System Requirements / 系統需求 / 動作環境 / 시스템 요구 사항

• Flagship Rust Edition (FirewallGuard.exe)：Windows 10, Windows 11, Windows Server 2016 / 2019 / 2022 / 2025 (64-bit)
• Universal Server Edition (FirewallGuard_Server2012.exe)：Windows Server 2012 / 2012 R2, Server 2016 / 2019 / 2022 / 2025, Windows 10 / 11 (64-bit)
• Permissions / 權限要求 / 権限 / 권한：Administrator privileges required to manage Windows Defender Firewall rules (built-in UAC prompt).

📬 Support & Contact / 技術支援與聯繫 / サポート・お問い合わせ / 기술 지원 및 문의

• WhatsApp / 即時客服 / チャットサポート / 실시간 문의：+852 9860 0473
• Email / 客服信箱 / メール / 이메일：kelvin.popsoft@gmail.com
• Developer / 開發團隊 / 開発元 / 개발사：PopSoft Studio
