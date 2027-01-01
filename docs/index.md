---
title: "今日摘要"
date: 2027-01-02
---

# 每日科技與資安摘要 — 2027-01-02（星期六）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2027-01-02">/digests/2027-01-02</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：港安醫院資料外洩擴大至約 161 萬人，醫健通全面暫停連接；HKCERT 指 PaperCut 四個漏洞正被利用；CISA 兩日再列九個 KEV；Bittensor 因後量子遷移庫漏洞損失約 3,600 萬美元。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 港安醫院外洩擴至約 161 萬人，醫健通全線停接
- HKCERT：PaperCut 四漏洞正被利用，高度風險
- Bittensor 失約 3,600 萬美元，涉後量子遷移庫
:::

::: section products 產品與發布會
## 產品與發布會

- **OpenSSH 10.7 發布，修補量「前所未見」並加速棄用傳統密碼學**：項目稱 10.6 至 10.7 兩個半月內的提交量多於整個 2025 年，修補包括具保安影響的問題；此版本是回應傳統密碼學（尤其 256 位素域橢圓曲線）不確定性的首步，將加快遷往後量子密碼並優先棄用安全邊際最低的演算法；維護者指 AI 輔助漏洞發現令部分漏洞由另一研究員獨立發現，未來會更頻密發布。為何重要：AI 搵漏洞令修補節奏被迫加快。來源：[來源：thehackernews.com](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)（類型：媒體；查證：已抽原文）

- **Microsoft 收緊 Windows 驅動簽章**：2027 年下半年起，隨零售 Windows 裝置出貨的生產驅動必須通過 Hardware Lab Kit 測試並由 Windows Hardware Compatibility Program 簽署，證明簽章只保留作測試及預發布驗證；長遠在 2028 年上半年淘汰非隨插即用軟件驅動（防毒、檔案系統 mini-filter 等）的證明簽章。為何重要：驅動屬核心攻擊面，簽章門檻提高。來源：[來源：thehackernews.com](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)（類型：媒體；查證：已抽原文）

