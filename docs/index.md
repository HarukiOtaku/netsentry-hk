---
title: "今日摘要"
date: 2026-12-11
---

# 每日科技與資安摘要 — 2026-12-11（星期五）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-11">/digests/2026-12-11</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：微軟破例發布 IIS 頻外緊急更新，同日 Fortinet 與 PAN-OS 亦被 CISA 列入被利用清單；樟宜機場 170 萬旅客預訂資料外洩，Nestlé 遭索 8,000 萬美元；本港單日再添三宗外洩通報。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 微軟破例發 IIS 緊急更新，已被利用
- FortiManager 與 PAN-OS 同日列入 KEV
- 樟宜機場 170 萬旅客預訂資料外洩
:::

::: section products 產品與發布會
## 產品與發布會

- **Gemini agent 全球開放**：12 月 10 日起 Gemini agent for business 向全球企業推出，新增個人與團隊兩種「minis」，接入 Gmail、Docs、Sheets，支援 Gemini 4 Neon 並動態路由 Argon／Hydrogen，配備管理控制台、微 VM 沙箱、Agent Gateway 與 Model Armor。為何重要：代理治理成為賣點。來源：[來源：blog.google](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/) 、[來源：12pb.com](https://12pb.com/news/ai-daily-2026-12-10)（類型：官方／媒體；查證：已抽原文；多來源）
- **Claude 推出 Explore 頁**：12 月 10 日 beta，Team 及 Enterprise 可把同事分享的 artifact 集中一頁，按「Make your own」複製成私有版本再改；另有公開頁，但不開放歐盟與英國。為何重要：代理成果開始可重用。來源：[來源：claude.com](https://claude.com/changelog/explore-is-now-in-beta)（類型：官方；查證：已抽原文）
- **Cloudflare 開源 security-audit-skill**：把審計流程由提示詞改為程式碼 harness，盲測 10 個自家已修復漏洞找到 7 個，每次全量審計成本約 15 至 100 美元，同一代碼兩次運行一致率約 90%。為何重要：AI 審計結果開始可重現。來源：[來源：12pb.com](https://12pb.com/news/ai-daily-2026-12-10)（類型：媒體；查證：已抽原文）
- **AWS Continuum 在港推廣**：以代理式 AI 做程式碼掃描及滲透測試，在隔離沙盒驗證漏洞是否可利用；本地由 Ingram Micro HK 支援概念驗證。為何重要：先驗證再排修補次序。來源：[來源：unwire.hk](https://unwire.hk/2026/12/10/aws-continuum-ai-cybersecurity-hong-kong/genai-and-cloud/)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Amazon Ergo**：開源權重、1.1T 總參數、55B 激活、1,048,568 token 上下文，Bedrock 每百萬 token 1／3 美元，HF 30 日 39.7k 下載、2.93k like，自訂授權。為何重要：萬億級模型價格壓至 1 美元級。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending) 、[來源：iadecider.com](https://iadecider.com/ai-news/2026/12)（類型：官方／媒體；查證：已抽原文；多來源）
- **Cohere Transcribe 2.0**：2B 開源權重語音辨識，支援 14 種語言，HF 15k 下載、742 like。為何重要：商用級 ASR 可本地自架。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **MiniCPM5-15B-A2.5B**：15B 稀疏 MoE、2.5B 激活，HF 33.7k 下載、1.2k like；官方稱在 CMO 2026 取得 123 分金牌。為何重要：端側推理再上台階。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending) 、[來源：12pb.com](https://12pb.com/news/ai-daily-2026-12-10)（類型：官方／媒體；查證：已抽原文；多來源）
- **nanolize（NVIDIA）**：HF trending 論文，由代理重寫倉庫成行為等價的緊湊版本，9 個倉庫平均減 45.3% token、14 個跨語言倉庫減 58.8%，全部通過凍結測試。為何重要：代理讀碼成本可直接下降。來源：[來源：huggingface.co](https://huggingface.co/papers/trending)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **langbot-app/LangBot**：生產級即時通訊機械人平台，支援 Discord、Slack、LINE、Telegram、微信、飛書、釘釘，內建 MCP 端點。為何值得留意：代理接入聊天平台的門檻再降。
- **mksglu/context-mode**：把工具輸出留在代理上下文外，本機 SQLite 全文索引，中位回覆細 99.4%，零遙測，支援 11 個代理。為何值得留意：上下文體積等於成本。
- **hindsightai/hindsight**：代理記憶系統。為何值得留意：記憶層正獨立成產品。
- **MiniMax-AI/minimax-code**：2,951 星、單日 +200；技術報告稱與 Claude Code 分數接近（57.59% 對 58.18%）而少用 57.1% token。為何值得留意：harness 效率成新戰場。
來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **微軟破例發 IIS 頻外更新**：12 月 10 日修 CVE-2026-105519，評為 Critical；未認證者可繞過應用存取限制，導致資料外洩、阻斷服務或遠端執行程式碼，前提是應用使用 ASP.NET Forms 認證及設定式存取限制。CISA 同日列入 KEV，聯邦期限 12 月 13 日；微軟提醒曾中招伺服器要輪換 machine key。CVE：CVE-2026-105519｜CVSS：8.1｜受影響版本：Windows 及 Windows Server（KB5143578 至 KB5143588 等）｜已被利用(KEV)？是｜修補版本：12 月 10 日頻外更新｜HKCERT 級別：未見公告。為何重要：補丁後仍可能被盜鑰匙留住。來源：[來源：microsoft.com](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519) 、[來源：tsnmedia.org](https://tsnmedia.org/microsoft-iis-cve-2026-105519/)（類型：官方／媒體；查證：已抽原文；多來源）
- **FortiManager／FortiAnalyzer 管理介面繞過**：Fortinet 12 月 9 日公告，管理介面存在未認證繞過，並在 FortiManager 見實際利用及入侵指標。CVE：CVE-2026-147577｜CVSS：9.6｜受影響版本：8.0.1–8.0.2、7.6.8（7.4、7.2 不受影響）｜已被利用(KEV)？是｜修補版本：8.0.3 或 7.6.9 以上｜HKCERT 級別：中度風險。為何重要：管理主機等於全網鑰匙。來源：[來源：fortiguard.fortinet.com](https://fortiguard.fortinet.com/psirt/FG-IR-26-290) 、[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin/fortinet-products-multiple-vulnerabilities_20261210)（類型：官方；查證：已抽原文；多來源）
- **PAN-OS SAML 被試探攻擊**：Palo Alto 12 月 9 日披露 CVE-2026-0342，未認證者可送特製 SAML 回應令 PA／VM 系列及 Panorama 重啟進入維護模式，或代防火牆向內網發請求；13 個修補版本預計 12 月 16 日。CVE：CVE-2026-0342｜CVSS：8.3（v4.0）｜受影響版本：12.2、12.1、11.2、11.1、10.2 舊分支，需啟用 SAML｜已被利用(KEV)？是（12 月 10 日列入）｜修補版本：12.2.4-h5、11.2.16-h4 等｜HKCERT 級別：未見公告。為何重要：防火牆自身可被拖停。來源：[來源：security.paloaltonetworks.com](https://security.paloaltonetworks.com/CVE-2026-0342) 、[來源：pk-sharma.com](https://www.pk-sharma.com/briefing/fortinet-f5-palo-alto-networks-report-attacks-cisa-lists-four-cves-3-or-14-day-deadlines)（類型：官方／媒體；查證：已抽原文；多來源）
- **樟宜機場約 170 萬旅客資料外洩**：樟宜機場集團證實一個雲端支援系統遭未授權存取，約 170 萬名旅客航班預訂資料被竊，包括護照資料，不含信用卡及銀行資料；核心系統及航班運作正常。為何重要：機場周邊系統同樣握有護照。來源：[來源：unwire.hk](https://unwire.hk/2026/12/10/singapore-changi-airport-cloud-booking-data-breach/tech-secure/)（類型：媒體；查證：已抽原文）
- **Nestlé 確認外洩並被索 8,000 萬美元**：12 月 10 日確認員工、消費者及夥伴資料遭未授權存取；Emperador 稱竊 51GB／36 萬檔案並索 8,000 萬美元（BTC／XMR），The Cabal 稱取得逾 98.7 萬筆 Entra ID 紀錄，樣本被指同源。為何重要：贖金紀錄或再創新高。來源：[來源：therecord.media](https://therecord.media/nestle-data-breach-two-groups-claim-hack)（類型：媒體；查證：已抽原文）
- **澳洲醫療勒索潮**：新組織 2027 Dataleaks 稱竊 18,395 名 Monash IVF 客戶及 2,076 名捐贈者資料，限周日早上前付款；另稱入侵至少 10 間澳洲醫療及安老機構，與 Silent Ransom Group 共用基建。為何重要：社工配合勒索更難防。來源：[來源：abc.net.au](https://www.abc.net.au/news/2026-12-10/monash-ivf-hacker-threatens-data-release/107484078)（類型：媒體；查證：已抽原文）
- **FBI 外洩人數上調至逾 10 萬**：美國眾議員 Raskin 12 月 10 日引述 FBI 向國會通報，指 ShinyHunters 竊取逾 10 萬人資料，包括白宮職員、法官及國會職員的安全審查材料，並指另有 NCIC 資料庫事故未正式披露。為何重要：安全審查材料是最佳勒索料。來源：[來源：investing.com](https://www.investing.com/news/world-news/shinyhunters-fbi-hack-hit-more-than-100000-people-including-judges-white-house-staff-lawmaker-says-5078605)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **盈立證券外洩約 3.16 萬人**：私隱專員公署 12 月 4 日接報，初步估計 31,598 人受影響，涉姓名、電話、電郵；成因是外部攻擊者利用排程任務管理系統漏洞，以腳本注入建立未授權排程任務。為何重要：自動化任務成新入口。來源：[來源：hk01.com](https://www.hk01.com/%E7%A4%BE%E6%9C%83%E6%96%B0%E8%81%9E/60420611/%E7%9B%88%E7%AB%8B%E8%AD%89%E5%88%B8%E6%87%89%E7%94%A8%E7%A8%8B%E5%BC%8F%E8%B3%87%E6%96%99%E5%A4%96%E6%B4%A9-%E6%88%96%E9%80%BE3-1%E8%90%AC%E4%BA%BA%E5%8F%97%E5%BD%B1%E9%9F%BF)（類型：媒體；查證：已抽原文）
- **賽馬會眾心行善平台停運**：營運方「社職」12 月 7 日偵測伺服器異常，姓名、出生年份、電話、電郵及居住地區或曾被未授權查閱，平台即時停運並通報公署；該平台涉約 3.8 萬名義工。為何重要：同一營運方八日內兩度出事。來源：[來源：hk01.com](https://www.hk01.com/%E7%A4%BE%E6%9C%83%E6%96%B0%E8%81%9E/60420551/) 、[來源：news.tvb.com](https://news.tvb.com/tc/1211205-%E7%9B%88%E7%AB%8B%E8%AD%89%E5%88%B8%E8%B3%87%E6%96%99%E5%A4%96%E6%B4%A9%E6%B6%89%E5%A7%93%E5%90%8D%E9%9B%BB%E8%A9%B1%E7%AD%89%E7%A7%81%E9%9A%B1%E7%BD%B2%E6%88%96%E6%B6%89%E5%8F%8A%E9%80%BE31%E8%90%AC%E4%BA%BA%E5%80%8B%E4%BA%BA%E8%B3%87%E6%96%99)（類型：媒體；查證：已抽原文；多來源）
- **中大圖書館伺服器被入侵**：11 月 24 日發現網頁伺服器被植入惡意程式碼，涉約 125,000 張用戶照片；公署 12 月 1 日接報，稱可能影響約 107,000 名圖書證申請人，暫無證據顯示個人資料外洩。為何重要：舊系統未修補即成跳板。來源：[來源：hk01.com](https://www.hk01.com/%E7%A4%BE%E6%9C%83%E6%96%B0%E8%81%9E/60420172/)（類型：媒體；查證：已抽原文）
- **HKCERT 單日六項公告**：12 月 10 日就 ChromeOS、思科 Secure Email Gateway（CVE-2026-131530）、Fortinet、GitLab、MongoDB、Mozilla 發出公告，全部評「中度風險」；思科漏洞可讓未認證者以 root 執行指令。為何重要：郵件閘道是最前線。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin)（類型：官方；查證：已抽原文）
- **免費 AI 保安掃描近 500 宗申請**：創新科技及工業局局長孫東 12 月 10 日表示，中小企免費 AI 保安掃描已收近 500 宗申請，並會提前推出「數碼轉型支援先導計劃 2.0」。為何重要：政策由事後補救轉向先掃描。來源：[來源：unwire.hk](https://unwire.hk/2026/12/10/hong-kong-ai-security-scan/tech-secure/)（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **2026 高科技製造智慧安防與營運韌性研討會**｜2026-12-18｜台灣新竹 豐邑喜來登 東館三樓宴會1廳｜實體｜報名中。來源：[來源：digitimes.com.tw](https://www.digitimes.com.tw/eventplus/index.asp)（類型：媒體；查證：已抽原文）
- **Cybersec Asia x Thailand International Cyber Week 2027**｜2027-01-20 至 01-21｜泰國曼谷 QSNCC｜實體｜官網登記。來源：[來源：cybersec-asia.net](https://cybersec-asia.net/register/)（類型：官方；查證：已抽原文）
- **Microsoft Frontier Tour（台北站）**｜2027-01-20｜台北 南港展覽館二館｜實體｜報名中。來源：[來源：digitimes.com.tw](https://www.digitimes.com.tw/eventplus/index.asp)（類型：媒體；查證：已抽原文）
- **AI 驅動系統競爭時代：嵌入式系統 × 無人載具**｜2027-01-14｜台北文創 6F AB廳｜實體｜報名中。來源：[來源：digitimes.com.tw](https://www.digitimes.com.tw/eventplus/index.asp)（類型：媒體；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **DeepSeek 傳考慮上海科創板上市**：路透 12 月 10 日引述消息，指其目標估值約 2,500 億美元，2027 年 2 月 6 日前提交文件、2027 年中上市，計劃未定案。為何重要：開源模型商財務走向影響授權。來源：[來源：iadecider.com](https://iadecider.com/ai-news/2026/12)（類型：媒體；查證：已抽原文）
- **OpenAI 公布單次查詢耗能**：以 2026 年 7 月真實請求估算，典型查詢用電 0.33 瓦時、數據中心用水中位 0.002 毫升；3 至 7 月平均每查詢用電降 27%、用水降 49%。為何重要：代理規模化後能源帳要算清。來源：[來源：12pb.com](https://12pb.com/news/ai-daily-2026-12-10)（類型：媒體；查證：已抽原文）
- **Exchange OWA 零日仍未修補**：微軟 12 月 8 日更新只修 13 個其他 Exchange SE 漏洞，CVE-2026-145693 公告仍列「無安全更新」，只靠 5 月同一項 CSP 緩解；Exchange 2016／2019 永久不受修補。為何重要：緩解不等於修好。來源：[來源：smtpedia.com](https://smtpedia.com/microsoft-exchange-zero-day-cve-2026-145693-owa-no-patch)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **HKCERT 微軟月更新評級上調**：昨日僅 Azure 一項「高度風險」，12 月 10 日更新後為「開發者工具」及 Azure 兩項高度風險、9 項中度、1 項低度，整體仍「高度風險」。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin/microsoft-monthly-security-update-december-2026)（類型：官方；查證：已抽原文）
- **本港外洩統計上調**：昨日報至少 36 宗，12 月 10 日更新為 45 宗、約 478.0 萬人次，12 月暫有 11 宗。來源：[來源：unwire.hk](https://unwire.hk/2026/11/26/hong-kong-data-breach-timeline-2026/tech-secure/)（類型：媒體；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-11 05:30（HKT）</p>
</div>
