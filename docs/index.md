---
title: "今日摘要"
date: 2026-12-19
---

# 每日科技與資安摘要 — 2026-12-19（星期六）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-19">/digests/2026-12-19</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：LiteLLM 代理五個漏洞可讓任何虛擬金鑰接管管理員；ServiceNow 與 Mitel 漏洞已被利用；Google 及 OpenAI 同日推出 Gemini Helium 與 GPT-Live-1.2；香港醫衞局研究基金系統約 5,000 個帳戶資料受影響，兩間證券行交易系統亦接連出事。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- LiteLLM 代理五個漏洞，任何有效金鑰可接管管理員並偷取模型供應商金鑰
- Gemini Helium 與 GPT-Live-1.2 同日登場，主打速度與全雙工實時視頻
- 醫衞局研究基金系統遭入侵，約 5,000 帳戶受影響，千項紀錄含銀行帳號
:::

::: section products 產品與發布會
## 產品與發布會

- **Gemini Helium 主打高吞吐與平行子代理**：Google DeepMind 12 月 18 日推出 Gemini Helium，定價每百萬輸入 token 1.50 美元、輸出 7.50 美元，上下文 100 萬 token；官方稱預設思考模式下與 Gemini Hydrogen 智能相若，但輸出 token 少逾 40%，Artificial Analysis 智能指數 v5.1 得 55 分（Hydrogen 為 50），Gray Swan 間接提示注入測試 15 次攻擊僅 1.3% 成功（Hydrogen 3.7%）。為何重要：低延遲模型成為代理工作主力。來源：[來源：blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)（類型：官方；查證：已抽原文）
- **OpenAI 推出 GPT-Live-1.2，原生支援全雙工視頻**：12 月 18 日發布，語音模型可同時聽、講、看，實時處理鏡頭或螢幕分享畫面；成為 Plus／Pro／Business／Enterprise 用戶在 ChatGPT 的預設語音模型，Free／Go 用戶用 GPT-Live-1.2 Quip；新增 15 種聲音，ChatGPT 合共 41 種聲音、11 種語言，開發者亦可經 API 使用。為何重要：實時語音助手進入看畫面階段。來源：[來源：openai.com](https://openai.com/index/introducing-gpt-live-1-2/)（類型：官方；查證：已抽原文）
- **Meta 推出 Muse Video 2 與 Muse Image 2**：本週起在 Meta Model API 與 Muse Code 提供；Muse Video 2 生成 4 至 30 秒、720p、帶同步聲音的片段，支援 21:9 至 9:16 六種比例，可續接及修改現有影片；Muse Image 2 支援文字生成圖像及指定範圍的自然語言編輯。為何重要：影音生成直接接上代理工具鏈。來源：[來源：dev.meta.ai](https://dev.meta.ai/resources/blog/build-with-muse-image-2-and-muse-video-2)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **DeepSeek-V4.1-Flash-1214 續居趨勢榜首位**：763B 圖文模型，90.3k 下載、3.75k like。為何重要：榜首連續多日不變。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **Qwen4-35B-A3B 系佔多席**：原版 57B、404k 下載、10.5k like；unsloth GGUF 36.3M 下載、4.28k like；AtomicChat 無審查 GGUF 14.5M／4.22k；ISTA-DASLab GSQ-RCO-GGUF 5.78M／2.46k。為何重要：量化改版下載量遠超原版。來源：同上（類型：官方；查證：已抽原文）
- **ACE-Music-V1-Flash 走高**：文字生成音頻模型，9.94k 下載、1.11k like。為何重要：音頻生成擠入模型榜前列。來源：同上（類型：官方；查證：已抽原文）
- **新上榜模型**：thinkingmachines/Inkling-2-Mini-Base（26B 圖文、10.1k 下載、535 like）與 LoyalAI/loyal-6gb（27B 文字、147k 下載、466 like）。為何重要：小型與新廠模型同受關注。來源：同上（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **mattpocock/skills**：工程師用的代理技能集，351,943 星、29,845 fork、單日 +1,242 星，居趨勢榜首位。為何值得留意：技能檔已成開發者分發單位。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
- **openai/plugins**：OpenAI 外掛倉庫，11,950 星、1,400 fork、單日 +1,117 星。為何值得留意：官方主導代理擴充格式。來源：同上（類型：社群；查證：已抽原文）
- **shanraisshan/claude-code-best-practice**：由 vibe coding 到代理工程的實踐集，73,422 星、7,137 fork、單日 +1,179 星。為何值得留意：方法論與技能同樣被收藏。來源：同上（類型：社群；查證：已抽原文）
- **commaai/openpilot**：支援 300 多款車款的駕駛輔助系統，65,791 星、單日 +715 星。為何值得留意：機器人作業系統持續受注視。來源：同上（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **LiteLLM 代理五個漏洞可接管管理員並偷取 AI 金鑰**：無 CVE 編號｜CVSS 9.9 及 9.8（另有 8.8、8.2、7.5）｜受影響：1.108.33 前、1.109.0 至 1.112.8、1.113.0 至 1.113.6、1.114.0｜已被利用：公告未說明｜修補：1.108.33／1.112.9／1.113.7／1.114.1｜HKCERT 級別：未見。任何虛擬金鑰可把供應商請求指向自控伺服器換取供應商 API 金鑰，並讀取環境變數包括主金鑰；另一路徑經支出日誌注入建立 proxy_admin 再逃出 custom_code 沙盒。為何重要：AI 閘道中招即洩全部模型金鑰。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)（類型：媒體；查證：已抽原文）
- **ServiceNow AI Platform 沙盒逃逸曾被有限利用**：CVE-2026-138442｜CVSS 9.3｜受影響：Zurich／Australia／Brazil 指定 patch 前版本｜已被利用：是（ServiceNow 稱修補前偵測到有限利用）｜修補：按 KB3241765 更新，另修 CVE-2026-133518（6.9）與 CVE-2026-129922（8.7）｜HKCERT 級別：未見。未認證用戶可繞過腳本沙盒執行任意程式碼。為何重要：企業 AI 平台成新攻擊面。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html)（類型：媒體；查證：已抽原文）
- **Mitel 八個漏洞被利用**：CVE-2026-146868（9.9）、CVE-2026-146888（9.0）等八個｜已被利用：是｜修補：MiCollab 10.3 HF1（10.3.0.105）或以上、MiVB SVI R2.1.0.9-6 或以上｜HKCERT 級別：未見。另修補 CVE-2026-155120 與 CVE-2026-155121 兩個 CVSS 10.0 漏洞，未被利用。為何重要：語音會議元件成入侵入口。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html)（類型：媒體；查證：已抽原文）
- **SonicWall SMA 1000 管理介面認證繞過**：CVE-2026-152654｜CVSS 9.8｜受影響：6210／7210／8200v 韌體 12.4.3-03670 及更早 12.4.x｜已被利用：疑似有利用嘗試，未確認｜修補：12.4.3-04052｜HKCERT 級別：未見。未認證者可讀取配置並改安全設定，SSH 可達時或接管系統；由 Anthropic 研究員報告。為何重要：遠端存取閘道再成目標。來源：[來源：securityweek.com](https://www.securityweek.com/sonicwall-fixes-sma-1000-flaw-after-suspected-attacks)（類型：媒體；查證：已抽原文）
- **Apache Traffic Server 修補 39 個漏洞**：CVE-2026-150577 與 CVE-2026-150543（CVSS 3.1 為 10.0）、CVE-2026-150536（9.3）｜受影響：至 9.2.16、10.1.5、10.2.1｜已被利用：未見回報｜修補：9.2.17／10.2.2｜HKCERT 級別：未見。兩個請求走私漏洞可令隱藏請求繞過緩存代理。為何重要：CDN 邊緣設備信任模型受衝擊。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/apache-traffic-server-patches-39.html)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **醫衞局研究基金秘書處系統遭未經授權取用**：12 月 2 日偵測到可疑登入後即時斷網，12 月 14 日恢復對外服務；外部顧問 12 月 17 日提交報告，確定約 5,000 個帳戶個人資料受影響（不含身份證號碼），另有約 2,600 名非本地評審員收款資料被查閱，其中約 1,000 項紀錄載有銀行帳戶號碼，局方將通知其餘約 27,000 名用戶。為何重要：政府外判系統管理員權限成弱點。來源：[來源：info.gov.hk](https://www.info.gov.hk/gia/general/202612/18/P2026121800763.htm)（類型：官方；查證：已抽原文）
- **第一上海與鴻昇證券接連公布保安事故**：第一上海指客戶帳戶可能遭未經授權存取；鴻昇確認交易系統遭入侵，已暫停網上平台及手機 App 操作，客戶暫只可電話落單。為何重要：券商交易系統接連中招。來源：[來源：unwire.hk](https://unwire.hk/2026/12/18/first-shanghai-hong-shing-securities-cyber-incidents/tech-secure)（類型：媒體；查證：已抽原文）
- **HKCERT 12 月 18 日連發四份公告**：PHP 多個漏洞（高度風險，影響 8.6.1／8.5.14／8.4.29／8.3.38／8.2.37 前版本）；Google Chrome、Node.js 遠端執行程式碼及 VMware 產品同列中度風險。為何重要：一次過收攏本週修補到本地警示。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **香港網絡安全與未來應變研討會 2027**｜日期：2027-01-07｜地點：香港會議展覽中心 2 樓 S222-S225｜形式：實體，設方案展位及奪旗賽開幕直播｜報名狀態：免費，截止 2027-01-05 中午 12 時。來源：[來源：hkcert.org](https://hkcert.org/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
- **ICCRPPIA 2027（網絡風險、後量子協議與資訊保證會議）**｜日期：2027-02-05 至 06｜地點：香港（場地未列）｜形式：實體及線上｜報名狀態：論文截止 2027-01-04，早鳥 01-06，最後報名 01-16。來源：[來源：scienceglobe.org](https://scienceglobe.org/conferences/international-conference-on-cyber-risk-post-quantum-protocols-and-information-assurance-hong-kong-5th-february-2027)（類型：社群；查證：已抽原文）
- **Smart and Safe AI Workshop（香港總商會）**｜日期：2027-02-16 至 17（18:00 至 21:00）｜地點：香港金鐘統一中心 22 樓 Chamber Theatre｜形式：實體，廣東話，兩晚工作坊｜報名狀態：會員 HK$1,900／非會員 HK$2,200，1 月 18 日前早鳥 HK$1,700。來源：[來源：chamber.org.hk](https://www.chamber.org.hk/en/academy/W270216TD)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **CISA KEV 未見 12 月 18 日新增項目**：目錄最新仍是 12 月 15 日入列的 ONLYOFFICE Workspace（CVE-2026-142119）與 VMware vCenter（CVE-2026-123903），兩者期限為 12 月 18 日。為何值得留意：期限已到，須確認是否完成修補。來源：[來源：cisa.gov](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
- **Vero Security 同日公開 LiteLLM 概念驗證**：研究人員示範把模型回應改寫成工具呼叫，並在自動模式代理執行被注入的指令；公告未表示曾有在野攻擊。為何值得留意：閘道被接管後可再污染下游代理。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **Node.js 本地評級補上**：昨日報告指 Node.js 26.x 遠端執行程式碼漏洞未見本地公告；HKCERT 12 月 18 日發出中度風險公告。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）
- **google-gemini/gemini-skills 星數上升**：由昨日 5,890 星升至 6,529 星，單日 +711 星。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-19 05:30（HKT）</p>
</div>
