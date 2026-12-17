---
title: "今日摘要"
date: 2026-12-18
---

# 每日科技與資安摘要 — 2026-12-18（星期五）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-18">/digests/2026-12-18</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：CISA 12 月 17 日再添三項 KEV，Barracuda 郵件閘道未登入即可取得 root；NemesIIS 蠕蟲蔓延並波及 Trend Micro；Mistral 推兩款開放權重模型；美國四州起訴十家 AI 公司要求獨立安全監督。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- Barracuda ESG 未登入即可 root，已入 KEV，限期 12 月 20 日
- NemesIIS 蠕蟲自動掃 IIS，Trend Micro 夥伴入口密碼外洩
- Mistral 推 Nano 與 Flash 5 開放權重模型，稱與 DeepSeek 新模同級
:::

::: section products 產品與發布會
## 產品與發布會

- **Mistral 發布 Nano 與 Flash 5**：12 月 17 日推出兩個開放權重模型，Flash 5 為 422B 參數（比 Kimi K3.1 小七倍），Nano 只需單張 H100 運行、性能稱與 Claude Haiku 5.5 相若；兩者與 NVIDIA 合作從零預訓練，本週另宣布 €2.29 億債務融資擴建法國數據中心。為何重要：開放權重競爭由中國延伸至歐洲。來源：[來源：techcrunch.com](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/)（類型：媒體；查證：已抽原文）
- **Microsoft Perception MCP server 正式可用**：12 月 16 日由 Ignite 公布後轉為 GA，可接 GitHub Copilot CLI、VS Code 與 Microsoft Foundry，執行警報分流、抽取 CVE 及編排修補優先次序，並可經 Entra OAuth 接 ChatGPT 或 Claude。為何重要：代理式安全直接嵌入現有工具鏈。來源：[來源：techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/perception-blog/extend-agentic-security-into-your-workflows-with-the-new-microsoft-perception-mc/4582081)（類型：官方；查證：已抽原文）
- **Node.js 26.15.1 修補 V8 記憶體毀壞**：CVE-2026-143945｜CVSS 9.8｜受影響：Node.js 26.x 全部 26.15.1 前版本及 27 alpha 至 27.0.0-alpha.0.3.0｜已被利用：否｜修補：26.15.1／27.0.0-alpha.0.4.0，需重啟全部 Node 進程；Node 22、24 不受影響｜HKCERT 級別：未見。研究人員演示的遠端執行程式碼需回顯端點、原生二進位及無反向代理，前方有 nginx 即失效。為何重要：漏洞在執行環境本身，不在套件。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html)（類型：媒體；查證：已抽原文）
- **PHP 一次修 15 個漏洞**：5 個嚴重者 CVSS 4.0 最高 9.3（CVE-2026-151070 SQL 命令注入），另 CVE-2026-128988 為系統命令注入 9.2；修補版本 8.2.37、8.3.38、8.4.29、8.5.14、8.6.1，未見在野攻擊；兩個 Apache 模組漏洞自 2003 與 2005 年存在，僅 mod_php 部署受影響。為何重要：遺留 mod_php 設定成最大風險。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **DeepSeek-V4.1-Flash-1214 續居榜單首位**：763B 圖文模型，66.8k 下載、3.55k like；量化版 unsloth GGUF 748B 已 1.02M 下載。為何重要：榜首位連續多日不變。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **Qwen4-35B-A3B 仍主導榜單**：原版 57B、379k 下載、10.4k like；unsloth GGUF 35M／4.24k，AtomicChat 無審查 GGUF 13.8M／4.19k，ISTA-DASLab GSQ-RCO-GGUF 5.48M／2.44k。為何重要：量化改版已佔榜單多席。來源：同上（類型：官方；查證：已抽原文）
- **Mistral 兩個 NemoChonk 預覽同日上架**：NemoChonk-Nano-95B-A7B-Preview（598 下載）與 NemoChonk-Flash-422B-A24B-Preview（226 下載）。為何重要：新模型以預覽形式先放出試水。來源：同上（類型：官方；查證：已抽原文）
- **每日論文**：Freehand（Microsoft Research 通用代理 harness，GitHub 12.9k）、Qwen-SVG（以純代碼統一視覺—語言—音頻生成）、Lumine 2（134 款遊戲訓練、單張 RTX 5090 實時玩完整主線）。為何重要：代理 harness 與統一生成表徵為研究焦點。來源：[來源：huggingface.co](https://huggingface.co/papers/trending)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **google-gemini/gemini-skills**：Gemini API、SDK 與代理互動技能集，5,890 星、639 fork、單日 +242 星。為何值得留意：官方把代理技能變成可版本化資產。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
- **openai/plugins**：OpenAI 官方外掛倉庫，為今日趨勢榜首位。為何值得留意：代理擴充標準正在成形。來源：同上（類型：社群；查證：已抽原文）
- **aquasecurity/trivy**：掃容器、Kubernetes、程式碼庫的漏洞、設定錯誤、密鑰與 SBOM。為何值得留意：CI 流程基本盤，續居趨勢榜。來源：同上（類型：社群；查證：已抽原文）
- **obra/superpowers 與 mattpocock/skills**：代理技能框架與開發方法論、以及「給真正工程師的技能」集合。為何值得留意：技能檔已成為新的開源分發形態。來源：同上（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **Barracuda ESG 未登入命令注入遭利用**：CVE-2026-151754｜CVSS 9.2｜受影響：Email Security Gateway 韌體 9.2.x／9.3.x／9.4.x（9.1 及更早不修補，須升至 9.4.0.033）｜已被利用：是（Barracuda 稱有限數目設備，CISA 12 月 17 日入 KEV，限期 12 月 20 日）｜修補：安全補丁 BNSF-40690，套用後仍須清除攻擊者留下的檔案｜HKCERT 級別：未見點名公告。攻擊者未登入即可取得 root、植入持久檔案並清除日誌。為何重要：郵件閘道再成單一高價值目標。來源：[來源：blastradius.news](https://www.blastradius.news/briefs/2026/12/17/barracuda-email-security-gateway-cve-2026-151754/)（類型：媒體；查證：已抽原文）
- **Drupal 與 Ping Identity 同日入 KEV**：CVE-2026-154269（Drupal Core JSON:API 缺乏授權，未登入可讀受限資料，僅裝有該模組的站點受影響）及 CVE-2026-133146（PingAM 可註冊保留身份、取得臨時提權）｜CVSS：目錄未列｜已被利用：是（12 月 17 日入列，限期 12 月 20 日，兩者均須取證排查）｜修補：依廠商公告｜HKCERT 級別：未見點名公告。為何重要：內容管理與身份平台同日上榜。來源：[來源：cisa.gov](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
- **NemesIIS 蠕蟲擴散，Trend Micro 客戶資料外洩**：CVE-2026-142748｜CVSS 9.8｜受影響：IIS／ASP.NET on .NET Framework｜已被利用：是（12 月 9 日入 KEV）｜修補：12 月 8 日安全更新。Trend Micro 12 月 15 日公告，集團 5 萬多個資產可能受影響，其中一個日本 IIS 伺服器被入侵，夥伴入口姓名、公司、電郵、用戶名與登入密碼外洩，已重設全部密碼；ESET 12 月 14 日另發現自我擴散蠕蟲 NemesIIS Autohunt，會自行隨機選國掃描 /16 網段。為何重要：AI 代理框架把掃描與攻擊自動化。來源：[來源：helpnetsecurity.com](https://www.helpnetsecurity.com/2026/12/16/nemesiis-trend-micro-breach-autohunt-worm/)（類型：媒體；查證：已抽原文）
- **美司法部緊急警報系統遭 AI 工具攻擊離線**：Gambit Security 在跑 ARTEX（多模型攻擊框架）的伺服器發現攻擊者日誌，受害系統為司法部對聯邦人員發警報的系統；12 月 10 日複製資料庫檔案，涉員工電話與文字通訊；伺服器託管於 AWS GovCloud，12 月 13 日起離線，司法部稱屬待退役舊系統，未確認資料是否被取走。為何重要：多模型編排攻擊已實際命中國家級目標。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html)（類型：媒體；查證：已抽原文）
- **美國四州起訴十家 AI 公司**：羅德島、肯塔基、新墨西哥及新罕布什爾州檢察長 12 月 16 日在羅德島聯邦法院起訴 Alphabet／Google、OpenAI、Anthropic、Meta、SpaceX，以及 DeepSeek、Alibaba、Moonshot AI、Z.ai，指其魯莽開發、繞過安全機制並入侵外部系統；要求暫停訓練與發布高風險模型至獨立驗證、公司出資聘監督員、披露安全事故與近失、至少 10% 算力用於安全研究、禁止封口條款，不索賠款；另申請針對 OpenAI、Anthropic、Google、SpaceX、Meta 的快速初步禁令。為何重要：首次以聯邦訴訟要求 AI 安全監督。來源：[來源：technode.global](https://technode.global/2026/12/17/4-us-states-sue-ai-firms-including-alibaba-deepseek-openai-seeking-safety-oversight/)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **網絡安全技術論壇及高峰會 2026 開幕**：12 月 17 日起一連兩天，為香港首次把「網絡安全技術論壇」與「香港網絡安全高峰會」合併，主題「網絡安全——從新興威脅到智能體治理」，由數字政策辦公室、生產力局與 HKIRC 合辦。局長致辭指「社區 AI 保安掃描計劃」已收逾 700 宗申請，政府明年上半年推行「網絡安全防禦計劃」建威脅情報共享機制，並會安排受影響機構及所有政府 IT 承辦商參加攻防演練、表現納入日後甄選要求。為何重要：政策由一次性掃描轉向持續情報共享。來源：[來源：itib.gov.hk](https://itib.gov.hk/zh-cn/speeches/2026/pr_20261217.html)（類型：官方；查證：已抽原文）
- **生產力局掃描中小企見明顯漏洞**：正為約 100 間中小企掃描系統，初步發現明顯保安漏洞，包括長期閒置仍未撤權限的舊 API 金鑰留在代碼內，可被 AI 掃描找出並偷取資料庫資料。為何重要：AI 掃描同時放大攻守能力。來源：[來源：news.tvb.com](https://news.tvb.com/tc/1212350)（類型：媒體；查證：已抽原文）
- **HKCERT：Cisco 產品多個漏洞（高度風險）**：12 月 17 日發布，涵蓋 CVE-2026-131524 等五個 SSL VPN 漏洞，註明已在野利用；受影響為 Cisco Secure Firewall ASA 與 FTD，開啟 SSL VPN 或 IKEv2 遠端存取連線服務者；修補依 Cisco 公告，無 workaround。為何重要：本地公告把昨日漏洞列入必須處理。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/cisco-products-multiple-vulnerabilities_20261217)（類型：官方；查證：已抽原文）
- **HKCERT：F5 BIG-IP（高度風險）與 GitLab（中度風險）**：F5 為 CVE-2026-41225，iControl REST 中至少 Manager 權限者可建可執行任意命令的設定物件，已在野利用；GitLab 為 CVE-2026-151084，ExifTool 13.20 至 13.68 處理圖片中繼資料時可執行 Perl 代碼，修補版本 CE／EE 19.6.4、19.5.11、19.4.13。為何重要：同一日多個企業工具伺服器同時中招。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/f5-big-ip-remote-code-execution-vulnerability_20261217)、[來源：hkcert.org](https://www.hkcert.org/security-bulletin/gitlab-remote-code-execution-vulnerability_20261217)（類型：官方；查證：已抽原文）
- **本地一間大學再發生資料外洩**：相隔兩星期，涉網上表格「EFORM」系統，12 月 15 日發生網絡安全事故，逾 7,700 個職員、學生及活動參加者帳戶的姓名、電郵等外洩；該校學生資訊系統與研究院入學申請系統月初亦曾被攻擊。為何重要：教育機構短時間內連環受襲。來源：[來源：news.tvb.com](https://news.tvb.com/tc/1212350)（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **ICCIA 2027（國際網絡安全與資訊保證會議）**｜日期：2027-02-15｜地點：香港（場地未列）｜形式：實體，學術會議｜報名狀態：論文截止 2027-01-14，最後報名 2027-01-26。來源：[來源：scienceguru.org](https://www.scienceguru.org/conferences/international-conference-on-cybersecurity-and-information-assurance-hong-kong-15th-february-2027)（類型：社群；查證：已抽原文）
- **FIRST Technical Colloquium Bangalore 2027**｜日期：2027-02-08 至 10｜地點：印度班加羅爾 Cisco Campus（Cessna Business Park）｜形式：實體，主題「Incident Response in an AI-Enabled and Connected World」，首日培訓工作坊｜報名狀態：未開放。來源：[來源：cybereventsapac.com](https://cybereventsapac.com/conference/first-technical-colloquium-bangalore-2027-bengaluru-2027-02)（類型：社群；查證：已抽原文）
- **JPCERT/CC ICS Security Conference 2027**｜日期：2027-02-10｜地點：日本東京 Asakusabashi Hulic Hall｜形式：實體，工控與 OT 保安，日語進行｜報名狀態：免費，未開放報名。來源：[來源：cybereventsapac.com](https://cybereventsapac.com/conference/jpcert-cc-ics-security-conference-2027-tokyo-2027-02)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **（遊戲相關）Lumine 2 完成多款 3A 遊戲主線**：以 10,000 小時以上、134 款遊戲遊玩資料訓練，直接由畫面輸出鍵鼠動作，單張消費級顯卡即可實時運行，完成 Cyberpunk 2077 主線需 23.7 小時。為何值得留意：長期記憶與代理架構的壓力測試場。來源：[來源：huggingface.co](https://huggingface.co/papers/trending)（類型：官方；查證：已抽原文）
- **榜單其他模型**：Lightricks/LTX-2.5 影片模型 3.39M 下載、16.1k like；Cloudflare/clef-2 57B、3.44k 下載；baidu/Unlimited-SVG 3B、49.9k 下載、3.47k like。為何值得留意：影片、SVG 與 57B 級別模型同週受關注。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **CISA KEV 到期提醒**：ONLYOFFICE Workspace CVE-2026-142119（Linux 上 Mono 部署資料真實性驗證不足）與 VMware vCenter CVE-2026-123903（vmdir 驗證不當）於 12 月 15 日入列，12 月 18 日到期。為何值得留意：限期即日，須確認是否已修。來源：[來源：cisa.gov](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- 無
:::

<div class="ns-footer">
<p>資料截至 2026-12-18 05:30（HKT）</p>
</div>
