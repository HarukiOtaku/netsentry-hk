---
title: "今日摘要"
date: 2026-12-28
---

# 每日科技與資安摘要 — 2026-12-28（星期一）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-28">/digests/2026-12-28</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：AI 加速攻擊成主線：PaperCut 遭 AI 生成多步攻擊，修補今晚 23:00 UTC 推出；Google 為 Gemini 加密碼分析防護；中國逾 50 家第三方支付機構結算帳戶遭 AI 攻擊。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- PaperCut 今晚 23:00 UTC 推 26.0.8／25.0.15 修補
- Google DeepMind 為 Gemini 加密碼分析防護
- 中國逾 50 家第三方支付機構結算帳戶遭 AI 攻擊
:::

::: section products 產品與發布會
## 產品與發布會

- **Google DeepMind 為 Gemini 加密碼分析防護**：12 月 27 日公布，更新生成式 AI 禁用政策，明言不得用模型削弱常用密碼學；已對現行 Gemini 型號 Carbon 與 Neon 推出防護，阻止破解常用加密方案、削弱硬度假設或縮窄複雜度類差距，同時保留後量子遷移、防禦性保安與課堂級密碼學研究。為何重要：前沿實驗室收緊 AI 破解密碼學。來源：[來源：deepmind.google](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini)（類型：官方；查證：已抽原文）

- **PaperCut 預告今晚 23:00 UTC 修補 AI 生成攻擊鏈**：12 月 24 日預告，NG/MF 26.0.8 與 25.0.15 於 12 月 28 日 23:00 UTC（香港時間 12 月 29 日 07:00）推出；官方稱接獲情報機構及 Anthropic 安全研究實驗室通報，複雜 AI 生成多步攻擊正被用於可從互聯網接觸的伺服器；建議先封鎖所有入站連線（含經反向代理）、改經 VPN 管理，並檢查不明管理員帳戶、server/lib-ext 內未安裝插件、server.log 缺失或遭改等跡象；版本 24 或更早無法回溯修補，攻擊鏈涉多個 CVE，編號待隨公告公布。為何重要：修補未出，先要離線止血。來源：[來源：papercut.com](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/)（類型：官方；查證：已抽原文）