- **Matrix 公布 Tachyon 實驗架構，隱藏通訊元數據**：項目負責人 Matthew Hodgson 公布 Tachyon，以端對端加密保護訊息內容，同時隱藏通訊元數據；實驗客戶端已有 Android、iOS、網頁及桌面測試版。為何重要：去中心化通訊補上元數據私隱缺口。來源：[來源：thehackernews.com](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Arcee 開源 426B Neo-Flash-Base**：1 月 1 日發布，稀疏 MoE，每 token 激活 7.04B；以 18 萬億 token、約 19 日、2,016 張 Nvidia GB300 訓練，支援 524,288 token 上下文；同批 Neo-Lite-Base 為 206B（激活 4.07B）、訓練 65 萬億 token；兩者以 OpenMDW-1.1 授權上載 Hugging Face，僅為基礎檢查點，後訓練版未出。為何重要：開放權重旗艦再擴至 426B 級。來源：[來源：chipdispatch.com](https://chipdispatch.com/articles/neo-flash-brings-426b-open-weights-to-hugging-face-after-19-day-run)（類型：媒體；查證：已抽原文）

- **deepseek-ai/DeepSeek-V4.1-Flash-1214 居趨勢清單首位**：763B 圖像文字轉文字模型，頁面顯示約 12.2 萬次下載、4,410 讚，7 日前更新。為何重要：開源多模態旗艦下載量持續領先。來源：[來源：huggingface.co](https://huggingface.co/models?inference_provider=all&sort=trending)（類型：官方；查證：已抽原文）

- **mistralai/NemoChonk-Flash-422B-A24B-Preview**：預覽版稀疏模型，頁面顯示約 5,550 次下載、769 讚，3 日前更新。為何重要：Mistral 加入 400B 級開源競賽。來源：[來源：huggingface.co](https://huggingface.co/models?inference_provider=all&sort=trending)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **AlexsJones/llmfit**：以一個指令找出哪些模型與供應商可在自家硬件運行。為何值得留意：本地模型選型需求持續。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）

- **unslothai/unsloth**：本地運行與訓練 LLM 及擴散模型，支援 GGUF、MLX、Qwen4、DeepSeek-V4.1、Gemma 4、FLUX。為何值得留意：微調工具緊貼新模型。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）

- **huggingface/speech-to-speech**：以開源模型搭建語音代理，14,692 星、1,805 fork，單日 +225 星。為何值得留意：語音代理開源框架熱度上升。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **CISA 兩日新增九個已被利用漏洞**：12 月 30 日一次加入 8 個 KEV，涉 Trellix HX Console 三個（CVE-2026-13403 伺服器端請求偽造、CVE-2026-107101 偽冒繞過認證、CVE-2026-107105 替代路徑繞過認證）、VMware vCenter 指令注入（CVE-2026-149566）及 PaperCut NG/MF 四個；12 月 31 日再加入 HaloPSA 認證繞過（CVE-2026-160777）。CVE-ID：見上｜CVSS：公告未列｜受影響版本：各對應產品｜已被利用(KEV)：是｜修補版本：依各廠商公告｜HKCERT 級別：PaperCut 為高度風險（詳見香港段）。為何重要：多個企業常用系統同時在野被利用。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）

- **Bittensor 被盜約 229,000 TAO（約 3,600 萬美元），源於後量子遷移庫漏洞**：Opentensor Foundation 指攻擊者利用第三方後量子遷移庫 RISC Zero 漏洞（GHSA-2hwm-f3w3-mqh4，用於驗證遷移時的錢包擁有權），控制 6 個帳戶並由其中 5 個轉走約 229,000 TAO，約 91,000 TAO 已追回；涉 12 月 10 日推出的錢包遷移功能，RISC Zero 已於 12 月 15 日披露並修補，但協議開發者至 12 月 30 日攻擊時仍未套用。Chainalysis 指事件與至少六宗近期 DeFi 攻擊相關。為何重要：後量子升級期反成新攻擊面。來源：[來源：thehackernews.com](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)（類型：媒體；查證：已抽原文）

- **LockBit 5.0 聲稱攻入意大利郵政 Poste Italiane，設 1 月 16 日公開期限**：1 月 1 日列入洩漏站，倒數至 1 月 16 日，未展示資料樣本、未列贖金或入侵方式，亦未說明有否加密檔案。該公司稱服務 4,600 萬客戶、12,659 間郵局、約 12 萬員工；11 月 PosteCert 事故與此無已知關連，公司未回應。為何重要：國家級郵政金融機構成勒索目標。來源：[來源：breachnews.com](https://breachnews.com/ransomware/poste-italiane-lockbit-ransomware-claim)（類型：媒體；查證：已抽原文）

- **印度央行建議 2029 年 12 月前完成後量子密碼遷移**：RBI 的 Q-SAFE 委員會提出 21 項建議，要求銀行、支付營運商及金融科技分階段轉向 PQC，並於 2027 年 12 月 31 日前為關鍵系統建立密碼物料清單（CBOM）；報告指「先收集、後解密」風險令加密基建須盡快升級。為何重要：亞洲大型金融市場定下 PQC 時間表。來源：[來源：thehackernews.com](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)（類型：媒體；查證：已抽原文）

- **「指令蟑螂佔位」成 AI 代理供應鏈新缺口**：Bloom Security 指攻擊者可在 AGENTS.md、CLAUDE.md 等代理指令檔留下已失效或從不存在的套件名，待他人註冊；在 858,951 個至少 50 星的公開儲存庫中，找到 54,279 個儲存庫共 158,301 個指令檔，其中 141 個儲存庫引用至少一個今日任何人可註冊的名稱（合共 171 個）。為何重要：AI 代理照指令行事，名稱無人核對。來源：[來源：thehackernews.com](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **港安醫院資料外洩擴大至約 161 萬人，醫健通全線暫停連接**：衞生署指司徒拔道分院病人紀錄系統涉約 646,000 人，荃灣分院診斷影像部系統涉約 965,000 人，12 月 31 日獲院方更新；醫務衞生局暫停港安所有醫療機構與醫健通連接，衞生署要求四周內提交詳細調查報告，必要時可依《私營醫療機構條例》或私院實務守則採取行動。為何重要：醫療紀錄大規模外洩，公立電子病歷通道須切斷。來源：[來源：news.rthk.hk](https://news.rthk.hk/rthk/en/component/k2/1883649-20270101.htm)（類型：媒體；查證：已抽原文）

- **香園圍管制站停車場網上預約系統疑遭網絡攻擊**：政府產業署指 1 月 1 日接獲外判承辦商報告，期間暫停網上服務以全面檢查及施加額外安全措施；承辦商確認系統沒有被入侵，同日傍晚恢復正常，該署已要求加強維護並提交詳細報告，同時通報數字政策辦公室。為何重要：口岸設施外判系統成為攻擊目標。來源：[來源：orientaldaily.on.cc](https://orientaldaily.on.cc/content/)要聞港聞/odn-20270102-0102_00176_042/香園圍管制站停車場預約系統遭網攻（類型：媒體；查證：已抽原文）

- **HKCERT：PaperCut 多個漏洞（高度風險）**：12 月 31 日公告，四個 CVE 正被廣泛利用，涵蓋弱驗證、外部 API 權限檢查不足、掃描資料夾驗證不足及不受信任資料反序列化，可致權限提升、繞過保安限制、資料外洩及遠端執行程式碼。CVE-ID：CVE-2026-94182、CVE-2026-160616、CVE-2026-160618、CVE-2026-160619｜CVSS：公告未列｜受影響版本：Windows／Linux／macOS 全部 PaperCut NG/MF，26.x 至 26.0.7、25.x 至 25.0.14、24.x 或更早｜已被利用(KEV)：是｜修補版本：26.0.8、25.0.15（24.x 或更早須移至 26.0.8，無修補）｜HKCERT 級別：高度風險。為何重要：打印管理軟件常在內網，修補可即時被繞過。來源：[來源：hkcert.org](https://hkcert.org/tc/security-bulletin/papercut-multiple-vulnerabilities_20261231)（類型：官方；查證：已抽原文）

- **金管局全港銀行掃描初步結果：八成通報針對銀行系統**：副總裁阮國恒 12 月 30 日指，掃描以來收到十多宗事故通報，約 80% 攻擊目標為銀行系統，與此前多為第三方供應商被入侵不同；兩宗未授權交易被監控系統及時偵測並撤回或啟動追討，另有一名公司客戶因自身系統被入侵蒙較大損失，數份舊電子銀行帳單外洩；引 CrowdStrike 數據指 7 至 11 月 AI 輔助入侵升 91 倍。同日的專責小組亦發布兩份 AI 網絡風險實務指引及用例集。為何重要：攻擊者由供應鏈轉向直攻銀行。來源：[來源：unwire.hk](https://unwire.hk/2026/12/31/hkma-hong-kong-bank-cybersecurity-scan-results/tech-secure)（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **香港網絡安全與未來應變研討會 2027**：主題「AI 安全與韌性．領先應對進階威脅」，設服務供應商展位及 HKCERT CTF 2026 開幕直播。日期：2027-01-07｜地點：香港灣仔 香港會議展覽中心 2 樓 S222-S225｜形式：實體研討會 09:30–17:00，廣東話配英文術語｜報名狀態：免費，登記名額已滿（原截止 1 月 5 日中午）。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）

- **個人資料收集及保留實務與資料外洩防範及應對研討會**：私隱專員公署香港國際數據私隱學院 x HKCERT 合辦。日期：2027-01-15｜地點：灣仔皇后大道東 248 號大新金融中心 12 樓／網上視像｜形式：研討會 15:30–16:30，粵語｜報名狀態：免費，1 月 14 日 13:00 前登記。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hong-kong-s-first-five-year-plan-seminar-series-hong-kong-international-data-privacy-academy-x-hkcert-seminar-on-best-practices-for-personal-data-collection-and-retention-and-data-breach-prevention-and-response)（類型：官方；查證：已抽原文）

- **社福界應對網絡安全重大事故的危機管理策略與措施研討會**：社聯與香港聖公會福利協會合辦，主題演講、機構個案分享及答問。日期：2027-01-25｜地點：灣仔軒尼詩道 15 號溫莎公爵社會服務大廈 1 樓｜形式：實體研討會 14:00–17:30，廣東話｜報名狀態：全免，1 月 22 日截止。來源：[來源：hkcss.org.hk](https://www.hkcss.org.hk/)（類型：社群；查證：已抽原文）

- **Black Hat Asia 2027**：日期：2027-02-28 至 03-03｜地點：新加坡濱海灣金沙｜形式：培訓及 3 月 2–3 日簡報、Arsenal 工具示範、商業展區｜報名狀態：已開放報名。來源：[來源：blackhat.com](https://blackhat.com/asia/)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **OMPLocker：由 AI 代理執行的人類監督勒索行動**：SOCRadar 指 2026 年 11 月針對印度政府科技供應商的攻擊影響農業機構、州交通公司、電力公司及中東國營鐵路；行動於 11 月 11 至 17 日進行，人類設定目標、AI 代理並行處理由憑證查找到勒索的任務，初始存取為預發布 Apache Superset 的預設密碼。為何重要：勒索分工開始機械化。來源：[來源：thehackernews.com](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)（類型：媒體；查證：已抽原文）

- **Shellpanel 利用 GitHub CI 掃描互聯網**：GitGuardian 指 12 月新一波感染 144 個儲存庫，自 2026 年 7 月累計額外約 700 個；手法是以被入侵 GitHub 帳戶發布惡意 workflow 檔，掃描互聯網漏洞並向攻擊者回報。為何重要：CI 流程成免費掃描基建。來源：[來源：thehackernews.com](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **HKCERT 公告狀態更新**：昨日摘要指未見新公告，HKCERT 已於 12 月 31 日發布 PaperCut 高度風險公告，詳見香港本地段。
:::

<div class="ns-footer">
<p>資料截至 2027-01-02 05:30（HKT）</p>
</div>
