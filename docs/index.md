---
title: "今日摘要"
date: 2026-12-14
---

# 每日科技與資安摘要 — 2026-12-14（星期一）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-14">/digests/2026-12-14</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：NemesIIS 漏洞 12 月 12 日起被用於部署勒索軟件，Huntress 見至少 3,395 部伺服器受影響；私隱公署披露實惠平台事故可能涉 133.9 萬名會員；OpenAI 與 Anthropic 同期推出新旗艦模型。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- NemesIIS 轉向勒索攻擊，3,395 部 IIS 伺服器受影響
- 實惠第三方平台事故，133.9 萬會員資料或外洩
- Anthropic 推 Fable 5.2／Mythos 5.2，每百萬 token 8 美元
:::

::: section products 產品與發布會
## 產品與發布會

- **GPT-6.3 Astra 成新旗艦**：Terminal-Bench 4.1 得 67.3%、Vals Index v2.3 得 71.7%；API 每百萬 token 輸入 8 美元、輸出 40 美元，與 GPT-6.2 Astra 同價；ChatGPT Plus／Pro／Business 用量提升 3 倍，首次原生理解音訊與影片，同日在 ChatGPT、Codex 及 API（gpt-6.3-astra）推出。為何重要：旗艦模型價格戰延續。來源：[來源：openai.com](https://openai.com/index/introducing-gpt-6-3-astra/)（類型：官方；查證：已抽原文）
- **Claude Fable 5.2 與 Mythos 5.2 為同一底層模型**：輸出速度較 5.1 快最多 30%，每百萬 token 輸入 8 美元、輸出 40 美元，快速模式 16／80 美元；Mythos 5.2 在 CyScenarioBench 得 76.3%、CVE 重現 89.6%。Fable 開放所有用戶，Mythos 須經 Cyber 或生命科學驗證計劃申請。為何重要：安全等級變成產品分層。來源：[來源：anthropic.com](https://www.anthropic.com/claude-fable-and-mythos-5-2)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Qwen/Qwen4-35B-A3B**：圖文模型 57B，291k 下載、9.2k like；12 月 7 日更新多 token 預測模組提升生成速度，權重不變。為何重要：Qwen4 系仍主導趨勢榜。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **unsloth/Qwen4-35B-A3B-GGUF**：56B 量化版，28.5M 下載、3.71k like。為何重要：本地部署需求遠高於原模型。
- **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF**：20B 壓縮版，4.1M 下載、2.03k like。
- **CohereLabs/cohere-transcribe-2.0**：2B 語音辨識，26.4k 下載、940 like，2 日前更新。為何重要：轉錄模型競爭持續。（以上三條來源同上）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **BitterSecurity/Decepticon**：自主紅隊攻擊代理，一週 +3.6k、總 11.6k。為何值得留意：連續居首。
- **BaaRai/ARTEX**：自架、模型無關的自主滲透測試系統（AGPL-3.0），一週 +6.6k、總 40.1k。為何值得留意：已與真實入侵個案並提。
- **Exploit-Garbage/Plumb**：針對閉源自架軟件的多代理 0-day 研究系統，做實機 RCE 驗證，一週 +338（新倉）。為何值得留意：漏洞研究產業化。
- **ThreatDefence/agentic-attack-detections**：為 11 個代理攻擊框架提供 KQL／Sigma／YARA 規則與雲端誘餌，一週 +727、總 2k。為何值得留意：防守方改以框架為單位布防。
來源：[來源：upstar.dev](https://upstar.dev/t/security)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **NemesIIS 由探測轉為勒索**：CVE-2026-142748｜CVSS：已抽來源未列｜受影響：IIS 上以 classic ASP.NET／.NET Framework 運行的網站｜已被利用：是，12 月 12 日起見勒索軟件部署｜修補：12 月 8 日 .NET Framework 更新後重啟｜HKCERT 級別：12 月月度更新整體高度風險。Huntress 指截至 12 月 12 日 13:33（UTC）至少 3,395 部伺服器、約 3,066 個組織受影響，新增感染一度每小時 145 部，12 月 11 日下午回落至約 3 部；近三分之一受害伺服器見載荷、持久化或手動操作。為何重要：已中招機器才是當前風險。來源：[來源：huntress.com](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet) 、[來源：hkcert.org](https://www.hkcert.org/security-bulletin/microsoft-monthly-security-update-december-2026)（類型：官方／媒體；查證：已抽原文；多來源）
- **IIS 存取限制繞過漏洞**：CVE-2026-105519｜受影響：Windows 10、11 及 Windows Server 上的 IIS｜已被利用：是，HKCERT 指正被廣泛利用｜修補：微軟 12 月 10 日超月度更新｜HKCERT 級別：高度風險。未經認證者可繞過應用程式的部分存取限制，視設定可致敏感資料外洩、阻斷服務或遠端執行程式碼。為何重要：與 NemesIIS 相隔兩日，要一併補齊。來源：[來源：hkcert.org](https://hkcert.org/tc/security-bulletin/microsoft-information-services-iis-remote-code-execution-vulnerability_20261211)（類型：官方；查證：已抽原文）
- **Exchange OWA 零日只有臨時緩解**：CVE-2026-145693｜受影響：Exchange Server Subscription Edition 任何更新級別，Exchange Online 不受影響；Exchange 2016／2019 已停止支援，應視為永久有漏洞｜已被利用：是｜修補：暫無永久更新，靠 Exchange EM Service 自動套用或 EOMT 手動套用與 5 月 CVE-2026-42897 相同的緩解。特製郵件在 OWA 開啟後可執行任意 JavaScript，以該用戶身分讀發郵件；IE 或 Edge IE 模式不支援相關 CSP，仍然暴露。為何重要：自架郵件系統仍有大量存量。來源：[來源：techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588)（類型：官方；查證：已抽原文）
- **法國財政總局遭入侵**：經濟財政部 12 月 11 日公報指，12 月 9 至 10 日夜間有惡意行為者利用「一個近期 Microsoft 應用程式的嚴重漏洞」進入資訊系統，已預防性下線部分服務，未公布漏洞編號及有否資料外洩。為何重要：政府核心財務系統成目標。來源：[來源：presse.economie.gouv.fr](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/)（類型：官方；查證：已抽原文）
- **PostHog 經 MCP 伺服器被入侵**：12 月 6 至 8 日攻擊者串連 MCP 伺服器漏洞、已停用內部端點的 SQL 注入及驗證邏輯缺陷，取走 329 條第三方 AI 供應商金鑰，並查看 321 名客戶的姓名與電郵；金鑰多來自明文貼入提示、LLM 追蹤紀錄及 SQL 查詢。為何重要：AI 追蹤紀錄成憑證外洩新渠道。來源：[來源：posthog.com](https://posthog.com/blog/posthog-attack-dec-2026)（類型：官方；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **實惠第三方會員平台事故**：私隱公署 12 月 12 日回覆傳媒，指實惠集團有限公司 11 月 9 日發現會員帳戶資料未授權被更改、11 月 18 日通報，初步可能影響約 1,339,668 名會員，涉姓名、電郵地址及會員編號，其中 18 人電話及地址亦可能受影響；另有 Pricerite Home Limited 同日通報的購物紀錄事故，人數待定。實惠稱不涉銀行帳戶或信用卡資料，已停用 API 並關閉平台，公署已就兩宗事故展開調查。為何重要：第三方平台成共通弱點。來源：[來源：unwire.hk](https://unwire.hk/2026/12/12/pricerite-two-data-breach-reports-member-details/tech-secure)（類型：媒體；查證：已抽原文）
- **社區 AI 保安掃描接約 600 間企業申請**：創新科技及工業局局長孫東 12 月 13 日表示，18 項網絡安全措施過去一星期加快落實，掃描計劃截至 12 月 12 日接獲約 600 間企業申請；HKIRC 未來一兩星期推出預警計劃，偵測到黑客鎖定目標即通知企業；各政策局及部門將逐步建立「加密資產清單」，並研究分階段過渡至後量子密碼學。為何重要：由事後補救轉向預警與 PQC 準備。來源：[來源：news.rthk.hk](https://news.rthk.hk/rthk/ch/component/k2/1881318-20261213.htm)（類型：媒體；查證：已抽原文）
- **HKCERT 12 月 Microsoft 月度更新整體高度風險**：Developer Tools 及 Azure 兩項列高度風險，分別因 CVE-2026-142748 與 CVE-2026-139934 正被利用；Windows、Office、SQL Server、Dynamics 等列中度風險。為何重要：同月兩個已被利用漏洞集中開發與雲端層。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/microsoft-monthly-security-update-december-2026)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **香港網絡安全與未來應變研討會 2027**｜2027-01-07｜香港 灣仔 香港會議展覽中心 2 樓 S222-S225｜實體，免費，廣東話配英文術語｜報名至 2027-01-05 中午 12 時，網上表格報名。暫定議程包括 AWS 講 AI 加速威脅下的程式碼與執行環境安全、理大陳漢偉講代理式 AI 韌性、金管局代表主講，另有兩場專題討論（AI 驅動詐騙、公共服務韌性），同場直播香港網安奪旗賽 2026 開幕典禮。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
- **第五屆大灣區大數據與人工智能大會暨廣東省計算機學會 2026 年學術年會**｜2027-01-15 至 2027-01-17｜深圳 深圳大學粵海校區演會中心｜實體｜網上報名，註冊費會員 1000 元、非會員 1500 元；1 月 16 日主論壇及三場分論壇，1 月 17 日上午企業參觀；協議酒店每晚 430 元，1 月 10 日前訂房。議題含網絡安全、低空經濟。來源：[來源：scholat.com](https://www.scholat.com/orgPost.html?id=25181)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **安全類倉庫增星連續兩週放緩**：12 月 7 至 13 日，315 個上榜倉庫合共 +56,214 星，較上週少 16%。
- **量化與壓縮版主導下載**：Qwen4-35B-A3B 原模型 291k，unsloth GGUF 28.5M、ISTA 20B 版 4.1M。
- **兩個 IIS 未認證 RCE 相隔兩日修補**：12 月 8 日 .NET Framework 更新與 12 月 10 日 IIS 緊急更新，同類管理介面宜一併檢查。
:::

::: section followup 昨日跟進
## 昨日跟進

- 社區 AI 保安掃描計劃：截至 12 月 7 日約 350 宗申請 → 12 月 12 日約 600 間企業。
- HKCERT 12 月 10 日公告群全屬中度風險 → 12 月 11 日新增 IIS 遠端執行程式碼公告，級別為高度風險。
- 安全類倉庫增星：上週 -16% → 本週再 -16%（315 個、+56,214）。
:::

<div class="ns-footer">
<p>資料截至 2026-12-14 05:30（HKT）</p>
</div>
