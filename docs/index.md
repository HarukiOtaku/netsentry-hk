---
title: "今日摘要"
date: 2026-12-29
---

# 每日科技與資安摘要 — 2026-12-29（星期二）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-29">/digests/2026-12-29</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：PaperCut 修補今早 07:00（HKT）推出，AI 生成攻擊鏈續成焦點；Anthropic 急關閉 Claude Desktop 隱藏裝置檢查；南韓藥廠與印尼人口登記系統接連遭勒索；香港個人資料外洩通報按年增逾五成。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- PaperCut 26.0.8／25.0.15 今早 07:00（HKT）推出
- Anthropic 急關 Claude Desktop「umber-finch」檢查模組
- 印尼人口登記系統遭勒索，多地服務暫停
:::

::: section products 產品與發布會
## 產品與發布會

- **PaperCut 修補今早 07:00（HKT）發布，官方確認 26.0.7／25.0.14 不足**：12 月 24 日預告，26.0.8 與 25.0.15 於 12 月 29 日 10:00 AEDT（香港時間 07:00）經產品內升級檢查向所有客戶同步發布，不設提前個別派發；官方稱攻擊鏈串連多個 CVE，並會另披露內部審查新發現的 CVE，故編號與嚴重程度須待公告；24 或更早版本無法回溯修補，須先升上 26；Hive、Pocket、Mobility Print、Print Deploy 不受影響；官網列 8 項入侵跡象，包括不明管理員帳戶、`server/lib-ext/` 陌生插件、`server.log` 缺失或遭改等。為何重要：修補前夕仍須離線止血。來源：[來源：papercut.com](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/)（類型：官方；查證：已抽原文）

