---
title: "今日摘要"
date: 2026-11-26
---

# 每日科技與資安摘要 — 2026-11-26（星期四）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-11-26">/digests/2026-11-26</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：CISA 單日新增 10 個在野利用漏洞，Mitel MiCollab 佔 5 個；香港虛擬保險公司 OneDegree 確認約 11 萬人資料外洩，私隱公署已調查；Anthropic 把 MCP 由工具接口擴展為可跑長任務的代理層。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- CISA 一次新增 10 個 KEV，Mitel MiCollab 佔 5 個
- OneDegree 約 11 萬客戶資料外洩，私隱公署調查
- Anthropic MCP 加入技能、背景任務與檔案上傳
:::

::: section products 產品與發布會
## 產品與發布會

- **Anthropic 擴充 MCP 代理能力**：11 月 24 日把 Skills over MCP 開公測，Tasks 與 Elicitation 正式可用（Pro／Max／Ultra，Team／Enterprise 陸續開放），File Uploads 即將推出；官方稱 MCP SDK 於截至 11 月 23 日的 30 日內逾 7 億次下載，Claude 有逾 10,000 個 connector，tool search 可減逾 85% 工具定義上下文。為何重要：代理可自行跑長任務。來源：[來源：claude.com](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more)（類型：官方；查證：已抽原文）
- **Google 把 Wallet 接入搜尋 Personal Intelligence**：11 月 23 日起 AI Mode 可選擇連接 Google Wallet，Drive 與 Gemini App 於數週內推出；官方強調只讀取帳戶資料，不能調動資金。為何重要：搜尋變成個人資料代理入口。來源：[來源：blog.google](https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/)（類型：官方；查證：已抽原文）
- **OpenAI 稱 GPT-6 具蛋白質設計能力**：11 月 24 日 Science 分類帖文，題為 GPT-6 系列展現內在蛋白質設計能力；官方新聞目錄未列成功率等量化數字。為何重要：模型開始涉足濕實驗室設計。來源：[來源：openai.com](https://openai.com/news/)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **prism-ml/Ternary-Bonsai-2.5-27B-GGUF**：27B 文本生成、三元量化 GGUF，月下載 59.4k、like 307，一日前更新。為何重要：低位元推理再降門檻。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **baidu/ERNIE-5.5-Flash-Preview**：300B 文本生成，月下載 1.19k、like 301。為何重要：百度以巨型模型加入開源競爭。來源同上
- **inclusionAI/LingSante-3.1-flash**：572B 文本生成，月下載 1.49k、like 191。為何重要：MoE 規模再向上推。來源同上
- **unsloth/Inkling-2-Mini-GGUF**：26B 多模態量化版月下載升至 2.45M、like 1.36k，遠超原生版 96.5k。為何重要：實際部署仍以量化副本為主。來源同上
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **elementalsouls/Claude-BugHunter**（Python，22,826 星，單日 +1,644）：內含 84 個技能、15 個 slash 指令、681 個已披露報告模式，覆蓋 24 類漏洞。為何值得留意：漏洞研究流程被包成代理技能。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
- **HKUDS/CLI-Anything**（Python，65,604 星，+1,094）：把軟件包成 agent-native CLI 接口，另設 CLI-Hub。為何值得留意：代理可觸及的工具面擴大。來源同上
- **obra/superpowers**（Shell，326,529 星，+902）：代理技能框架與開發方法論。為何值得留意：技能沉澱成可重用流程。來源同上
- **mjmirza/app-store-compliance**（Shell，6,421 星，+853）：124 個上架被拒模式、114 個法規期限（EU AI Act、DSA、COPPA）。為何值得留意：合規變成可執行檢查。來源同上
:::

::: section global 全球重點新聞
## 全球重點新聞

- **CISA 單日新增 10 個在野利用漏洞**：11 月 25 日加入 KEV，涉 Danfoss AK-SM 800A 系列 3 個（路徑穿越、輸入驗證不當、認證不當）、HPE Juniper Session Smart Conductor／Router 命令注入、Mitel MiCollab 5 個（任意檔案上傳、XML 注入、弱認證、命令注入、失敗時未安全關閉）、Vates Xen Orchestra 輸入驗證不當。Juniper 一項可經特製 salt minion ID 以 root 執行任意命令；Mitel 一項容許未認證者上傳任意檔案，影響至 10.3.0.18。CVE-2026-103406｜CVSS 9.8｜Session Smart Conductor 及 Router｜已被利用：是（KEV 11/25）｜修補：見 Juniper 公告｜HKCERT：未見公告。為何重要：冷凍與通訊設備同成目標。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/11/25/cisa-adds-10-known-exploited-vulnerabilities-catalog)、[來源：cve.org](https://www.cve.org/CVERecord?id=CVE-2026-103406)（類型：官方；查證：已抽原文）
- **Drupal 核心漏洞被利用，由 Anthropic 掃描器發現**：CVE-2026-132165 於 11 月 18 日修補，Drupal 稱 11 月 19 日 19:00 UTC 起已在真實網站被利用；CISA 11 月 24 日列入 KEV，聯邦機構須 11 月 27 日前修補。問題在安裝程式，未認證者在特定條件下可重裝 Drupal 並接管網站；修補版本 11.4.13、11.3.22、10.6.22，已終止支援分支不獲修補。CVE-2026-132165｜CVSS 未標示｜Drupal Core｜已被利用：是（KEV 11/24）｜修補：上述版本｜HKCERT：未見公告。為何重要：AI 掃描器正改變漏洞發現速度。來源：[來源：securityweek.com](https://www.securityweek.com/drupal-flaw-found-by-anthropic-scanner-exploited-in-attacks/)（類型：媒體；查證：已抽原文）
- **韓國 KEPCO 約 150 萬人資料外洩**：客戶平台 KEPCO ON 涉 650,487 人，包括姓名、地址、身份證號、卡號與銀行帳戶、繳費紀錄；供應商平台涉 869,761 人，其中 426,827 人的姓名與公司地址、442,934 人的員工編號與電話。11 月 20 日確認外洩，個人資訊保護委員會已調查。為何重要：公營能源商成財務資料目標。來源：[來源：securityweek.com](https://www.securityweek.com/1-5-million-impacted-by-data-breach-at-south-korean-electric-company-kepco/)（類型：媒體；查證：已抽原文）
- **Turnitin 披露網絡攻擊**：11 月 23 日行政總裁公開信稱客戶端系統出現未經授權活動，已通報當局並聘外部專家；系統現全面運作，未交代有否資料外洩或影響人數。為何重要：學術平台牽連數千院校。來源：[來源：securityweek.com](https://www.securityweek.com/plagiarism-checker-turnitin-investigating-cyberattack/)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **OneDegree 約 11 萬人資料外洩**：11 月 16 日偵測可疑活動、20 日發通報；私隱公署 11 月 24 日稱 19 日接報，初步或影響約 110,000 人，涉姓名、身份證號碼及照片、出生日期、相片及財務資料。公司稱部分客戶身份證、少數銀行戶口號碼被盜，不涉信用卡，已報警、通報保監局及私隱公署，並限制部分網上服務。為何重要：身份證影像可支撐冒名詐騙。來源：[來源：hk01.com](https://hk01.com/article/60414576)（類型：媒體；查證：已抽原文）
- **HKCERT：Mozilla 產品多個漏洞**：11 月 25 日公告｜HKCERT 級別：中度風險｜受影響：Firefox 161 之前、Firefox ESR 153.8 及 115.46 之前、Thunderbird 153.8 及 161 之前｜已被利用：否｜修補：更新至上述版本。可致遠端執行程式碼、權限提升與資料外洩。為何重要：瀏覽器與郵件客戶端最常被針對。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/mozilla-products-multiple-vulnerabilities_20261125)（類型：官方；查證：已抽原文）
- **F5 BIG-IP 遠端執行程式碼，概念驗證碼已公開**：HKCERT 11 月 23 日公告、政府電腦保安事故協調中心 11 月 24 日警報｜HKCERT 級別：高度風險｜CVE-2026-126714｜CVSS 未標示｜受影響：17.1.0 至 17.1.3、17.5.0 至 17.5.1、21.1.0｜已被利用：未列 KEV，但 PoC 已公開｜修補：官方現只有緩解措施。已認證攻擊者可執行系統命令、建立或刪除檔案、停用服務。為何重要：對外負載平衡器屬高價值入口。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/f5-big-ip-remote-code-execution-vulnerability_20261123)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **香港網絡安全與未來應變研討會 2027**｜2027-01-07｜香港會議展覽中心 2 樓 S222–S230｜實體｜免費入場，供企業及機構參加。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
- **釣魚電郵及短訊演習 2026**｜2026-10-20 至 2026-12-07｜線上進行，全港機構｜免費，12 月 7 日前報名，名額先到先得。來源：[來源：cyberdefender.hk](https://cyberdefender.hk/ethical-phishing-email-sms-campaign_2026/)（類型：官方；查證：已抽原文）
- **AIPNS 2026 人工智能、隱私保護與網絡安全國際學術會議**｜2026-11-27 至 2026-11-29｜廣州（廣州大學）｜實體｜聽眾報名開放，論文由 IEEE 出版。來源：[來源：ais.cn](https://www.ais.cn/attendees/index/BAER3I)（類型：官方；查證：已抽原文）
- **NCA Annual Conference 2026**｜2026-12-02 至 2026-12-04｜東京（12 月 2 日 IIJ 飯田橋；12 月 3 至 4 日赤坂インターシティコンファレンス）｜實體，無網上直播｜免費，須事先登記。來源：[來源：annualconf.nca.gr.jp](https://annualconf.nca.gr.jp/)（類型：官方；查證：已抽原文）
- **Cyber Initiative Tokyo 2026**｜2026-12-02 至 2026-12-03｜東京 日経ホール｜12 月 2 日線上、12 月 3 日線上加會場（會場抽選）｜免費，事前登記。來源：[來源：global-nikkei.com](https://www.global-nikkei.com/cit/26/index.html)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **CrowdStrike 以 439 億美元全股票收購 Zscaler**：每 1 股 Zscaler 換 1.135 股 CrowdStrike，按上週五收市價折合每股 260.41 美元、溢價約 34%；兩公司董事會一致通過，預計 2028 財年下半年完成，合併後年度經常性收入料逾 100 億美元。為何重要：端點與零信任併成單一平台。來源：[來源：securityweek.com](https://www.securityweek.com/crowdstrike-to-acquire-zscaler-in-43-9-billion-deal/)（類型：媒體；查證：已抽原文）
- **歐盟委員會 AI 輔助攻擊確認資料外洩**：10 月 22 日偵測的入侵，調查後發現 EU Academy 用戶姓名與電郵外洩，平台暫停並通報歐洲資料保護監督局；Euronews 報道委員會懷疑與中國背景組織有關，官方稱待調查完成才作歸因。為何重要：AI 工具已進入國家級滲透流程。來源：[來源：securityweek.com](https://www.securityweek.com/european-commission-uncovers-data-breach-in-cyberattack-investigation/)（類型：媒體；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-11-26 05:30（HKT）</p>
</div>
