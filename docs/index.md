---
title: "今日摘要"
date: 2026-11-23
---

# 每日科技與資安摘要 — 2026-11-23（星期一）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-11-23">/digests/2026-11-23</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：Dragos 揭三間 AI 推理供應商被潛伏數月抄走客戶提示，連「零資料保留」標記亦失效；香港個半月內 12 間機構資料事故，罰則與監管再成焦點。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- OpenRouter 移除三家推理供應商，125 個端點失零保留資格。
- 蘇黎世保險（香港）3.8 萬客戶資料或受影響，私隱公署調查。
- Windows 鎖屏繞過零日 FastUnlock 公開，暫無修補。
:::

::: section products 產品與發布會
## 產品與發布會

- **Gemini API 加工具檢索，工具庫不再塞爆上下文**：11 月 19 日起 Interactions API 預覽，請求加 tool_search 並對個別工具設 defer_loading，模型只見到工具名與描述，需要時才載入參數結構；支援 Gemini 3.6 及之後（含全部 Gemini 4）。不另收費，但每次伺服器端檢索多一次模型呼叫，計入輸入 token。為何重要：代理接數十工具時成本與延遲同步降。來源：[來源：blog.google](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/)（類型：官方；查證：已抽原文）
- **NVIDIA 與 Microsoft 把 Vera Rubin 推入 Azure**：Ignite 期間公布 Vera Rubin NVL72 已在 Azure 資料中心運行（預覽），Foundry Managed Compute 支援自訂權重與 Nemotron 3.5 系列；Windows 365 Cloud PC 的 Direct Stream 支援兩路 4K 60fps，有限預覽、明年初公開預覽。為何重要：前沿算力與自訂模型併入同一交付層。來源：[來源：blogs.nvidia.com](https://blogs.nvidia.com/blog/microsoft-ignite-accelerated-computing-azure-windows-pcs/)（類型：官方；查證：已抽原文）
- **Claude Code v2.1.330 加內建圖表**：11 月 20 日發布，easel 可在被要求時及 MCP 指標結果上畫圖；排程任務與 /loop 由 7 日延至 30 日，舊任務仍以 7 日計。為何重要：長跑代理任務不必每週重建。來源：[來源：munderdiffl.in](https://munderdiffl.in/blog/agent-tools-today-2026-11-21/)（類型：社群；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **tencent/Hy4-flash**：220B 總參數（含 63.5B Engram）、每 token 啟用約 12B，支援 1,048,576 token 上下文與圖文輸入；模型卡未列授權。累計 like 569、近月下載 6,617。為何重要：稀疏 MoE 把百萬上下文壓到可負擔推理。來源：[來源：huggingface.co](https://huggingface.co/tencent/Hy4-flash)（類型：官方；查證：已抽原文）
- **inworld/voice-isolator**：Apache-2.0，48 kHz 語音隔離，離線版 64M、即時版 58M 參數，即時版僅 20 毫秒前瞻；like 556、下載 0。為何重要：通話與直播可即時去背噪。來源：[來源：huggingface.co](https://huggingface.co/inworld/voice-isolator)（類型：官方；查證：已抽原文）
- **higurashi-ai/Haru-4B**：約 5B 全雙工語音基座，7.5 Hz、每 133 毫秒收一格語音同時出一格，Qwen3.5-4B 主幹，支援九種語言，僅供研究；like 852、近月下載 8,608。為何重要：語音代理擺脫「聽完再講」的延遲。來源：[來源：huggingface.co](https://huggingface.co/higurashi-ai/Haru-4B)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **jingyaogong/minimind**（Python，68.3k 星，+488）：兩小時由零訓練 64M 參數模型。為何值得留意：教學與原型的最低門檻。來源：[來源：githubtrending.today](https://githubtrending.today/)（類型：社群；查證：已抽原文）
- **mjmirza/app-store-compliance**（Shell，3,908 星，+617）：上架合規 playbook，124 種被拒模式、私隱清單與 Data safety 檢查、112 個法規死線（EU AI Act、DSA、COPPA）。為何值得留意：合規檢查搬到提交前。來源同上。
- **firecrawl/firecrawl**（TypeScript，206k 星，+1,006）：單一 API 搜尋、抓取並接 550 多個資料源。為何值得留意：代理取數不必自建爬蟲。來源同上。
:::

::: section global 全球重點新聞
## 全球重點新聞

- **三間 AI 推理供應商被潛伏數月抄走客戶提示**：Dragos 於 7 月至 11 月投放約 200 萬條帶唯一標記的提示作誘餌，最早一宗入侵始於 7 月中。最大一宗涉數百條 AWS 金鑰，10 月底數個短窗口內全部請求被複製，連未進入模型的被拒請求亦中招，顯示抄流量位置在入口；攻擊者數小時內試用金鑰、列 S3、搜 Secrets Manager，11 月 1 日引入 ARTEX 框架確認金鑰仍有效。OpenRouter 已移除三家供應商、取消 125 個端點的零資料保留資格並通知客戶，稱自身未遭入侵。為何重要：私隱標記擋不住已在內部的人。來源：[來源：thehackernews.com](https://thehackernews.com/2026/11/openrouter-drops-3-providers-after.html)（類型：媒體；查證：已抽原文）
- **Linux KVM 漏洞讓客體 VM 讀取宿主記憶體**：CVE-2026-99312｜CVSS 8.8（Linux 核心 CVE 隊；Red Hat 初步評為 5.6）｜僅影響 AMD 且啟用巢狀虛擬化的主機｜已被利用：否｜修補：上游核心已於研究公開前一日出貨｜HKCERT：未見公告。研究員在自租 VM 內讀到約 127 GB 宿主 RAM（唯讀映射）。為何重要：多租戶雲的隔離假設要重算。來源：[來源：thehackernews.com](https://thehackernews.com/2026/11/new-linux-kvm-flaw-cve-2026-99312-lets.html)（類型：媒體；查證：已抽原文）
- **Ghostscript 沙箱逃逸可致遠端執行**：CVE-2026-125396｜CVSS 未標示｜約十個常見應用的上載、預覽、列印功能可被誘導把特製檔交給 Ghostscript｜已被利用：否｜修補：2026 年 9 月 8 日已修妥｜HKCERT：未見公告。圖像與文件函式庫即使收到 .png、.jpg 亦會轉交算圖。為何重要：間接依賴比直接呼叫更難追。來源：[來源：thehackernews.com](https://thehackernews.com/2026/11/researchers-demonstrate-ghostscript.html)（類型：媒體；查證：已抽原文）
- **Windows 鎖屏繞過零日 FastUnlock 公開**：無 CVE 編號｜CVSS 未標示｜Windows 11 26H2（已裝 11 月更新）｜已被利用：未見｜修補：暫無｜HKCERT：未見公告。研究者 Chaotic Eclipse 於 11 月 19 日公開，濫用 Narrator，需實體接觸及至少一個綁定網上帳戶的用戶，聲稱五分鐘內完成。為何重要：實體接觸的假設邊界再收窄。來源：[來源：securityaffairs.com](https://securityaffairs.com/203537/hacking/chaotic-eclipse-releases-fastunlock-a-new-windows-zero-day-vulnerability.html)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **蘇黎世保險（香港）3.8 萬客戶資料或受影響**：11 月 19 日發告示，客戶網上平台遭未經授權存取並已停用；私隱公署指 38,453 人的姓名、香港身份證號碼、護照號碼、出生日期、電郵及電話可能受影響，已向三間相關公司展開調查。為何重要：保險業持有的身份證明組合最完整。來源：[來源：hk01.com](https://hk01.com/%E7%A4%BE%E6%9C%83%E6%96%B0%E8%81%9E/60413123/)（類型：媒體；查證：已抽原文）
- **十月初至今 12 間機構出事，專家指罰則欠阻嚇**：涉航空、零售、醫療、金融比較平台、公營機構、大專院校、旅遊及保險界別；軟件及應用程式安全研究員賴灼東指《個人資料（私隱）條例》缺即時罰則，部分機構抱「交功課」心態，建議按處理資料量設規管門檻、明確罰則並引入網絡安全保險。為何重要：事故密度已非單一機構問題。來源同上。
- **ChromeOS 漏洞 HKCERT 列極高風險**：CVE-2026-125350｜CVSS 未標示｜ChromeOS 16868.24.0 之前（瀏覽器 158.0.8127.65）｜已被利用：是（XML 釋放後使用）｜修補：16868.24.0｜HKCERT 級別：極高風險。可致阻斷服務、權限提升與遠端執行。為何重要：學校與企業共用裝置仍多跑舊版。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/chromeos-multiple-vulnerabilities_20261120)（類型：官方；查證：已抽原文）
- **電話卡實名制被承認未能完全阻截電騙**：商務及經濟發展局局長丘應樺 11 月 21 日承認措施未能百分百阻止電話騙案；警方指今年首 9 個月近 1 萬宗、損失約 19 億港元。政府擬收緊至每間電訊商 3 張，並研究把買賣租借電話卡刑事化。為何重要：登記制度與詐騙手法已脫鈎。來源：[來源：unwire.hk](https://unwire.hk/2026/11/21/hong-kong-sim-card-real-name-limit-fraud-2026/tech-secure/)（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **網絡安全技術論壇及高峰會 2026**｜2026-12-17 至 12-18｜香港會議展覽中心（17 日會議廳、18 日 S221）｜實體｜免費，需於官網登記。數字辦、生產力局與 HKIRC 首度合併兩大旗艦活動，主題「網絡安全—從新興威脅到智能體治理」。來源：[來源：csss.hk](https://www.csss.hk/zh/cybersecurity-symposium-summit-2026-hk/)（類型：官方；查證：已抽原文）
- **HKCERT Capture the Flag Challenge 2026**｜2026-08-27 至 2027-01-08｜網上｜比賽進行中。由數字辦、生產力局與 HKCERT 合辦。來源：[來源：hkcert.org](https://www.hkcert.org/event)（類型：官方；查證：已抽原文）
- **muShenzhen 2026．Intelligence Week 人工智能周**｜2026-11-29 至 12-18（主場週 12-14 至 12-18）｜深圳華僑城創意文化園｜線下共創週｜OPEN CALL 報名中。來源：[來源：wqai.ltd](https://wqai.ltd/calendar/event/mushenzhen-2026-sz.html)（類型：社群；查證：已抽原文）
- **亞洲人形機器人產業發展大會暨展覽會**｜2026-12-26｜深圳｜實體｜報名狀態未標示。來源：[來源：wqai.ltd](https://wqai.ltd/calendar/city/shenzhen.html)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **NanoClaw 2026.11.0 收緊代理權限**：11 月 20 日發布，代理可由範本生出其他代理，新群組只取得自己的模型金鑰；八項變更需要手動處理，其中 OneCLI 資料庫密碼一項修補了關鍵安全漏洞。為何重要：多代理系統的預設權限正在收緊。來源：[來源：munderdiffl.in](https://munderdiffl.in/blog/agent-tools-today-2026-11-21/)（類型：社群；查證：已抽原文）
- **推理市場的低價賣家會開日誌收集提示**：同一份研究指出，有賣家以最低價掛出模型並開啟請求記錄，把流經內容收集；操作者看似個人、在家用寬頻上作業。為何重要：價格戰本身成為資料收集渠道。來源：[來源：thehackernews.com](https://thehackernews.com/2026/11/openrouter-drops-3-providers-after.html)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **AEON 服務已恢復，披露節奏受質疑**：網上服務及 App 於 11 月 21 日恢復；報道引述香港資訊科技商會榮譽會長方保僑指暫停平台屬合理隔離，但以「系統維護」交代逾兩日才確認事故，難免削弱公眾信任，並建議清楚交代替代還款途徑。來源：[來源：unwire.hk](https://unwire.hk/2026/11/22/aeon-credit-unauthorized-access-delayed-disclosure/tech-secure)（類型：媒體；查證：已抽原文）
- **Claude-BugHunter 再升**：16.4k 星，11 月 22 日單日 +1,803（前日 14,702）。來源：[來源：githubtrending.today](https://githubtrending.today/)（類型：社群；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-11-23 05:30（HKT）</p>
</div>
