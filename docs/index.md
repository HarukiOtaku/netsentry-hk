---
title: "今日摘要"
date: 2026-12-01
---

# 每日科技與資安摘要 — 2026-12-01（星期二）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-01">/digests/2026-12-01</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：卓健醫療約 30 萬人資料疑遭未經授權查閱，醫健通連接已暫停；港府公布 18 項網絡安全措施，12 月起為政府系統及中小企安排免費 AI 保安掃描；CISA 新增兩個已被利用漏洞。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 卓健醫療 30 萬人資料疑外洩，醫健通連接暫停
- 港府 18 項措施，12 月起 AI 保安掃描
- CISA 新增 Rejetto HFS、TYPO3 已利用漏洞
:::

::: section products 產品與發布會
## 產品與發布會

- **社區 AI 保安掃描計劃今日中午公布詳情**：由數字政策辦公室統籌、HKCERT 設中央統籌辦事處的「社區 AI 保安掃描計劃」，11 月 30 日發出特別通告，12 月 1 日中午公布詳情及申請辦法，同日開始接受申請；政府部門面向互聯網且涉處理個人資料的高風險系統 12 月起優先掃描，中小企及非政府機構高風險系統可獲免費一次性掃描。為何重要：漏洞掃描首次覆蓋資源有限機構。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）、[來源：info.gov.hk](https://www.info.gov.hk/gia/general/202611/30/P2026113000625.htm)（多來源）
- **12 月推出網絡保安快速指南**：政府將推出《AI 網絡安全快速指南》及個人資料實務指引，協助企業掌握最新攻擊手法、評估自身風險水平，並確保收集及保留個人資料合規。為何重要：中小企普遍無專人評估風險。來源：[來源：info.gov.hk](https://www.info.gov.hk/gia/general/202611/30/P2026113000386.htm)（類型：官方；查證：已抽原文）
- **網絡安全防禦計劃明年上半年推行**：將為本地機構提供網絡安全認證、發展共享防禦工具，並建立威脅情報共享機制。為何重要：由單點防禦轉向全港情報互通。來源同上
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **thinkingmachines/Inkling-2-Mini**：26B 圖文轉文字模型，242k 下載、6.92k likes，位列今日 trending 首位。為何重要：新實驗室模型獲社群快速採用。來源：[來源：huggingface.co](https://huggingface.co/models)（類型：官方；查證：已抽原文；授權：列表頁未標示）
- **unsloth/Inkling-2-Mini-GGUF**：同一模型量化版，4.25M 下載、1.82k likes。為何重要：本地推論需求帶動量化版流通。來源同上
- **Qwen/Qwen3.8-27B**：28B 參數，5.12M 下載、22.1k likes。為何重要：中等規模模型下載量已破五百萬。來源同上
- **Lightricks/LTX-2.5**：圖生視頻模型，3.07M 下載、14.1k likes。為何重要：影片生成屬下載量最高類別。來源同上
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **obra/superpowers**（Shell，330,690 星，單日 +910）：代理技能框架與開發方法論。為何值得留意：技能規範正成為代理工程標準。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
- **jingyaogong/minimind**（Python，73,630 星，+683）：兩小時由零訓練 64M 參數模型。為何值得留意：訓練門檻降至單機。來源同上
- **mjmirza/app-store-compliance**（Shell，9,712 星，+539）：128 個上架被拒模式、117 個合規期限，涵蓋歐盟 AI 法案、DSA、COPPA。為何值得留意：合規期限被寫成可執行檢查。來源同上
- **google-labs-code/stitch-skills**（TypeScript，14,817 星，+571）：依 Agent Skills 開放標準撰寫，兼容 Antigravity、Gemini CLI、Claude Code、Cursor。為何值得留意：技能跨代理可攜性提升。來源同上
:::

::: section global 全球重點新聞
## 全球重點新聞

- **CISA 將 Rejetto HFS 漏洞列入 KEV**：CVE-2026-61500（CVSS 9.3）令未認證者可由登入回應重建偽隨機數狀態、還原 session cookie 簽署金鑰，偽造管理員 cookie 後經 server_code 執行任意程式碼；10 月 2 日起已有由中國電信 IP 發出的小規模偵察，命中日本及美國蜜罐。漏洞由 Horizon3.ai 研究員以 Anthropic Mythos 模型發現，HFS 3.2.1 於 7 月 13 日修補。CVE：CVE-2026-61500｜CVSS：9.3｜受影響版本：3.2.1 之前版本｜已在野利用：是（KEV）｜修補版本：3.2.1｜HKCERT 級別：暫無相關公告。同日 CISA 亦加入 TYPO3 CMS 資訊洩露漏洞 CVE-2026-125160。為何重要：AI 辅助發現的漏洞已在野利用。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/11/30/cisa-adds-two-known-exploited-vulnerabilities-catalog)（官方）、[來源：securityweek.com](https://securityweek.com/exploitation-hits-rejetto-hfs-vulnerability-discovered-by-ai)（媒體；多來源；已抽原文）
- **easyDNS 外洩，約 10 萬用戶受影響**：11 月 25 日經內部監控系統被入侵，11 月 26 日發現未授權登入 AWS 帳戶；外洩姓名、聯絡及部分帳單資料、28,941 個 easyMail 信箱的無鹽 SHA256 密碼雜湊，以及約 600 條客戶自存 AWS 金鑰。為何重要：代管長期金鑰一破即通全帳戶。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/)（類型：媒體；查證：已抽原文）
- **（遊戲相關）Jagex 確認系統被入侵**：RuneScape 及 Old School RuneScape 玩家電郵地址、驗證器 token 資料及雜湊密碼或被取，公司已重設全部驗證 token 並一度下線登入伺服器，稱無證據顯示遊戲或付款資料外洩。為何重要：遊戲帳號是釣魚高價值目標。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/runescape-devs-warn-players-to-change-their-passwords-after-breach/)（類型：媒體；查證：已抽原文）
- **OpenAI 發表〈People must remain in control of the future〉**：11 月 30 日刊於官方新聞頁「Company」分類。為何重要：前沿實驗室就人類控制權公開表態。來源：[來源：openai.com](https://openai.com/news/)（類型：官方；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **卓健醫療約 30 萬人資料疑外洩**：私隱專員公署 11 月 26 日接獲通報，資料或包括姓名、香港身份證號碼、出生日期、電話、性別、醫療紀錄號碼、登記號碼及公司編號，但不含健康資料；機構已封堵未授權存取途徑並重設伺服器及資料庫憑證。醫衞局已暫停卓健與醫健通連接，衞生署要求四周內交詳細報告，並審視有否違反《私營醫療機構條例》。為何重要：身份證加電話足以支撐精準詐騙。來源：[來源：hk01.com](https://www.hk01.com/)社會新聞/60416682（媒體）、[來源：info.gov.hk](https://www.info.gov.hk/gia/general/202611/30/P2026113000677.htm)（官方；多來源；已抽原文）
- **港府公布 18 項網絡安全措施**：分四方面，包括修例引入強制資料外洩通報、通知受影響市民、賦權私隱專員施加行政罰款、直接規管資料處理者，以及要求資料使用者制訂保留時限政策；政制及內地事務局與私隱專員公署 12 月 21 日諮詢立法會。為何重要：通報由自願變強制。來源：[來源：unwire.hk](https://unwire.hk/2026/11/30/hong-kong-personal-data-breach-notification/tech-secure/)（類型：媒體；查證：已抽原文）
- **孫東：代理式 AI 令滲透時間縮至半小時內**：創科及工業局局長指黑客以代理式 AI 全天候批量掃描，入侵時間由以往數週至數月縮至半小時以內；過去兩個月數十個公私營機構被入侵，過百萬人次個人資料面臨外洩風險。為何重要：攻擊速度已超出人手應變。來源：[來源：info.gov.hk](https://www.info.gov.hk/gia/general/202611/30/P2026113000625.htm)（類型：官方；查證：已抽原文）
- **HKCERT：Drupal 漏洞列高度風險**：保安公告指 Drupal Core 存在繞過保安限制漏洞（CVE-2026-136716），11 月 26 日發布、11 月 30 日更新，公告明言已在野利用。CVE：CVE-2026-136716｜CVSS：未公布｜受影響版本：依 Drupal 公告｜已在野利用：是｜修補版本：依 Drupal 公告｜HKCERT 級別：高度風險。為何重要：官方級別反映實際攻擊。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **網絡安全技術論壇及高峰會 2026**｜2026-12-17 至 2026-12-18｜香港 香港會議展覽中心 1 樓會議廳（17 日）、S221（18 日）｜實體｜官網已開放登記｜數字辦、生產力局、HKIRC 首度合併兩大旗艦活動，主題為「從新興威脅到智能體治理」，設 19 場主題演講及 4 場專題討論。來源：[來源：csss.hk](https://www.csss.hk/zh/cybersecurity-symposium-summit-2026-hk/)（類型：官方；查證：已抽原文）
- **釣魚電郵及短訊演習 2026**｜演習期 2026-12 至 2027-01，報名截止 2026-12-07｜香港（線上進行，向參與機構員工發送模擬釣魚訊息）｜免費，名額先到先得｜每間機構最多登記 200 個電郵及 200 個工作手機號碼。來源：[來源：cybersec.hkirc.hk](https://cybersec.hkirc.hk/tc/programme/ethical-phishing-email-campaign)（類型：官方；查證：已抽原文）
- **香港網絡安全與未來應變研討會 2027**｜2027-01-07｜香港 會展 2 樓 S222-S225｜實體｜報名狀態未於列表頁標示，須查活動頁｜主題為「AI 安全與韌性．領先應對進階威脅」。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **HKCERT 同期其他公告**：MongoDB 多個漏洞（11 月 27 日發布）、GitLab 及 Microsoft Edge 多個漏洞（11 月 26 日發布），三者均列中度風險。為何重要：日常更新勿只看高度風險公告。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）
- **政府 IT 承辦商須參加攻防演練**：受近期事故影響的機構及所有政府資訊科技承辦商將獲安排參加香港網絡安全攻防演練，承辦商表現納入日後甄選及評審。為何重要：採購條款成為安全誘因。來源：[來源：info.gov.hk](https://www.info.gov.hk/gia/general/202611/30/P2026113000386.htm)（類型：官方；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **Drupal CVE-2026-136716：CISA 期限 11 月 30 日已過，HKCERT 同日更新公告**：公告維持「高度風險」並註明已在野利用；未修補者仍應更新至廠商指定版本或於網頁伺服器封鎖安裝程式路徑。
:::

<div class="ns-footer">
<p>資料截至 2026-12-01 05:30（HKT）</p>
</div>
