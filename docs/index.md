---
title: "今日摘要"
date: 2026-12-20
---

# 每日科技與資安摘要 — 2026-12-20（星期日）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-20">/digests/2026-12-20</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：波蘭兩大能源企業 Orlen 與 Tauron 同日遭網攻，Orlen 確認勒索軟件；Meta 開源 30B 本地代理模型 Muse Glimmer 1.5；香港銀行公會與結算公司同日停站，樹仁大學再洩 7,700 帳戶，政府系統掃描亦見漏洞。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- Orlen 遭勒索軟件攻擊，波蘭多國加油站與燃氣交易一度中斷
- Meta 開源 Muse Glimmer 1.5，30B 可於 32GB 記憶體跑 100 萬上下文
- 香港銀行公會、銀行同業結算 12 月 18 日同日暫停公眾網站
:::

::: section products 產品與發布會
## 產品與發布會

- **Meta 開源 30B 本地代理模型 Muse Glimmer 1.5**：12 月 18 日發布，30B 稠密多模態、Apache 2.0、100 萬 token 上下文，附 INT4／NVFP4 量化與開源 muse-inference 引擎，32GB 記憶體可跑；官方稱 DeepSWE v1.1 由 4.4 升至 74.1，AA 智能指數 34。為何重要：單張消費級顯示卡可跑代理。來源：[來源：research.meta.ai](https://research.meta.ai/blog/muse-glimmer-1-5)（類型：官方；查證：已抽原文）
- **Anthropic 更新 FlashProve 推論證明**：證明吞吐較上版最多高 30 倍（每張 H100 每秒 3,680 token），上下文增至 256,000 token，並新增架構隱藏與安全防護已執行證明。為何重要：可驗證供應商有否偷換模型。來源：[來源：anthropic.com](https://www.anthropic.com/research/progress-on-flashprove)（類型：官方；查證：已抽原文）
- **ChatGPT 語音助理登上 Apple Watch**：手錶版主打個人 AI「dot」，需 watchOS 26 或以上，向 18 歲以上 Plus／Pro／Business 用戶逐步開放。為何重要：代理入口延伸至穿戴裝置。來源：[來源：newsletter.unwire.hk](https://newsletter.unwire.hk/p/hkab-website-suspension-hibor-rates-tma)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Hugging Face 趨勢榜首仍為 DeepSeek-V4.1-Flash-1214**：763B，下載 110k、like 4.03k（前一日為 90.3k／3.75k）。為何重要：榜首多日不變。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **Qwen4-35B-A3B 系佔多席**：原版 57B、424k 下載、10.7k like；unsloth GGUF 37.6M／4.38k；AtomicChat 無審查版 15.2M／4.33k。為何重要：量化改版流量遠超原版。來源：同上
- **新上榜本地代理模型**：Meta Muse-Glimmer-1.5-30B（30B，Apache 2.0）4.65k／727；NVIDIA Nemotron-Labs-Cascade-3-30B-A3B（32B）1.39k／223；Mistral NemoChonk-Nano-95B-A7B 預覽 15.5k／1.71k。為何重要：30B 級本地代理成新戰場。來源：同上
- **論文 nanolize 以代理重寫壓縮程式碼**：重寫 9 個開源庫後平均減 45.3% token，715 項行為檢查全過。為何重要：降低代理讀碼成本。來源：[來源：huggingface.co](https://huggingface.co/papers/trending)（類型：社群；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **0x4m4/hexstrike-ai**：MCP 伺服器讓 AI 代理自動執行 150 多個資安工具，涵蓋滲透測試與賞金自動化；15,667 星、單日 +334。為何值得留意：攻擊性工具被包成代理外掛。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
- **sickn33/agentic-awesome-skills**：3,823+ 個代理技能，供 Claude Code、Codex、Cursor、Gemini CLI 使用；52,075 星。為何值得留意：技能庫成開發者分發單位。來源：同上
- **google/GNM**：參數化人體模型與感知堆疊，先推 GNM Head；2,812 星、單日 +329。為何值得留意：開源 3D 人體資產平台化。來源：同上
- **fastrepl/anarlog**：本地優先 AI 會議筆記（SQLite、BYOK），11,031 星、單日 +598。為何值得留意：敏感會議轉向本地處理。來源：同上
:::

::: section global 全球重點新聞
## 全球重點新聞

- **波蘭 Orlen 與 Tauron 同日遭網攻**：12 月 17 日披露，Orlen 加油站卡支付與電力交易所燃氣交易中斷，波及立陶宛 30 個加油站、斯洛伐克與捷克，煉油廠與電廠正常；12 月 18 日波蘭數字事務部長確認 Orlen 遭勒索軟件。Tauron 兩間零售子公司系統疑遭存取，或涉大量客戶資料；官員稱未確認兩事相關。為何重要：能源業成地緣網攻前線。來源：[來源：therecord.media](https://therecord.media/poland-orlen-tauron-cyber-incidents-disruptions)（類型：媒體；查證：已抽原文）
- **FamilyMart 列印 App 遭未授權存取**：365,303 件印刷編號與預覽縮圖可能外洩，涉 11 月 30 日至 12 月 16 日上傳內容；App 12 月 17 日起停用，系統不持有姓名與付款資料。為何重要：匿名服務仍可洩敏感文件。來源：[來源：family.co.jp](https://www.family.co.jp/info/info_20261218.html)（類型：官方；查證：已抽原文）
- **Acronis Backup for cPanel 兩漏洞入 KEV**：CVE-2026-152070、CVE-2026-152079｜CVSS 8.8｜受影響：Acronis Backup plugin for cPanel & WHM｜已被利用：是，12 月 18 日入 CISA KEV｜修補：build 1.9.3.1039｜美國聯邦限期 2027-01-01｜HKCERT 級別：未見。為何重要：備份外掛成提權跳板。來源：[來源：toller.io](https://www.toller.io/briefings/2026-12-19)（類型：媒體；查證：已抽原文）
- **Kubernetes Cluster API Provider Azure 四漏洞**：CVE-2026-153060、CVE-2026-150035｜CVSS 9.9｜受影響：多租戶管理叢集｜已被利用：未見｜修補：v1.26.3／v1.27.2／v1.28.2｜HKCERT 級別：未見。可跨命名空間讀取其他租戶 Azure 憑證。為何重要：共享叢集租戶隔離失效。來源：同上
:::

::: section hk 香港本地
## 香港本地

- **銀行公會與銀行同業結算同日暫停公眾網站**：12 月 18 日銀行公會發現網站異常即時暫停並加保安措施；HKICL 基於網絡安全短暫停站後恢復，支付系統未受影響，期間可經財資市場公會網站查 HIBOR。為何重要：金融業對外網站接連受壓。來源：[來源：newsletter.unwire.hk](https://newsletter.unwire.hk/p/hkab-website-suspension-hibor-rates-tma)（類型：媒體；查證：已抽原文）
- **樹仁大學 eForm 外洩逾 7,700 個帳戶**：12 月 15 日發現，涉職員、學生、家長、入讀申請者及活動參加者的姓名、電郵、聯絡地址與電話；已通報私隱專員公署及警方、委託獨立專家；該校月初學生資訊系統曾遭入侵。為何重要：同一院校短期兩度中招。來源：[來源：news.rthk.hk](https://news.rthk.hk/rthk/ch/component/k2/1881874-20261217.htm)（類型：媒體；查證：已抽原文）
- **政府高風險系統 AI 掃描已見漏洞**：數字辦稱 12 月起為面向互聯網的高風險系統安排掃描，初步發現漏洞並即時整改，目標 2027 年 2 月底前完成；社區計劃接獲約 700 宗申請，擬覆蓋約 3,000 間機構。為何重要：政府系統同非安全堡壘。來源：[來源：dw-media.tkww.hk](https://dw-media.tkww.hk/epaper/tkp/20261219/A3_Screen.pdf)（類型：媒體；查證：已抽原文）
- **私隱條例修訂 12 月 21 日諮詢立法會**：建議資料使用者 48 小時內通報外洩，行政罰款最高 800 萬元，營業額逾 8,000 萬元者最高為本地營業額一成。為何重要：強制通報與罰則未落地。來源：同上
- **HKCERT 12 月 17 日多份公告**：Cisco、F5 BIG-IP、ONLYOFFICE（CVE-2026-142119 已在野利用）列高度風險；GitLab、IBM WebSphere 中度風險。為何重要：對外服務器每週要清單排查。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **HKCERT Capture the Flag Challenge 2026**｜日期：2026-08-27 至 2027-01-08｜地點：香港｜形式：網絡保安比賽，數字辦、生產力局與 HKCERT 合辦｜報名狀態：賽事進行中，詳見官網。來源：[來源：hkcert.org](https://www.hkcert.org/event)（類型：官方；查證：已抽原文）
- **JSAC 2027**｜日期：2027-01-19 至 22（19–20 訓練日、21–22 會議日）｜地點：日本東京 赤坂 Intercity Conference｜形式：實體｜報名狀態：免費、需預先登記，訓練日 250 名、會議日 400 名。來源：[來源：jsac.jpcert.or.jp](https://jsac.jpcert.or.jp/abstract.html)（類型：官方；查證：已抽原文）
- **Cybersec Asia 2027（暨泰國國際網絡安全週）**｜日期：2027-01-20 至 21｜地點：泰國曼谷 QSNCC｜形式：實體展覽與會議｜報名狀態：開放登記。來源：[來源：cybersec-asia.net](https://cybersec-asia.net/)（類型：官方；查證：已抽原文）
- **JPCERT/CC ICS Security Conference 2027**｜日期：2027-02-10｜地點：日本東京 浅草橋 Hulic Hall｜形式：實體、日語｜報名狀態：免費，報名未開放。來源：[來源：cybereventsapac.com](https://cybereventsapac.com/conference/jpcert-cc-ics-security-conference-2027-tokyo-2027-02)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **（遊戲相關）Konami Style 商店遭入侵**：最多 224 萬帳戶登記資料（2003 年 7 月 24 日至 2026 年 12 月 16 日）與最多 600 萬筆配送紀錄或外洩，涉姓名、出生日期、電話、地址、電郵、購買紀錄與登入 ID；密碼與信用卡資料未受影響。為何重要：23 年客戶資料一次暴露。來源：[來源：bleepingcomputer.com](https://bleepingcomputer.com/news/security/konami-breach-impacts-up-to-224-million-accounts-dating-back-to-2003)（類型：媒體；查證：已抽原文）
- **Quest Diagnostics 外洩 245 萬名病人健康資料**：12 月 18 日消息。為何重要：醫療資料成黑客目標。來源：[來源：toller.io](https://www.toller.io/briefings/2026-12-19)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **Mitel 八個漏洞正式入 CISA KEV**：CISA 12 月 18 日新增 10 項，包括 8 個 Mitel MiCollab 與 2 個 Acronis Backup 漏洞；Mitel 限期 12 月 21 日。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/12/18/cisa-adds-10-known-exploited-vulnerabilities-catalog) 及 [來源：toller.io](https://www.toller.io/briefings/2026-12-19)（類型：官方及媒體；查證：已抽原文；多來源）
- **google-gemini/gemini-skills 由 6,529 升至 7,028 星**，單日 +464。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-20 05:30（HKT）</p>
</div>
