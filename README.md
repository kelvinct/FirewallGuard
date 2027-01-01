# 🛡️ FirewallGuard Pro (v1.0.3)
**Enterprise Windows Geo-IP Firewall, Anti-AI Attack Defense & Ransomware Canary**
*Developed by PopSoft Studio — Lightweight · Dual-Engine · 5 Languages, identical help in every language*

[![Platform](https://img.shields.io/badge/Platform-Windows%20Server%202012--2025-blue)](https://github.com/kelvinct/FirewallGuard)
[![Version](https://img.shields.io/badge/Version-1.0.3-brightgreen)](https://github.com/kelvinct/FirewallGuard/releases)
[![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20%E7%B9%81%E4%B8%AD%20%7C%20%E7%AE%80%E4%B8%AD%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E%20%7C%20%ED%95%9C%EA%B5%AD%EC%96%B4-green)](https://github.com/kelvinct/FirewallGuard)
[![License](https://img.shields.io/badge/License-Commercial-red)](https://github.com/kelvinct/FirewallGuard)

[English](#-english) | [繁體中文](#-繁體中文) | [简体中文](#-简体中文) | [日本語](#-日本語) | [한국어](#-한국어) | [Emergency](#-emergency-anti-lockout-command)

```mermaid
flowchart LR
    Internet([Internet / AI Attackers]) --> FW["Windows Firewall"]
    FW --> GE["Geo-IP Whitelist<br/>APNIC CIDR"]
    FW --> TRAP["Fake-Door + Fake AI Trap<br/>22 / 445 / 11434..."]
    FW --> AI["Anti-AI Scoring<br/>Spraying · Campaigns · Canary"]
    FW --> SVC["24/7 Service<br/>Ransomware Canary Watch"]
    GE --> HOST["Protected Windows Host"]
    TRAP --> BAN["Ban List"]
    AI --> BAN
    SVC --> ALERT["ALERT Log"]
```

| Module | Flagship (`FirewallGuard.exe`) | Universal Server (`FirewallGuard_Server2012.exe`) |
|---|---|---|
| Runtime | Rust native | Windows built-in .NET Framework |
| OS Support | Windows Server 2016–2025 / Win10–11 | Windows Server 2012 / 2012 R2 – 2025 |
| APNIC Geo-IP Whitelist | ✅ | ✅ |
| Fake-Door Trap + `/24` Escalation | ✅ | ✅ |
| Anti-AI Behaviour Scoring (stuffing / spraying / campaigns / canary accounts) | ✅ | ✅ |
| Fake AI Service Trap (decoy Ollama :11434) | ✅ | — |
| 60-Second Compromise Check (live 🔴🟡🟢 + score) | ✅ | — |
| Ransomware Canary Trap (detect + alert) | ✅ (2-second watcher) | ✅ (checked on AutoBan scan) |
| Spamhaus Threat Intel + 24/7 Service | ✅ | ✅ |
| Deep Security Audit | ✅ | ✅ |
| 5-Language Help & Mouse-Over Hints (identical content) | ✅ | ✅ |
| Defense-in-Depth Diagram (Help Tab) | ✅ | ✅ |
| Live UI Font Zoom (`100%–160%`, `ui_scale.cfg`) | ✅ | ✅ |
| Async Engine + Startup Splash | ✅ | ✅ |
| Mobile QR Web Admin (`:9090`) | ✅ | — |
| 5-min Dynamic IP Sync | ✅ | — |
| Open API + Android App sample (build your own app) | ✅ | — |
| Telegram Phone Alerts (ban / ALERT, 30s throttle) | ✅ | — |
| Ed25519 Signed License (unforgeable keys) | ✅ | ✅ |
| Shared Config & License (`FW2-XXXX-XXXX`) | ✅ | ✅ |

---

## 🌐 English

### Overview
**FirewallGuard Pro** is a lightweight Windows firewall manager and active intrusion defense tool for Windows Server 2012–2025, cloud VPS and DMZ hosts. It drives the built-in Windows Firewall, blocks brute-force and AI-driven attacks, and is designed so a complete beginner can run it: plain-language help and mouse-over hints in 5 languages, with identical content in every language.

### 🆕 What's New (v1.0.3)
* **Ed25519 licensing (v1.0.3):** license keys are cryptographically signed; the program contains only a public key, so keys cannot be forged. Old key formats are no longer accepted — existing buyers get free reissues.
* **Anti-AI Attack Pack (v1.0.3):** behaviour scoring instead of per-IP counting — credential stuffing, password spraying across many IPs, distributed campaigns, machine-speed bursts, canary accounts, success-after-failures breach alerts, attack-wave auto-escalation.
* **Fake AI Service Trap (v1.0.3):** a decoy Ollama-style endpoint on port 11434. Probing agents get fake data, a slow tarpit and an instant ban. If a real local LLM uses the port, the trap stays off.
* **Newbie help & hints (v1.0.3):** unified 5-language help (same content in every language) and mouse-over hints on controls.
* **60-Second Compromise Check (v1.0.3):** one click, 13 compromise signs stream in live as 🔴 danger / 🟡 warning / 🟢 OK rows with a safety score /100. A THOR-style deep scan takes 30 min–2 hr; this answers in about 60 seconds. Deep-audit button now shows spinner + progress instead of freezing. Server 2012 edition gained its own Ransomware Canary tab with folder picker.
* **Ransomware Canary Trap (v1.0.3):** decoy files in drives/shared folders you choose, checked every 2 seconds; tampering raises an ALERT within seconds. Detect + alert only — no automatic SMB lockdown, so false alarms cannot stop the office.

### Key Features
* **Dual-engine, one license:** Rust flagship (`FirewallGuard.exe`, QR Web Admin, 5-min dynamic IP sync) + Server 2012 edition (`FirewallGuard_Server2012.exe`, uses Windows' built-in .NET Framework). Same Machine ID, license and settings.
* **APNIC Geo-IP whitelist:** country CIDR blocks applied in batches of 500 rules.
* **Fake-door trap + /24 escalation:** probing decoy ports (22, 445, 3306, 11434...) = permanent ban; 2+ attackers in one /24 = subnet ban. LAN/VPN/DNS/admin IPs always protected.
* **24/7 background service:** protection before logon, including Anti-AI scoring and the ransomware canary watcher.
* **Deep security audit:** SQL xp_cmdshell, rogue admins, remote tools, suspicious tasks, port 445.
* **Mobile QR Web Admin (:9090):** LAN/VPN/admin IPs only, PIN login.
* **RDP office-hours schedule**, Spamhaus threat-intel sync, custom log scanning, post-ban commands.
* **5 languages:** English / 繁體中文 / 简体中文 / 日本語 / 한국어 — help and hints identical in content across languages.

### 📦 Installation & Quick Start
1. Download from GitHub Releases. Extract to a permanent folder (e.g. `C:\FirewallGuard\`), not Downloads.
2. Right-click → **Run as Administrator**. Note your Machine ID `FW2-XXXX-XXXX`.
3. **Whitelist your own IP first**, then apply Geo-IP rules, then install the 24/7 service. Never reverse this order.
4. 30-day full-featured trial. Buy on Polar from the activation screen; your license key is emailed to you. Paste it back to activate.
5. Moving machines: use *Deactivate & Transfer* on the old machine, send the DEACT receipt + new Machine ID for a free reissue.

### 💳 Licensing (30% OFF: `LAUNCH30`)
* **1YR** (1 year, 1 PC): US$99/year
* **PRO1** (lifetime, 1 PC): US$249
* **PRO3** (lifetime, 3 PCs): US$499
* **ENTP** (lifetime, 10 PCs): US$999
* Buy PRO1 on Polar: https://buy.polar.sh/polar_cl_NF1V5khD6RxjBS4ebyWcHwndwtEfRo9PAV9WF0ZClHc · kelvin.popsoft@gmail.com

---

## 🇭🇰 繁體中文

### 產品簡介
**FirewallGuard Pro** 係為 Windows Server 2012–2025、雲端 VPS 及 DMZ 主機而設嘅輕量防火牆管理同主動防禦工具。佢驅動 Windows 內置防火牆，阻擋暴力破解同 AI 自動攻擊，設計俾完全新手都用到：五種語言說明同滑鼠提示，每種語言內容完全一致。

### 🆕 更新重點（v1.0.3）
* **Ed25519 授權（v1.0.3）：**授權碼用加密簽名，程式只有公鑰，偽造唔到。舊格式碼唔再接受，舊買家免費換發。
* **Anti-AI 攻擊包（v1.0.3）：**行為評分代替淨數單一 IP——撞庫、多 IP 輪流試同一帳戶、分散式攻擊、機器速度爆發、金絲雀帳戶、失敗後成功入侵警告、攻擊浪潮自動升級。
* **假 AI 服務陷阱（v1.0.3）：**11434 開假 Ollama，攻擊者 AI 探測攞假資料、俾拖慢、一掂即封。真 Ollama 用緊就自動唔開。
* **新手說明與提示（v1.0.3）：**五語說明內容統一，控件有滑鼠提示。
* **60 秒入侵檢查（v1.0.3）：**一撳掣，13 項入侵跡象即時逐項顯示 🔴危險／🟡警告／🟢安全，連安全評分 /100。THOR 式深掃要 30 分鐘至 2 小時，呢個約 60 秒俾答案。深度審計掣加咗 spinner 同進度條，唔再凍結畫面。Server 2012 版加咗獨立勒索金絲雀分頁，連揀資料夾掣。
* **勒索軟件金絲雀陷阱（v1.0.3）：**喺你揀嘅磁碟／共享資料夾放假檔案，服務每 2 秒檢查，俾人改即刻 ALERT。只偵測警告，唔自動鎖 SMB，誤報唔會搞停全公司。

### 核心功能
* **雙引擎一授權：**Rust 旗艦版（QR Web 後台、5 分鐘浮動 IP 同步）＋ Server 2012 版（用 Windows 內置 .NET Framework）。同一 Machine ID、授權同設定。
* **APNIC Geo-IP 白名單：**國家網段每 500 條分批套用。
* **假門誘捕＋/24 升級：**探測假端口（22、445、3306、11434 等）即永久封鎖；同 /24 有 2 個以上攻擊 IP 成段封。內網／VPN／DNS／管理員 IP 永遠保護。
* **24/7 背景服務：**開機未登入都保護，包括 Anti-AI 評分同勒索金絲雀監察。
* **深度安全審計：**SQL xp_cmdshell、異常管理員、遠控木馬、可疑排程、445 曝露。
* **手機 QR Web 後台（:9090）：**只俾內網／VPN／管理員 IP，PIN 登入。
* **RDP 工作時段排程**、Spamhaus 威脅情報、自訂 log 掃描、封禁後命令。
* **五種語言：**English／繁體中文／简体中文／日本語／한국어，說明同提示內容一致。

### 📦 安裝與快速上手
1. 喺 GitHub Releases 下載，解壓去固定資料夾（例如 `C:\FirewallGuard\`），唔好放 Downloads。
2. 右鍵「以管理員身分執行」，記低 Machine ID `FW2-XXXX-XXXX`。
3. **先加自己 IP 白名單**，再套用 Geo-IP 規則，最後裝 24/7 服務。次序唔好掉轉。
4. 30 日全功能試用。喺啟用畫面經 Polar 購買，授權碼會電郵俾你，貼返入去即刻啟用。
5. 換機：舊機用「註銷並遷移授權」攞 DEACT 憑證，連新機 Machine ID 俾我哋免費換發。

### 💳 授權方案（7 折碼 `LAUNCH30`）
* **1YR**（一年期單機）：US$99／年
* **PRO1**（單機永久）：US$249
* **PRO3**（三機永久）：US$499
* **ENTP**（企業十機永久）：US$999
* Polar 購買 PRO1：https://buy.polar.sh/polar_cl_NF1V5khD6RxjBS4ebyWcHwndwtEfRo9PAV9WF0ZClHc · kelvin.popsoft@gmail.com

---

## 🇨🇳 简体中文

### 产品简介
**FirewallGuard Pro** 是为 Windows Server 2012–2025、云端 VPS 及 DMZ 主机打造的轻量防火墙管理与主动防御工具。它驱动 Windows 内置防火墙，阻挡暴力破解与 AI 自动攻击，设计给完全新手也能用：五种语言说明与鼠标提示，每种语言内容完全一致。

### 🆕 更新重点（v1.0.3）
* **Ed25519 授权（v1.0.3）：**授权码用加密签名，程序只有公钥，无法伪造。旧格式码不再接受，旧买家免费换发。
* **Anti-AI 攻击包（v1.0.3）：**行为评分代替只数单一 IP——撞库、多 IP 轮流试同一账户、分布式攻击、机器速度爆发、金丝雀账户、失败后成功入侵警告、攻击浪潮自动升级。
* **假 AI 服务陷阱（v1.0.3）：**11434 开假 Ollama，攻击者 AI 探测拿假数据、被拖慢、一碰即封。真 Ollama 在用就自动不开。
* **新手说明与提示（v1.0.3）：**五语说明内容统一，控件有鼠标提示。
* **60 秒入侵检查（v1.0.3）：**一键 13 项入侵迹象实时逐项显示 🔴危险／🟡警告／🟢安全，带安全评分 /100。THOR 式深扫要 30 分钟至 2 小时，这个约 60 秒给答案。深度审计按钮加了 spinner 和进度条，不再冻结画面。Server 2012 版新增独立勒索金丝雀分页，带选文件夹按钮。
* **勒索软件金丝雀陷阱（v1.0.3）：**在你选的磁盘／共享文件夹放假文件，服务每 2 秒检查，被改立即 ALERT。只侦测警告，不自动锁 SMB，误报不会搞停全公司。

### 核心功能
* **双引擎一授权：**Rust 旗舰版（QR Web 后台、5 分钟动态 IP 同步）＋ Server 2012 版（用 Windows 内置 .NET Framework）。同一 Machine ID、授权和设置。
* **APNIC Geo-IP 白名单：**国家网段每 500 条分批应用。
* **假门诱捕＋/24 升级：**探测假端口（22、445、3306、11434 等）即永久封禁；同 /24 有 2 个以上攻击 IP 整段封。内网／VPN／DNS／管理员 IP 永远保护。
* **24/7 后台服务：**开机未登录也保护，包括 Anti-AI 评分和勒索金丝雀监察。
* **深度安全审计：**SQL xp_cmdshell、异常管理员、远控木马、可疑计划、445 暴露。
* **手机 QR Web 后台（:9090）：**只允许内网／VPN／管理员 IP，PIN 登录。
* **RDP 工作时段排程**、Spamhaus 威胁情报、自定义 log 扫描、封禁后命令。
* **五种语言：**English／繁體中文／简体中文／日本語／한국어，说明与提示内容一致。

### 📦 安装与快速上手
1. 在 GitHub Releases 下载，解压到固定文件夹（例如 `C:\FirewallGuard\`），不要放 Downloads。
2. 右键「以管理员身份运行」，记下 Machine ID `FW2-XXXX-XXXX`。
3. **先加自己 IP 白名单**，再应用 Geo-IP 规则，最后装 24/7 服务。顺序不要颠倒。
4. 30 天全功能试用。在激活画面经 Polar 购买，授权码会电邮给你，贴回去即可激活。
5. 换机：旧机用「注销并迁移授权」拿 DEACT 凭证，连新机 Machine ID 给我们免费换发。

### 💳 授权方案（7 折码 `LAUNCH30`）
* **1YR**（一年期单机）：US$99／年
* **PRO1**（单机永久）：US$249
* **PRO3**（三机永久）：US$499
* **ENTP**（企业十机永久）：US$999
* Polar 购买 PRO1：https://buy.polar.sh/polar_cl_NF1V5khD6RxjBS4ebyWcHwndwtEfRo9PAV9WF0ZClHc · kelvin.popsoft@gmail.com

---

## 🇯🇵 日本語

### 製品概要
**FirewallGuard Pro** は Windows Server 2012–2025、クラウド VPS、DMZ ホスト向けの軽量ファイアウォール管理・能動防御ツールです。Windows 内蔵ファイアウォールを制御し、ブルートフォースとAI自動攻撃を遮断。完全な初心者でも使えるよう、5言語の説明とマウスヒントを備え、全言語で内容は同一です。

### 🆕 更新内容（v1.0.3）
* **Ed25519 ライセンス（v1.0.3）：**暗号署名キー。プログラムには公開鍵のみで偽造不可。旧形式は無効、既存購入者は無料再発行。
* **Anti-AI攻撃パック（v1.0.3）：**単一IPでなく行動を採点——クレデンシャルスタッフィング、多数IPによる同一アカウント試行、分散攻撃、機械的速度の失敗、カナリアアカウント、失敗後の成功警告、攻撃波の自動強化。
* **偽AIサービストラップ（v1.0.3）：**11434に偽Ollama。探査エージェントは偽データと遅延を受け即遮断。本物のOllama使用時は自動で無効。
* **初心者ガイドとヒント（v1.0.3）：**5言語の説明を統一し、コントロールにマウスヒント追加。
* **60秒侵入チェック（v1.0.3）：**ワンクリックで13項目の侵入兆候が🔴危険／🟡警告／🟢安全でリアルタイム表示、安全スコア/100付き。THOR式深掘りは30分〜2時間、こちらは約60秒。詳細監査ボタンにスピナーと進捗バーを追加し画面が固まらなくなりました。Server 2012版にフォルダ選択付きランサムウェア・カナリア専用タブを追加。
* **ランサムウェア・カナリア罠（v1.0.3）：**選んだドライブ／共有フォルダに偽ファイルを配置し2秒ごとに確認。改ざんで即ALERT。検知と警告のみでSMB自動ロックなし、誤報でも業務停止しません。

### 主な機能
* **デュアルエンジン・1ライセンス：**Rustフラッグシップ版（QR Web管理、5分ごとの動的IP同期）＋Server 2012版（Windows内蔵.NET Framework使用）。Machine ID・ライセンス・設定を共有。
* **APNIC Geo-IPホワイトリスト：**国別CIDRを500件単位で適用。
* **偽ドア罠＋/24昇格：**おとりポート（22、445、3306、11434等）探査で永久遮断。同一/24で2つ以上攻撃するとサブネット全体を遮断。LAN/VPN/DNS/管理者IPは常時保護。
* **24/7バックグラウンドサービス：**ログオン前から保護。Anti-AI判定とランサムウェア監視を含む。
* **詳細セキュリティ監査：**SQL xp_cmdshell、不正管理者、遠隔ツール、不審タスク、445露出。
* **スマホQR Web管理（:9090）：**LAN/VPN/管理者IPのみ、PINログイン。
* **RDP営業時間スケジュール**、Spamhaus脅威情報、カスタムログスキャン、遮断後コマンド。
* **5言語：**English／繁體中文／简体中文／日本語／한국어。説明とヒントの内容は全言語同一。

### 📦 インストールとクイックスタート
1. GitHub Releases からダウンロードし、固定フォルダ（例 `C:\FirewallGuard\`）へ展開。Downloadsには置かないこと。
2. 右クリック「管理者として実行」。Machine ID `FW2-XXXX-XXXX` を控える。
3. **まず自分のIPをホワイトリストへ**、次にGeo-IPルール適用、最後に24/7サービス登録。順序を逆にしないこと。
4. 30日間全機能試用。認証画面から Polar で購入すると、ライセンスキーがメールで届きます。貼り付けて認証してください。
5. 機種変更：旧機で「ライセンス移行」からDEACT証明書を取得し、新Machine IDと一緒に送付で無料再発行。

### 💳 ライセンス（30%OFF `LAUNCH30`）
* **1YR**（1年間・1台）：US$99／年
* **PRO1**（永久・1台）：US$249
* **PRO3**（永久・3台）：US$499
* **ENTP**（永久・10台）：US$999
* Polar で PRO1 購入：https://buy.polar.sh/polar_cl_NF1V5khD6RxjBS4ebyWcHwndwtEfRo9PAV9WF0ZClHc · kelvin.popsoft@gmail.com

---

## 🇰🇷 한국어

### 제품 개요
**FirewallGuard Pro**는 Windows Server 2012–2025, 클라우드 VPS, DMZ 호스트를 위한 경량 방화벽 관리 및 능동 방어 도구입니다. Windows 내장 방화벽을 제어해 무차별 대입과 AI 자동 공격을 차단하며, 완전 초보자도 쓸 수 있도록 5개 언어 설명과 마우스 힌트를 제공하고 모든 언어의 내용이 동일합니다.

### 🆕 업데이트 (v1.0.3)
* **Ed25519 라이선스 (v1.0.3):** 암호 서명 키. 프로그램에는 공개키만 있어 위조 불가. 구 형식은 무효이며 기존 구매자는 무료 재발급.
* **Anti-AI 공격 팩 (v1.0.3):** 단일 IP가 아닌 행동 채점 — 크리덴셜 스터핑, 여러 IP로 한 계정 시도, 분산 공격, 기계 속도 실패, 카나리아 계정, 실패 후 성공 경고, 공격 파도 자동 강화.
* **가짜 AI 서비스 트랩 (v1.0.3):** 11434에 가짜 Ollama. 탐지 에이전트는 가짜 데이터와 지연 후 즉시 차단. 실제 Ollama 사용 시 자동 비활성화.
* **초보자 가이드와 힌트 (v1.0.3):** 5개 언어 설명 통일, 컨트롤 마우스 힌트 추가.
* **60초 침해 점검 (v1.0.3):** 원클릭으로 13가지 침해 징후가 🔴위험/🟡경고/🟢안전으로 실시간 표시되고 안전 점수 /100이 나옵니다. THOR식 심층 스캔은 30분~2시간, 여기는 약 60초. 심층 감사 버튼에 스피너와 진행 바를 추가해 화면이 멈추지 않습니다. Server 2012 에디션에 폴더 선택 버튼이 있는 랜섬웨어 카나리아 전용 탭 추가.
* **랜섬웨어 카나리아 함정 (v1.0.3):** 선택한 드라이브/공유 폴더에 가짜 파일을 배치하고 2초마다 확인. 변조 시 즉시 ALERT. 탐지와 경고만 하며 SMB 자동 잠금이 없어 오탐으로 업무가 멈추지 않습니다.

### 주요 기능
* **듀얼 엔진, 하나의 라이선스:** Rust 플래그십(QR 웹 관리, 5분 유동 IP 동기화) + Server 2012 에디션(Windows 내장 .NET Framework 사용). Machine ID, 라이선스, 설정 공유.
* **APNIC Geo-IP 화이트리스트:** 국가 CIDR을 500개 단위로 적용.
* **가짜 문 함정 + /24 승격:** 미끼 포트(22, 445, 3306, 11434 등) 탐지 시 영구 차단. 같은 /24에서 2개 이상 공격 시 대역 전체 차단. 내부망/VPN/DNS/관리자 IP는 항상 보호.
* **24/7 백그라운드 서비스:** 로그인 전부터 보호. Anti-AI 채점과 랜섬웨어 감시 포함.
* **심층 보안 감사:** SQL xp_cmdshell, 비인가 관리자, 원격 도구, 의심 작업, 445 노출.
* **모바일 QR 웹 관리 (:9090):** 내부망/VPN/관리자 IP만, PIN 로그인.
* **RDP 업무시간 스케줄**, Spamhaus 위협 정보, 사용자 지정 로그 스캔, 차단 후 명령.
* **5개 언어:** English/繁體中文/简体中文/日本語/한국어. 설명과 힌트 내용이 모든 언어에서 동일합니다.

### 📦 설치 및 빠른 시작
1. GitHub Releases에서 다운로드해 고정 폴더(예 `C:\FirewallGuard\`)에 압축 해제. Downloads에 두지 마세요.
2. 우클릭 '관리자 권한으로 실행'. Machine ID `FW2-XXXX-XXXX`를 기록하세요.
3. **먼저 내 IP를 화이트리스트에** 넣고, 그다음 Geo-IP 규칙 적용, 마지막으로 24/7 서비스 설치. 순서를 바꾸지 마세요.
4. 30일 전체 기능 체험. 인증 화면에서 Polar로 구매하면 라이선스 키가 이메일로 발송됩니다. 붙여넣어 인증하세요.
5. 기기 교체: 구 기기에서 '라이선스 이전'으로 DEACT 증명서를 받아 새 Machine ID와 함께 보내면 무료 재발급됩니다.

### 💳 라이선스 (30% 할인 `LAUNCH30`)
* **1YR** (1년, 1대): US$99/년
* **PRO1** (영구, 1대): US$249
* **PRO3** (영구, 3대): US$499
* **ENTP** (영구, 10대): US$999
* Polar PRO1 구매: https://buy.polar.sh/polar_cl_NF1V5khD6RxjBS4ebyWcHwndwtEfRo9PAV9WF0ZClHc · kelvin.popsoft@gmail.com

---

## 🚑 Emergency Anti-Lockout Command
**EN · 緊急防鎖死恢復指令 · 紧急防锁死恢复指令 · 緊急ロック解除コマンド · 긴급 잠금 해제 명령**

If you lock yourself out of RDP, open your cloud VNC console or local Administrator PowerShell and run:
```powershell
Get-NetFirewallRule -DisplayName "Safe_*" | Remove-NetFirewallRule
netsh advfirewall set allprofiles firewallpolicy allowinbound,allowoutbound
```

---

## 📜 License & Copyright

© 2025–2026 **PopSoft Studio**. All rights reserved.

**FirewallGuard Pro** is commercial software. Redistribution, resale, reverse engineering, or removal of this attribution is prohibited without prior written permission from PopSoft Studio. License keys are Ed25519-signed and bound to a hardware fingerprint (`FW2-XXXX-XXXX`); transfer via the official `DEACT-...` deactivation flow only.

For licensing inquiries: `kelvin.popsoft@gmail.com`
