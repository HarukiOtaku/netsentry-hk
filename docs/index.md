---
title: "今日摘要"
date: 2026-12-07
---

# 每日科技與資安摘要 — 2026-12-07（星期一）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-07">/digests/2026-12-07</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：本港單日再添兩宗外洩，會計師公會 11 萬人、宏利 7.5 萬人中招，政府 AI 保安掃描今日開機；美國三項已被利用漏洞今日屆聯邦修補期限，WordPress 外掛攻擊亦擴大。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 會計師公會 11 萬會員資料外洩
- CISA 三項已利用漏洞今日到期
- Antigravity 週活躍用戶達 500 萬
:::

::: section products 產品與發布會
## 產品與發布會

- **Antigravity 破 500 萬週活躍用戶**：Google 12 月 5 日公布達到 500 萬週活躍用戶，同日為所有用戶重置 Gemini 配額；雲端代理新增 `/swarm` 平行代理編隊與互動終端，可在雲沙箱內直接執行指令、檢查檔案。為何重要：雲端代理功能開始追上本機版。來源：[來源：9to5google.com](https://9to5google.com/2026/12/05/google-antigravity-5-million-users/)（類型：媒體；查證：已抽原文）
- **DeepMind 開放 Lean 4 論文形式化庫**：12 月 4 日建立的 formal-papers 以 Apache-2.0 發布，共用庫 PaperLib 建於 Mathlib 等之上，另按年代分設獨立倉庫（由 pre1500 至 2026）；官方明言內容由 AI 自動生成、預期有錯，用前須核對定義與公理依賴。為何重要：可機檢的證明成為 AI 數學的信任層。來源：[來源：github.com](https://github.com/google-deepmind/formal-papers)（類型：官方；查證：已抽原文）
- **AWS 擴充 Continuum 保安服務**：re:Invent 期間把 Continuum 擴至軟件供應鏈（預覽）、威脅（限制預覽）與代理（限制預覽）；AWS Assurance 正式可用，覆蓋 600 多種資源類型及 15 個以上監管框架；WAF 新增 AI 保安規則組，阻擋畸形 MCP／A2A 訊息與提示注入。為何重要：雲商把代理保安變成標準產品。來源：[來源：aws.amazon.com](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Qwen/Qwen4-35B-A3B**：35B 總參數、3B 激活，另設 20B n-gram 嵌入與 2B MTP，原生 1,048,576 token 上下文，Apache-2.0；頁面顯示 103k 下載、5,690 likes。為何重要：稀疏架構把百萬上下文帶到本地部署。來源：[來源：huggingface.co](https://huggingface.co/Qwen/Qwen4-35B-A3B)（類型：官方；查證：已抽原文）
- **unsloth/Qwen4-35B-A3B-GGUF**：56B 量化版，11.2M 下載、2,040 likes，授權沿用 Apache-2.0。為何重要：量化版先行，消費級硬件入場門檻再降。來源：[來源：huggingface.co](https://huggingface.co/models)（類型：官方；查證：已抽原文）
- **thinkingmachines/Inkling-2-Mini**：26.4B 總參數、3.4B 激活（循環層令每 token 有效激活約 5.4B），100 萬 token 上下文，Apache-2.0，約 20GB 檢查點，可於 32GB 以上 Apple Silicon 運行；350k 下載、4,010 likes。為何重要：小體積多模態模型主打本機代理。來源：[來源：huggingface.co](https://huggingface.co/thinkingmachines/Inkling-2-Mini)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **Infisical/infisical**（TypeScript，32,509 星、單日 +702）：開源密鑰、憑證、存取權與 AI 代理保安平台。為何值得留意：代理時代的憑證管理自成一個類別。
- **ChromeDevTools/chrome-devtools-mcp**（TypeScript，61,301 星、單日 +405）：把 Chrome DevTools 接給編碼代理。為何值得留意：瀏覽器除錯能力可直接被代理調用。
- **RinDig/icm-architect**（Python，7,151 星、單日 +2,810）：把流程、構想或問題設計成 ICM 工作區的代理技能。為何值得留意：單日增幅最大，「資料夾即架構」做法受注視。
- **thesysdev/openui**（TypeScript，19,156 星、單日 +1,055）：生成式 UI 的開放標準。為何值得留意：代理輸出介面開始標準化。
來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **PingIDM 與 Azure APIM 三漏洞已遭利用**：CISA 12 月 4 日把 CVE-2026-80325、CVE-2026-80326（PingIDM，CVSS 9.3）及 CVE-2026-139934（Azure API Management，CVSS 9.8）列入 KEV，聯邦機構須於 12 月 7 日前修補；APIM 僅 Classic 層受影響，v2 及 Consumption 不受影響，平台端已緩解，但事發前外洩的 secrets 須輪換。CVE：CVE-2026-80325、CVE-2026-80326、CVE-2026-139934｜CVSS：9.3／9.3／9.8｜受影響版本：PingIDM 8.1.x、8.0.x、7.5.x 等；APIM Classic｜已被利用(KEV)？是｜修補版本：廠商公告版本；APIM 平台端緩解｜HKCERT 級別：未見公告。為何重要：身份系統與 API 網關一破，憑證全線外洩。來源：[來源：cisa.gov](https://cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文；多來源）
- **WP Rocket 嚴重漏洞遭大規模掃射**：CVE-2026-125812（CVSS 9.8）容許未認證者寫入並執行 PHP，影響 3.24.2 之前版本，僅在啟用 CSS 背景圖 LazyLoad 或本機字體時中招；首個利用嘗試見於 11 月 25 日，11 月 26 日單日已攔截數萬次，此外掛稱有 550 萬個 WordPress 網站使用。CVE：CVE-2026-125812｜CVSS：9.8｜受影響版本：< 3.24.2｜已被利用(KEV)？未列入，已確認實際攻擊｜修補版本：3.24.2（11 月 19 日）｜HKCERT 級別：未見公告。為何重要：快取外掛一破即可接管網站。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html)（類型：媒體；查證：已抽原文）
- **Veeam 與 OpenEMR 共 10 個漏洞被利用**：加拿大網絡安全中心警告 Veeam Service Provider Console 的 CVE-2026-58072（CVSS 9.0，任意檔案寫入導致遠端執行碼）與 CVE-2026-58073（CVSS 9.5，冒充受管代理取得憑證）已遭利用，8 月版本 9.3.0.35057 已修；VulnCheck 另指 OpenEMR 8 個漏洞被利用，11 月 9 日起錄得逾 1,000 次針對蜜罐的攻擊、來自 12 個 IP。CVE：CVE-2026-58072、CVE-2026-58073｜CVSS：9.0／9.5｜受影響版本：Veeam SPC < 9.3.0.35057；OpenEMR < 8.5.0｜已被利用(KEV)？否，已確認實際攻擊｜修補版本：9.3.0.35057；OpenEMR 8.5.0（10 月 26 日）｜HKCERT 級別：未見公告。為何重要：備份與醫療系統同時成為靶心。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html)（類型：媒體；查證：已抽原文）
- **Woolworths 1,400 萬會員紀錄外洩**：澳洲超市集團 12 月 4 日通報顧客資料庫遭未經授權存取，涉約 1,400 萬名澳洲會員及顧客紀錄；12 月 6 日更新確認外洩姓名、地址、出生日期、電郵、電話及 Everyday Rewards 卡號，不含信用卡、銀行資料、密碼、交易紀錄或護照／駕照，紐西蘭及商業客戶不受影響。為何重要：姓名加出生日期已足夠精準詐騙。來源：[來源：woolworthsgroup.com.au](https://www.woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/woolworths-group-cyber-incident.html)（類型：官方；查證：已抽原文）
- **Chrome、Edge 明年 3 月停信 P-256 CA**：Google 12 月 3 日宣布，2027 年 3 月 15 日起 Chrome 不再信任憑證鏈中任何使用 ECDSA P-256 的 CA 憑證，受影響網站顯示整頁警告，預計 Chrome 164 起執行；截至 12 月 2 日約 330 個下屬 CA 憑證及 3 個根憑證使用 P-256，涉 8 個 CA 營運商，覆蓋約 25% 未過期 TLS 憑證；微軟 Edge 翌日跟隨，並涵蓋 WebView2 應用。為何重要：網站憑證鏈須在 101 日內更換。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html)（類型：媒體；查證：已抽原文；多來源）
:::

::: section hk 香港本地
## 香港本地

- **會計師公會 11 萬人資料外洩**：公會 12 月 5 日稱部分系統前一日遭惡意攻擊，約 11 萬名現任、過往及學生會員的姓名、身份證明文件號碼、通訊、電郵及電話被盜，公會致歉並稱會全面跟進；私隱專員公署已接獲通報。為何重要：專業團體會員庫成新目標。來源：[來源：scmp.com](https://www.scmp.com/news/hong-kong/law-and-crime/article/3376954/)（類型：媒體；查證：已抽原文）
- **宏利醫生交表程式疑遭入侵**：私隱專員公署 12 月 6 日指，宏利一個供醫生提交表格及醫療資料的應用程式疑遭未經授權存取，可能影響 68,667 名客戶及 6,578 名經紀，合共逾 7.5 萬人；宏利 12 月 3 日發現事件，稱不涉密碼資料、非核心系統，已停用程式及封鎖外部存取。為何重要：外判或輔助系統成黑客捷徑。來源：[來源：unwire.hk](https://unwire.hk/2026/12/06/manulife-medical-app-data-breach/tech-secure/)（類型：媒體；查證：已抽原文）
- **社區 AI 保安掃描今日開機**：數字辦署理數字政策專員 12 月 6 日表示，計劃自 12 月 1 日起接獲近 300 宗申請，12 月 7 日起陸續為中小企掃描網站、API 及流動應用程式的高風險漏洞，3 個月目標約 3,000 間機構，費用全免，中小企及非牟利機構仍可申請。為何重要：申請量僅達目標一成，提速壓力明顯。來源：[來源：hktvnews.com](https://hktvnews.com/)免費ai保安掃描（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **Cybersec Asia 2027**｜2027-01-20｜泰國曼谷（場地未在列表公布）｜實體會議｜報名狀態未列明，須往官網登記。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/conference/cybersec-asia-2027-bangkok-2027-01)（類型：社群；查證：已抽原文）
- **JSAC 2027 日本保安分析員會議**｜2027-01-21｜日本東京（場地未在列表公布）｜實體｜免費，由 JPCERT/CC 主辦。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/conference/jsac-2027-tokyo-2027-01)（類型：社群；查證：已抽原文）
- **SANS January Singapore 2027**｜2027-01-25｜新加坡（場地未在列表公布）｜實體＋線上直播｜收費培訓。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/conference/sans-january-singapore-2027-singapore-2027-01)（類型：社群；查證：已抽原文）
- **SCIS2027 密碼學與資訊安全研討會**｜2027-01-26｜日本廣島（場地未在列表公布）｜實體｜收費，由 IEICE ISEC 主辦。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/conference/scis2027-symposium-on-cryptography-and-information-security-hiroshima-2027-01)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **HKCERT 首 11 個月逾 15,000 宗事故**：HKCERT 今年 1 至 11 月錄得逾 15,000 宗網絡保安事故，按年升約 8%；私隱專員公署截至 11 月 29 日接獲 339 宗外洩通報，較去年同期增逾五成，其中 165 宗涉黑客入侵、升逾一倍。為何重要：事故量已由偶發轉為常態。來源：[來源：hktvnews.com](https://hktvnews.com/)免費ai保安掃描（類型：媒體；查證：已抽原文）
- **新加坡網攻個案升至三倍**：私隱專員鍾麗玲指，新加坡 9 月後遭受網絡攻擊的個案為以往三倍，並歸納近期香港個案三大共通點：第三方服務供應商出事、系統未及時更新、API 密鑰被取走。為何重要：區域聯動攻擊已成模式。來源：[來源：hktvnews.com](https://hktvnews.com/)免費ai保安掃描（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- OpenAI／Anthropic 密碼學風波後續：Google Chrome 12 月 3 日、微軟 Edge 12 月 4 日先後宣布 2027 年 3 月 15 日起停信 P-256 CA 憑證（詳見全球段）。
:::

<div class="ns-footer">
<p>資料截至 2026-12-07 05:30（HKT）；週末消息較少，部分條目覆蓋 12 月 3 至 6 日。</p>
</div>