- **NVIDIA 開源 NOCA 電腦使用代理框架**：Apache-2.0，13,619 星；以 Go CLI 建立目標虛擬機與 OpenShell 沙箱，Python 代理分規劃、執行、評估三角色，經 HTTPS 控制桌面、瀏覽器與終端，模型供應商憑證留在路由器、不進沙箱。OSWorld 1.0（360 項）配 Claude Opus 5.5 得 88.1% 完全成功率。為何重要：代理安全護欄走向可重現實驗。來源：[來源：github.com](https://github.com/NVIDIA/NOCA)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **mistralai/NemoChonk-Nano-95B-A7B-Preview**：Mistral 5 Nano 系列預覽，圖文輸入文輸出；同系 GGUF 版本標 95B 參數；30 天下載 52.4k、讚 2.94k，授權屬 other（非 OSI）。為何重要：95B 級稀疏預覽模型受關注。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）

- **Qwen/Qwen4-35B-A3B**：57B 參數，Apache-2.0；30 天下載 568k、讚 11.9k，圖文輸入文輸出。為何重要：榜上讚數與下載最廣的開放模型。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）

- **deepseek-ai/DeepSeek-V4.1-Flash-1214**：763B 參數、MIT 授權；30 天下載 236k、讚 5.3k。為何重要：大參數開源權重續保熱度。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）

- **tencent/Hy4.1-flash**：220B 參數，授權屬 other；30 天下載 6.32k、讚 445；配套 DFly2.1 投機解碼草稿器，與稀疏注意力層共用 KV 快取，草稿符號成本與上下文長度無關。為何重要：投機解碼壓低長上下文推理成本。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **Panniantong/Agent-Reach**：MIT，126,493 星；一個 CLI 讓 AI 代理讀取及搜尋 X、Reddit、YouTube、GitHub、Bilibili、小紅書等 14 個渠道，須登入渠道建議用小號，登入態只留本機。README 明確警告 PyPI 上同名 agent-reach 套件非本項目，另列出 agentreach.cfd、agentreach.net 等仿冒網域及「無官方代幣」提醒。為何值得留意：熱門代理工具已成搶註與仿冒目標。來源：[來源：github.com](https://github.com/Panniantong/Agent-Reach)（類型：社群；查證：已抽原文）

- **alibaba/open-code-review**：Apache-2.0，58,943 星；阿里內部 AI 代碼評審 CLI 開源，以確定性流程配 LLM 代理，內建 NPE、執行緒安全、XSS、SQL injection 多語言規則，附 AACR-Bench（50 個開源庫、200 個 PR、1,505 條標註問題）。為何值得留意：把保安規則硬約束引入 LLM 評審。來源：[來源：github.com](https://github.com/alibaba/open-code-review)（類型：社群；查證：已抽原文）

- **pydantic/monty**：以 Rust 寫成、專為 AI 生成代碼而設的 Python 沙箱，今日位列 GitHub trending 榜。為何值得留意：代理執行代碼的隔離問題成熱點。來源：[來源：github.com](https://github.com/trending)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **中國逾 50 家第三方支付機構結算帳戶遭 AI 攻擊**：Caixin 12 月 26 日報導，最新一波在 12 月 24 日晚，攻擊者利用企業內部管理系統（多為金蝶、用友產品）漏洞改動代碼，直接向銀行發出轉帳指令，至少一間損失數百萬元人民幣；監管機構週五發警告要求加強防禦，業界消息指內部預期週末再有攻擊。為何重要：AI 攻擊直達銀行企業直連帳戶。來源：[來源：channelnewsasia.com](https://www.channelnewsasia.com/east-asia/ai-hack-50-chinese-payment-firms-6738096)（類型：媒體；查證：已抽原文）

- **Vodafone 確認少於 25,000 名英國客戶資料外洩**：12 月 22 日發現未經授權存取，涉電郵與聯絡資料、部分支付卡資料、銀行戶口號碼及 sort code、帳戶資料（含近期裝置購買）；不含 PIN、網上銀行登入與密碼；已通報資訊專員辦公室，通訊服務未受影響。為何重要：電訊商內網可直達銀行資料。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/vodafone-data-breach-exposes-banking-details-of-some-uk-customers/)（類型：媒體；查證：已抽原文）

- **Rogers 警告互聯網及電視客戶資料或遭存取**：12 月 20 日發現內部員工系統被第三方未經授權存取，涉安大略、新賓士域及紐芬蘭客戶，可能包括姓名、地址、電郵、電話與 Rogers 帳戶號碼；財務資料、出生日期與密碼未涉；未披露人數，已通報執法部門。為何重要：帳戶號碼便於冒充客服詐騙。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/rogers-warns-of-data-breach-impacting-internet-and-tv-customers)（類型：媒體；查證：已抽原文）

- **美國三機構 12 月 2 日建議加速後量子遷移**：DeepMind 指國家安全局、CISA 與國家網絡總監辦公室 12 月 2 日發出建議，Google 聯同另外七間 AI 及互聯網公司承諾支持遷移。為何重要：AI 密碼分析進展觸發政策級回應。來源：[來源：deepmind.google](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini)（類型：官方；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **HKCERT 窗口內無新公告**：最新仍為 12 月 23 日 IBM WebSphere 及 Microsoft Edge 多個漏洞（兩者中度風險）、12 月 22 日 Apple 產品多個漏洞（高度風險，CVE-2026-145459 正被零星攻擊）。CVE-ID：CVE-2026-145459｜CVSS：未列｜受影響版本：iOS／iPadOS 27.3.1 前版本等｜已被利用(KEV)：是（零星針對性攻擊）｜修補：iOS／iPadOS 27.3.1 等｜HKCERT 級別：高度風險。為何重要：假期公告放緩，高度風險未除。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）

- **友邦香港否認暗網兜售 300 萬客戶資料**：網傳截圖稱有人以 800 美元（約 6,240 港元）兜售約 300 萬名港澳客戶姓名、保單、索償及賬單資料；友邦香港 12 月 25 日稱調查未發現證據支持，已報警；私隱專員公署稱未接獲外洩通報，將主動聯絡機構了解；保安專家提醒客戶如接獲相關訊息應自行經官方渠道核實。為何重要：未經核實聲稱易被用作釣魚話術。來源：[來源：hketime.com](https://hketime.com/news/aia-dark-web-data-claim)（類型：媒體；查證：已抽原文）

- **友邦旗下藍十字保險系統 12 月 16 日遭網絡攻擊**：公司即時暫停所有電子平台及應用程式服務，稱未發現客戶資料遭未經授權存取；報道指暫無證據顯示與上述暗網聲稱有關。為何重要：保險業系統事故接連。來源：[來源：hketime.com](https://hketime.com/news/aia-dark-web-data-claim)（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **香港網絡安全與未來應變研討會 2027**：日期 2027-01-07（09:30–17:00）｜地點：香港會議展覽中心｜形式：實體研討會及展覽，主題「AI 安全與韌性．領先應對進階威脅」，粵語配英文術語｜報名狀態：免費、須預先登記。為何重要：HKCERT 年度旗艦本地研討會。來源：[來源：cybersecurity.hk](https://www.cybersecurity.hk/en/events.php)（類型：官方；查證：已抽原文）

- **HKCERT Capture the Flag Challenge 2026**：日期 2026-08-27 至 2027-01-08｜地點：活動頁未列明｜形式：網絡安全奪旗賽｜報名狀態：賽期至 1 月 8 日屆滿。為何重要：本地大型 CTF 進入最後階段。來源：[來源：cybersecurity.hk](https://www.cybersecurity.hk/en/events.php)（類型：官方；查證：已抽原文）

- **BugHunting Campaign 2026**：日期 2026-09-07 至 2027-02-28｜地點：活動頁未列明｜形式：漏洞獵人計劃｜報名狀態：活動期內，由香港警務處網絡安全及科技罪案調查科與 Cyberbay 主辦。為何重要：警方主導的持續式漏洞獎勵。來源：[來源：cybersecurity.hk](https://www.cybersecurity.hk/en/events.php)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **Anthropic 以 Claude 協助發現 PaperCut 攻擊鏈**：PaperCut 稱 Anthropic 安全研究人員經自身偵測機制發現問題，並以 Claude 識別及在自家實驗室重現潛在 exploit，按協調漏洞披露政策通知。為何重要：AI 實驗室成為防禦側一環。來源：[來源：papercut.com](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/)（類型：官方；查證：已抽原文）

- **修補推出後 24 至 48 小時內即被武器化**：PaperCut 指業界已見自動化機械人反編譯修補並加以武器化，故選擇預先公告讓客戶準備。為何重要：修補到被利用的空窗愈來愈短。來源：[來源：papercut.com](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/)（類型：官方；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **CISA KEV 12 月 23 日 4 項修補期限屆滿**：CVE-2026-125615、CVE-2026-144980（Six Apart Movable Type）與 CVE-2026-156441、CVE-2026-156442（Quantum CatDV）修補期限 12 月 26 日已過，項目仍列於目錄；本窗口未見 CISA 新增 KEV 公告。來源：[來源：cisa.gov](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-28 05:30（HKT）</p>
</div>
