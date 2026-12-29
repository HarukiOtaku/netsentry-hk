---
title: "今日摘要"
date: 2026-12-30
---

# 每日科技與資安摘要 — 2026-12-30（星期三）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-30">/digests/2026-12-30</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：PaperCut 修補七個漏洞，確認曾遭針對攻擊；Citrix 客戶憑證外洩、新加坡愛滋病組織收勒索；明德醫院病人資料遭存取、都大資料疑遭兜售；理大建成 150 公里量子加密網。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- PaperCut 26.0.8／25.0.15 推出，修 7 個 CVE（兩個 9.2 分）
- Citrix 雲端管理服務遭入侵，客戶憑證與金鑰外洩
- 明德醫院病人身份證號碼遭存取，衞生署限 4 週交報告
:::

::: section products 產品與發布會
## 產品與發布會

- **PaperCut NG/MF 26.0.8 與 25.0.15 推出，修補 7 個漏洞**：公告於 12 月 29 日 10:00 AEDT（香港 07:00）發布；CVE-2026-160619（Java 反序列化遠端執行程式碼）與 CVE-2026-160620（Unicode 正規化提權）同為 CVSS 4.0 9.2 分，其餘為 7.5、7.1、7.1、6.3、5.9 分。官方稱攻擊者串連最多 4 個漏洞取得遠端執行程式碼，並確認有「少量」針對可從互聯網存取伺服器的攻擊；部分漏洞由 Anthropic Threats team 協助（並由 Claude 協助）發現。CVE-ID：CVE-2026-160619、CVE-2026-160620｜CVSS：9.2（CVSS 4.0）｜受影響版本：26.x 至 26.0.7、25.x 至 25.0.14，24.x 或更早無修補｜已被利用(KEV)：官方確認曾被利用，未見列入 CISA KEV｜修補版本：26.0.8／25.0.15｜HKCERT 級別：未見公告。為何重要：公開伺服器應即離線並升級。來源：[來源：papercut.com](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/)（類型：官方；查證：已抽原文）

