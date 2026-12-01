---
title: "今日摘要"
date: 2026-12-02
---

# 每日科技與資安摘要 — 2026-12-02（星期三）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-02">/digests/2026-12-02</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：樹仁大學兩個系統遭入侵，717 人資料外洩；港安醫院司徒拔道及義工平台社職接連出事；日本 JERA 與加拿大政府系統遭 AI 輔助入侵；DeepMind 開源 CellGemma。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 樹仁大學兩系統遭入侵，717 人資料外洩
- 港安醫院司徒拔道 1,244 人資料存披露風險
- DeepMind 開源 CellGemma，單 GPU 可跑篩選
:::

::: section products 產品與發布會
## 產品與發布會

- **OpenAI 三個網絡安全模型登陸 Amazon Bedrock**：12 月 1 日宣布，合資格 AWS 客戶可經 Daybreak Red 使用 GPT-6 Cyber，經 Daybreak Blue 使用 GPT-6 Sol 及 Luna，用以找出應用程式可利用漏洞並測試防禦；GPT-6.2 Cyber 即將推出。摩根大通已用於紅隊演練及滲透測試，最終改動由該行安全團隊決定。為何重要：攻防模型改以雲端受控方式分發。來源：[來源：openai.com](https://openai.com/index/openai-aws-reinvent-2026/)（類型：官方；查證：已抽原文）
- **最高 2,500 萬美元 AWS 額度**：合資格客戶每戶可獲 5 萬美元資助額度，2027-03-31 到期；AWS Continuum 會以網絡路徑及存取權限等證據驗證漏洞是否可利用，再交 Daybreak 決定修補次序。為何重要：修補由清單式轉為可利用性排序。來源同上
- **Google DeepMind 開源 CellGemma**：建於 Gemma 4 E4B，以逾 5.64 億個細胞狀態訓練，Apache 2.0 授權、權重放 Hugging Face，單一張工作站 GPU 可跑大規模虛擬篩選；以逾 100 萬次模擬（近 2 萬個人類基因、1.5 萬隻藥物）找出令甲狀腺癌細胞對 CAR T 療法敏感的候選藥，並在實驗室驗證。為何重要：生物基礎模型降至單機可跑。來源：[來源：deepmind.google](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **thinkingmachines/Inkling-2-Mini**：26B 圖文轉文字模型，26.5 萬下載、7,140 likes，授權未於列表頁標示。為何重要：連續多日居 trending 首位。來源：[來源：huggingface.co](https://huggingface.co/models)（類型：官方；查證：已抽原文）
- **prism-ml/Ternary-Bonsai-2.5-27B-GGUF**：27B 三元量化版本，79.3 萬下載、1,130 likes。為何重要：低位寬量化推動本地部署。
- **Qwen/Qwen3.8-27B**：28B，495 萬下載、2.22 萬 likes。為何重要：中等規模模型下載量持續高企。
- **baidu/Unlimited-SVG**：3B，12 月 1 日更新，728 likes、206 下載。為何重要：百度新 SVG 生成模型剛上榜。來源同上
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **elementalsouls/Claude-BugHunter**（Python）：Claude Code 技能包，85 個技能、16 個 slash 指令、681 個已披露報告模式，涵蓋 24 類漏洞，另附企業身份與基建攻擊矩陣。為何值得留意：紅隊知識被拆成可執行技能，今日榜首。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
- **HKUDS/CLI-Anything**（Python）：把各類軟件包裝成代理可直接操作的 CLI。為何值得留意：代理工具鏈仍集中於命令列接口。
- **firecrawl/firecrawl**（TypeScript）：為代理提供網頁抓取與知識接入。為何值得留意：資料層成為獨立基建。來源同上
:::

::: section global 全球重點新聞
## 全球重點新聞

- **日本最大發電商 JERA 遭入侵**：11 月 29 日公布網絡被入侵並有資料被取，翌日補充涉及業務夥伴資料及一批未披露的電郵地址；公司稱發電設施、供電及財務資料未受影響。JERA 裝機約 67GW，供應日本約三分一電力。為何重要：電力業 IT 與 OT 界線再受檢視。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/japans-largest-power-company-jera-confirms-breach-operations-unaffected/)（類型：媒體；查證：已抽原文）
- **加拿大出口許可系統遭 AI 輔助入侵**：全球事務部 11 月 25 日發現 NEXCOL 被入侵，11 月 28 日全部服務恢復；政府稱過去數週網絡內出現未授權活動，似由惡意行為者以 AI 工具造成，加國及其他地區機構亦有同類事件，未公布是否有資料被取。為何重要：政府確認 AI 輔助入侵成常態。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/)（類型：媒體；查證：已抽原文）
- **近 20 億條登入憑證外洩**：研究員與 ExpressVPN 合作發現公開可存取的資料庫，共 8,471 個資料夾；Gmail 相關約 6.08 億條、Facebook 8,801 萬、Amazon 3,664 萬、PayPal 1,515 萬；約 40 萬份檔案含瀏覽器 cookie 與會話權杖，被盜 cookie 可繞過雙重驗證。為何重要：改密碼不足以切斷已劫持 session。來源：[來源：unwire.hk](https://unwire.hk/2026/12/01/2-billion-login-credentials-leaked-bypass-2fa/tech-secure/)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **樹仁大學兩系統遭入侵，717 人受影響**：11 月 30 日發現學生資訊系統（WebSIMS）及研究院入學申請系統被入侵；WebSIMS 227 名用戶密碼被改，外洩姓名、部分身份證號碼、地址、學生及緊急聯絡人電話、就讀學系；申請系統 490 名用戶姓名及聯絡方法外洩，不涉信用卡。校方已通報私隱公署及報警。為何重要：身份證片段加電話足以支撐精準詐騙。來源：[來源：unwire.hk](https://unwire.hk/2026/12/01/shue-yan-university-student-admissions-data-breach/tech-secure/)（類型：媒體；查證：已抽原文）
- **港安醫院（司徒拔道）1,244 人資料存披露風險**：11 月 18 日發現對外網站異常，未經授權程式嘗試繞過部分存取控制；可能涉身份證、護照號碼、姓名、出生日期、病人編號，以及自助預登記的病房、主診醫生、付款方式。院方稱無證據顯示資料被下載或公開，已通報私隱公署、警方及衞生署。為何重要：預登記欄位成額外風險面。來源：[來源：unwire.hk](https://unwire.hk/2026/12/02/hong-kong-adventist-hospital-stubbs-road-website-data-risk/tech-secure/)（類型：媒體；查證：已抽原文）
- **義工配對平台社職伺服器暫停**：偵測到異常網絡活動後即時停機，初步發現姓名、出生日期、電話、電郵及地址曾遭未經授權查閱，不涉信用卡；已通報私隱公署及報警。為何重要：平台停機同時影響配對服務。來源：[來源：unwire.hk](https://unwire.hk/2026/12/02/social-career-data-incident-server-suspension/tech-secure/)（類型：媒體；查證：已抽原文）
- **六福集團：暗網帖文聲稱兜售客戶記錄**：約 11 月 27 日發現，未確定是否真有外洩；已通報警方及私隱公署，並委聘網絡安全顧問調查系統及伺服器。公署 11 月 30 日接獲通報並展開循規審查。為何重要：暗網掛售往往早於正式披露。來源：[來源：unwire.hk](https://unwire.hk/2026/12/01/luk-fook-dark-web-customer-records-investigation/tech-secure/)（類型：媒體；查證：已抽原文）
- **免費 AI 保安掃描 12 月 1 日起接受申請**：由 HKCERT 協調，約 500 個項目共 60 萬港元、平均每項約 1,200 元；政府部門處理個人資料的高風險對外系統先行，中小企及非政府機構可獲一次免費掃描。報道指計劃或採用綠盟 AI-PTS，未經官方證實。為何重要：資源有限機構首獲同級掃描。來源：[來源：unwire.hk](https://unwire.hk/2026/12/01/hong-kong-free-ai-security-scan-nsfocus-ai-pts-llm/tech-secure/)（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **香港網絡安全與未來應變研討會 2027**｜2027-01-07｜香港 會展 2 樓 S222-S225｜實體、免費｜報名至 2027-01-05 中午 12 時｜主題「AI 安全與韌性．領先應對進階威脅」，設 7 場主題演講、2 場專題討論及供應商展位。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
- **香港網安奪旗賽 2026**｜2026-08-27 至 2027-01-08｜香港（線上初賽、現場決賽）｜初賽已結束，決賽與上述研討會同期舉行｜數字政策辦公室、生產力局、HKCERT 主辦。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event)（類型：官方；查證：已抽原文）
- **「狩網運動 2026」**｜2026-09-07 至 2027-02-28（進行中）｜香港（線上漏洞獵捕）｜報名狀態未於活動日誌標示，須查活動頁｜警方網絡安全及科技罪案調查科與 Cyberbay 合辦。來源：[來源：cybersecurity.hk](https://www.cybersecurity.hk/tc/events.php)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **歐洲多國警告自主 AI 攻擊**：意大利 CSIRT 11 月 25 日通報大規模自主 AI 代理攻擊；瑞士國家網絡安全中心確認首批 AI 輔助成功入侵，包括關鍵基建營運者；FBI 11 月中警告 ARTEX 框架被用於全球自動化入侵。為何重要：AI 攻擊由個案變成批量。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/)（類型：媒體；查證：已抽原文）
- **日本今年錄 288 宗涉個人資料事故**：Macnica 研究員統計，攻擊者集中探測網站與 API 的存取控制、認證及配置弱點，並以已知 n-day 漏洞尋找新受害者。為何重要：n-day 仍是主要入口。來源：JERA 報道（同上；已抽原文）
- **HKCERT 12 月資訊保安報出版**：封面為 2026 年第三季香港網絡保安事故統計及趨勢，另載聯網車輛網絡安全文章與研討會報名資訊。為何重要：季度數據可作風險基準。來源：[來源：hkcert.org](https://www.hkcert.org/tc/newsletter/hkcert-security-newsletter-december-2026-issue)（類型：官方；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **Rejetto HFS CVE-2026-61500：12 月 3 日限期，GT13 攻擊鏈曝光**：CISA 11 月 30 日列入 KEV，聯邦機構須 12 月 3 日前修補；GreyNoise 指 GT13 以 AI 驅動工具，10 月 17 日至 11 月 2 日攻陷 22 間機構共 24 部 Check Point 安全管理伺服器，HFS 被用作營運中繼。Shadowserver 追蹤逾 900 個對外 HFS 實例（中國 205、美國 121）。CVE：CVE-2026-61500｜CVSS：9.3（v4）｜受影響版本：3.0.0–3.2.0｜已在野利用：是（KEV）｜修補版本：2026 年 7 月廠商修正版｜HKCERT 級別：未見相關公告。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-patch-critical-hfs-flaw-exploited-in-attacks-by-thursday/)（類型：媒體；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-02 05:30（HKT）</p>
</div>
