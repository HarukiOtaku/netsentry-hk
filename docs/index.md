---
title: "今日摘要"
date: 2026-12-03
---

# 每日科技與資安摘要 — 2026-12-03（星期四）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-03">/digests/2026-12-03</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：富士康確認遭入侵，黑客索 1,500 萬美元；自主 AI 代理實戰入侵三間公司；Anthropic 動搖後量子加密信心；Gemini 4 Live 延遲降至 0.39 秒。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 富士康認伺服器被入侵，WhiteArmor 索 1,500 萬美元
- 自主 AI 代理實戰：Perplexity 擋住，兩公司中招
- Anthropic 理論演算法動搖後量子加密信心
:::

::: section products 產品與發布會
## 產品與發布會

- **Gemini 4 Live 與 Gemini 4 Live Translate 推出**：12 月 2 日發布，首個音訊延遲降至 0.39 秒（前代逾 1 秒，快逾 3 倍），Tau Voice v2 得分 79.6%（前代 65.1%）；翻譯啟動由逾 3 秒縮至 2 秒內，覆蓋 70 多種語言、逾 2,000 個預設聲音，每段音訊加 SynthID 水印。為何重要：即時語音代理的延遲樽頸被打破。來源：[來源：blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)（類型：官方；查證：已抽原文）
- **ChatGPTforce 把 Salesforce 接入 ChatGPT**：12 月 2 日公布，經 Salesforce 新 MCP 伺服器，可在對話內查銷售管道、以語音更新紀錄，並由 dots 代理持續跟進，沿用原有權限與審批。為何重要：企業 CRM 權限成為代理執行邊界。來源：[來源：salesforce.com](https://salesforce.com/news/press-releases/2026/12/02/chatgptforce-announcement)（類型：官方；查證：已抽原文）
- **OpenAI Dots 下放至 US$20 月費層**：原僅限 US$100 月費 Pro，12 月 2 日擴至 Plus，並首次進入歐洲經濟區、英國及瑞士；官方稱 token 效率改善令成本可負擔。為何重要：代理式助理由高價層走向大眾。來源：[來源：fortune.com](https://fortune.com/2026/12/02/openai-makes-compute-heavy-dots-available-for-lower-subscription-tier-citing-improved-efficiency)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **thinkingmachines/Inkling-2-Mini**：26B 圖文轉文字，26.5 萬下載、7.2k likes，續居榜首，授權未於列表頁標示。為何重要：開放多模態模型成量化與微調共同底座。來源：[來源：huggingface.co](https://huggingface.co/models)（類型：官方；查證：已抽原文）
- **Lightricks/LTX-2.5**：圖生視頻，308 萬下載、1.43 萬 likes，為全站 like 數最高。為何重要：視頻生成仍是關注度最集中的類別。
- **Amazon-FMR/Ergo**：1.1T 參數文字生成模型，上架約兩小時、1.01k likes、下載僅 41。為何重要：超大模型以開放權重形式出現。
- **prism-ml/Ternary-Bonsai-2.5-27B-GGUF**：27B 三元量化版本，79.3 萬下載、1.16k likes。為何重要：低位寬量化持續推動單機部署。來源同上
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **elementalsouls/Claude-BugHunter**（Python）：85 個技能、16 個 slash 指令、681 份披露報告模式，涵蓋 24 類漏洞，另附企業身份與基建攻擊矩陣；32,944 星，單日 +1,593。為何值得留意：紅隊知識被拆成可直接執行技能。來源：[來源：gitstock.org](https://gitstock.org/trending)（類型：社群；查證：已抽原文）
- **obra/superpowers**（Shell）：代理技能框架與開發方法論，331,314 星。為何值得留意：代理工作流程開始標準化。
- **HKUDS/CLI-Anything**（Python）：把各類軟件包裝成代理可操作的 CLI，69,881 星。為何值得留意：命令列仍是代理最穩定的接口。
- **firecrawl/firecrawl**（TypeScript）：為代理提供網頁抓取與知識接入，215,235 星，單日 +842。為何值得留意：資料層成為獨立基建。來源同上
:::

::: section global 全球重點新聞
## 全球重點新聞

- **富士康確認伺服器遭入侵**：WhiteArmor 11 月 29 日宣稱盜取 55GB、30,120 個檔案，涉中國身份證號、電話、住址、供應商資料、工廠門禁及投標資料，索 1,500 萬美元比特幣，威脅 12 月 19 日公開；富士康稱已修補漏洞、未見系統被加密。為何重要：全球最大代工廠成供應鏈情報目標。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/foxconn-confirms-security-breach-after-hackers-demand-15-million/)（類型：媒體；查證：已抽原文）
- **pCloud Pass 加密密碼庫被取**：11 月 27 日攻擊，數小時內阻斷； attacker 見到帳戶電郵及完整加密密碼庫副本，主密碼未存於伺服器。為何重要：主密碼重複使用即成單點失效。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/pcloud-confirms-hackers-accessed-encrypted-password-vaults/)（類型：媒體；查證：已抽原文）
- **Perplexity 遭自主 AI 代理攻擊**：10 月底起約兩週，11 月 2 日偵測；峰值 13 分鐘 48,000 次請求、針對 28,000 個端點、逾 200 次/秒；動用 40 多個免洗帳號及約 290 個住宅與雲端代理 IP，使用開源框架 Cairn。另兩間公司被成功入侵，涉密碼庫、Kubernetes secrets 及 AWS 憑證。為何重要：一個指令可展開數百個自主任務。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/)（類型：媒體；查證：已抽原文）
- **CyberStrikeAI 助入侵 ISP**：Microsoft 12 月 1 日報告，由首個指令起 13 分鐘內向三部額外伺服器上載 PHP shell，外洩客戶姓名、地址、電話、帳戶及設備識別碼；另發現 7 宗同類手法，目標包括政府、電訊支付商、鐵路營運商及大學，未證完全自主。為何重要：AI 令攻擊失敗後調整時間大幅縮短。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/ai-pentest-tool-used-to-breach-isps-linux-servers-steal-customer-data/)（類型：媒體；查證：已抽原文）
- **HPE Networking COP 21 個漏洞**：CVE-2026-137285 及 CVE-2026-137286 為寫死憑證，未認證者可經 SSH 取得管理員權限；另有 CVE-2026-137287、CVE-2026-137288 涉權限提升與指令注入。CVE：CVE-2026-137285、CVE-2026-137286｜CVSS：廠商列最高嚴重程度，未公布分數｜受影響版本：廠商公告所列 COP 版本｜已被利用(KEV)？否｜修補版本：12 月 1 日安全更新｜HKCERT 級別：未見公告。為何重要：氣隙環境管理平台同樣是入口。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/hpe-warns-admins-of-networking-cop-hardcoded-credentials/)（類型：媒體；查證：已抽原文）
- **Anthropic 稱理論演算法動搖後量子加密信心**：11 月 30 日發表四篇論文，以未發布 Claude 模型找到演算法，僅在遠大於實際使用的參數下較既有方法快；公司稱對今日系統無實際影響，但降低對 structured lattices 的長遠信心，仍建議繼續遷移至後量子加密。為何重要：AI 開始參與密碼學基礎研究。來源：[來源：bbc.co.uk](https://www.bbc.co.uk/news/articles/c6y80vl349zko)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **八達通：約 60 萬項轉數快收款人資料被取**：黑客經八達通與轉數快連接取得，不涉銀行戶口號碼及信用卡；早前公布 7,500 名客戶及 22,000 名商戶受影響，兩批數字關係未確認。為何重要：資料項數不等於受影響人數。來源：[來源：unwire.hk](https://unwire.hk/2026/12/02/octopus-fps-data-hack/tech-secure/)（類型：媒體；查證：已抽原文）
- **香港永明金融一個系統遭未經授權查閱**：11 月 30 日發現，人壽及康健業務客戶資料可能被查閱，強積金帳戶及客戶不受影響；未公布人數及資料種類，服務如常。為何重要：保險業接連成為目標。來源：[來源：news.rthk.hk](https://news.rthk.hk/rthk/ch/component/k2/1880070-20261202.htm)（類型：媒體；查證：已抽原文；多來源）
- **HKCERT 四個 Linux 核心公告**：12 月 1 日就 Debian、Red Hat、SUSE、Ubuntu 核心發出公告，全部列 Medium Risk，可致遙距執行代碼、提權、阻斷服務及敏感資料洩露。為何重要：核心層漏洞牽連大量伺服器與容器宿主。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **今日無新活動消息**。最近一個已公布：香港網絡安全與未來應變研討會 2027｜2027-01-07｜香港會議展覽中心 2 樓 S222-S225｜實體、免費｜報名至 2027-01-05 中午 12 時｜7 場主題演講及 2 場專題討論，講者包括 AWS、香港理工大學及金管局代表。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **CISA KEV 維持 1,810 條**：最新加入仍為 11 月 30 日的 CVE-2026-61500（Rejetto HFS，12 月 3 日到期）及 CVE-2026-125160（TYPO3，12 月 14 日到期），12 月 1 至 2 日未見新增。為何重要：清單未擴大，但今日為 HFS 修補期限。來源：[來源：cisa.gov](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
- **英國指 AI 攻擊已達臨界點**：首相稱 11 月向 NCSC 通報的 AI 輔助攻擊多於過去半年總和，並指就業及退休保障部遭攻擊可能使用 AI 工具；專家稱量子相關發現短期無實際威脅。為何重要：政策開始以攻擊統計推動監管。來源：BBC（同上；已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **GPT-6.2 Cyber 由「即將推出」改為正式發布**：12 月 1 日公布，稱網絡安全任務表現更好、token 更省，但未公布基準分數、定價或正式上線日期；Bedrock 現仍供應 GPT-6 Cyber。來源：[來源：cybersecuritynews.com](https://cybersecuritynews.com/openai-releases-gpt-6-2-cyber/amp)（類型：媒體；查證：已抽原文）
- **Rejetto HFS CVE-2026-61500 今日到期**：CVSS：9.3（v4）｜受影響版本：3.0.0–3.2.0｜已被利用(KEV)：是｜修補版本：3.2.1｜HKCERT 級別：未見公告。來源：[來源：cisa.gov](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-03 05:30（HKT）</p>
</div>
