---
title: "今日摘要"
date: 2026-12-09
---

# 每日科技與資安摘要 — 2026-12-09（星期三）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-09">/digests/2026-12-09</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：微軟 12 月更新修補 1,329 個 CVE，並補上 Exchange 零日；Azure API Management 零日早前被用於竊取客戶憑證，修好漏洞仍要輪換密鑰；HashiCorp 建置系統被入侵，暫停新版本發布；本港宏利 7.5 萬客戶及經紀資料外洩。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 微軟 12 月更新修補 1,329 CVE，補上 Exchange 零日
- HashiCorp 建置系統被入侵，暫停新版本發布
- 宏利 7.5 萬客戶及經紀資料外洩
:::

::: section products 產品與發布會
## 產品與發布會

- **AWS API Portal 統一盤點 API 與 AI 端點**：Amazon API Gateway 新增 API Portal，讀取 API Gateway、ALB 及 CloudFront 的流量與設定，自動建立全組織清單，並辨識哪些是 MCP 伺服器、A2A 伺服器或 LLM 端點；新發現端點先列為 shadow API，再標示缺驗證、限流或 WAF 的設定缺口，亦會找出長期無流量及所屬帳戶已離開組織的 API。覆蓋 32 個區域，但只及 REST API，HTTP 與 WebSocket API 不在範圍；兩組相關 AWS WAF 規則組已一般可用。為何重要：未登記的 MCP 伺服器會現形。來源：[來源：infoq.com](https://www.infoq.com/news/2026/12/aws-api-gateway-api-portal/)（類型：媒體；查證：已抽原文）
- **Strands Box 可直接部署到 Bedrock AgentCore**：AWS 12 月 8 日示範以 AgentCore CLI 把開源 Strands Box 部署到 AgentCore runtime：代理跑在 Box 內、Box 跑在每工作階段獨立的 Firecracker microVM 內，對外流量經 AgentCore gateway，工具憑證留在 microVM 之外；Dogwood 政策逐次檢查檔案路徑、指令、HTTP 請求及 MCP 工具呼叫，亦可放進無對外路由的 VPC。為何重要：代理被入侵亦拿不到憑證。來源：[來源：aws.amazon.com](https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/)（類型：官方；查證：已抽原文）
- **微軟 12 月更新規模破紀錄**：MSRC 12 月 8 日發布 1,329 個自家產品 CVE 修補，Windows 佔 811、Office 220、SQL Server 104、Developer Tools 78、SharePoint Server 43、Exchange Server 16；第三方統計當日修補 1,541 個、105 個嚴重級（其中 78 個遠端執行程式碼）。為何重要：年結前一次過補齊。來源：[來源：msrc.microsoft.com](https://msrc.microsoft.com/update-guide/en-us/releaseNote/2026-Dec)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Inkling 2 Mini**：Thinking Machines 11 月 20 日發布，Apache 2.0 授權；26.4B 總參數、3.4B 激活（中間 12 層循環三次，每 token 約 5.4B 有效），100 萬 token 上下文，檢查點約 20GB（NVFP4／MXFP8），可跑於 1 部 DGX Spark 或 32GB 以上 Apple Silicon；模型卡稱在 32B 以下組別，DeepSWE、Terminal-Bench v4.0 等代理測試排第一。為何重要：32GB 機可跑代理級模型。來源：[來源：huggingface.co](https://huggingface.co/thinkingmachines/Inkling-2-Mini)（類型：官方；查證：已抽原文）
- **Ternary Bonsai 2.5 27B GGUF**：27.36B 參數壓到每權重 1.76 bit、5.93GB（FP16 版 53.8GB），五項工具呼叫基準平均 77.2，對 FP16 的 77.7；SWE-bench Verified 75.6、Terminal-Bench 2.1 60.1、DeepSWE 27.0；MTP 版本解碼快 1.5–1.8 倍，H200／B200 約 300 tokens/s，可直接跑上游 llama.cpp。為何重要：10GB 以下最強代理模型。來源：[來源：huggingface.co](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)（類型：官方；查證：已抽原文）
- **MiniCPM5-15B-A2.5B**：15B 總參數、2.5B 激活，主打手機端代理；官方稱 iPhone 18 Pro Max 上達 52 tokens/s，限約 3GB 記憶體時 30 tokens/s；2026 年中國數學奧林匹克決賽得 123/126 金牌認證，IMO 自評 32 分（金牌線 29）。為何重要：離線代理落入手機。來源：[來源：huggingface.co](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)（類型：官方；查證：已抽原文）
- **LTX-2.5**：Lightricks 開放權重世界模型，同一管線做文字／圖像／影片生成同步影音，新增多鏡頭生成與擴散影片解碼器；上月下載 3,132,479 次；LTX-2.x 社群授權，年收入 1,000 萬美元以下可免費商用。為何重要：本地影片生成可商用。來源：[來源：huggingface.co](https://huggingface.co/Lightricks/LTX-2.5)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **ChromeDevTools/chrome-devtools-mcp**（TypeScript，62,088 星、單日 +400）：把 Chrome DevTools 交給 coding agent 操作。為何值得留意：代理前端除錯開始標準化。
- **jackwener/OpenCLI**（JavaScript，32,631 星、單日 +576）：把網站變成 CLI，並以已登入的 Chrome 自動化，內建 170 多個站點適配。為何值得留意：已登入工作階段交予代理，權限風險要算清。
- **Infisical/infisical**（TypeScript，31.7K 星、12 月 6 日單日 +513）：開源密鑰、憑證、存取與 AI 代理權限管理平台。為何值得留意：與 HashiCorp 事故同一需求。
來源：[來源：goodinfo.net](https://goodinfo.net/posts/github-trending-2026-12-09-00/) 、[來源：readmex.ai](https://readmex.ai/trending?lang=en)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **Azure API Management 零日被用來偷憑證**：未認證攻擊者發特製請求即可提升權限，對 APIM 做管理操作包括讀寫密鑰；影響 Classic 的 Developer、Basic、Standard、Premium 層，微軟 11 月 19 日已修，但明言不會令已外洩憑證失效，須輪換 APIM 及 Key Vault 內相關密鑰，外媒指事故涉挪威能源企業 Equinor 及 Skagerak Energi。CVE：CVE-2026-139934｜CVSS：9.8｜受影響版本：APIM Classic 四個層級｜已被利用(KEV)？是（12 月 4 日加入，12 月 7 日到期）｜修補版本：雲端修復（11 月 19 日）｜HKCERT 級別：未見公告。為何重要：修好漏洞不等於止血。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/)（類型：媒體；查證：已抽原文；多來源）
- **Entra Connect 與 Windows Narrator 兩個公開零日**：CVE-2026-20961（CVSS 7.2）讓已認證攻擊者由內部 AD 的寫入權限升到 Entra 雲端租戶管理員，即 Syncjacking 手法；CVE-2026-135312（CVSS 6.8）只需有人在鎖機畫面用 Narrator，即可繞過登入限制並以登入畫面帳戶身分執行程式碼，裝置須提供微軟帳戶登入選項。兩者在修補前已公開，微軟評「較不可能被利用」。CVE：CVE-2026-20961、CVE-2026-135312｜CVSS：7.2／6.8｜受影響版本：Entra Connect Sync、Windows Narrator｜已被利用(KEV)？否｜修補版本：12 月 8 日更新｜HKCERT 級別：未見公告。為何重要：雲端身份同步成提權跳板。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/)（類型：媒體；查證：已抽原文）
- **澳洲郵政 500 萬客戶資料外洩**：Australia Post 披露攻擊者取得約 500 萬名客戶資料，不含銀行或信用卡資料，亦不含稅號、護照、車牌等身份證件；已通報澳洲資訊專員公署，服務及產品未受影響。同月澳洲已有多宗：Woolworths 一宗涉 1,400 萬名澳洲人，Coles 亦在調查。為何重要：同月第三宗大型零售外洩。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/australia-post-discloses-data-breach-affecting-5-million-customers/)（類型：媒體；查證：已抽原文）
- **HashiCorp 建置系統遭入侵、暫停新版本**：HashiCorp 12 月 5 日發現 CI 系統有惡意活動，12 月 7 日發出 HCSEC-2026-64，指可能涉及建置、簽署及發布流程所用憑證被未經授權存取，至今未發現已發布的社群或企業版本被篡改；已限制新版本發布並輪換憑證，另列 3 個 IP 及 2 個網域為指標。用戶應以 lock file 鎖定 Terraform 依賴、只從官方 Registry 取得 provider、暫時停止自動升級。為何重要：簽名權限外流可造出「真」假版本。來源：[來源：discuss.hashicorp.com](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)（類型：官方；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **宏利應用程式遭未經授權存取**：宏利 12 月 3 日發現一個並非供客戶直接使用的應用程式被入侵，涉約 68,600 名客戶及 6,500 多名經紀的資料，不含密碼；已通報本港及澳門執法、私隱及監管機構。私隱專員公署 12 月 4 日接報，稱受影响資料類別仍在確認，已展開循規審查。為何重要：內部系統同為資料庫。來源：[來源：std.stheadline.com](https://std.stheadline.com/daily-hongkong/3645062/)（類型：媒體；查證：已抽原文）
- **警方：兩個月 68 宗入侵、攻擊 AI 化**：警方網絡安全及科技罪案調查科指 10 至 11 月處理約 68 宗系統入侵及勒索軟件事故，接近今年首 9 個月約 69 宗的總和；代理式人工智能令攻擊可全天候自動運作，受襲機構不足十分之一資料在暗網流出，黑客更傾向整合後轉售作精準詐騙。為何重要：攻擊速度已超人手防守。來源：[來源：std.stheadline.com](https://std.stheadline.com/daily-hongkong/3645062/)（類型：媒體；查證：已抽原文）
- **GovCERT 警報：Junos OS Evolved 漏洞**：政府電腦保安事故協調中心 12 月 8 日發出 A26-12-11，涉 Linux 核心 IPv4 TCP use-after-free，成功利用可致服務被拒或資訊洩漏，修補程式已推出。CVE：CVE-2026-98432｜CVSS：未列｜受影響版本：Junos OS Evolved｜已被利用(KEV)？否｜修補版本：有（依廠商公告）｜HKCERT 級別：未見公告。為何重要：邊緣路由器屬高價值目標。來源：[來源：govcert.gov.hk](https://www.govcert.gov.hk/tc/alerts_detail.php?id=2232)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **香港網安奪旗賽 2026 決賽**｜2027-01-07（賽期至 2027-01-08）｜香港會議展覽中心｜實體｜決賽只限晉級隊伍，同場方案展區免費開放。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hkcert-capture-the-flag-challenge-2026)（類型：官方；查證：已抽原文）
- **MTS-ISAC 亞太海事網絡韌性峰會**｜2027-01-13 至 01-14｜新加坡 PARKROYAL on Beach Road｜實體｜報名開放，一般票 600 美元（會員）／750 美元（非會員），2027-01-01 截止。來源：[來源：mtsisac.org](https://www.mtsisac.org/event-details/maritime-cyber-resilience-summit-in-the-asia-pacific-region-january-13-14-presented-by-the-mts-isac-1)（類型：官方；查證：已抽原文）
- **JSAC 2027 日本保安分析員會議**｜2027-01-21 至 01-22（19、20 日為日語培訓日）｜日本東京｜實體｜免費但須預先登記，限 400 人先到先得。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/conference/jsac-2027-tokyo-2027-01)（類型：社群；查證：已抽原文；主辦為 JPCERT/CC）
:::

::: section misc 其他要點
## 其他要點

- **CISA：五年內 21 個 Exchange 漏洞曾被利用**：其中 14 個亦被勒索集團使用，Exchange Server 連續第七個月有修補。為何重要：Exchange 長期是入侵首選。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/)（類型：媒體；查證：已抽原文）
- **HKCERT 12 月 7 日更新三項公告**：Red Hat Linux 核心、SUSE Linux 核心及 Veeam 產品公告同日更新，三項均列「中度風險」。為何重要：企業底層系統要跟進。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin)（類型：官方；查證：已抽原文）
- **澳洲外洩潮未止**：除 Australia Post，Woolworths 及 Coles 同月先後中招，反映零售與物流業持有的客戶資料已成主要目標。為何重要：行業性風險非單一事故。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/australia-post-discloses-data-breach-affecting-5-million-customers/)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **Exchange OWA 零日已獲修補**：CVE-2026-145693 昨日仍屬「暫無永久修補」，微軟 12 月 8 日隨 12 月更新發布 Exchange Server 累積更新（該月 Exchange 共修 16 個 CVE）；CISA 的聯邦機構期限仍為 12 月 10 日，IE 及 Edge IE 模式不受 CSP 緩解保護的限制亦未改變。CVE：CVE-2026-145693｜CVSS：9.3｜受影響版本：Exchange SE 全部、2016／2019（後兩者已停止支援）｜已被利用(KEV)？是｜修補版本：12 月 8 日累積更新｜HKCERT 級別：未見公告。來源：[來源：msrc.microsoft.com](https://msrc.microsoft.com/update-guide/en-us/releaseNote/2026-Dec)（類型：官方；查證：已抽原文；多來源）
:::

<div class="ns-footer">
<p>資料截至 2026-12-09 05:30（HKT）</p>
</div>
