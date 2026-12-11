---
title: "今日摘要"
date: 2026-12-12
---

# 每日科技與資安摘要 — 2026-12-12（星期六）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-12">/digests/2026-12-12</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：NemesIIS 漏洞爆大規模利用，Huntress 指逾 3,000 部伺服器中招，修補後仍可能被後門留住；OpenAI 發布 GPT-6.3 Astra；位元堂 42.7 萬會員資料外洩；HKCERT 同日兩項「高度風險」公告。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- NemesIIS 逾 3,000 伺服器中招，補丁後仍有後門
- OpenAI 發布 GPT-6.3 Astra，用量放寬 3 倍
- 位元堂 42.7 萬會員資料外洩，涉中介軟體漏洞
:::

::: section products 產品與發布會
## 產品與發布會

- **OpenAI 發布 GPT‑6.3 Astra**：12 月 11 日推出，ChatGPT Plus、Pro、Business 用量放寬 3 倍，API 標準與快速模式速度提升 25%，官方稱其為歷來最快前沿模型；持久模式在 24 小時上限下，於一批原本未解的數學研究難題取得 78.5%（原最高努力 67.3%），KernelGen 1P 得 76.5%（原 60.8%），並原生理解音訊與影片。為何重要：前沿模型能力再上台階。來源：[來源：openai.com](https://openai.com/index/introducing-gpt-6-3-astra/)（類型：官方；查證：已抽原文）
- **Claude Duet 走出研究預覽**：12 月 10 日起向 Pro、Max、Ultra 及 Team 開放，會主動查看已連接的電郵與日曆並自行接手任務，不再等待指令。為何重要：代理由被動回應轉為主動接手。來源：[來源：claude.com](https://claude.com/changelog)（類型：官方；查證：已抽原文）
- **Claude Dispatch 退役**：12 月 11 日起 Claude Cowork 的 Dispatch 停止服務，桌面應用內的 Dispatch 資料只可在限期內保存。為何重要：功能整合期，資料要及早備份。來源：[來源：claude.com](https://claude.com/changelog)（類型：官方；查證：已抽原文）
- **Claude 狀態頁改計法**：12 月 11 日起改以成功請求比例計算可用率，按各 API 模型級別、claude.ai 與 Claude Code 分開報告，畫面顯示 11 月 11 日至 12 月 11 日 Opus 級 99.97%、Fable 級 99.8%。為何重要：可用率數字更貼近實際體驗。來源：[來源：claude.com](https://claude.com/changelog)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Qwen/Qwen4-35B-A3B**：57B 圖文模型，245k 下載、8.42k like，Hugging Face trending 第一。為何重要：開源多模態熱度集中單一世代。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **unsloth/Qwen4-35B-A3B-GGUF**：56B 量化版，24.1M 下載、3.37k like。為何重要：本地推理需求主導下載榜。來源：同上（類型：官方；查證：已抽原文）
- **Lightricks/LTX-2.5**：圖生視頻模型，15.2k like、3.15M 下載，like 數全榜最高。為何重要：影片生成開源權重仍以口碑取勝。來源：同上（類型：官方；查證：已抽原文）
- **baidu/Unlimited-SVG**：3B 圖文模型，36.8k 下載、3.14k like。為何重要：內地廠商在向量圖生成冒起。來源：同上（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **awarexone/AXguard**：掃描並修補「vibe-coded」專案的漏洞，上線前先驗，一週 +931 星、總 989。為何值得留意：先掃後上線成默認流程。來源：[來源：upstar.dev](https://upstar.dev/t/security?p=emerging)（類型：社群；查證：已抽原文）
- **PrismorSec/prismor**：自架代理執行時控制平面，可觀察、人工批准或封鎖工具呼叫，針對機密外洩、提示注入與供應鏈，一週 +331 星、總 1.2k。為何值得留意：護欄由提示搬到執行層。來源：同上（類型：社群；查證：已抽原文）
- **BitterSecurity/Decepticon**：紅隊自主攻擊代理，本週 +3,650 星，為該榜單最高。為何值得留意：攻擊自動化速度已超越防守。來源：同上（類型：社群；查證：已抽原文）
- **obielin/skillshield**：安裝前掃描代理 skill 的提示注入與外洩模式，一週 +80 星、總 373。為何值得留意：skill 供應鏈成新攻擊面。來源：同上（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **NemesIIS 遭數十個團夥大規模利用**：12 月 8 日月度更新修補後數小時即被利用，攻擊者以 AI 代理框架自動化攻擊鏈；Huntress 12 月 10 日指逾 3,000 部伺服器、2,724 個客戶機構受影響，Previdian 錄得來自 1,037 個 IP、53 個國家的 20,193 次嘗試。攻擊者偷 machineKey 植後門、以 EtherHiding 手法經以太坊智能合約取 C2、裝 Cobalt Strike 與挖礦程式，並部署包括 Mallox 在內的勒索家族。CVE：CVE-2026-142748｜CVSS：9.8｜受影響版本：.NET Framework 3.5、4.6.2、4.7、4.7.1、4.7.2、4.8、4.8.1｜已被利用(KEV)？是（12 月 9 日，12 月 12 日到期）｜修補版本：12 月 8 日月度更新，修補後須輪換 machine key｜HKCERT 級別：未見針對本 CVE 公告。為何重要：補丁不等於已清除入侵。來源：[來源：arstechnica.com](https://arstechnica.com/security/2026/12/critical-windows-vulnerability-is-under-mass-exploitation-by-dozens-of-adversaries) 、[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching)（類型：媒體／官方；查證：已抽原文；多來源）
- **JetBrains TeamCity 授權繞過**：未認證者可冒充並接管已授權 build agent，藉此截取建置、讀取建置 secrets、篡改結果與產物。CVE：CVE-2026-136858｜CVSS：9.1｜受影響版本：2026.3、2026.2.3、2026.1.7 之前｜已被利用(KEV)？是（12 月 10 日，12 月 13 日到期）｜修補版本：上述版本或以上｜HKCERT 級別：未見公告。為何重要：CI 主機是憑證金庫。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
- **F5 BIG-IP APM 與 AI 產品同告被利用**：BIG-IP APM 的 CVE-2026-145717 可令 TMM 執行攻擊者代碼，前提為已配置 VDI profile；另一項 CVE-2026-144435 影響 AI Guardrails 與 AI Red Team 網頁介面，可向內網服務發請求。CVE：CVE-2026-145717／CVE-2026-144435｜CVSS：9.8（v4 為 9.3）／6.5（v4 為 8.5）｜受影響版本：BIG-IP 21.1.0、17.5.0–17.5.1、17.1.0–17.1.3；AI Guardrails 10.102.0–10.160.5｜已被利用(KEV)？是（12 月 9 日，期限 12 月 12 日／12 月 23 日）｜修補版本：21.1.0.4.0.48.3、17.5.1.11.0.177.12 等 hotfix；AI Guardrails 10.160.5.1｜HKCERT 級別：未見公告。為何重要：VDI 閘道是外部入口。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html)（類型：媒體；查證：已抽原文）
- **思科郵件閘道 root 執行漏洞**：Anti-Spam 引擎解析電郵標頭保護不足，crafted 郵件即可注入代碼並以 root 執行指令，屬未認證遠端攻擊。CVE：CVE-2026-131530｜CVSS：6.5｜受影響版本：Cisco Secure Email Gateway 實體與虛擬裝置（Cisco AsyncOS）｜已被利用(KEV)？是（12 月 9 日，12 月 12 日到期）｜修補版本：Cisco 12 月公告所列 AsyncOS 版本｜HKCERT 級別：高度風險（12 月 11 日更新評級）。為何重要：郵件閘道是最前線入口。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin/cisco-secure-email-gateway-remote-code-execution-vulnerability_20261210) 、[來源：thehackernews.com](https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html)（類型：官方／媒體；查證：已抽原文；多來源）
:::

::: section hk 香港本地
## 香港本地

- **位元堂會員資料外洩涉 42.7 萬人**：私隱專員公署 12 月 11 日接報，初步顯示可能影響 427,019 人，涉姓名、出生日期、地址、電郵、電話及年齡組別；機構 12 月 7 日發現可疑 SQL 異常讀取會員資料，公署指可能涉中介軟體漏洞，已展開調查。集團稱不涉病人醫療紀錄、信用卡或付款資料，已報警並將聘外部專家。為何重要：中介軟體成資料庫側門。來源：[來源：news.rthk.hk](https://news.rthk.hk/rthk/ch/component/k2/1881224-20261211.htm)（類型：媒體；查證：已抽原文）
- **HKCERT 就 IIS 發高度風險公告**：CVE-2026-105519 正被廣泛利用，未認證者可繞過應用部分存取限制，視設定可致資料外洩、阻斷服務或遠端執行代碼，影響 Windows 10、11 及 Windows Server。為何重要：網頁伺服器暴露面最大。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin/microsoft-internet-information-services-iis-remote-code-execution-vulnerability_20261211)（類型：官方；查證：已讀原文）
- **HKCERT 就 Palo Alto 發高度風險公告**：指 CVE-2026-0342 正被利用，已啟用 SAML 設定檔的 PAN-OS 防火牆及 Panorama，可被未認證者以 crafted SAML 回應觸發阻斷服務，或代防火牆向內網發請求，同批公告另涉 CVE-2026-0343。為何重要：防火牆自身可被拖停。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/palo-alto-products-multiple-vulnerabilities_20261211)（類型：官方；查證：已抽原文）
- **五間院校通報 Turnitin 平台外洩**：自 11 月 30 日起 THEi、科大、城大、浸大及教大先後通報，抄襲檢測平台懷疑被非法入侵，初步合共約 1.6 萬名用戶受影響，主要涉姓名及電郵；城大 12,602 人（11,640 名 Turnitin、962 名 iThenticate）、THEi 3,267 人。為何重要：共用 SaaS 令多校同時中招。來源：[來源：orientaldaily.on.cc](https://orientaldaily.on.cc/content/%E8%A6%81%E8%81%9E%E6%B8%AF%E8%81%9E/odn-20261211-1211_00176_261/)（類型：媒體；查證：已讀原文）
:::

::: section events 活動與展會
## 活動與展會

- **網絡安全技術論壇及高峰會 2026**｜2026-12-17 至 2026-12-18｜香港 香港會議展覽中心 會議廳（17 日）、S221（18 日）｜實體｜免費，需網上登記｜數字辦、生產力局與 HKIRC 首度合併兩大旗艦活動，主題為「從新興威脅到智能體治理」。來源：[來源：csss.hk](https://www.csss.hk/zh/cybersecurity-symposium-summit-2026-hk/)（類型：官方；查證：已抽原文）
- **香港網絡安全與未來應變研討會 2027**｜2027-01-07｜香港 香港會議展覽中心 2 樓 S222-S225｜實體｜免費，報名至 2027-01-05 中午 12 時｜設 CSPCP 展位及 HKCERT CTF 決賽。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
- **香港網安奪旗賽 2026**｜決賽 2027-01-07（賽期 2026-08-27 至 2027-01-08）｜香港 香港會議展覽中心（與研討會同場）｜實體｜報名已截止，初賽已完成。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hkcert-capture-the-flag-challenge-2026)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **量化版下載量遠超原模型**：unsloth 的 Qwen4-35B-A3B-GGUF 錄得 24.1M 下載，原模型為 245k，相差約 98 倍。為何重要：本地可運行版本才是實際需求所在。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **安全類倉庫一週增星放緩**：12 月 5 至 11 日，320 個上榜安全倉庫合共增加 58,489 星，較上週少 15%，按加速度計以 AXguard、Decepticon、quantum-safe 居前。為何重要：熱度回落但代理安全仍最吸睛。來源：[來源：upstar.dev](https://upstar.dev/t/security?p=emerging)（類型：社群；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **HKCERT 評級上調**：昨日已報的 PAN-OS SAML 漏洞，12 月 11 日獲 HKCERT 正式列為「高度風險」；同一輪更新中，思科 Secure Email Gateway 由「中度風險」上調為「高度風險」。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin)（類型：官方；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-12 05:30（HKT）</p>
</div>
