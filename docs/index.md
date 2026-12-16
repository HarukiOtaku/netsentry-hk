---
title: "今日摘要"
date: 2026-12-17
---

# 每日科技與資安摘要 — 2026-12-17（星期四）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-17">/digests/2026-12-17</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：Cisco ASA／FTD 的 10.0 分 VPN 遠端執行程式碼漏洞確認遭利用並入 KEV；FortiWeb 9.8 分驗證繞過同入榜；Google 推網絡防禦專用模型 Gemini Titanium；eClass 確認約 50 間學校資料遭未授權存取。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- Cisco ASA／FTD VPN 漏洞 CVSS 10.0 已遭利用，限期 12 月 19 日
- FortiWeb 9.8 分驗證繞過遭利用建立後門管理員
- Google 推 Gemini Titanium 網絡防禦模型，限審核夥伴
:::

::: section products 產品與發布會
## 產品與發布會

- **Google 推 Gemini Titanium**：12 月 16 日發表，只經 Fairwind Beacon 審核層向關鍵基建、盟國政府及授權紅隊開放，API 每百萬 token 輸入 US$6、輸出 US$30；Chrome 團隊以 CodeMender 測出 140 個先前未知漏洞，驗證漏洞數為同類模型 5 倍；Wiz Red Agent 15 分鐘完成先前 370 多代理小時無發現的雲端繞過。為何重要：最強攻防模型只發給受審核防守方。來源：[來源：blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)（類型：官方；查證：已抽原文）
- **Gemini Live 1 與 Gemini Live Duplex 1 推出**：12 月 16 日發布，前者支援 70 多種語言、2,000 多種聲音，後者首創全雙工可同時看、聽、講；Artificial Analysis 語音對語音榜 Duplex 1 居首、Live 1 第三；快取輸入 token 有 95% 折扣，兩者已在 Google AI Studio 及 Live Interactions API 提供。為何重要：語音代理由輪流對話轉為重疊對話。來源：[來源：blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)（類型：官方；查證：已抽原文）
- **OpenAI Foundation 撥 US$2 億**：12 月 16 日公布，最大兩筆為南非開普敦大學 US$7,720 萬（肺結核疫苗，含 AI 設計候選）及美國西北大學 US$3,740 萬（新生兒高危預警）；另撥 US$1,860 萬予 Simprints 建 25,000 名五歲以下兒童面部影像數據集，涉四國。為何重要：前沿 AI 直接投入全球衛生，亦引私隱關注。來源：[來源：investing.com](https://www.investing.com/news/stock-market-news/openai-foundation-commits-200-million-in-grants-to-fight-tb-newborn-deaths-5090249)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **DeepSeek-V4.1-Flash-1214 續居榜首**：763B 圖文模型，更新 2 日前，44.5k 下載、3.2k like（12 月 16 日榜）。為何重要：榜首位連續多日不變。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **Qwen4-35B-A3B 衍生版主導榜單**：57B 原版 356k 下載、10.1k like；AtomicChat 無審查 GGUF 13M 下載、4k like；ISTA-DASLab 的 GSQ-RCO-GGUF 5.04M 下載、2.35k like（約 11 小時前更新）；unsloth GGUF 33.4M 下載、4.12k like。為何重要：量化與改版生態已佔榜單多席。來源：同上（類型：官方；查證：已抽原文）
- **新面孔集中多模態**：Ideogram-4.6-dev（9B，8.62k 下載、1.29k like）、ACE-Music-V1-Flash（7.85k、952）、Inkling-2-Mini（26B，517k、4.54k）、Dexter-1-0.8B 機器人模型（2.96k、550）。為何重要：圖像、音樂與實體操作模型同步受關注。來源：同上（類型：官方；查證：已抽原文）
- **12 月 16 日每日論文**：TileStream（編解碼器引導的串流影片理解）、From States to Transitions（世界—動作模型表徵對齊）、I-WAM（以人類影片做上下文學習）、EgoShift（視覺語言模型第一身空間更新）。為何重要：影片理解與機械人動作學習最集中。來源：[來源：huggingface.co](https://huggingface.co/papers)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **hindsightai/hindsight**：代理記憶框架，七日 +6,748 星、總 73.7k，增幅榜第五。為何值得留意：Agent 長期記憶需求急升。來源：[來源：whatstrending.ai](https://whatstrending.ai/repos)（類型：社群；查證：已抽原文）
- **blader/humanizer**：移除 AI 寫作痕跡的代理技能，七日 +2,722 星、總 81.1k，三十日 +11,653。為何值得留意：AI 生成痕跡已成可量度市場。來源：同上（類型：社群；查證：已抽原文）
- **QwinkleTee/fastsh**：以 Rust 寫的 Windows 10／11 原生命令執行器，兼網頁蒸餾與 MCP 伺服器，七日 +1,518 星、總 2.3k。為何值得留意：Windows 端代理工具鏈仍被忽略。來源：同上（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **Cisco ASA／FTD VPN 漏洞 CVSS 10.0 已遭利用**：CVE-2026-131524｜CVSS 10.0｜受影響：開啟 SSL VPN 或 IKEv2 遠端存取（含 client services）的 ASA 9.16.1 起及 FTD 7.0.0 起，共 133 個 ASA、60 個 FTD 版本｜已被利用：是（Cisco 11 月知悉，CISA 12 月 16 日入 KEV，限期 12 月 19 日）｜修補：9 月 16 日硬化版已修，ASA 9.20.4.54、9.22.3.50、9.24.10.3，FTD 熱修 7.4.12-HZ-3、7.6.10-ES-1，無 workaround｜HKCERT 級別：未見獨立公告。同批另有四個 SSL VPN 漏洞（CVE-2026-131525 等，7.4 至 5.3 分）。為何重要：未登入即可 root 取得防火牆控制。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html)（類型：媒體；查證：已抽原文）
- **FortiWeb 驗證繞過遭利用建立後門帳戶**：CVE-2026-142383｜CVSS 9.8｜受影響：FortiWeb 8.0.2–8.0.5、7.6.5–7.6.9、7.4.10–7.4.13、7.2.12｜已被利用：是（Lava Security 蜜罐 12 月 15 日起見八個來源，CISA 12 月 16 日入 KEV）｜修補：8.0.6、7.6.10、7.4.14、7.2.13，無 workaround｜HKCERT 級別：未見。攻擊者建管理員帳戶、下載含密碼雜湊與 TLS 私鑰的設定備份；漏洞由 Fortinet 研究員以 Claude Mythos 模型發現。為何重要：更新後仍須清除被植入的管理帳戶。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-fortiweb-flaw-to-create-rogue-admin-accounts/)（類型：媒體；查證：已抽原文）
- **CISA 單日新增逾 20 項 KEV**：CVSS：目錄未列｜受影響：Windows HTTP.sys（CVE-2026-145705，未授權可讀敏感記憶體）、SAP NetWeaver（CVE-2026-120017，可冒充特權用戶）、Veeam Service Provider Console（CVE-2026-58072、58073）、F5 BIG-IP、Claris FileMaker 等，並含多個 2022 至 2025 年舊漏洞如 Next.js CVE-2025-29927、Apache Tomcat CVE-2023-45648｜已被利用：是（12 月 16 日入列，多項限期 12 月 19 日並須取證排查）｜修補：依各廠公告｜HKCERT 級別：未見點名。為何重要：舊漏洞被追溯列入，暴露長期未修資產。來源：[來源：cisa.gov](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
- **RandReaper UEFI 抹除器技術分析公開**：ESET 12 月 16 日公開分析，Rust 撰寫，針對以色列一間公司（2026 年 3 月攻擊），以 Outlook_Installer.exe 加 uefi_eraser.efi 部署，用處理器 RDRAND 產生隨機資料覆寫固定及可移除磁碟，並以假 CHKDSK 畫面掩飾；安裝程式有編碼錯誤找不到 EFI 系統分割區，且檔案未簽署被 Secure Boot 阻擋。為何重要：韌體層抹除開始模仿系統工具。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/randreaper-uefi-data-wiper-poses-as-windows-chkdsk-while-erasing-drives/)（類型：媒體；查證：已抽原文）
- **Resy 訂座平台安全事件離線逾七小時**：12 月 16 日偵測系統有可疑活動後，Resy 主動停用 App、網站及餐廳端 ResyOS，列出 27 個元件重大中斷，Tock 服務正常；平台覆蓋逾 25,000 個場地。為何重要：餐飲預訂基礎設施已成高價值目標。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/resy-dining-reservation-service-taken-offline-after-security-incident/)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **HKCERT：Google Chrome 多個漏洞（中度風險）**：12 月 16 日發布，可致偽冒、遠端執行程式碼、資訊洩露及繞過保安限制；修補版本 Chrome 159.0.8154.107（Linux）及 159.0.8154.107／.108（Mac、Windows）。為何重要：瀏覽器漏洞一週內多次更新，需盡快套用。來源：[來源：hkcert.org](https://hkcert.org/security-bulletin/google-chrome-multiple-vulnerabilities_20261216)（類型：官方；查證：已抽原文）
- **HKCERT：Apple 與 Oracle 產品多個漏洞（均中度風險）**：12 月 16 日各發一則公告，兩者均可致阻斷服務、權限提升、繞過保安限制、資訊洩露、遠端執行程式碼及資料操控，未列具體版本。為何重要：企業伺服器與終端同時受影響。來源：[來源：hkcert.org](https://hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）
- **HKCERT 更新 VMware 產品公告（高風險）**：12 月 16 日更新 11 月 25 日首發的公告，影響保持高風險級別，並註明涉及被利用的 CVE。為何重要：與本週 vCenter 遭利用事件同源，屬高風險。來源：[來源：hkcert.org](https://hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **JSAC 2027（Japan Security Analyst Conference）**｜日期：2027-01-21 至 22（培訓日 01-19 至 20）｜地點：日本東京｜形式：實體｜報名狀態：免費，須預先登記。JPCERT/CC 主辦，專攻惡意程式分析、鑑證與事故應變。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/whats-on/2027-01)（類型：社群；查證：已抽原文）
- **Cybersec Asia 2027**｜日期：2027-01-20｜地點：泰國曼谷｜形式：實體｜報名狀態：頁面未列。來源：同上（類型：社群；查證：已抽原文）
- **CISO Malaysia 2027**｜日期：2027-01-28｜地點：馬來西亞吉隆坡｜形式：實體｜報名狀態：頁面未列（Corinium Intelligence 主辦）。來源：同上（類型：社群；查證：已抽原文）
- **AI in Cyber ASEAN Online 2027**｜日期：2027-01-27｜地點：線上｜形式：虛擬｜報名狀態：頁面未列（Corinium 主辦）。來源：同上（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **AI 倉庫一週星數總量**：12 月 9 至 16 日，681 個可量度 AI 倉庫合共 +199,779 星，中位數 +16；榜首 stablyai/orca +19,572、總 186.0k。為何值得留意：增幅高度集中於少數代理工具。來源：[來源：whatstrending.ai](https://whatstrending.ai/repos)（類型：社群；查證：已抽原文）
- **DeepSeek 量化版本擴散**：unsloth 的 DeepSeek-V4.1-Flash-1214-GGUF（748B）551k 下載、315 like；無審查版本 4.03k 下載、468 like。為何值得留意：旗艦模型本地化需求仍強。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **eClass 確認未經授權資料存取**：eClass 12 月 15 日公布事件涉約 50 間學校，已直接聯絡各校，並暫定本星期五恢復服務；私隱專員公署回覆查詢指已收到外洩通報並展開調查，可能涉及姓名、出生日期、地址、電郵及電話號碼，受影響人數待確認。來源：[來源：am730.com.hk](https://www.am730.com.hk/article/1069202)（類型：媒體；查證：已抽原文）
- **BitterSecurity/Decepticon 增星加快**：12 月 16 日快照總 16.0k 星，七日 +6,784，增幅榜第四。來源：[來源：whatstrending.ai](https://whatstrending.ai/repos)（類型：社群；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-17 05:30（HKT）</p>
</div>
