---
title: "今日摘要"
date: 2026-11-27
---

# 每日科技與資安摘要 — 2026-11-27（星期五）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-11-27">/digests/2026-11-27</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：城市售票網被黑客進入，約 130 萬用戶姓名、電話、電郵外洩；Drupal 新漏洞 CVE-2026-136716 已在野利用，HKCERT 列高度風險；Anthropic 把 Messages API 改寫成 Rust，每請求 CPU 減約七成。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 城市售票網遭入侵，涉約 130 萬用戶資料
- Drupal 新漏洞 CVE-2026-136716 已在野利用
- Anthropic Messages API 轉 Rust，CPU 減七成
:::

::: section products 產品與發布會
## 產品與發布會

- **Anthropic 把 Messages API 由 Python 改寫成 Rust**：11 月 25 日工程文章稱，Rust 版每請求少用約 70% CPU、逾 80% 記憶體，首字延遲中位數減約 20%，全程無停機；Claude 約一週寫出核心請求路徑初版，API 流量由 2024 年初至 2026 年秋增長約 1,800 倍。先前只把解析部分改寫成 Rust，僅省 8% 至 10% CPU，因每個 token 來回跨越語言三次而放棄。為何重要：驗證而非寫碼成為遷移瓶頸。來源：[來源：anthropic.com](https://www.anthropic.com/research/migrating-api-to-rust)（類型：官方；查證：已抽原文）
- **OpenAI 合併 ChatGPT 的 Chat 與 Work 用量**：11 月 25 日起向小部分 Pro 用戶推出，兩者共用單一用量額度；Instant 模型對話仍無限且不計入，官方稱少數最重度用戶可能更早觸頂，12 月擴大推行。為何重要：同一訂閱的推理額度變相收緊。來源：[來源：techcrunch.com](https://techcrunch.com/2026/11/25/openai-says-heavy-chatgpt-users-may-hit-limits-sooner-as-it-merges-chat-and-work/)（類型：媒體；查證：已抽原文）
- **HKCERT 促更新 Microsoft Edge**：11 月 26 日公告 Edge 多個漏洞，級別中度風險，可致阻斷服務、偽冒、繞過保安限制、敏感資料外洩及遠端執行程式碼，修補為更新至廠商最新版本。為何重要：瀏覽器仍是最常被針對的入口。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/microsoft-edge-multiple-vulnerabilities_20261126)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Qwen/Qwen3.8-27B**：28B 圖文輸入，月下載 6.05M、like 21.9k。為何重要：中型開源模型仍以數百萬下載領先。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **tencent/Hy4-flash**：220B 圖文輸入，月下載 10.5k、like 748，約 14 小時前更新。為何重要：騰訊以 220B 級模型加入開源競爭。來源同上
- **thinkingmachines/Inkling-2-Small**：594B 圖文輸入，月下載 78.3k、like 1.53k。為何重要：Inkling 系列向更大尺寸延伸。來源同上
- **SulphurAI/Sulphur-3**：參數量未標示，月下載 190k、like 1.21k，6 天前更新。為何重要：社群微調模型熱度不減。來源同上
（上述模型頁面列表未標示 license。）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **superdesigndev/treg**（Python，9,537 星，單日 +557）：自稱「代理工具的 OpenRouter」，集中接入各類 agent tool。為何值得留意：工具來源一旦集中即成供應鏈節點。來源：[來源：github.com](https://github.com/trending/python?since=daily)（類型：社群；查證：已抽原文）
- **phone-harness/phone-harness**（Python，5,910 星，+105）：讓代理直接操控手機。為何值得留意：手機權限與資料暴露面大增。來源同上
- **google-research/paper-orchestra**（Python，6,503 星，+112）：多代理自動撰寫研究論文的框架。為何值得留意：研究工作流程被代理化。來源同上
:::

::: section global 全球重點新聞
## 全球重點新聞

- **N-able 修補 SSRF，CISA 列入 KEV**：11 月 16 日關閉 Mail Assure／SpamExperts 入口與 API，18 日確認遭攻擊（web 伺服器上憑證或曾被存取），21 日復原；調查中發現 LDAP 同步連線檢查不限制目的地，具權限的 API 用戶可令伺服器連向任意內網主機與埠。N-able 稱利用範圍限於單一自營伺服器。CVE-2026-134624｜CVSS 9.3（v4.0）｜Mail Assure／SpamExperts 早於 20261121.1943｜已被利用：是（KEV 11/26，同日另加 CVE-2026-133968）｜修補：20261121.1943｜HKCERT 級別：未見公告。為何重要：電郵過濾商成跳板。來源：[來源：securityweek.com](https://www.securityweek.com/n-able-patches-critical-flaw-disclosed-after-mail-assure-cyberattack/)（類型：媒體；查證：已抽原文）
- **1Password 客戶資料被竊，起點是員工 GitHub 帳戶**：11 月 19 日開始調查；攻擊者以該帳戶讀取私有 repo，並在後端服務植入惡意碼下載客戶紀錄，外洩姓名、電郵、帳戶與用戶 ID、公開金鑰、邀請與復原 token；密碼庫及加密金鑰未受影響，驗證碼由 6 位數字改為 10 位英數。為何重要：開發帳戶權限等同一把萬用鑰匙。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/1password-customer-data-stolen-after-employee-github-account-breach/)（類型：媒體；查證：已抽原文）
- **京王電鐵逾 1,100 萬人資料或外洩**：9 月 26 日勒索攻擊，涉集團數十間子公司，10.63M 客戶、約 36 萬求職者、7.7 萬在職及前員工與家屬受影響；包括 160 萬外國旅客護照相片、約 1,000 人護照號碼、2 萬多張聯名信用卡、4.6 萬人身份文件；報道指集團為 Qilin。為何重要：交通與酒店資料庫一次過見底。來源：[來源：japantimes.co.jp](https://www.japantimes.co.jp/news/2026/11/25/japan/keio-personal-data-leakage/)（類型：媒體；查證：已抽原文）
- **Flight Centre 第三方住宿系統被入侵**：11 月 26 日向澳交所通報，涉 Flight Centre、Travel Associates、Cruiseabout 及部分獨立代理；姓名與基本行程外洩，極少數含護照資料、電郵、電話、出生日期，罕見情況含健康或行動資訊；信用卡資料未受影響，已聘 Mandiant。為何重要：外判系統再成共同弱點。來源：[來源：abc.net.au](https://www.abc.net.au/news/2026-11-26/flight-centre-investigating-cyber-breach-passports-details/107432534)（類型：媒體；查證：已抽原文）
- **漢堡王母公司遭勒索聲稱，未提供樣本**：組織 Inception 稱自 Restaurant Brands International 竊取約 80 萬個檔案，涉 12.6 萬名顧客客服紀錄、21.6 萬個事故資料夾、員工 OneDrive 與 Slack 訊息，並給予 48 小時回覆期限；未提供任何資料樣本，公司未確認。為何重要：未經證實的聲稱同樣可被用作釣魚誘餌。來源：[來源：cybernews.com](https://cybernews.com/security/burger-king-owner-ransomware-claims/)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **城市售票網被黑客進入，約 130 萬用戶受影響**：康文署 11 月 25 日公布，24 日接獲外判承辦商通報；外洩用戶名稱／姓名、電話、電郵，系統無登記身份證明文件，信用卡資料已遮蔽；已報警並通報保安局、數字政策辦公室及私隱公署，正陸續通知受影響者。系統由承辦商自資開發及擁有。為何重要：公營票務外判即風險集中點。來源：[來源：info.gov.hk](https://www.info.gov.hk/gia/general/202611/25/P2026112500564.htm)（類型：官方；查證：已抽原文）
- **Drupal 保安限制繞過漏洞**：11 月 26 日公告。CVE-2026-136716｜CVSS 未標示｜受影響：早於 10.6.23、11.0.0 至 11.3.22、11.4.0 至 11.4.13｜已被利用：是｜修補：10.6.23、11.3.23、11.4.14｜HKCERT 級別：高度風險。可致權限提升、繞過保安限制及資料篡改；Drupal 11.2.x 及 10.5.x 以下已停止支援。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/drupal-security-restriction-bypass-vulnerability_20261126)（類型：官方；查證：已抽原文）
- **近兩月至少 13 間機構向私隱公署通報**：11 月 26 日報道整理，另有蘇黎世保險約 3.8 萬客戶（11 月 17 日）、香港藝術節協會數千人（11 月 23 日，含信用卡號但不含 CVV）、港怡醫院（11 月 18 日，消息指約 49 萬人，院方未確認）、MoneySmart 約 30.5 萬項紀錄、崇光約 82 萬會員。報道引 HKCERT《香港網絡安全展望 2026》指問題源於外判與舊系統，並指現行條例無強制通報及直接罰款。為何重要：通報量反映制度誘因不足。來源：[來源：hkepc.com](https://www.hkepc.com/27359/)（類型：媒體；查證：已抽原文）
- **GitLab 多個漏洞**：11 月 26 日公告｜HKCERT 級別：中度風險｜受影響：CE／EE 早於 19.6.2、19.5.9、19.4.11｜已被利用：未列｜修補：更新至上述版本。可致權限提升、資料外洩、阻斷服務、資料篡改及繞過保安限制。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/gitlab-multiple-vulnerabilities_20261126)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **網絡安全技術論壇及高峰會 2026**｜2026-12-17 至 2026-12-18｜香港會議展覽中心（12 月 17 日會議廳、12 月 18 日 S221）｜實體｜免費，網上登記已開放。數字辦、生產力局與 HKIRC 首度合併兩大旗艦活動，主題「網絡安全—從新興威脅到智能體治理」。來源：[來源：csss.hk](https://www.csss.hk/zh/cybersecurity-symposium-summit-2026-hk/)（類型：官方；查證：已抽原文）
- **聯校人工智能與網絡安全大賽 2026**｜賽前線上訓練 2026-11-28；比賽暨頒獎 2026-12-19 13:00–17:30｜香港（頁面未列場地）｜實體｜報名開放，每校最多 2 隊、每隊最多 2 名中四至中六學生及 1 名負責老師。來源：[來源：hkiit.edu.hk](https://hkiit.edu.hk/zh-hant/node/375)（類型：官方；查證：已抽原文）
- **香港網安奪旗賽 2026**｜2026-08-27 至 2027-01-08，決賽 2027-01-07 10:00–17:00｜香港會議展覽中心（暫定）｜預賽線上、決賽實體｜報名已於 2026-11-04 12:00 截止，決賽由各組預賽前 10 隊（國際組前 5 隊）晉級。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hkcert-capture-the-flag-challenge-2026)（類型：官方；查證：已抽原文）
- **「狩網運動2026」**｜2026-09-07 至 2027-02-28｜香港，線上及機構參與｜報名狀態：資訊安全網未列明，須向主辦（警方網罪科／Cyberbay）查詢。來源：[來源：infosec.gov.hk](https://www.infosec.gov.hk/tc/news-events/search-by-news-events?year=2026)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **Anthropic 開始派發 15 億美元版權和解金**：11 月 26 日已有作者表示收到款項，全額折合約每本書 3,000 美元，部分款項明年初補發。為何重要：集體訴訟進入實際賠付階段。來源：[來源：theverge.com](https://www.theverge.com/ai-artificial-intelligence/1043087/anthropic-has-started-paying-out-its-copyright-settlement-to-authors)（類型：媒體；查證：已抽原文）
- **Anthropic IPO 交割細節曝光**：11 月 25 日提交 8-K；公開發行 11.27 億股、每股 83 美元，集資約 935 億美元；AMD、Broadcom、Google、Micron、Microsoft、Nvidia 與 TSMC Partners 另以同價認購約 3.13 億股無投票權 Class N，涉 260 億美元；創辦人公司以 7 美元持 1 股 Class F，握 50.1% 投票權。為何重要：巨額資金與創辦人控制權並行。來源：[來源：thedeskresearch.com](https://www.thedeskresearch.com/publications/anthropics-filing-confirms-its-ipo-closing-and-sets-9784cf3b)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **Drupal 屬兩個不同漏洞**：昨日報的 CVE-2026-132165（11 月 19 日修補）與今日 HKCERT 的 CVE-2026-136716 並非同一問題，後者修補版為 10.6.23、11.3.23、11.4.14，同樣已在野利用。
- **香港網絡安全與未來應變研討會 2027 報名已開放**：截止 2027-01-05 中午 12 時，地點與時間不變。
:::

<div class="ns-footer">
<p>資料截至 2026-11-27 05:30（HKT）</p>
</div>
