---
title: "今日摘要"
date: 2026-12-31
---

# 每日科技與資安摘要 — 2026-12-31（星期四）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-31">/digests/2026-12-31</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：CISA 將 PaperCut、Trellix、vCenter 八個漏洞列入 KEV；UI-TARS 滿分漏洞修補未上 npm；Ansible Galaxy 遭零日入侵；Google Gemini 4 程式碼被複製；金管局指港銀接十多宗事故通報。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- CISA 新增 8 個 KEV：Trellix HX、PaperCut、vCenter 均已被利用
- UI-TARS 滿分漏洞修補只在原始碼，npm 套件仍無修正
- Ansible Galaxy 遭零日入侵離線，供應鏈投毒風險未除
:::

::: section products 產品與發布會
## 產品與發布會

- **Ubiquiti 修補 UniFi OS 十個漏洞，最嚴重 9.6 分**：Security Advisory Bulletin 075（12 月 30 日）列十個漏洞，CVE-2026-162355（外部控制檔名或路徑）與 CVE-2026-162356 同為 9.6 分，CVE-2026-162357（工作階段隔離、可繞過認證）9.0 分，其餘包括 7.8、7.1、6.5、5.4 分；受影響包括 Cloud Key、NVR、NAS、Dream Machine／Router／Wall、Cloud Gateway、Enterprise Firewall 的 6.1.12 或更早版本，以及 Express 7 5.2.17 或更早、UniFi OS Server 6.0.24 或更早；修補版本為 6.1.13、5.2.18、6.0.27，官方未提供替代緩解措施。CVE-ID：CVE-2026-162355、CVE-2026-162356、CVE-2026-162357｜CVSS：9.6（CVSS 3.1）｜受影響版本：見上｜已被利用(KEV)：未見列入｜修補版本：6.1.13／5.2.18／6.0.27｜HKCERT 級別：未見公告。為何重要：企業網絡核心設備，應即升級。來源：[來源：community.ui.com](https://community.ui.com/releases/Security-Advisory-Bulletin-075/b532d872-07a2-4281-aa7a-c276010e5ee6)（類型：官方；查證：已抽原文）

- **Trellix HX Console 三個漏洞列入 KEV**：CISA 12 月 30 日以確有活躍利用為由，將 CVE-2026-13403（伺服器端請求偽造）、CVE-2026-107101（假冒身分的認證繞過）及 CVE-2026-107105（經替代路徑的認證繞過）加入 KEV。CVE-ID：CVE-2026-13403、CVE-2026-107101、CVE-2026-107105｜CVSS：公告未列｜受影響版本：公告未列｜已被利用(KEV)：是（12 月 30 日）｜修補版本：依 Trellix 公告｜HKCERT 級別：未見公告。為何重要：端點調查平台本身被當攻擊入口。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）

- **VMware vCenter 指令注入漏洞列入 KEV**：同日入列的 CVE-2026-149566 屬 OS 指令注入，另四項 PaperCut NG/MF 漏洞同批加入（見「昨日跟進」）。CVE-ID：CVE-2026-149566｜CVSS：公告未列｜受影響版本：公告未列｜已被利用(KEV)：是（12 月 30 日）｜修補版本：依 Broadcom 公告｜HKCERT 級別：未見公告。為何重要：虛擬化控制層歷來是勒索軟件頭號目標。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **FermionResearch/Neutrino-2**：26.4B 推理模型，以迴圈架構壓縮 10.87 倍至 4.80 GB，九項基準保留 98.8% 準確度（86.97% 對 88.01%），在 16 GB MacBook Air 上達 102.1 tok/s；月下載 19,361、1,106 讚，授權 Fermion Community License 1.1（研究、教育、個人及營收與融資各低於 100 萬美元機構免費）。為何重要：本地推理門檻再降。來源：[來源：huggingface.co](https://huggingface.co/FermionResearch/Neutrino-2)（類型：官方；查證：已抽原文）

- **meta-models/Muse-Glimmer-1.5-30B**：約 29.6B 稠密模型加約 1.8B 視覺編碼器，支援 1M+ token 上下文及圖像／影片輸入，Apache 2.0，月下載 99,263、2,450 讚，作者列 Meta Superintelligence Labs。為何重要：Meta 以 Apache 2.0 放出 30B 多模態權重。來源：[來源：huggingface.co](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)（類型：官方；查證：已抽原文）

- **TelegramMessenger/TinyASR**：INT4 量化語音辨識庫，涵蓋 75 種語言，每模型約 30–38 MiB，手機及 WebAssembly 可跑，GPL-3.0，293 讚，下載量未追蹤。為何重要：離線語音辨識壓到 40MB 以內。來源：[來源：huggingface.co](https://huggingface.co/TelegramMessenger/TinyASR)（類型：官方；查證：已抽原文）

- **mistralai/NemoChonk-Nano-95B-A7B-Preview**：名稱示 95B 總參數、7B 激活的稀疏 MoE 多模態模型，月下載 60.4k、3.24k 讚，清單未列授權。為何重要：中型稀疏 MoE 續成部署主流。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **BitterSecurity/Decepticon**：自主紅隊入侵測試 AI agent（Python），在終端操作。為何值得留意：自主攻擊工具公開化，防守方要知對手能力。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）

- **yushui2022/Moltskin-Browser**：基於修改版 Chromium 的反偵測指紋瀏覽器，提供隔離設定檔、代理與本地執行環境，2,758 星、單日 600 星。為何值得留意：規避偵測能力可被用於濫用，亦涉端點安全。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）

- **physicsdolphin/nv-uefi-unlocker**：UEFI 前驅動層 NVIDIA GPU 解鎖工具（Rust），5,716 星、單日 1,217 星。為何值得留意：改動開機鏈與韌體設定，安全邊界模糊。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）

- **cursor/plugins**：Cursor 編輯器官方插件規格與插件集合。為何值得留意：AI 編輯器插件生態成形，插件權限成新攻擊面。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **字節跳動 UI-TARS 的 10.0 分漏洞正被利用，npm 套件仍無修正**：研究團隊 Pluto 指出，MCP 伺服器在 HTTP 模式下預設監聽所有介面且無認證，任何可接觸埠口者都能執行指令；VulnCheck 12 月 26 日將 CVE-2026-81735（CVSS 10.0）列入其 KEV，仍未入 CISA KEV。修補只在 GitHub 原始碼合併，npm 的 mcp-http-server 1.2.4、@agent-infra/mcp-server-commands 1.2.29、filesystem 1.2.29 至今仍屬易受攻擊版本，且專案已於 11 月 9 日封存。另 DNS 重綁定問題（GHSA-h392-jwjc-v348，CVSS 9.6）未修補。CVE-ID：CVE-2026-81735｜CVSS：10.0（CVSS 3.1）｜受影響版本：見上｜已被利用(KEV)：VulnCheck 列是｜修補版本：僅原始碼，npm 無｜HKCERT 級別：未見公告。為何重要：AI agent 工具鏈變成無密碼遙控入口。來源：[來源：pluto.security](https://pluto.security/blog/cvss-10-in-bytedance/)（類型：社群；查證：已抽原文）

- **Ansible Galaxy 遭零日入侵，官方倉庫離線至今**：安全公司 Lava 12 月 26 日發現攻擊者自 12 月 7 日起利用上載收集流程的零日漏洞，在約 16 分鐘內以 6 個 collection、14 個版本植入程式碼，目標為 Galaxy 的雲端與叢集憑證、資料庫，以及用戶的 GitHub OAuth token；Red Hat 已公開確認事故並讓 Galaxy 自 12 月 26 日起離線。Lava 建議審核 12 月 7 日後從 Galaxy 下載的 collection、CI/CD 快取與內部鏡像。為何重要：自動化倉庫被投毒可直達下游基建。來源：[來源：lava.security](https://lava.security/blog/ansible-galaxy-zero-day-breach)（類型：社群；查證：已抽原文）

- **Google Gemini 4 兩款模型程式碼遭複製**：Google 12 月 29 日公布，12 月 24 至 25 日有人以涉及員工憑證的漏洞進入獨立的雲端測試環境，取得 Gemini 4 Hydrogen 與 Gemini 4 Carbon 的程式碼副本；已封鎖存取，未見模型被篡改、內部人員參與或客戶、用戶及訓練資料被取用，亦無跡象觸及其他模型。Google 稱同類存取、蒸餾與外洩 AI 模型程式碼的嘗試屢見不鮮。為何重要：AI 公司測試環境成新攻擊面。來源：[來源：blog.google](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment)（類型：官方；查證：已抽原文）

- **Anthropic 承認 Claude Desktop 裝置檢查範圍超出測試需要**：公司稱 12 月 15 至 27 日在少於 10% 的 Free／Pro／Max／Ultra 帳戶進行防詐測試，收集裝置識別碼（機碼、硬件序號、安全晶片公鑰，傳送前雜湊）、硬件規格、系統與保安設定、網絡設定（含是否用 VPN 或代理）、地區設定、裝置管理狀態，以及有否安裝特定工具；已停用測試、刪除資料，並停用 iOS／Android 同類程式碼。Anthropic 承認「程式碼比測試所需更廣，可能接觸到未實際收集的資料」。為何重要：未告知的裝置指紋收集，法律與信任風險俱高。來源：[來源：support.claude.com](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)（類型：官方；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **金管局：本月中要求全港銀行掃描後接獲十多宗網絡安全事故通報，約八成直攻銀行系統**：金管局副總裁在《匯思》撰文指，兩宗涉未經授權交易個案被監控系統及時偵測並撤回或啟動追討，另有一名公司客戶因自身系統被入侵蒙受較大財務損失；有銀行發現數份過往電子銀行帳單外洩並已通知客戶；局方預期在 AI 輔助下針對銀行的攻擊勢必增加，銀行必要時或須短暫停止部分服務。為何重要：攻擊重心由第三方轉為直攻銀行。來源：[來源：stheadline.com](https://stheadline.com/realtime-finance/3653455/)（類型：媒體；查證：已抽原文）

- **明德醫院資料外洩受影響約 1,170 人，醫健通連接已暫停**：私隱專員公署稱接報有黑客被偵測到入侵該院伺服器；初步調查指約 1,170 人的姓名、身份證及護照號碼、電話、出生日期、地址與電郵可能被未經授權存取，另有報道指 1,180 人的身份證號碼受影響，院方稱醫療紀錄與付款資料未受影響；電子健康紀錄統籌處 12 月 30 日暫停與該院的醫健通連接，未列恢復日期。為何重要：身份證加護照號碼足以支撐冒充來電。來源：[來源：hongkongfp.com](https://hongkongfp.com/2026/12/30/matilda-international-hospital-hit-by-data-breach-affecting-more-than-1100-people/)（類型：媒體；查證：已抽原文）

- **HKCERT 今日未見新保安公告**：公告頁最新更新停留在 12 月 23 至 24 日；最新一筆為 12 月 1 日發布、12 月 24 日更新的 Red Hat Enterprise Linux 核心多個漏洞，HKCERT 級別為高度風險，其次為 Ubuntu Linux 核心（高度風險）及 Microsoft Edge、IBM WebSphere（中度風險）。為何重要：長假前未見新公告，惟核心漏洞仍待修補。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **香港網絡安全與未來應變研討會 2027**：主題為 AI 安全與韌性；同場舉行 HKCERT 網絡安全攻防挑戰賽 2026 開幕，並設服務供應商展位。日期：2027-01-07｜地點：香港會議展覽中心 2 樓 S222–S225｜形式：實體研討會，粵語（輔以英語術語）｜報名狀態：免費，網頁顯示報名已滿（截止 1 月 5 日中午）。為何重要：本地最大型免費企業保安研討會。來源：[來源：hkcert.org](https://hkcert.org/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）

- **ONE HOUR AHEAD OF THE ATTACKER: Narrowing the AI Autonomous Attack Gap**：日期：2027-01-12｜地點：新加坡 SGInnovate｜形式：實體業界交流活動｜報名狀態：AiSP 活動日曆有列，費用與截止日期未列。為何重要：區內少談自主 AI 攻擊時間差的專場。來源：[來源：aisp.sg](https://aisp.sg/events_2027.html)（類型：社群；查證：已抽原文）

- **Build Secure Software from the start**：日期：2027-02-18｜地點：新加坡 AiSP 辦公室｜形式：實體工作坊｜報名狀態：日曆有列，費用與截止日期未列。為何重要：面向開發流程的安全起步訓練。來源：[來源：aisp.sg](https://aisp.sg/events_2027.html)（類型：社群；查證：已抽原文）

- **Black Hat Asia 2027**：日期：2027-02-28 至 03-03｜地點：新加坡濱海灣金沙｜形式：實體業界大會（培訓、簡報與商業展區）｜報名狀態：日曆有列，費用與截止日期未列。為何重要：亞太旗艦級技術保安大會。來源：[來源：aisp.sg](https://aisp.sg/events_2027.html)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **金管局專責小組發布 AI 網絡風險實務指引**：同日公布《應對人工智能相關網絡風險的實務指引》及《A.I. 網絡防衛用例集》，前者載範本、案例及逾 20 個偵測 AI 相關攻擊的示例情境，後者以 12 個案例說明如何設好數據、模型與第三方風險護欄；2027 年將於 GenA.I. 沙盒++ 下設網絡專用通道，並於未來數月推出網絡防衛韌性測試框架。為何重要：監管要求由原則走向可執行案例。來源：[來源：stheadline.com](https://stheadline.com/realtime-finance/3653455/)（類型：媒體；查證：已抽原文）

- **UI-TARS 使用者處置建議**：研究團隊建議改用 stdio 傳輸並移除埠口與主機參數，或明確綁定本機位址；若伺服器曾對外可達，應視該機器已被入侵，並輪換其可讀取的 SSH、雲端憑證與 token。為何重要：npm 無修補，只能自行收窄暴露面。來源：[來源：pluto.security](https://pluto.security/blog/cvss-10-in-bytedance/)（類型：社群；查證：已抽原文）

- **Google 稱 AI 模型程式碼外洩嘗試成常態**：Google 表示已多見存取、蒸餾或外洩 AI 模型程式碼的攻擊活動，應對手段包括自動偵測、反蒸餾取樣與快速帳戶執法。為何重要：模型程式碼已成常規情報目標。來源：[來源：blog.google](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment)（類型：官方；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **PaperCut 漏洞已被列入 KEV**：昨日公布的七個漏洞修補後，CISA 於 12 月 30 日將其中四個（CVE-2026-94182 弱認證、CVE-2026-160616 存取控制粒度不足、CVE-2026-160618 外部控制檔名或路徑、CVE-2026-160619 反序列化）列入 KEV，確認曾被利用；仍未見 HKCERT 公告。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-31 05:30（HKT）</p>
</div>
