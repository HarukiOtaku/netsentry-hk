---
title: "今日摘要"
date: 2026-12-06
---

# 每日科技與資安摘要 — 2026-12-06（星期日）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-06">/digests/2026-12-06</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：OpenAI 與 Anthropic 確認未發布模型發現互聯網加密的數學弱點，並把自身遷移提前至 2027 上半年；TeamCity 與 vBulletin 高危漏洞數日內分別被實際利用及公開利用碼；本港再多兩宗資料外洩。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- OpenAI、Anthropic 確認 AI 發現加密弱點
- TeamCity 認證繞過漏洞披露翌日即被利用
- 都會大學外洩潛在影響升至 67 萬人
:::

::: section products 產品與發布會
## 產品與發布會

- **Google 開放 MedGemma 2**：12 月 3 日發布，建基 Gemma 4，提供 26B 混合專家版（每 token 約 3.8B 激活）與 4B E4B 版，上下文驗證至 128K，採 HAI-DEF 使用條款，支援文字、影像、影片（4B 另有音訊）。為何重要：醫療 AI 由問答走向可推理的臨床工具。來源：[來源：huggingface.co](https://huggingface.co/google/medgemma-2-26B-A4B-it)（類型：官方；查證：已抽原文）
- **Nvidia 稱調校後 NIM profile 提升開放模型吞吐**：12 月 5 日消息，指針對開放權重模型預設參數調校可提高輸出吞吐，惟未公布具體倍數或受測型號。為何重要：推理層調校成為開放模型落地關鍵。來源：[來源：ventureatlas.org](https://www.ventureatlas.org/news/archive/2026-12)（類型：媒體；查證：已抽原文）
- **加州政府機構可免席位費購 ChatGPT Enterprise**：12 月 5 日消息指，加州各機構可按既有採購渠道購入，不另收每席位費用。為何重要：公共部門採購模式開始繞過按人頭計價。來源：[來源：ventureatlas.org](https://www.ventureatlas.org/news/archive/2026-12)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **openbmb/MiniCPM5-15B-A2.5B**：15B 稀疏混合專家（2.5B 激活），主打裝置端代理；官方稱 iPhone 18 Pro Max 解碼 52 tok/s、約 3GB 記憶體下 30 tok/s，並稱在 2026 中國數學奧林匹克決賽取 123/126 金獎認證。Hugging Face 上月下載 6,248 次、686 likes。為何重要：代理模型開始以手機為第一目標。來源：[來源：huggingface.co](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)（類型：官方；查證：已抽原文）
- **PaddlePaddle/PaddleOCR-VL-1.8**：沿用 0.9B 識別模型，換上 PP-DocLayoutV4 版面模型，OmniDocBench v1.6 得 97.44，單張 A100 每秒 4.34 頁，Apache-2.0；頁面顯示下載 17k、435 likes。為何重要：文件解析速度與長尾字元準確度同時提升。來源：[來源：huggingface.co](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8)（類型：官方；查證：已抽原文）
- **Qwen/Qwen4-35B-A3B-FP8**：FP8 版本 57B，頁面顯示下載 36k、464 likes；社群 unsloth GGUF 版 56B、下載 7.42M、1.59k likes。為何重要：量化版本先行，本地部署門檻再降。來源：[來源：huggingface.co](https://huggingface.co/models)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **Niko1221/Strata**（C++）：一鍵在 Windows／Linux／Mac 跑大型模型，支援 Intel、AMD、Nvidia 及 Apple 硬件，51,897 星、單日 +787。為何值得留意：消費級硬件運行大模型趨向一鍵化。
- **jundot/omlx**（Python）：為 Apple Silicon 而設的推理伺服器，具連續批次與 SSD 快取，可從 macOS 選單列管理，24,435 星、單日 +75。為何值得留意：Mac 本機推理開始有正式服務層。
- **unslothai/unsloth**（Python）：本機訓練與運行 LLM 及擴散模型的 UI，支援 GGUF、MLX、Qwen4、DeepSeek-V4.1 等，81,153 星、單日 +175。為何值得留意：微調與推理工具整合成單一介面。
- **cursor/plugins**（TypeScript）：Cursor 外掛規格與官方外掛，21,876 星、單日 +276。為何值得留意：編輯器外掛生態成為代理擴充入口。
來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **OpenAI 與 Anthropic 承認 AI 找出加密弱點**：12 月 5 日聯合聲明稱，兩家研究員在測試未發布模型時「各自」發現保護互聯網的部分加密存在弱點，屬底層數學問題、一直存在，不影響 NIST 後量子標準，亦非即時公眾威脅；兩家已向美國政府報告，並把自身系統遷移由數年後提前至 2027 上半年，關鍵系統更早完成，同時收緊最強模型存取、不公開方法與發現時間線。為何重要：前沿模型開始直接撼動既有密碼學假設。來源：[來源：anthropic.com](https://www.anthropic.com/news/joint-statement-cryptography)（類型：官方；查證：已抽原文；多來源）
- **JetBrains TeamCity 認證繞過被即日利用**：CVE-2026-136858 讓未認證者可經 HTTP(S) 冒充既有 build agent，截取建置內容與 secrets、篡改產物，並可令下游建置執行惡意碼。CVE：CVE-2026-136858｜CVSS：9.1｜受影響版本：所有 TeamCity On-Premises 版本（Cloud 已自動更新）｜已被利用(KEV)？WatchTowr 12 月 3 日在蜜罐網絡觀察到利用，未見列入 KEV｜修補版本：2026.1.7、2026.2.3、2026.3，另提供 2021.2 起免重啟修補外掛｜HKCERT 級別：未見公告。為何重要：CI/CD 一破，供應鏈全線受污染。來源：[來源：securityweek.com](https://securityweek.com/jetbrains-teamcity-vulnerability-exploited-one-day-after-disclosure)（類型：媒體；查證：已抽原文）
- **vBulletin 公開利用碼**：CVE-2026-137330（vBulletin2Shell）為 BBCode 附件設定的 PHP 物件注入，單一未認證請求即可執行系統命令，讀取設定檔與資料庫。CVE：CVE-2026-137330｜CVSS：9.8（3.1）／9.3（4.0）｜受影響版本：6.2.2 PL1 之前、以及未修補的 6.2.3、6.2.4｜已被利用(KEV)？未列入，暫無確認攻擊｜修補版本：6.2.2／6.2.3／6.2.4 之 Patch Level 1｜HKCERT 級別：未見公告。為何重要：自架論壇管理員須即時修補。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/critical-vbulletin-flaw-gets-public.html)（類型：媒體；查證：已抽原文）
- **Azure SAP 控制平面 CVSS 10.0 漏洞**：CVE-2026-133300 屬不當授權（CWE-863），未認證者可經網絡在 Azure Center for SAP Solutions 執行碼；微軟 12 月 3 日公布時已於平台端修妥，客戶無需安裝，亦未見利用、未入 KEV。CVE：CVE-2026-133300｜CVSS：10.0｜受影響版本：平台代管服務（無客戶端版本）｜已被利用(KEV)？否｜修補版本：微軟伺服器端緩解｜HKCERT 級別：未見公告。為何重要：雲端修不到的部分，只能靠事後查證。來源：[來源：zerohunt.ai](https://zerohunt.ai/blog/azure-center-sap-solutions-cve-2026-133300-mitigated)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **都會大學外洩潛在影響約 67 萬人**：校方 12 月 2 日向私隱專員公署補交資料，確認 5,000 多人受影響、潛在受影響約 670,852 人，涉學生編號、身份證或護照號碼、地址、成績與付款紀錄等；已隔離系統、要求重設密碼並聘數碼鑑證。為何重要：通報數字由確認人數擴至潛在人數。來源：[來源：stheadline.com](https://www.stheadline.com/daily-hongkong/3644497/)（類型：媒體；查證：已抽原文）
- **水務署電子申請系統遭入侵**：12 月 5 日公布，系統載約 1,400 個公司或團體用戶的聯絡人姓名及電話，是否有個人資料外洩仍在調查。為何重要：政府外判系統再成入口。來源：[來源：unwire.hk](https://unwire.hk/2026/11/26/hong-kong-data-breach-timeline-2026/tech-secure/)（類型：媒體；查證：已抽原文）
- **八達通外洩涉 60 萬項轉數快資料**：公布詳情指黑客經「轉數快」取得約 60 萬項收款人資料，另有約 700 人的身份證明副本外洩。為何重要：支付連接層外洩影響面極廣。來源：[來源：hk01.com](https://www.hk01.com/)政情/60418463/（類型：媒體；查證：已抽原文）
- **私隱修例 12 月 21 日諮詢立法會**：政府 18 項措施中的修例工作，將於 12 月 21 日提交立法會政制事務委員會，涉強制通報、資料保留時限、直接規管資料處理者及行政罰款；今年上半年黑客入侵導致的外洩事故 58 宗、按年增六成多。為何重要：香港私隱規管由自願走向強制。來源：[來源：hk01.com](https://www.hk01.com/)政情/60418463/（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **網絡安全技術論壇及高峰會 2026**｜2026-12-17 至 2026-12-18｜香港會議展覽中心（17 日會議廳、18 日 S221）｜實體、免費、已開放登記｜完整議程已公布，設 18 場主題演講及 4 場專題討論，涵蓋代理式 AI 治理、AI 監管、後量子 PKI 與網絡保險。來源：[來源：csss.hk](https://www.csss.hk/zh/cybersecurity-symposium-summit-2026-hk/)（類型：官方；查證：已抽原文）
- **香港網絡安全與未來應變研討會 2027**｜2027-01-07｜香港會議展覽中心 2 樓 S222–S230｜實體、免費｜報名至 2027-01-05 中午 12 時，額滿即止｜主題「AI 安全與韌性．領先應對進階威脅」。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
- **香港網安奪旗賽 2026**｜賽期至 2027-01-08｜決賽於香港會議展覽中心｜實體｜報名已截止｜設中學、大專、公開及國際四組，與上述研討會同日開幕。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **歐盟初步認定 Meta 未有效遏制詐騙廣告**：12 月 3 日消息指歐盟就平台詐騙廣告問題作出初步結論。為何重要：監管開始把詐騙廣告視為系統性風險。來源：[來源：ventureatlas.org](https://www.ventureatlas.org/news/archive/2026-12)（類型：媒體；查證：已抽原文）
- **HKCERT「社區AI保安掃描計劃」接受申請**：12 月 1 日起接受本地機構申請，由 HKCERT 統籌並安排 AI 保安掃描。為何重要：中小企可藉外部掃描補自身不足。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event)（類型：官方；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-06 05:30（HKT）；部分條目覆蓋 12 月 3 至 5 日消息。</p>
</div>
