---
title: "今日摘要"
date: 2026-11-28
---

# 每日科技與資安摘要 — 2026-11-28（星期六）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-11-28">/digests/2026-11-28</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：康文署 SmartPLAY 與八達通同日披露被入侵，分別涉約 9 萬及 7,500 名用戶；警方近兩個月處理 30 宗網安事故，11 宗屬 API 漏洞；美軍 Cloud One 雲平台被攻入控制層，WP Rocket 外掛漏洞已在野利用。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 康文署 SmartPLAY 洩約 9 萬舊帳戶資料
- 八達通 7,500 客戶姓名相片受影響
- CISA 將 GeoServer 兩漏洞列入 KEV
:::

::: section products 產品與發布會
## 產品與發布會

- **騰訊混元發布 Hy3D 3.6**：11 月 27 日推出，重點優化高模及 PBR 材質貼圖生成，已上線騰訊雲 Token Hub 提供 API，並接入 Miora、LAP、WorkRally；公司稱數百名內部 3D 美術盲測顯示幾何與紋理質素優於同類。為何重要：3D 資產生產流程被模型化。來源：[來源：hk.investing.com](https://hk.investing.com/news/stock-market-news/article-1779180)（類型：媒體；查證：已抽原文）
- **Visa 擴展 Agentic Ready 至亞太第二階段**：11 月 27 日公布，初期逾 50 個合作夥伴，測試如何識別可信 AI 代理、代幣化憑證及支付處理；首階段 2026 年 4 月推出，區內 10 個市場逾 100 間發卡機構參與。為何重要：代理付款先要解決授權。來源：[來源：visa.com.hk](https://www.visa.com.hk/zh_HK/about-visa/newsroom/press-releases/nr-hk-261127-1.html)（類型：官方；查證：已抽原文）
- **小鵬在港設機器人與 AGI 研究中心**：11 月 27 日宣布落戶香港科學園，聚焦機械人與通用人工智能研究，並計劃建立香港、深圳、廣州團隊協作機制；同日稱 IRON 人形機械人 76 個自由度、3 枚自研圖靈晶片（2,250 TOPS），2027 年 1 月進入硬件量產。為何重要：具身智能研發移近香港。來源：[來源：tw.tokenpost.com](https://tw.tokenpost.com/news/blockchain/77671)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **thinkingmachines/Inkling-2-Mini**：26.4B 總參數、3.4B 活躍（迴圈後等效 5.4B），1M context，Apache 2.0；Hugging Face trending 第一，156k 下載、6.45k likes。為何重要：20GB 檢查點可跑 32GB Apple Silicon。來源：[來源：huggingface.co](https://huggingface.co/thinkingmachines/Inkling-2-Mini)（類型：官方；查證：已抽原文）
- **unsloth/Inkling-2-Mini-GGUF**：26B 量化版，3.3M 下載、1.6k likes，下載量遠高於原版。為何重要：本地推理需求集中到量化檔。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **prism-ml/Ternary-Bonsai-2.5-27B-GGUF**：27B 三元量化，383k 下載、625 likes，3 天前更新；列表未標 license。為何重要：低精度量化續成熱門賽道。來源同上
- **baidu/ERNIE-5.5-Flash-Preview**：300B，2.61k 下載、391 likes；列表未標 license。為何重要：內地大模型以預覽版持續試水。來源同上
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **elementalsouls/Claude-BugHunter**（Python，25,931 星，單日 +1,615）：打包 85 個 skill、681 個已披露報告模式，供漏洞獵人與外部紅隊使用。為何值得留意：攻擊知識被打包成代理技能。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
- **HKUDS/CLI-Anything**（Python，66,922 星，+668）：把各類軟件包成 CLI 供代理呼叫。為何值得留意：代理可觸及的系統面擴大。來源同上
- **firecrawl/firecrawl**（TypeScript，211,605 星，+833）：一個 API 接入 550 多個資料來源。為何值得留意：爬取層集中成單點風險。來源同上
:::

::: section global 全球重點新聞
## 全球重點新聞

- **美空軍 Cloud One 被攻入控制層**：路透 11 月 27 日報道，入侵於近一個月升級系統時發現，並導致平台運作受擾；消息指攻擊者利用軟件漏洞進入控制層，理論上可查軍機狀態及零件流動，惟未確認身分、範圍及有否取走資料；空軍稱不評論特定系統安全狀況。為何重要：雲端控制層等於總開關。來源：[來源：theguardian.com](https://www.theguardian.com/technology/2026/nov/27/hackers-breach-us-air-force-cloud-computing)（類型：媒體；查證：已抽原文）
- **CISA 新增三個在野利用漏洞**：11 月 27 日列入 KEV，涉 GeoServer 兩個漏洞及 Drupal Core。CVE-2026-120705 為未認證 XML 注入（CVSS 8.6），CVE-2026-129243 為授權錯誤（8.8），可串連成未認證遠端執行程式碼。CVE-2026-120705、CVE-2026-129243｜CVSS 8.6／8.8（廠方評分）｜GeoServer 早於 2.27.7、2.28.0 至 2.28.5、3.0.0 至 3.0.1；GeoTools 早於 33.7、34.0 至 34.5、35.0 至 35.1｜已被利用：是｜修補：3.0.2、2.28.6、2.27.7｜GovCERT 級別：高威脅。為何重要：地圖伺服器常被忽略。來源：[來源：govcert.gov.hk](https://www.govcert.gov.hk/en/alerts_detail.php?id=2220)（類型：官方；查證：已抽原文）
- **WP Rocket 未認證 RCE 已在野利用**：Patchstack 11 月 27 日稱首見利用為 11 月 25 日 15:27 UTC，其後急升；影響啟用 CSS 背景 LazyLoad 或本機字體功能的網站。CVE-2026-125812｜CVSS 9.8（Patchstack）｜早於 3.24.2｜已被利用：是（未入 KEV）｜修補：3.24.2｜HKCERT 級別：未見公告。為何重要：外掛是 WordPress 最弱一環。來源：[來源：patchstack.com](https://patchstack.com/articles/critical-wp-rocket-rce-cve-2026-125812-under-active-attack/)（類型：社群；查證：已抽原文）
- **日本文部科學省採購系統被入侵**：10 月 1 日發現，11 月 25 日披露；約 16.4 萬筆公司及代表人紀錄、近 1,700 個電郵或外洩；已切斷內外通訊，通報個資保護委員會。為何重要：偵測與披露相隔近兩個月。來源：[來源：therecord.media](https://therecord.media/japan-education-ministry-cyberattack)（類型：媒體；查證：已抽原文）
- **pCloud Pass 確認遭攻擊**：11 月 27 日承認，小量用戶電郵外洩並出現登入嘗試，部分已開雙重驗證的用戶亦收到新裝置通知；公司稱密碼及筆記未受影響，但未交代有否取走加密保險庫。為何重要：保險庫外流可離線破解。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/pcloud-confirms-password-manager-hack-after-suspicious-login-alerts/)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **康文署 SmartPLAY 被黑客非法進入**：11 月 26 日接外判承辦商通報，涉約 9 萬個 Leisure Link 帳戶的出生日期、電話、地址、性別及電郵，其中約 1,500 人有姓名；不涉身份證明及付款資料。已取消「重新啟動 Leisure Link 帳戶」、暫停「忘記用戶編號或密碼」功能，並將移除舊資料；已報警並通報保安局、數字政策辦公室及私隱公署。為何重要：舊系統資料成遺留缺口。來源：[來源：info.gov.hk](https://www.info.gov.hk/gia/general/202611/27/P2026112700634.htm)（類型：官方；查證：已抽原文）
- **八達通系統遭網絡攻擊**：11 月 27 日早上偵測，涉約 7,500 名客戶姓名及相片，部分涉自動增值資料（銀行編號及金額），不涉信用卡或銀行戶口；另約 22,000 名商戶聯絡資料受影響，未發現客戶財務損失。為何重要：姓名加相片足以冒認身分。來源：[來源：octopus.com.hk](https://www.octopus.com.hk/tc/corporate/media/press-releases/2026/20261127.html)（類型：官方；查證：已抽原文）
- **警方兩個月處理 30 宗網安事故**：10 月 1 日至 11 月 24 日，14 宗勒索軟件、11 宗 API 漏洞、5 宗其他，最大一宗涉約 100 萬名客戶；私隱署今年至 11 月 25 日接獲 330 宗通報（按年升 48%），黑客入侵 156 宗佔 47%。為何重要：API 金鑰寫入原始碼是共同死因。來源：[來源：hk01.com](https://www.hk01.com/%E7%A4%BE%E6%9C%83%E6%96%B0%E8%81%9E/60415714)（類型：媒體；查證：已抽原文）
- **保柏香港客戶資料被未經授權查閱**：客戶通知指香港身份證號碼、出生日期、保單或會員號碼曾被查閱；已暫停受影響功能、重設手機應用程式密碼，並通報警方、私隱公署及保監局；未披露人數及事發日期。為何重要：身份證號碼難以更改。來源：[來源：unwire.hk](https://unwire.hk/2026/11/27/bupa-hong-kong-unauthorised-customer-data-access/tech-secure)（類型：媒體；查證：已抽原文）
- **MongoDB 多個漏洞**：11 月 27 日公告｜HKCERT 級別：中度風險｜影響阻斷服務、遠端執行程式碼、資料洩露、繞過保安限制、篡改及權限提升｜公告列 48 個 CVE，受影響版本及修補依 MongoDB 保安公告｜已被利用：未列。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin/mongodb-multiple-vulnerabilities_20261127)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **2027 WAIC HONG KONG 全球啟新盛會**｜2026-12-10 至 2026-12-11｜香港科學園｜實體｜售票中，兩日套票人民幣 5,800（約港幣 7,250）。首日談算力與 Agentic AI，次日談產業落地。來源：[來源：it-square.hk](https://it-square.hk/article/2026/11/20261127waichkguide)（類型：媒體；查證：已抽原文）
- **2026 人工智能合作與治理國際論壇**｜2026-12-02 至 2026-12-03｜香港科技大學｜實體｜報名開放。清華大學、香港科技大學與新加坡國立大學合辦，主題為「共創可信、安全、普惠的人工智能未來」。來源：[來源：news.qq.com](https://news.qq.com/rain/a/20261112A0EJVA00)（類型：媒體；查證：已抽原文）
- **2026 XAIR 大會（AI 躍遷，具身明智）**｜2026-12-10 至 2026-12-12｜深圳前海國際會議中心｜實體｜日曆頁標「待舉行」，報名狀態以官方報名頁為準。來源：[來源：wqai.ltd](https://wqai.ltd/qa/ai-events-2026-12.html)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **立法會擬加緊急議程討論資料外洩**：有議員初步統計過去兩個月 17 間機構、312 萬人次資料外洩，已去信保安事務委員會要求下周二加插緊急議程；另有議員要求檢視《私隱條例》，研究強制通報及規管外判承辦商。為何重要：制度層面壓力升溫。來源：[來源：hk.on.cc](https://hk.on.cc/hk/bkn/cnt/news/20261128/bkn-20261128033019421-1128_00822_001.html)（類型：媒體；查證：已抽原文）
- **HKCERT 首十個月處理逾 1.4 萬宗事故**：按年增 7%，釣魚最嚴重，電子商貿及零售約佔一成；顧問指騙徒近期直接提供轉數快號碼收款，行騙對象延伸至事主親友。為何重要：事故總量未見回落。來源同上
:::

::: section followup 昨日跟進
## 昨日跟進

- **Drupal CVE-2026-136716 已列入 CISA KEV**：昨日 HKCERT 列高度風險並指在野利用，11 月 27 日 CISA 正式納入 KEV，與昨日判斷一致。
- **城市售票網事件升級處理**：康文署指過去數天 URBTIX 及 SmartPLAY 接連被黑客非法進入，將請警方檢視是否涉及嚴重不法行為。
:::

<div class="ns-footer">
<p>資料截至 2026-11-28 05:30（HKT）</p>
</div>
