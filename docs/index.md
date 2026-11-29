---
title: "今日摘要"
date: 2026-11-30
---

# 每日科技與資安摘要 — 2026-11-30（星期一）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-11-30">/digests/2026-11-30</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：香港單日再有兩間保險公司公布資料外洩，富衛涉約 4,300 人、保誠客戶平台遭未授權查閱；日本 KARTE 營銷平台事故擴至 New Balance 374 萬筆紀錄，AWS re:Invent 今日開幕。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 富衛香港 4,300 人外洩，涉代理身份證號碼
- 保誠客戶平台遭未授權查閱，已通報
- KARTE 事故擴至 New Balance 日本
:::

::: section products 產品與發布會
## 產品與發布會

- **AWS re:Invent 2026 今日開幕**：11 月 30 日至 12 月 4 日於拉斯維加斯舉行，逾 2,200 場 session、5 場 keynote，預計逾 6 萬人出席，開發者 keynote 於開幕日晚上舉行。為何重要：代理式 AI 與雲端安全年度發布集中於此。來源：[來源：aboutamazon.com](https://www.aboutamazon.com/news/aws/what-is-aws-reinvent)（類型：官方；查證：已抽原文）
- **百度 ERNIE-5.5-Flash-Preview 上架**：Hugging Face 顯示為 300B 文字生成模型，4.71k 下載、466 likes，授權未於列表頁標示。為何重要：國產旗艦以預覽版先行釋出。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **Gemini 4 Carbon 促銷價今日到期**：官方公告的每百萬 token $2 輸入、$10 輸出推廣價於 11 月 30 日結束，之後為 $4 及 $20。為何重要：代理營運成本須重新估算。來源：[來源：blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **deepseek-ai/DeepSeek-V4.1-Flash-1017**：763B、554k 下載、6.92k likes。為何重要：旗艦規模模型仍提供權重下載。來源同上
- **nvidia/Nemotron-Labs-Image-30B-A3B**：33B 文字生成圖像，2.33k 下載、439 likes。為何重要：晶片廠以自家模型切入生成圖像。來源同上
- **KRAFTON/Raon-1-mini（遊戲相關）**：29B 文字生成，2.24k 下載、255 likes。為何重要：遊戲公司開始發布自研基礎模型。來源同上
- **SulphurAI/Sulphur-3**：888k 下載、1.52k likes，本週新上榜。為何重要：非主流團隊以量取勝。來源同上（授權：列表頁未標示）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **elementalsouls/Claude-BugHunter**：技能包含 85 個技能、16 個 slash command、681 個已披露報告模式，覆蓋 24 類漏洞。為何值得留意：紅隊流程被打包成代理技能。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
- **HKUDS/CLI-Anything**（Python，68,109 星，單日 +617）：把各類軟件包成代理可用的 CLI。為何值得留意：代理的工具權限邊界由 CLI 界定。來源同上
- **firecrawl/firecrawl**（TypeScript，212,892 星，+657）：供代理抓取與檢索 550+ 數據源。為何值得留意：檢索層成主要攻擊面。來源同上
- **mvanhorn/last30days-skill**（Python，77,394 星，+556）：跨 Reddit、X、YouTube 做主題研究。為何值得留意：公開情報蒐集門檻再降。來源同上
:::

::: section global 全球重點新聞
## 全球重點新聞

- **New Balance 日本 374 萬筆紀錄外洩**：11 月 29 日公布，源於營銷分析平台 KARTE（PLAID）被入侵，涉客戶編號、性別、出生日期、購買產品名稱及 120,000 個雜湊電郵，不含姓名、電話、信用卡及密碼；PLAID 指連線數據涉 570 間企業、分析數據涉 487 間、整合憑證涉 754 間。為何重要：一個營銷平台可拖累數百間企業。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/new-balance-japan-suffers-breach-exposing-37-million-customer-records/)（類型：媒體；查證：已抽原文）
- **SAP 確認 GitHub 環境遭入侵**：德媒引述內部備忘錄指事件代號「Project Granite」，攻擊者竊取員工認證 token，複製並修改 GitHub 上的原始碼，疑有 AI 工具協助；SAP 稱未發現客戶業務數據被存取。為何重要：源碼託管帳戶成供應鏈入口。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/sap-confirms-security-incident-after-suspicious-github-activity/)（類型：媒體；查證：已抽原文）
- **pCloud Pass 確認被攻擊**：11 月 27 日承認部分用戶電郵外洩及有人嘗試登入，稱密碼庫內容未被破解，但未交代加密密碼庫有否被取走；同月 mSecure 及 1Password 亦分別出事，後者為員工 GitHub 帳戶被盜後遭推送惡意代碼。為何重要：密碼管理器成集中目標。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/pcloud-confirms-password-manager-hack-after-suspicious-login-alerts/)（類型：媒體；查證：已抽原文）
- **CISA 一次過加入 10 個 KEV**：11 月 25 日新增，包括 5 個 Mitel MiCollab 漏洞（CVE-2026-133275 任意檔案上傳、CVE-2026-133311 弱認證、CVE-2026-133323 命令注入等）、HPE Juniper Session Smart 的 CVE-2026-103406 及 Xen Orchestra 的 CVE-2026-133469。CVE：上述多個｜CVSS：公告未列｜已在野利用：是｜修補：依廠商公告。為何重要：通訊與虛擬化平台同時被點名。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/11/25/cisa-adds-10-known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
- **PAN-OS 遭 PHP2Shell 與 Fragnesia 串連攻擊**：Palo Alto 11 月 25 日確認，被針對者均把管理介面暴露於互聯網，已為 10.2、11.1、11.2、12.1、12.2 提供修補。為何重要：管理介面外露等同開門。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/palo-alto-networks-warns-of-fragnesia-flaw-exploited-in-pan-os-attacks/)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **富衛香港 4,300 人資料外洩**：11 月 29 日公布 11 月 24 日偵測到網上平台有未經授權活動；私隱專員公署指涉約 1,600 名客戶及約 2,700 名保險代理，客戶或涉姓名、出生日期及銀行戶口號碼，代理涉姓名、香港身份證號碼及地址，公署已展開循規審查。為何重要：身份證號碼外洩無法補救。來源：[來源：hk01.com](https://www.hk01.com/)社會新聞/60416249（類型：媒體；查證：已抽原文）
- **保誠客戶服務平台遭未授權查閱**：11 月 29 日公布 11 月 26 日發現事件，可能涉身份證、保單號碼及部分聯絡資料，不涉完整信用卡資料，已通報警方及私隱專員公署，myPrudential 服務如常。為何重要：保單號碼足以支撐精準詐騙。來源：[來源：news.tvb.com](https://news.tvb.com/sc/1209036)（類型：媒體；查證：已抽原文）
- **警方兩個月處理 30 宗事故，11 宗涉 API 漏洞**：10 月 1 日至 11 月 24 日共 30 宗，14 宗勒索軟件、16 宗黑客入侵；部分機構把 API 密鑰留在 App 或網頁原始碼，密鑰外洩後可越權存取客戶資料。為何重要：密鑰管理比防火牆更關鍵。來源：[來源：unwire.hk](https://unwire.hk/2026/11/28/hong-kong-police-cyber-incidents-ai-scams/tech-secure/)（類型：媒體；查證：已抽原文）
- **私隱公署今年接獲 330 宗外洩通報**：截至 11 月 25 日，156 宗涉黑客入侵（佔 47%），較去年同期 75 宗增逾一倍，113 宗在 10 月或之後接獲。為何重要：通報量反映實際攻擊密度。來源同上
:::

::: section events 活動與展會
## 活動與展會

- **AI 與人型機械人全接觸 2026**｜2026-11-30 至 2026-12-05｜香港 九龍達之路 78 號生產力大樓｜實體｜今日開始，部分訓練營需登記。涵蓋大灣區國際人工智能與機器人高峰會、企業賦能訓練營及具身智能訓練場導賞。來源：[來源：campaigns.hkpc.org](https://campaigns.hkpc.org/zh-hk/ai-with-hkpc)（類型：官方；查證：已抽原文）
- **人工智能教育應用展 2026**｜2026-12-15 至 2026-12-16｜生產力大樓 1 樓及 LG1｜實體｜需預先登記。逾 50 間參展單位、40 場以上講座及工作坊，含數據保安及網絡安全建議。來源：[來源：campaigns.hkpc.org](https://campaigns.hkpc.org/zh-hk/aiineducation2026)（類型：官方；查證：已抽原文）
- **數碼港人工智能互動體驗**｜2026-12-17（16:00、17:00 兩場）｜數碼港 3 期 C 區 302 室｜實體｜需網上報名。廣東話進行，含 AI 生成圖片辨識與防騙。來源：[來源：cyberport.hk](https://www.cyberport.hk/zh-hk/ai_for_all_programme/)（類型：官方；查證：已抽原文）
- **GAIC 全球人工智能大會·AI 教育論壇（深圳站）**｜2026-12-22｜深圳南山 深圳灣 ECO 國際會議中心｜實體｜活動行售票中。議程涵蓋 AI 教育政策、課程革新與安全合規。來源：[來源：huodongxing.com](https://huodongxing.com/event/6881238463100)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **KARTE 停運至最快 2027 年 1 月中**：PLAID 指需重建系統結構，目標 1 月中旬分階段重開並委第三方驗證；又確認契約終止後應刪除的數據因管理缺失而殘留。為何重要：停運成本可與外洩本身相當。來源：[來源：plaid.co.jp](https://plaid.co.jp/news/20261120/)（類型：官方；查證：已抽原文）
- **德國 BSI 警告代理式 AI 攻擊工具**：聯邦資訊安全局點名 ARTEX、CAIRN、PentAGI 等可自主執行任務的工具，呼籲機構以事故應變為重心。為何重要：自動化攻擊已進入監管視野。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/sap-confirms-security-incident-after-suspicious-github-activity/)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **Drupal CVE-2026-136716 今日為 CISA 期限**：Drupal 確認「正在被利用」，未修補者應升級至 10.6.23、11.3.23 或 11.4.14，或於網頁伺服器封鎖安裝程式路徑。CVE：CVE-2026-136716｜CVSS：未公布｜已在野利用：是｜HKCERT 級別：高度風險。
- **Cacti 修補已合併但未發新版**：11 月 28 日 PR #9013 併入 1.2.31 維護分支，阻止訪客帳戶儲存設定；仍無 CVE、無新發行版，官方修補預期在 1.2.32。
- **SmartPLAY 受影響人數約 9 萬**：私隱專員公署 11 月 27 日接獲康文署通報，初步估計涉約 9 萬人，資料或包括姓名、性別、出生日期、地址、電郵及電話。
:::

<div class="ns-footer">
<p>資料截至 2026-11-30 05:30（HKT）</p>
</div>
