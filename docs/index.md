---
title: "今日摘要"
date: 2026-11-29
---

# 每日科技與資安摘要 — 2026-11-29（星期日）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-11-29">/digests/2026-11-29</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：建造業議會 App 被未經授權存取，或涉約 50 萬名註冊工人資料，成近期最大宗；數字辦向各部門發緊急保安警示，孫東指 AI 令漏洞更快被發現；美國 College Board 確認遭 AI 工具輔助入侵。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 建造業議會 App 或洩 50 萬工人資料
- 數字辦向各決策局發緊急保安警示
- College Board 確認遭 AI 工具入侵
:::

::: section products 產品與發布會
## 產品與發布會

- **中國電信開源 Xing4.1-Preview**：287B 稀疏 MoE，結合 MLA 與 DSA 注意力、原生 100 萬 token 上下文；全程以 8,192 張昇騰 910C 及 MindSpore 訓練，權重已上架 Hugging Face，並提供天翼 MaaS API。為何重要：國產算力訓練路線完整公開。來源：[來源：huggingface.co](https://huggingface.co/XingChen-AGI/Xing4.1-Preview)（類型：官方；查證：已抽原文）
- **Sber 的 GigaChat4-708B-A41B 上榜**：710B 文字生成模型，一日內升至 Hugging Face 熱門榜第 16 位，30 日下載 644 次、145 likes。為何重要：俄語系模型加入開源競賽。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **thinkingmachines/Inkling-2-Mini**：26B 圖文輸入模型，連續 8 日上榜，177k 下載、6.59k likes。為何重要：小體積多模態仍最受關注。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **unsloth/Inkling-2-Mini-GGUF**：3.62M 下載、1.68k likes，量化版下載量約為原版 20 倍。為何重要：本地推理集中於量化檔。來源同上
- **prism-ml/Ternary-Bonsai-2.5-27B-GGUF**：27B 三元量化，474k 下載、727 likes。為何重要：低精度量化續成熱門。來源同上
- **Lightricks/LTX-2.5**：圖生視頻模型，3.09M 下載、13.8k likes，累計 26 日上榜。為何重要：影片生成需求未見降溫。來源同上
（授權：上述列表頁未標示，需逐一核對模型卡）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **mjmirza/app-store-compliance**（Shell，8,524 星，單日 +907）：整理 128 個 App Store 與 Google Play 被拒模式，並追蹤 117 個合規期限（EU AI Act、DSA、COPPA）。為何值得留意：合規知識被打包成代理技能。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
- **Tracer-Cloud/opensre**（Python，16,388 星，+270）：開源的 CI/CD 可靠性代理。為何值得留意：發佈流程自動化擴大攻擊面。來源同上
- **jingyaogong/minimind**（Python，72,536 星，+391）：聲稱兩小時由零訓練 64M 參數模型。為何值得留意：本地訓練門檻再降。來源同上
- **cursor/plugins**（TypeScript，20,163 星，+214）：Cursor 外掛規格與官方外掛。為何值得留意：代理權限邊界由外掛定義。來源同上
:::

::: section global 全球重點新聞
## 全球重點新聞

- **College Board 確認資料外洩**：11 月 28 日確認，攻擊者以 AI 工具在專業帳戶註冊頁找到漏洞，進入建立新帳戶及提交 CSS Profile 的系統，可重設部分用戶密碼並取得姓名、電郵；已暫停新註冊及 CSS Profile 服務，考試分數與試題庫未被存取；同一時間另一間存檔財務資料的第三方供應商亦遭入侵。為何重要：AI 已用於實戰找漏洞。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)（類型：媒體；查證：已抽原文）
- **Cacti 零日公開 PoC，暫無修補**：11 月 26 日公開的「4HTTP2SHELL」只需四個 HTTP 請求即可在啟用 guest 帳戶的伺服器執行命令，研究員未先通報廠方。CVE：未分配｜CVSS：未評分｜受影響：Cacti 1.2.31（更早版本未確認）｜已被利用：暫無報告｜修補：無，建議停用 guest 帳戶並限制網頁介面存取。為何重要：監控平台握有 SNMP 憑證。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution/)（類型：媒體；查證：已抽原文）
- **GitLab 多漏洞，RCE 已有 PoC**：GovCERT 11 月 27 日發高威脅警報，涉多個 CVE。CVE-2026-105437｜CVSS：未公布｜受影響：CE 及 EE 早於 19.6.2、19.5.9、19.4.11｜已被利用：未列 KEV，已有 PoC｜修補：19.6.2、19.5.9、19.4.11｜級別：GovCERT 高威脅（HKCERT 已列公告）。為何重要：版本控制系統一封即全線停擺。來源：[來源：govcert.gov.hk](https://www.govcert.gov.hk/en/alerts_detail.php?id=2217)（類型：官方；查證：已抽原文）
- **Q-Dir 與 DesktopOK 官方渠道被入侵**：AhnLab 證實官方網站下載檔及自動更新均被替換，附 Python 遙控木馬，並以開發者有效數碼簽章簽署；涉 Q-Dir 12.83.0.0、12.84.0.0、12.85.0.0 及 DesktopOK 12.82.0.0、12.85.0.0；木馬內含 1,206 個防毒及 EDR 程序清單。為何重要：簽章有效不等於安全。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)（類型：媒體；查證：已抽原文）
- **NVIDIA 被列勒索軟件洩密站**：Gentlemen 於洩密站列出 NVIDIA 並設倒數至 11 月 28 日，但未提供被竊檔案樣本；NVIDIA 稱未見系統或網絡被入侵，正調查可能受影響的第三方夥伴；該組織聲稱累計逾 1,100 名受害者。為何重要：供應鏈成為勒索切入點。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/nvidia-investigating-gentlemen-ransomware-breach-claims/)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **建造業議會 App 或洩約 50 萬工人資料**：11 月 27 日偵測到 CIC APP 伺服器可疑活動，未經授權人士存取姓名、出生日期、性別、電話及身份證明文件號碼，不涉財務資料；已暫停 App、委聘第三方鑑證、報警並通報私隱公署及數字辦，工地拍卡系統維持正常。為何重要：身份證號碼無法更改。來源：[來源：cic.hk](https://www.cic.hk/content/dam/cic-data/cic/press-release/media/2026/20261128CICAPPPressStatementcFinal.pdf)（類型：官方；查證：已抽原文）
- **數字辦向各部門發緊急保安警示**：11 月 28 日表示已指示各部門優先檢查涉個人及敏感資料的重要系統，要求部門與承辦商切實履行網絡安全責任、強化事故通報機制；並向各決策局及部門發出緊急警示，要求全面檢視所有面向互聯網的系統。為何重要：外判不等於免責。來源：[來源：news.rthk.hk](https://news.rthk.hk/rthk/ch/component/k2/1879606-20261128.htm)（類型：媒體；查證：已抽原文；另見 [來源：hk01.com](https://www.hk01.com/)社會新聞/60415908）
- **孫東：AI 令漏洞更快被發現**：11 月 28 日稱近日網絡攻擊非常嚴重，AI 可迅速找出系統問題及漏洞再展開攻擊，屬很大挑戰，政府與業界須共同研究應對；並預告年底公布「香港新型工業化中長期發展方案」。為何重要：政策重心由發展轉向風險並重。來源：[來源：news.rthk.hk](https://news.rthk.hk/rthk/ch/component/k2/1879599-20261128.htm)（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **網絡安全技術論壇及高峰會 2026**｜2026-12-17 至 2026-12-18｜香港會議展覽中心（17 日 1 樓會議廳、18 日 S221）｜實體｜報名即將開放。數字辦、生產力局與 HKIRC 首度合併兩大旗艦活動，主題為「從新興威脅到智能體治理」。來源：[來源：csss.hk](https://csss.hk)（類型：官方；查證：已抽原文）
- **教師持續專業發展研討會（13）：AI 輔助教與學**｜2026-12-03｜線上 Zoom｜免費｜報名至 2026-12-03 15:00。內容涉本地部署 LLM、RAG 及教學 Guardrails 下的私隱與資訊安全。來源：[來源：info.edcity.hk](https://info.edcity.hk/zh/event/12335)（類型：官方；查證：已抽原文）
- **2026 物聯網產業大會暨第 23 屆慧聰品牌盛會**｜2026-12-15｜深圳龍華希爾頓逸林酒店｜實體｜報名連結已開放。主題「智聯萬物•韌性生長」，設 AI 大模型落地、端側 AI 芯片及供應鏈韌性議題。來源：[來源：cnmobile.prnasia.com](https://cnmobile.prnasia.com/story/557204-1.shtml)（類型：官方新聞稿；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **河套香港園區數據流跨境流動下月啟動**：孫東指會先選試點單位，園區西面跨河橋預計明年中投入運作，年底前另有 5 幢大樓陸續落成，兩幢產業化大樓出租率已達 100%。為何重要：跨境數據安排進入執行階段。來源：[來源：news.rthk.hk](https://news.rthk.hk/rthk/ch/component/k2/1879599-20261128.htm)（類型：媒體；查證：已抽原文）
- **熱門榜被同一模型衍生版佔據**：Inkling-2-Mini 系列至少 5 個變體（GGUF、Uncensored、GSQ-RCO、Strata、abliterated）同時在榜，原版 177k 下載，量化版合計逾 500 萬。為何重要：社群以量化與微調分流需求。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **SmartPLAY 進入調查階段**：數字辦 11 月 26 日接獲康文署通報後，已與康文署及外判承辦商召開緊急會議，要求深入調查、提交報告並全面檢查系統，同時加強監控可疑活動。
- **Drupal CVE-2026-136716 修補期限逼近**：CISA 設定 2026-11-30 為期限，並要求按 BOD 26-04 進行取證檢視。來源：[來源：cisa.gov](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
:::

<div class="ns-footer">
<p>資料截至 2026-11-29 05:30（HKT）</p>
</div>