- **微軟 SMB 簽署漏洞 CVE-2026-126983 據報野外利用中、PoC 已公開**：政府電腦保安事故協調中心 12 月 28 日發出高度威脅警報（A26-12-57），指遠端執行程式碼漏洞 CVE-2026-126983 正被野外利用且已有概念驗證程式；CVE-ID：CVE-2026-126983｜CVSS：公告未列｜受影響版本：Windows 11 23H2、24H2、25H2、26H1、26H2；Windows Server 2022、2025｜已被利用(KEV)：警報稱野外利用中｜修補版本：未發布，按微軟 ADV260003 的 Windows Update／Microsoft Update Catalog 緩解措施處理｜HKCERT 級別：不適用（GovCERT 列高度威脅）。為何重要：未修補加假日窗，修補前風險高。來源：[來源：govcert.gov.hk](https://govcert.gov.hk/en/alerts_detail.php?id=2278)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **zai-org/GLM-5.4**：754B 文字生成模型，官方稱首個建於 Loop Transformer 架構的旗艦，智能水平可與 2T–3T 參數模型比較，月下載 19,682、1.3k 讚，頁面未列授權。為何重要：中國開源旗艦再換新架構。來源：[來源：huggingface.co](https://huggingface.co/zai-org/GLM-5.4)（類型：官方；查證：已抽原文）

- **Qwen/Qwen4-35B-A3B**：35B 總參數、激活 3B，另有 20B n-gram embedding 與 2B MTP，原生上下文 1,048,576 token，月下載 600,651、12.3k 讚，頁面未列授權。為何重要：稀疏 MoE 長上下文續成主流。來源：[來源：huggingface.co](https://huggingface.co/Qwen/Qwen4-35B-A3B)（類型：官方；查證：已抽原文）

- **deepseek-ai/DeepSeek-V4.1-Flash-1214**：763B，月下載 256k、5.54k 讚；清單未列授權。為何重要：DeepSeek Flash 系列正式在 Hugging Face 上榜。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）

- **nvidia/Nemotron-Labs-Cascade-3-30B-A3B**：32B，月下載 25.6k、1.32k 讚；清單未列授權。為何重要：企業級 MoE 小激活模型受注視。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **thisnick/agent-wechat**：開源微信客戶端替代品，支援桌面、CLI、API 與 AI agent（OpenClaw），Rust 撰寫，5,065 星、單日新增 1,875 星。為何值得留意：第三方通訊客戶端接上 AI agent，帳號與私隱風險需自負。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）

- **Panniantong/Agent-Reach**：一個 CLI 讓 AI agent 讀取與搜尋 Twitter、Reddit、YouTube、GitHub、Bilibili、小紅書，零 API 費用，130,120 星、單日 1,682 星。為何值得留意：繞開平台 API 收費的抓取方式，涉合規與被濫用風險。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）

- **Thysrael/Horizon**：個人 AI 新聞雷達，以 AI 過濾雜訊，23,670 星、單日 1,223 星。為何值得留意：資訊監察自動化可自架。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）

- **（遊戲相關）0x0funky/agent-sprite-forge**：agent skills 把請求直接生成 2D 遊戲美術（角色、動作、地圖）甚至可在瀏覽器玩的遊戲，12,845 星、單日 2,028 星。為何值得留意：AI 代理直接產出可玩內容，壓低遊戲製作門檻。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **Citrix 確認 Endpoint Management 雲端服務遭入侵，客戶憑證與金鑰被複製**：12 月 24 日攻擊者藉 CVE-2026-90436（服務所用第三方元件 Apache Axis 1.4，2006 年起停止維護）取得一台伺服器，再觸及服務憑證、客戶資料庫與備份；公司要求受影響客戶視所有儲存的憑證、金鑰與憑證書（包括加密值）已外洩，更換 Apple 裝置管理相關 token、APNs 憑證並重設目錄密碼。CVE-ID：CVE-2026-90436｜CVSS：未列｜受影響：Endpoint Management 雲端服務部分客戶｜已被利用(KEV)：已列入（11 月）｜修補：移除有問題元件、重建服務、XenMobile Server 另以 CTX697472 修補｜HKCERT 級別：未見公告。為何重要：裝置管理平台持有的金鑰可控制大批手機與電腦。來源：[來源：cyberscoop.com](https://cyberscoop.com/citrix-endpoint-management-cloud-breach-cve-2026-90436-apache-axis)（類型：媒體；查證：已抽原文）

- **新加坡 Action for AIDS 遭勒索，涉匿名檢測登記系統**：組織 12 月 29 日聲明，12 月 28 日下午收到匿名電郵，聲稱已從其匿名檢測服務與流動檢測登記系統取走資料，並威脅不付款就公開；已通知 IT 供應商、新加坡警察部隊、傳染病管理局與衛生部，並會同步通知可能受影響客戶，強調正核實勒索方說法真偽。為何重要：愛滋病檢測資料屬高度敏感個人私隱。來源：[來源：channelnewsasia.com](https://www.channelnewsasia.com/singapore/action-aids-singapore-receives-ransom-demand-over-alleged-data-breach-6741216)（類型：媒體；查證：已抽原文）

- **中國公安部稱黑客藉 AI 攻擊銀企直聯端口，企業帳戶資金被盜**：公安部刑偵局 12 月 29 日指，近日有黑客以 AI 工具批量掃描企業系統漏洞、取得控制權限並偽造付款指令，多家支付機構的銀企直聯業務端口遭入侵；作案時間多選夜間、週末及假日。當局呼籲企業及時修補漏洞、開通網銀人工覆核、設轉帳白名單與限額，並在非業務時段關閉付款功能。為何重要：AI 自動化把企業網銀變成高價值目標。來源：[來源：metroradio.com.hk](https://www.metroradio.com.hk/News/details.aspx?CategoryName=&NewsId=20261229173856)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **明德醫院病人姓名、身份證號碼及電話遭未經授權存取**：院方發現網站內部分病人資料在 12 月 27 日遭未經授權存取，12 月 28 日下午向衞生署通報並已通知執法及監管機構與受影響病人；衞生署 12 月 29 日稱已展開調查，要求院方 4 星期內提交詳細報告，並審視有否違反《私營醫療機構條例》或實務守則。院方未公布受影響人數。為何重要：身份證號碼加電話足以支撐假冒醫院來電的騙局。來源：[來源：unwire.hk](https://unwire.hk/2026/12/29/matilda-hospital-patient-data-unauthorised-access/tech-secure)（類型：媒體；查證：已抽原文）

- **都大資料疑遭地下論壇兜售，賣家稱涉 65.6 萬人**：資安情報帳戶 12 月 28 日凌晨披露有人在地下論壇放售聲稱屬都大約 65.6 萬人的資料，附 1,000 筆樣本，聲稱包括銀行戶口資料與登入密碼，相關說法未經核實；私隱專員公署公布的潛在受影響人數為 670,852 人，校方 12 月初確認逾 5,000 人受影響，11 月 4 日發現入侵、11 月 9 日通報。為何重要：出售資料若真確，等於為釣魚提供現成清單。來源：[來源：unwire.hk](https://unwire.hk/2026/12/29/hkmu-data-breach-dark-web-sale/tech-secure)（類型：媒體；查證：已抽原文）

- **理大聯同中移動香港、香港寬頻建成 150 公里量子晶片加密網**：6.7 GHz 晶片網絡設 5 個接入端口，連接紅磡校園、將軍澳兩個數據中心與屯門數據中心，同一光纖並行使用量子密鑰分發（QKD）、後量子密碼學（PQC）與傳統 RSA；理大稱是全球首條在真實網絡環境實測達 150 公里、可抵禦 AI 威脅的晶片級 QKD 網絡，現處實地部署及測試階段。為何重要：香港關鍵基建的後量子過渡由實驗走向實測。來源：[來源：unwire.hk](https://unwire.hk/2026/12/29/polyu-hong-kong-150-km-quantum-network/tech-secure)（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **SCIS2027（密碼學與資訊安全研討會）**：日期：2027-01-26｜地點：日本廣島（IEICE ISEC 主辦）｜形式：實體學術會議｜報名狀態：付費，網頁未列截止日期。為何重要：日本密碼學界年度會議。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/whats-on/2027-01)（類型：社群；查證：已抽原文）

- **Maritime Cyber Resilience Summit APAC 2027**：日期：2027-01-13 至 14｜地點：新加坡 PARKROYAL on Beach Road｜形式：實體，設港口勒索情境演練 Operation TIDEBREAK｜報名狀態：付費，會員 US$600、非會員 US$750，1 月 11 日 17:00（UTC+8）截止。為何重要：區內罕有的船東與碼頭同場演練。來源：[來源：mtsisac.org](https://www.mtsisac.org/event-details/maritime-cyber-resilience-summit-in-the-asia-pacific-region-january-13-14-presented-by-the-mts-isac-1)（類型：官方；查證：已抽原文）

- **Cybersec Asia 2027**：日期：2027-01-20｜地點：泰國曼谷（Cybersec Asia 主辦）｜形式：實體展會｜報名狀態：網頁未列費用與截止日期。為何重要：東南亞區內主要網絡安全商業展。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/whats-on/2027-01)（類型：社群；查證：已抽原文）

- **CISO Malaysia 2027**：日期：2027-01-28｜地點：馬來西亞吉隆坡（Corinium Intelligence 主辦）｜形式：實體會議｜報名狀態：網頁未列費用與截止日期。為何重要：面向 CISO 的區域決策者聚會。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/whats-on/2027-01)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **PaperCut 升級前後兩項操作限制**：官方提醒分機上的 Release Station 在升級後會停止連線，除非已完成 12 月 10 日公告的加固步驟（已在 26.0.7／25.0.14 做過的毋須重做）；另 25.0.15 雖含上述 7 個漏洞修補，但不含 12 月 10 日公告的 Linux／macOS Print Provider 修補，行 Linux 或 macOS 建議直接上 26.0.8。為何重要：跳過加固會令列印服務中斷。來源：[來源：papercut.com](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/)（類型：官方；查證：已抽原文）

- **新加坡 12 月已提升國家網絡威脅警戒級別**：新加坡網絡安全局局長在 12 月提高國家網絡威脅警戒級別至「heightened state of alert」後，呼籲企業勿等下一次預算週期、審計或事故才行動，指事後聲譽、復原與罰款成本可能遠高。為何重要：區內監管機構轉向事前催逼。來源：[來源：channelnewsasia.com](https://www.channelnewsasia.com/singapore/action-aids-singapore-receives-ransom-demand-over-alleged-data-breach-6741216)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **PaperCut 修補已如期推出**：昨日截稿時官網未見公告，12 月 29 日 10:00 AEDT（香港 07:00）公告已發布，七個 CVE 編號、分數與修補版本全部公開，詳見本摘要第 1 段。來源：[來源：papercut.com](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/)（類型：官方；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-30 05:30（HKT）</p>
</div>
