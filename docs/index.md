---
title: "今日摘要"
date: 2026-12-10
---

# 每日科技與資安摘要 — 2026-12-10（星期四）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-10">/digests/2026-12-10</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：CISA 一日內新增六個被利用漏洞，NemesIIS、Cisco 與 F5 均可未認證遠端執行程式碼；Ivanti ITSM 的 CVSS 10 漏洞見試探；南韓 PAYCO 泄漏 606 萬筆；本港機場登機系統一度停擺。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- CISA 新增六個被利用漏洞，三個可遠端執行程式碼
- 南韓 NHN Cloud 被入侵，PAYCO 606 萬筆外洩
- 本港機場登機系統故障約兩小時，不涉黑客
:::

::: section products 產品與發布會
## 產品與發布會

- **Amazon Bedrock 換新主控台**：12 月 7 日推出，把模型目錄、Workbench 測試、API 接入與用量監控整合成單一流程，支援 Anthropic 與 OpenAI 兼容 API，所有商業區域可用。為何重要：代理選型與治理同一介面。來源：[來源：aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-new-console-runtime/)（類型：官方；查證：已抽原文）
- **Chrome 159 修 273 個漏洞**：其中六個評為嚴重，連同 Firefox 更新合共修補 387 個，Google 稱未見利用。為何重要：瀏覽器仍是最大攻擊面。來源：[來源：cybersixt.com](https://cybersixt.com/briefing/2026-12-09)（類型：媒體；查證：已抽原文；多來源）
- **vLLM 0.35.0 支援新模型與舊卡**：12 月 8 日發布，1,709 個 commit、571 位貢獻者、24 項安全修正；新增 Kimi K3.1 Pro（2.8T 總參數、104B 激活、100 萬上下文）於 Blackwell 與 MI355X，DeepSeek-V4.1 可在 A100／H100 執行。為何重要：舊卡也可跑前沿模型。來源：[來源：gate.com](https://gate.com/news/detail/vllm-0350-adds-kimi-k31-pro-deepseek-v41-support-26173885)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Qwen4-35B-A3B**：Apache-2.0，35B 總參數、3B 激活，另加 20B n-gram embedding 與 2B MTP，原生 1,048,576 token 上下文，混合線性與稀疏注意力；HF trending 首位，15.5 萬次下載、7.2k like。為何重要：3B 激活即可處理百萬上下文。來源：[來源：huggingface.co](https://huggingface.co/Qwen/Qwen4-35B-A3B)（類型：官方；查證：已抽原文）
- **PaddleOCR-VL-1.8**：保留 0.9B 辨識模型與兩階段設計，新佈局模型 PP-DocLayoutV4 改為預測四邊形框並估算頁面幾何，針對拍攝變形頁與長尾字元；HF 3.42 萬下載、633 like。為何重要：手機拍攝文件亦可準確抽字。來源：[來源：huggingface.co](https://huggingface.co/papers/trending)（類型：官方；查證：已抽原文）
- **（遊戲相關）Lumine 2**：首個完成多款 AAA 遊戲主線的開源代理，以 10,000 小時、134 款遊戲訓練；賽博朋克 2077 用 23.7 小時、蜘蛛俠 2 約 23 小時、原神蒙德線 14.3 小時，單張 RTX 5090 實時運行，權重、遊戲數據與訓練配方已開源。為何重要：多模態記憶成下一瓶頸。來源：[來源：huggingface.co](https://huggingface.co/papers/trending)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **BitterSecurity/Decepticon**（Python，9,150 星、單日 +713）：自主紅隊攻擊代理。為何值得留意：攻擊自動化門檻再降一級。
- **RinDig/icm-architect**（Python，9,946 星、單日 +1,704）：把任何流程或問題設計成代理用的工作區資料夾結構。為何值得留意：代理專案結構開始標準化。
- **magnitudedev/magnitude**（Rust，12,956 星、單日 +1,416）：把模型分散到 GPU、RAM 與 SSD 的開源推理引擎，支援 Apple Silicon、NVIDIA、AMD、Intel 及純 CPU。為何值得留意：消費級機亦可跑大模型。
- **andrewyng/openworker**（Python，22,135 星、單日 +241）：桌面工作應用加代理 harness SDK。為何值得留意：非工程背景亦可操作代理。
來源：[來源：note.com](https://note.com/fujimotec/n/nab3e980b021e)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **CISA 一日內新增六個被利用漏洞**：12 月 9 日把 Microsoft .NET Framework 的 NemesIIS（CVE-2026-142748）、Cisco Secure Email Gateway（CVE-2026-131530）、F5 BIG-IP APM（CVE-2026-145717）、F5 AI Guardrails（CVE-2026-144435）、WhatsApp（CVE-2026-23871）及 Linux 核心（CVE-2026-52910）列入 KEV，前三個與 Linux 核心的聯邦期限為 12 月 12 日。NemesIIS 經 IIS 的 ASP.NET 編譯流程未認證執行任意程式碼，Rapid7 見攻擊者以 whoami 偵察並偷 machineKey 作修補後持久化。CVE：CVE-2026-142748 等六個｜CVSS：9.8（.NET、BIG-IP APM）、6.5（F5 AI Guardrails）｜受影響版本：.NET Framework 3.5 及 4.6.2–4.8.1、BIG-IP APM 需啟用 APM 與 VDI 設定檔｜已被利用(KEV)？是｜修補版本：12 月 8 日更新、Anti-Spam 3.13.3-118、BIG-IP EHF 21.1.0.4.0.48.3｜HKCERT 級別：未見公告。為何重要：補丁不等於清場，金鑰要一併輪換。來源：[來源：zerohunt.ai](https://zerohunt.ai/blog/security-incidents-december-8-9-2026-tracker/) 、[來源：agi.security](https://agi.security/watch)（類型：媒體／社群；查證：已抽原文；多來源）
- **Ivanti ITSM 最高危漏洞見試探**：CVE-2026-126124 為不安全反序列化，未認證即可遠端執行程式碼，CVSS 10；Previdian 蜜罐在披露翌日見到以 PowerShell 執行 Windows 指令並外連測試，但未確定打的是哪一個 CVE。CVE：CVE-2026-126124｜CVSS：10｜受影響版本：ITSM 含本地部署｜已被利用(KEV)？否（未分類）｜修補版本：ITSM 2026.3.1.3 及 2025.3／2025.4／2026.1／2026.2 的 11 月更新｜HKCERT 級別：未見公告。為何重要：修補窗口只有數小時。來源：[來源：securityweek.com](https://www.securityweek.com/hackers-target-ivanti-itsm-a-day-after-max-severity-flaw-comes-to-light/)（類型：媒體；查證：已抽原文）
- **南韓 PAYCO 606 萬筆資料外洩**：NHN Payco 12 月 8 日確認，5.7 百萬個人會員加 36 萬商戶受影響；攻擊自 11 月 29 日 05:25 開始，經 NHN Cloud 光州数据中心以 NVIDIA GPU 驅動漏洞取得 hypervisor 權限，12 月 5 日下午外傳。姓名、地址、電話、戶口號碼以加密形式外洩，出生日期、性別、國籍及 CI 未加密，部分人更涉身分證號與證件影像；金融監督院實地檢查至 12 月 14 日。為何重要：雲端商被入侵即拖垮多個客戶。來源：[來源：businesskorea.co.kr](https://businesskorea.co.kr/news/articleView.html?idxno=283263)（類型：媒體；查證：已抽原文；多來源）
- **LLM 輔助攻擊連破三間企業 SSO**：CrowdStrike 12 月 7 日披露，10 月 4 至 9 日同一操作者以 LLM 代理三次入侵 Apereo CAS，五項國家安全事件。第二次入侵 10 分鐘內由 Oracle MFA 資料庫竊取約 9,000 個 TOTP 種子、Kerberos keytab、SAML 簽署金鑰與 OAuth／JWT 簽署材料，足以偽造憑證繞過 MFA；第三次在 74 分鐘內反向工程專有加密類別。建議升級至 CAS 7.3.8.3 並輪換全部被竊密鑰。為何重要：機械速度攻擊壓縮防守窗口。來源：[來源：crowdstrike.com](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)（類型：官方；查證：已抽原文）
- **LG Energy Solution 全線復產**：12 月 6 日凌晨偵測到疑為勒索軟件的攻擊，早上 7 時主動停掉六國 15 間廠房，至 12 月 9 日晚上 10 時全部復產，歷時 87 小時；南韓警方已由內查轉為正式調查，公司稱未發現技術或資料被竊。為何重要：單一企業停產可震動全球供應鏈。來源：[來源：en.yna.co.kr](https://en.yna.co.kr/view/AEN20261209004551320)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **機場登機系統一度停擺**：12 月 9 日約中午 12 時，自助登機與行李託運失效，多間航空公司改人手辦理，至下午 1 時 45 分陸續恢復，部分航班延誤；機管局與國泰均稱屬第三方系統技術問題，不涉黑客。日本多間航空公司同日亦因同一供應商設備故障，出現登機證掃描器失效。為何重要：單一供應商可同時拖垮多地機場。來源：[來源：orientaldaily.on.cc](https://orientaldaily.on.cc/content/)要聞港聞/odn-20261210-1210_00186_001/（類型：媒體；查證：已抽原文）
- **本港兩個月至少 36 宗外洩事故**：香港01 12 月 8 日綜合六個界別，政府及公營 7 間、金融保險 10 間、醫療 4 間、大專 2 間、航空旅遊 4 間、零售文娛 9 間；城市售票網初步涉約 130 萬用戶、建造業議會約 50 萬、崇光約 82 萬、卓健約 30 萬，港怡有消息指約 49 萬。私隱專員公署至 11 月 29 日接獲 339 宗通報，按年升逾五成。為何重要：外洩後隨之而來是精準第二波詐騙。來源：[來源：hk01.com](https://hk01.com/18)區新聞/60419374/（類型：媒體；查證：已抽原文）
- **HKCERT：微軟 12 月更新整體「高度風險」**：12 月 9 日公告，12 個產品類別中 Azure 單獨評為高度風險，因 CVE-2026-139934 正被廣泛利用，可讓未認證攻擊者提升權限；其餘 10 項中度、1 項低度。CVE：CVE-2026-139934｜CVSS：9.8｜受影響版本：Azure API Management Classic｜已被利用(KEV)？是｜修補版本：雲端已修，需自行輪換密鑰｜HKCERT 級別：高度風險。為何重要：同一月份更新風險並不均等。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin/microsoft-monthly-security-update-december-2026)（類型：官方；查證：已抽原文）
- **HKCERT：Android 多個漏洞（中度風險）**：12 月 8 日公告，影響 2026-12-05 前的保安更新級別，可致阻斷服務、權限提升及資料洩露，共列 18 個 CVE。CVE：CVE-2026-55260 等 18 個｜CVSS：未列｜受影響版本：Android 12 月 5 日前更新級別｜已被利用(KEV)？否｜修補版本：2026-12-01 保安公告｜HKCERT 級別：中度風險。為何重要：未更新手機等同未修。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin/android-multiple-vulnerabilities_20261208)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **網絡安全技術論壇及高峰會 2026**｜2026-12-17 至 12-18｜香港會議展覽中心（17 日一樓會議廳、18 日 S221）｜實體｜免費，網上報名｜首度合併兩大旗艦活動，主題「網絡安全—從新興威脅到智能體治理」，逾 20 場演講及 4 場討論。來源：[來源：csss.hk](https://www.csss.hk/)（類型：官方；查證：已抽原文）
- **香港網絡安全與未來應變研討會 2027**｜2027-01-07｜香港會議展覽中心 2 樓 S222-S225｜實體｜免費，報名至 2027-01-05 中午 12 時｜主題「AI 安全與韌性」，同場直播網安奪旗賽開幕禮並設供應商展位。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
- **今日無其他新增亞洲活動**：MTS-ISAC 亞太海事網絡韌性峰會（2027-01-13 至 14，新加坡）及 JSAC 2027（2027-01-21 至 22，東京）報名仍然開放，詳見 12 月 9 日摘要。
:::

::: section misc 其他要點
## 其他要點

- **glibc 藏 26 年漏洞**：CVE-2026-136270 讓本地使用者經 setuid 程式提權，各發行版已在上游 2.45 推出前提供 backport。為何重要：幾乎所有 Linux 發行版都受牽連。來源：[來源：cybersixt.com](https://cybersixt.com/briefing/2026-12-09)（類型：媒體；查證：已抽原文）
- **WordPress 外掛更新來源被投毒**：攻擊者污染外掛 feed，藉此建立隱藏管理員帳戶。為何重要：網站自動更新就是供應鏈入口。來源：[來源：cybersixt.com](https://cybersixt.com/briefing/2026-12-09)（類型：媒體；查證：已抽原文）
- **Kong 修 MCP 漏洞並退役開源 server**：未認證的 MCP 缺陷可經 AI 編程工具泄漏 API 閘道憑證，Kong 已修補並把該開源伺服器下架歸檔。為何重要：AI 工具鏈成憑證外流點。來源：[來源：cybersixt.com](https://cybersixt.com/briefing/2026-12-09)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **Exchange 零日補丁與評級出爐**：CVE-2026-145693 昨日仍屬「暫無永久修補、HKCERT 未見公告」；HKCERT 12 月 8 日發出公告並評為「中度風險」，確認正被廣泛利用，同時指向微軟修補程式。CVE：CVE-2026-145693｜CVSS：9.3｜受影響版本：Exchange Server SE 任何更新層級｜已被利用(KEV)？是｜修補版本：12 月 8 日累積更新｜HKCERT 級別：中度風險。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin/microsoft-exchange-server-spoofing-vulnerability_20261208)（類型：官方；查證：已抽原文）
- **澳洲郵政外洩人數上調**：昨日報約 500 萬，SecurityWeek 12 月 9 日報道修訂為 530 萬人。來源：[來源：cybersixt.com](https://cybersixt.com/briefing/2026-12-09)（類型：媒體；查證：已抽原文）
- **Azure APIM 獲本地風險評級**：CVE-2026-139934 昨日 HKCERT 未見公告，12 月 9 日隨微軟月更新一併列為「高度風險」，並要求輪換相關密鑰。
:::

<div class="ns-footer">
<p>資料截至 2026-12-10 05:30（HKT）</p>
</div>
