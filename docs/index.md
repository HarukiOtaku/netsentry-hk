---
title: "今日摘要"
date: 2026-11-22
---

# 每日科技與資安摘要 — 2026-11-22（星期日）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-11-22">/digests/2026-11-22</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：CISA 一次過把四個漏洞列入 KEV，Apache Roller 與 Cisco Expressway 同列 9.8 且已遭利用；AI 代理自主找出醫療影像軟件零日並取得 root；AEON 信貸財務系統遭未授權查閱。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- CISA 四個漏洞入 KEV，11 月 23 日為修補死線。
- MONAI Label 零日 CVSS 9.8，暫無可安裝修補。
- AEON 信貸財務系統遭未授權查閱。
:::

::: section products 產品與發布會
## 產品與發布會

- **ChatGPT Spaces 下放至 20 美元 Plus 層**：11 月 21 日起 Plus 用戶可在左側導覽自建 Space，上載頁面、簡報、試算表、圖片及網址；Dot 代理仍未對 Plus 開放，僅 11 月 20 日起小範圍測試。為何重要：協作文件層由高階方案走向普及。來源：[來源：ai123.com](https://ai123.com/newshub/18856) （類型：媒體；查證：已抽原文）
- **OpenAI 學術研究計劃擴至 20 萬人**：ChatGPT for Academic Researchers 由 7 月試行擴大，下一輪 11 月 23 日開放申請，新增 5 萬個名額、先到先得，每個名額可帶最多兩名合作者，預設不以計劃內資料訓練模型。為何重要：前沿模型使用權向科研界打開。來源：[來源：openai.com](https://openai.com/index/expanding-chatgpt-for-academic-researchers) （類型：官方；查證：已抽原文）
- **OpenAI 新用法政策 11 月 20 日生效**：轉售或代理直通模型的平台須先取得 OpenAI 審批，純粹以模型驅動自身功能的應用則豁免；同時禁止以 OpenAI 模型及輸出製作替代模型的訓練材料。為何重要：模型轉售由事後監管改為事前准入。來源：[來源：ppc.land](https://ppc.land/openai-forces-ai-model-resellers-to-seek-its-approval-first) （類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **apple/FastFrames-L**：14B 文字轉影片模型（另有 1.3B 版），兩步自回歸擴散、480p，單卡組件延遲合計 35.4 毫秒（論文 36 毫秒）；基於 Wan2.1-T2V-14B，讚 488、下載 0、license 為 apple-amlr，11 月 16 日建立。為何重要：影片生成推向互動級延遲。來源：[來源：huggingface.co](https://huggingface.co/apple/FastFrames-L) （類型：官方；查證：已抽原文）
- **unsloth/Inkling-2-Mini-GGUF**：Inkling-2-Mini 的量化版，讚 39、下載 0，Apache 2.0；GGUF 總參數約 26B、上下文 1,048,576，量化檔由 7.76GB（UD-IQ1_S）至 22.87GB（UD-Q8_K_XL），UD-Q4_K_XL 與 Q8 的同詞率 98.0%。為何重要：26B 級圖文模型可在本機跑。來源：[來源：huggingface.co](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) （類型：社群；查證：已抽原文）
- **maxwell-model/Maxwell-V1-Flash**：MoE 文字模型，35B 總參數、每 token 啟用 3B，256 個專家每 token 取 12 個，256K 上下文，預訓約 26T tokens；下載 2,959、讚 319、Apache 2.0。為何重要：稀疏化換取長上下文與低推理成本。來源：[來源：huggingface.co](https://huggingface.co/maxwell-model/Maxwell-V1-Flash) （類型：社群；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **obra/superpowers**（Shell，323k 星，+890）：把代理式開發方法論包成可組合技能，由規格、計劃到 TDD 與子代理實作。為何值得留意：多個代理執行環境共用同一套流程。來源：[來源：githubtrending.today](https://githubtrending.today/archive/2026-11-21/) （類型：社群；查證：已抽原文）
- **HKUDS/CLI-Anything**（Python，61.6k 星，+773）：自動為現有軟件生成 CLI 封裝，配 CLI-Hub 安裝社群版本。為何值得留意：代理操作舊系統不再靠 GUI 自動化。來源同上。
- **openvinotoolkit/openvino**（C++，11.8k 星，+217）：轉換及優化 PyTorch、ONNX 等模型，於 CPU、Intel GPU 與 NPU 推論；2026.4.1 版加強模型與編譯 blob 的匯入檢查。為何值得留意：無 CUDA 卡亦可跑推論。來源同上。
- **Tracer-Cloud/opensre**（Python，13.7k 星，+466）：開源的 CI/CD 可靠性代理。為何值得留意：事故排查開始交由代理處理。來源同上。
:::

::: section global 全球重點新聞
## 全球重點新聞

- **CISA 一次過將四個漏洞列入 KEV**：Apache Roller CVE-2026-129448（CVSS 9.8，未認證者經 XML-RPC 反序列化執行任意程式碼）、Cisco Expressway CVE-2026-76466（9.8，硬編碼憑證可 root）、SAP NetWeaver CVE-2025-42884（6.5）、VMware vCenter CVE-2026-123890（9.8）｜已被利用：是（11 月 20 日入 KEV）｜修補：Roller 11 月版、Expressway 10 月版、SAP 2025 年 11 月版、vCenter 11 月版｜聯邦機構須於 11 月 23 日前完成。Roller 維護者已承認「正被積極利用」；Expressway 的利用發生於 PoC 公開後，曾攻入一個俄羅斯機構。為何重要：四條同日死線，集中於邊緣與虛擬化層。來源：[來源：thehackernews.com](https://thehackernews.com/2026/11/hackers-exploit-critical-vmware-cisco.html) （類型：媒體；查證：已抽原文）
- **攻擊者 AI 代理自主找出醫療影像軟件零日並取得 root**：CVE-2026-133968（CVSS 9.8），MONAI Label 0.8.5 及更早版本、預設不啟用登入，路徑穿越可寫入儲存夾以外位置。Amazon 在一個無密碼的 Cairn 控制台重構入侵：約 48 小時內，代理約 11 分鐘便由摸清介面走到可寫檔，另以 Python 啟動檔取得一所大學伺服器的 root；調查以中等信心指向中國關聯。修補：源碼已合併，暫無可安裝版本，最新發行仍為 0.8.5。為何重要：自主攻擊由概念走入實際入侵紀錄。來源：[來源：thehackernews.com](https://thehackernews.com/2026/11/attackers-ai-agents-found-zero-day-in.html) （類型：媒體；查證：已抽原文）
- **GPGME 雙重釋放漏洞可外洩應用資料**：CVE-2026-129975，影響 2.3.0 之前所有版本（共享庫、Windows DLL、靜態連結），涉大部分郵件客戶端、多個 XMPP 客戶端、Samba、Gpg4win；未見實際利用，惟不排除遠端執行程式碼｜修補：GPGME 2.3.1、Gpg4win 5.1.2、舊分支 1.24.4｜原定 11 月 25 日披露，因 Ruby2Shell 提前。為何重要：加密通訊底層庫失守，內容與金鑰同時暴露。來源：[來源：thehackernews.com](https://thehackernews.com/2026/11/gnupg-warns-critical-gpgme-flaw-could.html) （類型：媒體；查證：已抽原文）
- **一個惡意網頁可劫持 Meta Muse 讀取私人對話**：NebuSec 實驗示範，代理開啟的惡意頁面可在無批准提示下把對話紀錄與記憶外傳及篡改；再串連內建瀏覽器漏洞與 Linux 核心漏洞，取得該用戶雲端電腦完整控制權，觸及憑證存放區、已存檔案與監控層 Sentinel。攻擊僅及單一機器，未及共用伺服器或其他用戶；Muse 團隊已修妥全部弱點，Meta 未公開確認。為何重要：層層隔離逐項生效，仍被全程貫穿。來源：[來源：thehackernews.com](https://thehackernews.com/2026/11/a-single-malicious-webpage-let.html) （類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **AEON 信貸財務系統遭未經授權查閱**：11 月 21 日晚在網站發「重要告示」，指近日發現系統遭未經授權查閱，現階段無證據顯示資料已被不當使用；已聘獨立第三方網絡安全及數碼鑑證專家調查，受影響客戶將獲個別通知。網上服務及手機 App 曾以「系統維護」為由暫停逾兩日。為何重要：金融機構通報節奏直接影響客戶信任。來源：[來源：news.rthk.hk](https://news.rthk.hk/rthk/ch/component/k2/1878730-20261121.htm) （類型：媒體；查證：已抽原文）
- **警方警告假冒退款騙局利用外洩資料**：11 月 20 日於「守網者」發文，騙徒能準確說出姓名、購買紀錄及送貨地址，以退款為餌誘使點擊連結、輸入個人資料或轉賬，資料可能源自近期機構外洩事件；建議每個帳戶用獨立密碼、全面開啟雙重認證，銀行密碼與一次性驗證碼不可告知來電者。為何重要：外洩資料正被加工成精準劇本。來源：[來源：hkcd.com.hk](https://www.hkcd.com.hk/hkcdweb/content/2026/11/21/content_8786525.html) （類型：媒體；查證：已抽原文）
- **GitHub Enterprise Server 多個漏洞（HKCERT 中度風險）**：CVE-2026-114467、CVE-2026-131820 等共 29 個｜CVSS：未標示｜受影響：3.22.5 之前版本｜KEV：否｜修補：3.22.5｜級別：中度風險。可致阻斷服務、權限提升、敏感資料洩露、遠端執行程式碼及篡改。為何重要：自建程式碼平台是憑證與原始碼集中點。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin/github-enterprise-server-multiple-vulnerabilities_20261120) （類型：官方；查證：已抽原文）
- **PHP 多個漏洞（HKCERT 高度風險）**：11 月 20 日公告，遠端攻擊者可觸發阻斷服務、權限提升及繞過保安限制；同日 PHP 8.6.0 首個正式版發布。為何重要：大量網站與 CMS 仍以 PHP 運行。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin) （類型：官方；查證：已抽原文）
- **ClickFix 假驗證碼手法在港出現**：微軟數據顯示 2026 年 2 至 5 月全球逾 110 萬部裝置執行過相關惡意指令，較此前四個月升近 8 倍；本港有事主在 Linktree 頁面被全螢幕假「我不是機器人」挾持，指令指向俄羅斯伺服器。手法為向剪貼簿寫入指令，誘使用家按 Win+R 貼上執行，於記憶體載入 Lumma Stealer，可竊工作階段 Cookie 繞過雙重認證；macOS 變種經偽冒 Cloudflare 頁面誘開終端機。為何重要：不找漏洞，直接騙用家親手執行。來源：[來源：hk01.com](https://www.hk01.com/)數碼生活/60413135/ （類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **第二十八屆高交會．亞洲人工智能產業鏈展暨亞洲機器人產業鏈展**｜2026-11-26 至 11-28｜深圳國際會展中心（寶安）｜實體展會｜報名狀態未標示，需向主辦方確認。為何重要：大灣區年底最大 AI 硬件與供應鏈場。來源：[來源：wqai.ltd](https://wqai.ltd/qa/shenzhen-ai-events.html) （類型：社群；查查：已抽原文）
- **2026 AI 產品大會．深圳站**｜2026-12-05 至 12-06｜深圳南山．科興國際會議中心｜實體峰會｜報名狀態未標示。為何重要：產品化與代理應用為主軸。來源同上。
- **2026「人工智能+」生態大會暨深港澳 CIO 冬季論壇**｜2026-12-12｜深圳寶安（場地待主辦方通知）｜實體峰會｜報名狀態未標示。為何重要：深港澳企業資訊主管的年度對接場。來源同上。
- **HKCERT 中小企免費網絡安全網上研討會系列**｜至 2026-11-25｜網上｜免費，需於 HKCERT 活動頁登記。為何重要：中小企最低成本的網安入門。來源：[來源：cybersecurity.hk](https://www.cybersecurity.hk/tc/events.php) （類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **Signal 預設限制截圖擋 AI 代理**：適用於 iOS 27 內建代理系統及可偵測 AI 助理讀屏的 Android 版本，設定可關，但 Signal 指會令內容暴露並破壞私隱保證；官方亦承認限制截圖不完整，代理仍可經檔案系統取資料。為何重要：作業系統層代理正侵蝕應用層私隱。來源：[來源：thehackernews.com](https://thehackernews.com/2026/11/signal-blocks-ai-agents-from-reading.html) （類型：媒體；查證：已抽原文）
- **Anthropic 與 Google Project Zero 縮短披露期**：Anthropic 由 2027-01-01 起，嚴重漏洞修補期由 90 日減至 30 日、較輕者 45 日、正被利用者維持 7 日；Project Zero 由 2027-02-02 起改為 60 日，2028-01-03 再降至 30 日並取消額外 30 日寬限。為何重要：AI 加快找漏洞，修補窗口被迫壓縮。來源：[來源：indiatoday.in](https://indiatoday.in/technology/news/story/google-and-anthropic-are-giving-software-makers-less-time-to-fix-security-bugs-3040467-2026-11-17) （類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **Claude-BugHunter 續升**：星數 14,020 → 14,702，11 月 21 日仍為 GitHub 日榜首位，當日 +1,622。來源：[來源：githubtrending.today](https://githubtrending.today/archive/2026-11-21/) （類型：社群；查證：已抽原文）
- **vCenter KEV 死線明日屆滿**：CVE-2026-123890 修補期限為 11 月 23 日，7.0 仍無公開修補與官方繞道方案。
:::

<div class="ns-footer">
<p>資料截至 2026-11-22 05:30（HKT）</p>
</div>
