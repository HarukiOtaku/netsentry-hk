---
title: "今日摘要"
date: 2026-12-08
---

# 每日科技與資安摘要 — 2026-12-08（星期二）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-08">/digests/2026-12-08</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：Exchange OWA 零日已遭利用、CVSS 9.3 且暫無永久修補，聯邦限 12 月 10 日前緩解；工控軟件 CODESYS 再爆 9.8 分未認證遠端執行程式碼；本港百老匯院線 3 萬會員資料外洩，中國電信智算中心開幕。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- Exchange OWA 零日遭利用、無永久修補
- CODESYS 9.8 分漏洞可無密碼接管 PLC
- 百老匯院線 3 萬會員資料外洩
:::

::: section products 產品與發布會
## 產品與發布會

- **Bedrock 換新主控台**：AWS 12 月 7 日為 bedrock-runtime 推出新主控台，把模型目錄、Workbench 比對、API 接入與用量監控併成一條流程，所有商用區域可用。為何重要：選型到上線收成單一流程。來源：[來源：aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-new-console-runtime/)（類型：官方；查證：已抽原文）
- **Azure Speech LLM 11-2026 語言翻倍**：語言覆蓋由 09-2026 的 50 種增至 103 種、166 個地區，新增豪薩語、約魯巴語、塔吉克語等；快速轉錄 API 達 156 倍實時因子，10 分鐘錄音約 4 秒完成。為何重要：長尾語言一次接入。來源：[來源：devblogs.microsoft.com](https://devblogs.microsoft.com/foundry/announcing-azure-ai-speech-llm-11-2026/)（類型：官方；查證：已抽原文）
- **Splunk SecOps on AWS 代理式 SOC**：12 月 7 日推出 beta，直接接上 Security Hub、GuardDuty 與 CloudWatch，分流代理自動調查並建議處置；隔離執行個體等破壞性動作須人手批准，每步記入審計索引。為何重要：細團隊亦可營運 SOC。來源：[來源：aws.amazon.com](https://aws.amazon.com/blogs/security/introducing-splunk-secops-on-aws-agentic-secops-built-for-aws/)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Amazon-FMR/Ergo**：1.1 萬億參數 MoE、550 億激活、100 萬 token 上下文，MXFP4 檢查點 626GB；DeepSWE 74.2、Terminal-Bench 4.0 為 46.2；Bedrock 每百萬 token 輸入 1 美元、輸出 3 美元，逾 400 輸出 token／秒，Turbo 模式達 2,200；授權 Amazon Ergo Open-Weights License，可商用、改裝及分發；30 日下載 27,306。為何重要：開放權重直逼前沿閉源。來源：[來源：huggingface.co](https://huggingface.co/Amazon-FMR/Ergo)（類型：官方；查證：已抽原文）
- **Qwen4-35B-A3B 更新 MTP 模組**：官方模型卡指多 token 預測模組更新以提升生成速度，主權重不變、輸出品質應不受影響；架構為線性與稀疏注意力混合，原生 100 萬 token 上下文。為何重要：本地部署生成更快。來源：[來源：huggingface.co](https://huggingface.co/Qwen/Qwen4-35B-A3B)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **Niko1221/Strata**（C++，56,046 星、單日 +2,847）：一鍵於 Windows／Linux／Mac 安裝，支援 Intel、AMD、NVIDIA、Apple 硬件跑大型模型。為何值得留意：單日增幅居首，消費級硬件入場門檻再降。
- **magnitudedev/magnitude**（Rust，11,628 星、單日 +1,026）：把模型分散到 GPU、RAM、SSD，令普通 Mac／PC 可運行。為何值得留意：舊機亦可分擔大模型。
- **jesdga95/basalt**（C++，3,970 星、單日 +304）：針對 NVIDIA Blackwell 最佳化的本地推理引擎。為何值得留意：新硬件世代專用推理層浮現。
- **unslothai/unsloth**（Python，82,067 星、單日 +483）：本地 UI 執行及訓練 LLM 與擴散模型，支援 GGUF、MLX、Qwen4、DeepSeek-V4.1。為何值得留意：本地訓練門檻持續下移。
來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **Exchange OWA 零日已遭利用、暫無永久修補**：Microsoft 12 月 6 日披露 CVE-2026-145693，屬 OWA 跨站腳本（CWE-79）；未認證攻擊者發特製電郵，用戶在 OWA 開啟後可在其工作階段執行 JavaScript，讀取或以其名義發信。所有 Exchange Server SE 更新層級受影響，Exchange Online 不受影響，2016／2019 已停止支援、視為永久有漏洞。現無永久修補，只可重用 CVE-2026-42897 的 CSP 緩解（EM Service 自動套用或 EOMT 腳本），對 IE 及 Edge IE 模式無效，套用後日曆列印、內嵌圖片有已知問題。CISA 12 月 7 日列入 KEV，期限 12 月 10 日。CVE：CVE-2026-145693｜CVSS：9.3｜受影響版本：Exchange SE 全部；2016／2019（永久有漏洞）｜已被利用(KEV)？是｜修補版本：暫無，廠商將另行發布｜HKCERT 級別：未見公告。為何重要：一封電郵即可冒用帳戶。來源：[來源：techcommunity.microsoft.com](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588)（類型：官方；查證：已抽原文；多來源）
- **CODESYS 9.8 分漏洞可無密碼接管 PLC**：CVE-2026-127148 為 online services 的越界寫入，只要網絡可達即可以無認證、無用戶互動執行碼，影響 26 個產品；13 個已修（3.5.22.50），其餘 13 個含 Linux 執行環境待本月 4.24.0.0。發現源自 PLC2SHELL 研究，示範於 Windows、Linux、VxWorks 及 Schneider Electric Modicon M241。廠方稱逾 1,000 萬台相容控制器在用（生態數字，非受影響數量）；暫無利用紀錄，建議以防火牆、網段隔離及帶強認證的 VPN 限制 online services。CVE：CVE-2026-127148｜CVSS：9.8｜受影響版本：3.0.0.0 至 3.5.22.50、3.5.0.0 至 4.24.0.0 等 26 個產品｜已被利用(KEV)？否｜修補版本：3.5.22.50；4.24.0.0（本月）｜HKCERT 級別：未見公告。為何重要：工控暴露即被接管。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html)（類型：媒體；查證：已抽原文）
- **慕尼黑診所網絡勒索涉 22.5 萬病人**：巴伐利亞檢方 12 月 4 日確認 Sonnen-Gesundheitszentrum 網絡遭勒索軟件攻擊，最多 22.5 萬名病人資料或受影響；營運方稱已確認被存取的病人資料約 15%。涉姓名、地址、出生日期、聯絡方式，以及病歷、診斷、治療計劃。核心系統離線，電子處方與病假紙一度改為紙本。追蹤機構指「The Gentlemen」11 月 25 日曾列於洩密站、其後移除，執法機關未確認。為何重要：病歷外洩無法重設。來源：[來源：cyberbreaches.org](https://www.cyberbreaches.org/en/incidents/sonnen-gesundheitszentrum-2026-12-04)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **百老匯院線 3 萬會員資料外洩**：院線 12 月 5 日偵測會員系統遭網絡攻擊，約 3 萬名會員的姓名、電話、電郵及生日受影響，部分會員編號、積分結餘及購票紀錄亦可能涉及；不涉信用卡，交易在銀行及支付網關完成、院線不儲存卡資料。已為受影響會員重設密碼、登入前須改密碼，並已知會警方及私隱專員公署。為何重要：會員庫成新目標。來源：[來源：unwire.hk](https://unwire.hk/2026/12/07/broadway-circuit-member-data-breach/tech-secure)（類型：媒體；查證：已抽原文）
- **浸會醫院兩度通報、或涉 102 人**：私隱專員公署分別於 11 月 13 日及 18 日接獲通報；13 日事故或涉 57 名病人及員工（姓名、地址、電郵、電話及 1 人銀行戶口號碼），18 日事故或涉 45 名病人（姓名、出生日期、電郵、電話）。院方已封鎖攻擊者 IP 子網、隔離受影響伺服器並通知受影響人士。衞生署 12 月 4 日接報，要求四星期內提交詳細調查報告。為何重要：醫療事故通報趨密。來源：[來源：hk01.com](https://www.hk01.com/article/60418831)（類型：媒體；查證：已抽原文）
- **HKCERT 12 月初公告全屬中度風險**：12 月 3 至 4 日就 Android、Google Chrome、Synology 產品及 ChromeOS 發出公告，四項均列「中度風險」；11 月 26 日的 Drupal Core 繞過保安限制則為「高度風險」。CVE：CVE-2026-141680、CVE-2026-141681、CVE-2026-141682（Chrome）｜CVSS：未列｜受影響版本：Chrome 158.0.8127.107／.108 之前｜已被利用(KEV)？否｜修補版本：158.0.8127.107／.108｜HKCERT 級別：中度風險。為何重要：瀏覽器與 NAS 最常中招。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **香港網絡安全與未來應變研討會 2027**｜2027-01-07｜香港會議展覽中心 2 樓 S222–S230｜實體｜免費，網上登記現正開放｜主題「AI 安全與韌性．領先應對進階威脅」，同場設方案展位及 HKCERT CTF 決賽。來源：[來源：hkcert.org](https://hkcert.org/tc/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
- **SANS Tokyo January 2027**｜2027-01-25 至 01-30｜日本東京（頁面未列場地）｜實體＋線上直播｜6 個課程，每課程 ¥1,335,000、認證考試 ¥149,850（未含稅），英語授課。來源：[來源：sans.org](https://www.sans.org/cyber-security-training-events/tokyo-january-2027)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **中國電信香港 AI 智算中心揭幕**：12 月 7 日於將軍澳開幕，同場啟動多個國際通訊與算力項目。官員致辭指香港整體算力已達 5,000 PFLOPS，數碼港超算中心佔約六成、使用率逾九成；北部都會區沙嶺數據園區已動工，明年年中起陸續釋放算力，並將公布數據與算力中心 PUE 指引。為何重要：算力與能源效率掛鈎。來源：[來源：info.gov.hk](https://www.info.gov.hk/gia/general/202612/07/P2026120700316.htm)（類型：官方；查證：已抽原文）
- **PLC2SHELL 仍有約 30 個漏洞待披露**：研究在 CODESYS Control、Visualization 及工程組件找到約 40 個漏洞，11 個已獲 CVE 編號，其餘約 30 個仍在協調披露，完整簡報留待明年會議；修補廣泛部署前不公開利用細節。為何重要：披露期未完、修補未完。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **Cybersec Asia 2027 場地確認**：昨日只列日期與「場地未公布」，官網現標明 2027 年 1 月 20 至 21 日於泰國曼谷 QSNCC 舉行，展商登記已開放。來源：[來源：cybersec-asia.net](https://cybersec-asia.net/)（類型：官方；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-08 05:30（HKT）；部分條目覆蓋 12 月 4 至 7 日。</p>
</div>