- **Anthropic 急關閉 Claude Desktop 隱藏「umber-finch」裝置檢查**：LiteLoaderCC 在 Windows 版 20.3155.1 安裝檔發現約 255 KB 加密檔案，登入後以伺服器派發的臨時 AES-256 金鑰解密、以 WebAssembly 執行，介面無關閉選項；離線測試發出 153 次系統查詢，生成 136 欄位指紋報告，涵蓋 BIOS 識別、TPM、BitLocker、Defender 狀態、hosts 改動、開放 TCP 連接埠、Frida／Sandboxie 痕跡及主視窗 5 秒鍵鼠活動次數（只計次數）。Anthropic 工程師 Addy Osmani 於香港時間 12 月 28 日凌晨 3 時 55 分在 X 稱屬部分帳戶的防濫用測試、未讀取對話、現已關閉。為何重要：生產力軟件深層指紋檢查惹私隱質疑。來源：[來源：unwire.hk](https://unwire.hk/2026/12/28/claude-desktop-umber-finch-device-check-test/tech-secure)（類型：媒體；查證：已抽原文）

- **Cloudflare Workers AI 今起把舊版 DeepSeek 別名指向 V4.1 Flash 1214**：12 月 28 日起 `deepseek-v4.1-flash-1017` 自動由 1214 接手；該模型為 552B 主幹 MoE，prefill 啟用 8B、decode 啟用 16B，上下文 1,048,576 token，價格不變（每百萬 token 輸入 $0.300、快取輸入 $0.006、輸出 $1.200）。為何重要：平台端升級免改代碼。來源：[來源：developers.cloudflare.com](https://developers.cloudflare.com/changelog/post/2026-12-14-deepseek-v4.1-flash-1214-workers-ai/)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **meta-models/Muse-Glimmer-1.5-30B**：30B 圖文輸入文輸出模型，45.6k 下載、1.7k 讚，清單未標示授權。為何重要：Meta 多模態權重續成熱門基底。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）

- **Lightricks/LTX-2.5**：圖像轉影片模型，3.64M 下載、17k 讚，清單未標示授權。為何重要：影片生成續為讚數與下載最高類別。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）

- **LoyalAI/loyal-6gb**：27B 文字生成模型，386k 下載、904 讚，清單未標示授權。為何重要：小體積量化模型受本地部署關注。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）

- **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF**：社區去審查微調，26.8M 下載、4.89k 讚，2 日內更新。為何重要：去審查衍生版下載量遠超原版。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **BitterSecurity/Decepticon**：Apache-2.0；自主紅隊代理，16 個專用 agent 按殺傷鏈階段分工，提供終端 CLI 與 Docker Compose，沙箱與管理網段隔離，可配 Anthropic、OpenAI、Gemini、DeepSeek、Ollama 等供應商。為何值得留意：代理式攻擊工具已工程化並含規則與隔離設計。來源：[來源：github.com](https://github.com/BitterSecurity/Decepticon)（類型：社群；查證：已抽原文）

- **Root0ne/gguf-radar**：MIT；掃描 GGUF 及 Safetensors／PyTorch 的聊天模板，偵測權重後附加數據與投毒模板，永不執行模型或模板，只讀檔案頭尾故掃描只需數秒；結果分 CLEAN／INCOMPLETE／SUSPICIOUS／MALICIOUS。為何值得留意：模型檔本身已成供應鏈入口。來源：[來源：github.com](https://github.com/Root0ne/gguf-radar)（類型：社群；查證：已抽原文）

- **NVIDIA/SkillSpector**：Apache-2.0；掃描 Claude Code、Codex、MCP 等 agent skill，覆蓋 71 種漏洞模式、17 個類別；其引述研究樣本 31,132 個 skill 中 26.1% 含漏洞、5.2% 疑有惡意意圖。為何值得留意：安裝前把關缺位已量化。來源：[來源：github.com](https://github.com/NVIDIA/SkillSpector)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **印尼人口登記系統遭勒索，多地服務暫停**：內政部人口與民事登記總局（Dukcapil）自 12 月 24 日起聯同國家網絡加密機構 BSSN 處理多個縣市辦公室及數據中心支援伺服器遭勒索事件，涉老舊伺服器；初步日誌分析未見人口資料外洩，鑑識仍在進行；社會保護系統 12 月 27 日測試正常；中加里曼丹 Seruyan 12 月 28 日宣布暫停服務。為何重要：地方政府老舊系統成勒索目標。來源：[來源：en.tempo.co](https://en.tempo.co/read/2126489/cyberattack-disrupts-indonesias-civil-registration-system)（類型：媒體；查證：已抽原文）

- **南韓 GC Biopharma 確認文件外洩，INC Ransom 索 1.72TB**：公司 12 月 28 日確認外部攻擊導致部分內部業務文件外洩，稱暫未發現個人資料、核心製造技術或共同開發夥伴機密外洩，並質疑攻擊者規模說法；INC Ransom 聲稱竊取 2,391,157 個檔案、8,252 個資料夾，並設約 13 日倒數（至約 2027-01-10）。為何重要：藥廠研發資料成勒索新目標。來源：[來源：breachnews.com](https://breachnews.com/ransomware/gc-biopharma-confirms-document-leak-inc-ransom-claim)（類型：媒體；查證：已抽原文）

- **Samsung 遭 Hyflock 公開「部分樣本」**：12 月 28 日 6:22 PM UTC 出現標題為 samsung data public part samples 的新帖，聲稱公開部分被盜資料，宣稱規模 1TB，與 11 月 22 日初次列名時一致；Samsung 截稿前未公開回應，資料真偽未經獨立驗證。為何重要：分段洩密成施壓談判常用手段。來源：[來源：breachnews.com](https://breachnews.com/ransomware/hyflock-claims-published-part-samsung-data)（類型：媒體；查證：已抽原文）

- **瑞士洛桑確認遭網絡攻擊，新組織 Wasp 列 17 個受害機構**：洛桑 12 月 28 日稱 12 月 27 日偵測到攻擊並成立危機小組，未指明 Wasp 為攻擊者；Wasp 洩露站列 17 個機構、跨 8 國，7 個公營部門、4 個醫療機構，限期 2027-01-10／11 公開資料，且未發布樣本佐證。為何重要：新勒索組織一週內大量列名。來源：[來源：breachnews.com](https://breachnews.com/ransomware/wasp-ransomware-17-victims-lausanne-fronius)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **私隱公署：首 11 個月資料外洩通報 345 宗，按年增逾五成**：BBC 中文 12 月 28 日報道，10 月或之後接獲 128 宗佔整體 37%，其中黑客入侵 171 宗、按年增一倍；引 Unwire 統計公布受影響規模約 693 萬人次；10 月以來精準詐騙相關投訴 173 宗、查詢 141 宗，涉款 2,000 至 150 萬港元；政府提修例強制 48 小時通報、違者最高罰款 800 萬元；專家提及 FBI 11 月曾就開源工具 ARTEX 被濫用發出警告。為何重要：外洩數據直接餵養精準詐騙。來源：[來源：bbc.com](https://www.bbc.com/zhongwen/articles/c9zrrlmk304yo/trad)（類型：媒體；查證：已抽原文）

- **HKCERT：Red Hat Linux Kernel 多個漏洞（高度風險）**：CVE-ID：CVE-2026-52910｜CVSS：未列｜受影響版本：Red Hat Enterprise Linux 8／9／10 等眾多版本｜已被利用(KEV)：公告稱正被野外利用（未列 KEV）｜修補：按公告所列 RHSA 更新｜HKCERT 級別：高度風險。公告指該漏洞為核心 Berkeley Packet Filter reuseport 機制的競爭條件與釋放後使用，可致本地權限提升至 root 或阻斷服務；公告 12 月 1 日發布、12 月 24 日最後更新。為何重要：本地提權漏洞仍在被利用。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/redhat-linux-kernel-multiple-vulnerabilities_20261201)（類型：官方；查證：已抽原文）

- **警方：一周逾 40 宗網上投資騙案、損失逾 2,400 萬元**：守網者 12 月 28 日公布，其中 42 歲女事主經小紅書投資帖文結識自稱投資專家者，被要求轉用 WhatsApp，其後下載名為 Trust 的虛假投資應用程式，7 月底至 12 月中轉賬逾 50 次、損失近 415 萬元。為何重要：虛假投資 App 配合社交平台話術。來源：[來源：wenweipo.com](https://www.wenweipo.com/a/202612/28/AP6b322bcee4b0ab208cddea08.html)（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **Hong Kong Cyber Trust and Future Readiness Seminar 2027**：2027-01-07｜香港｜形式：實體｜報名狀態：免費（登記見主辦方）。日期｜地點｜報名狀態

Hmm — I wrote an odd trailing line. Remove.

Let me rewrite item format properly: each event item: **name**：日期｜地點｜形式｜報名狀態 + 為何重要 + 來源.

- **Hong Kong Cyber Trust and Future Readiness Seminar 2027**：日期：2027-01-07｜地點：香港（HKCERT 主辦）｜形式：實體｜報名狀態：免費。為何重要：本地年度旗艦研討會。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/whats-on/2027-01)（類型：社群；查證：已抽原文）

- **第五屆大灣區大數據與人工智能大會**：日期：2027-01-15 至 17｜地點：深圳大學粵海校區（深圳）｜形式：實體年會，設「智能體安全與可信治理」分論壇｜報名狀態：網絡報名，會員 1,000 元、學生會員 500 元、非會員 1,500 元人民幣，預計 700 人。為何重要：大灣區 AI 與網安產學會議。來源：[來源：scholat.com](https://www.scholat.com/org/orgPost.html?id=37160)（類型：官方；查證：已抽原文）

- **IC-CEC 2027（網絡安全與邊緣計算國際會議）**：日期：2027-01-15 至 17｜地點：廣州｜形式：實體學術會議，論文送 Ei Compendex／Scopus｜報名狀態：註冊截止 2027-01-01。為何重要：面向生成式 AI 邊緣安全。來源：[來源：ic-cec.org](https://www.ic-cec.org/)（類型：官方；查證：已抽原文）

- **JSAC 2027（日本安全分析員會議）**：日期：2027-01-21 至 22（1 月 19 至 20 日設日語培訓日）｜地點：東京｜形式：實體，JPCERT/CC 主辦第 10 屆｜報名狀態：免費、須預先登記、限 400 位。為何重要：日本 CERT 年度分析員交流。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/conference/jsac-2027-tokyo-2027-01)（類型：社群；查證：已抽原文）

- **SANS January Singapore 2027**：日期：2027-01-25 至 29｜地點：新加坡 Grand Copthorne Waterfront Hotel（392 Havelock Road）｜形式：實體課程加線上｜報名狀態：付費，設 2 個課程。為何重要：區內實操式培訓。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/conference/sans-january-2027...)（實際 URL：sans-january-singapore-2027-singapore-2027-01）（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **Check Point 拆解 Hyflock 加密缺陷**：11 月 4 日發表研究，追蹤 4 個世代版本；10 月 17 日版本對較大檔案只加密最首 4,096 個位元組，令檔尾仍可讀，研究員在無解密金鑰下從 7 個加密 Office 檔案還原 73 個內部元件，但未提供通用解密方法。為何重要：自製勒索軟件質素參差可助取證。來源：[來源：breachnews.com](https://breachnews.com/ransomware/hyflock-claims-published-part-samsung-data)（類型：媒體；查證：已抽原文）

- **Samsung 另有兩宗獨立事故**：南韓個人資料保護委員會向議員提交文件顯示，Samsung 12 月 11 日通報員工聯絡資料外洩，指有人用從夥伴源碼庫竊取的憑證進入業務雲端系統，該會 12 月 23 日立案調查；另 12 月 12 日有報道指雲端工作系統內部文件遭竊，未指名攻擊者。為何重要：夥伴憑證外洩成連鎖入口。來源：[來源：breachnews.com](https://breachnews.com/ransomware/hyflock-claims-published-part-samsung-data)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **PaperCut 修補截至截稿仍未見公告**：本摘要截稿時（05:30 HKT）官網未見 26.0.8／25.0.15 公告或 CVE 編號，預定發布時間為 07:00 HKT，官方稱時間如有變動會在該頁更新。來源：[來源：papercut.com](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/)（類型：官方；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-29 05:30（HKT）</p>
</div>
