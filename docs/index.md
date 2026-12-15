---
title: "今日摘要"
date: 2026-12-16
---

# 每日科技與資安摘要 — 2026-12-16（星期三）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-16">/digests/2026-12-16</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：CISA 把 VMware vCenter 與 ONLYOFFICE 漏洞列入 KEV；NemesIIS 出現蠕蟲；香港 eClass 遭攻擊，逾千校停用雲端；立會交代網安措施與修例時間表。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- CISA 新增 vCenter 9.8 分與 ONLYOFFICE 兩個已利用漏洞
- NemesIIS 蠕蟲自動掃 74 國，涉 3,066 間機構
- 香港 eClass 遭惡意攻擊，逾千間學校雲端服務暫停
:::

::: section products 產品與發布會
## 產品與發布會

- **OpenAI 推出 Skydive 電腦操作代理**：12 月 14 日推出，官方稱速度較現有 ChatGPT computer use 快逾 10 倍；改以整個桌面即時視像與語音 token 串流，影像及音訊不作保存；macOS ChatGPT 桌面版，Pro 用戶（歐洲經濟區、瑞士、英國除外）及全球 Business Premium 可用。為何重要：電腦操作由截圖輪詢轉為持續串流。來源：[來源：theregister.com](https://www.theregister.com/ai-and-ml/2026/12/15/pack-a-parachute-openai-skydive-aims-to-get-you-jumping-into-agentic-pc-ops/5316574)（類型：媒體；查證：已抽原文）
- **Anthropic 把 Claude Duet 開放至 150 多國付費用戶**：結束研究預覽並移除等候名單，Pro／Max／Ultra／Team 可用，涵蓋 iOS、Android、Mac 及網頁；逾 15,000 個 connector 與插件；付款與刪除等高風險動作仍須批准；歐洲經濟區、英國、瑞士未開放，企業客可申請私測。為何重要：常駐式辦公代理由試用轉正式。來源：[來源：securitybrief.asia](https://securitybrief.asia/story/anthropic-opens-claude-duet-to-paid-users-in-150-countries)（類型：媒體；查證：已抽原文）
- **Anthropic 在韓國與日本推轉售夥伴計劃**：兩地共 9 個初始夥伴，韓國為 Samsung SDS、LG CNS、SK AX、MegazoneCloud，日本為 Classmethod、KDDI iret、NEC、NRI、Serverworks；韓國夥伴經 Amazon Bedrock 提供 Claude；Claude Partner Network 於 2026 年 3 月推出、逾 46,000 間公司，Anthropic 承諾 1 億美元培訓支援。為何重要：企業銷售改由本地整合商帶動。來源：[來源：koreaherald.com](https://www.koreaherald.com/article/10969846)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Hugging Face 榜首 DeepSeek-V4.1-Flash-1214**：圖文 763B、MIT 授權，1 日內 22k 下載、2.79k like；同日上榜有 unsloth 量化 GGUF（748B、32.5k 下載）與約 5 小時前更新的 Uncensored 版（1.97k 下載、360 like）。為何重要：新模型即日帶動量化與改版生態。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **Qwen4-35B-A3B 續居第二**：57B 圖文模型 332k 下載、9.89k like；Uncensored GGUF 12.1M 下載、3.81k like，另新增 sergiogmn 的 Cyber-GGUF（56B、1.24M 下載、560 like）。為何重要：單一模型衍生版本主導排行榜。來源：同上（類型：官方；查證：已抽原文）
- **輕量與語音模型上榜**：CohereLabs/cohere-transcribe-2.0（2B、33.3k 下載、1.08k like）、Nanbeige4.3-3B（4B、14.8k、1.57k）、baidu/Unlimited-SVG（3B、44.1k、3.35k）。為何重要：小模型與語音轉錄需求穩定。來源：同上（類型：官方；查證：已抽原文）
- **12 月 15 日每日論文**：OpenPhysics-Bench（OpenRSI-Physics，以公開物理問題評測自主 AI 研究）、OpenOCRv2（復旦大學）、NexTron（Physion Labs）、CoGrow（PKU-VaLuE-Lab）、香港大學「Cheap to Adapt, Easy to Attack」及香港理工大學 ScaleMore。為何重要：評測重點轉向自主研究與代理安全。來源：[來源：huggingface.co](https://huggingface.co/papers)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **KeygraphHQ/shannon**：自主 AI 滲透測試代理，讀源碼找攻擊路徑並實際執行利用，只報告有可重現 PoC 的漏洞；AGPL-3.0，53,085 星、6,279 fork，需 Docker 及 Node 22 以上，自帶模型金鑰，今日 GitHub trending。為何值得留意：把「無利用即不報告」帶入 CI/CD。來源：[來源：github.com](https://github.com/KeygraphHQ/shannon)（類型：官方；查證：已抽原文）
- **BitterSecurity/Decepticon**：紅隊自主攻擊代理，一週 +5,397 星、總 13.9k（12 月 15 日快照，前日為 11.3k）。為何值得留意：連續多週居 AI 安全倉增星前列。來源：[來源：whatstrending.ai](https://whatstrending.ai/repos)（類型：社群；查證：已抽原文）
- **Infisical/infisical**：開源密鑰、證書、存取與 AI agent 憑證管理平台，一週 +1,049 星、總 34.1k。為何值得留意：代理程式憑證管理需求上升。來源：同上（類型：社群；查證：已抽原文）
- **ThreatDefence/agentic-attack-detections**：針對 ARTEX、Cairn 等 AI 代理攻擊框架的偵測規則、IOC 與雲端誘餌，一週 +669 星、總 2.1k。為何值得留意：防守方開始為 AI 攻擊框架建偵測庫。來源：同上（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **CISA 將 vCenter 與 ONLYOFFICE 漏洞列入 KEV**：CVE-2026-123903｜CVSS 9.8｜受影響：vCenter 及 VMware Cloud Foundation 9.1.x、9.0.x、8.0、5.x 分支｜已被利用：是，12 月 15 日列入 KEV，聯邦期限 12 月 18 日｜修補：9.1.2、9.0.2.0300、8.0 U3m、VCF 5.2.5（VMSA-2026-0011，11 月 24 日，無 workaround，已有公開 PoC）｜HKCERT 級別：未見獨立公告。漏洞在 vmdir 目錄服務，經 LDAP 可繞過驗證並建立管理員帳戶。同批 CVE-2026-142119 為 ONLYOFFICE Workspace 在 Linux／Mono 的 ViewState 完整性驗證不足，未授權可執行命令，12.9 版修補，Windows 不在範圍。為何重要：控制 vCenter 即控制其下全部虛擬機。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/12/15/cisa-adds-two-known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文；多來源）
- **NemesIIS 出現自我複製蠕蟲**：CVE-2026-142748｜CVSS 9.8｜受影響：.NET Framework 上執行 ASP.NET 的 IIS 伺服器｜已被利用：是（12 月 9 日入 KEV）｜修補：12 月 8 日 .NET Framework 更新及 12 月 10 日緊急 IIS 更新，並輪換 ASP.NET machine key｜HKCERT 級別：未見點名。ESET 命名為 NemesIIS Autohunt：借 Ipdeny 取各國 IP 段，抽 /16 網段以 512 條執行緒掃 80／443 埠，覆蓋 74 國、優先 34 國，訊息用簡體中文故疑為中國來源；Huntress 統計至少 3,395 部伺服器、3,066 間機構受影響；Infrawatch 指攻擊者疑用 ARTEX 框架 13 小時內攻陷 81 部美國政府伺服器。為何重要：由人手利用升級為自動擴散。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/hackers-automate-nemesiis-exploitation-with-self-spreading-malware/)（類型：媒體；查證：已抽原文）
- **Redsys 電商支付網關被入侵**：西班牙支付處理商確認 11 月 30 日偵測到入侵並已控制；當地媒體報道約 500,000 張卡受影響，佔其支付工具 0.34%，外洩資料包括卡號、有效期與 CVV；只涉手動輸入卡資料的買家，實體店、Bizum 及已儲存卡不受影響；公司稱未見相關詐騙，按 GDPR 第 34(3)(b) 條延後公布。為何重要：支付處理商單點失守即危及大量卡資料。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/hackers-breach-redsys-payment-gateway-500-000-credit-cards-exposed/)（類型：媒體；查證：已抽原文）
- **Woolworths 兩宗事故損失約 1.8 億澳元**：12 月 15 日 ASX 公告指第二宗事故自 12 月 8 日起，至 13 日集團銷售損失約 A$180M（約 US$115M），其中澳洲食品約 A$140M；兩週前另一事故涉最多 1,400 萬名澳洲客戶資料；化名 KrimCo 者在 Exploit 論壇聲稱持 90GB、逾 1,000 萬人資料，索價 US$100,000 至 200,000。為何重要：零售中斷的財務代價開始具體化。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/woolworths-reports-180-million-sales-loss-after-cyberattacks/)（類型：媒體；查證：已抽原文）
- **Barnes & Noble 經服務商 Yotpo 外洩客戶資料**：12 月 14 日通知客戶，評分評論平台 Yotpo 被入侵，涉及姓名、電郵、部分電話與訂單資料，不含支付資料；公司警告可能出現提及訂單的釣魚訊息，並把 Barnes & Noble Press 下架。為何重要：第三方行銷平台成零售資料外洩入口。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/barnes-and-noble-discloses-data-breach-exposing-customer-info/)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **eClass 遭惡意攻擊，逾千間學校暫停雲端服務**：12 月 15 日 eClass 向學校發通告，稱 12 月 14 日遭惡意攻擊，雲端服務全日暫停，恢復時間視乎保安檢查；使用校本伺服器的學校被強烈建議下線。全港逾 1,000 間幼稚園、小學、中學及特殊學校使用，平台載有學生姓名及相片，有校長稱改用人手點名、家長通告須暫緩。為何重要：單一校園平台事故可同時拖垮千校日常運作。來源：[來源：news.tvb.com](https://news.tvb.com/tc/1211926-eClass%E9%81%AD%E7%B6%B2%E7%B5%A1%E6%94%BB%E6%93%8A%E9%9B%B2%E7%AB%AF%E6%9C%8D%E5%8B%99%E4%BB%8A%E6%97%A5%E5%85%A8%E6%97%A5%E6%9A%AB%E5%81%9C%E6%96%99%E5%BD%B1%E9%9F%BF%E9%81%8E%E5%8D%83%E9%96%93%E5%AD%B8%E6%A0%A1)（類型：媒體；查證：已抽原文）
- **立法會聯席會議交代網安措施進度**：警方 1 至 11 月處理約 3,628 萬項全球威脅情報，約 167 萬項針對香港（按年升 17%）；私隱專員公署至 11 月底接獲 345 宗外洩通報（按年升 53%），171 宗涉黑客入侵（升逾一倍）；HKCERT 截至 12 月 14 日收到逾 650 宗免費 AI 保安掃描申請，預計三個月內為約 3,000 間中小企及非政府機構掃描；政府明年上半年推「網絡安全防禦計劃」及機構為本網絡安全認證，並於 12 月 21 日就修訂《私隱條例》（強制通報、行政罰款、資料保留時限政策）諮詢政制事務委員會。為何重要：由自願措施轉向認證與立法。來源：[來源：info.gov.hk](https://www.info.gov.hk/gia/general/202612/15/P2026121500321.htm)（類型：官方；查證：已抽原文）
- **HKCERT：Xen 多個漏洞（中度風險）**：CVE-2026-142568｜CVSS：未列｜受影響：Xen 4.13 起（142568）及 4.9 起（CVE-2026-142566、CVE-2026-142567），僅 x86 系統的 HVM 及 PVH guest｜已被利用：公告未列｜修補：依廠方 XSA-549、550、551｜HKCERT 級別：中度風險（12 月 15 日）。可致阻斷服務，Arm 系統及 Xen 4.12／4.8 或之前不受影響。為何重要：虛擬化層阻斷服務可波及同一主機全部 guest。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/xen-multiple-vulnerabilities_20261215)（類型：官方；查證：已抽原文）
- **HKCERT 更新 RedHat 與 SUSE Linux Kernel 公告**：12 月 15 日更新，兩者均為中度風險，可致阻斷服務、權限提升、繞過保安限制、資訊洩露、遠端執行程式碼及資料操控。為何重要：伺服器核心修補易被忽略。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **香港網絡安全與未來應變研討會 2027**｜日期：2027-01-07 09:30–17:00｜地點：香港 灣仔 香港會議展覽中心 2 樓 S222–S225｜形式：實體，免費，須預先網上報名（截止 2027-01-05 12:00）｜主題「AI 安全與韌性．領先應對進階威脅」，同場直播香港網安奪旗賽 2026 開幕典禮，設服務商展位。為何重要：年初旗艦研討會聚焦 AI 安全。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
- **香港網安奪旗賽 2026**｜日期：2026-08-27 至 2027-01-08｜地點：香港（頁面未列場地）｜形式：比賽，設中學、大專、公開及國際四組｜報名狀態：頁面未列，賽事已進行，1 月 8 日結束。由數字政策辦公室、HKPC 及 HKCERT 主辦，第七屆，去年逾 1,000 人參賽。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hkcert-capture-the-flag-challenge-2026)（類型：官方；查證：已抽原文）
- **SANS January Singapore 2027**｜日期：2027-01-25｜地點：新加坡（場地待公布）｜形式：實體＋線上直播｜報名狀態：收費，需向 SANS Institute 報名。為何重要：區內少數一月舉行的實戰培訓。來源：[來源：cybereventsapac.com](https://www.cybereventsapac.com/whats-on/2027-01)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **AI 倉庫增星榜**：12 月 8 至 15 日，stablyai/orca 一週 +19,692 星、wrong-nebula/sculta +13,441、magnitudedev/magnitude +7,922；677 個可量度 AI 倉庫合共 +199,075 星，中位數 +17。為何值得留意：榜單幾乎全為代理工具與本地推論引擎。來源：[來源：whatstrending.ai](https://whatstrending.ai/repos)（類型：社群；查證：已抽原文）
- **Meta 兩個開源模型上榜**：facebook/grog3d（圖轉 3D，4 日前更新、372 like）與 facebook/universal-brain-base（0.1B、44.5k 下載、475 like）。為何值得留意：3D 與小型世界模型進入開源主流。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **Lightricks/LTX-2.5 全榜最多 like**：圖轉影片模型 330 萬下載、15.8k like，19 日前更新。為何值得留意：影片生成仍屬關注度最高模態。來源：同上（類型：官方；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- NemesIIS 由單一受害個案轉為自動化蠕蟲；Huntress 統計 3,395 部伺服器、3,066 間機構，Etherscan 調查仍在進行。
- 香港外洩通報數字更新：私隱專員公署由 339 宗（至 11 月 29 日）更新為 345 宗（至 11 月底）；AI 保安掃描申請由逾 600 宗增至逾 650 宗。
- HKCERT 高風險公告未有新增（F5 多個漏洞仍在列）；新增一項中度風險 Xen 公告。
:::

<div class="ns-footer">
<p>資料截至 2026-12-16 05:30（HKT）</p>
</div>
