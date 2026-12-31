---
title: "今日摘要"
date: 2027-01-01
---

# 每日科技與資安摘要 — 2027-01-01（星期五）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2027-01-01">/digests/2027-01-01</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：美五部門點名 P-256、Ed25519 等算法須加速遷向後量子密碼；維珍尼亞州因聖誕網絡攻擊宣布緊急狀態；香港警察招募 App 540 個帳戶遭未授權登入；Thrustmaster 疑遭勒索 200 萬美元。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 美五部門要 P-256、Ed25519 即時棄用，加速轉 PQC
- 維珍尼亞州網絡緊急狀態，SNAP 卡資料被存取
- 港警招募 App 540 帳戶遭未授權登入，已停運
:::

::: section products 產品與發布會
## 產品與發布會

- **美五部門聯合點名 P-256、Ed25519 等算法優先遷往後量子密碼**：ODNI、ONCD、NSA、CISA 與 NIST 12 月 30 日發後續聯合聲明，指前沿 SI 實驗室的數學發現對部分傳統公鑰密碼構成風險，要求加速遷移，最脆弱者為 DSA、已棄用 Diffie-Hellman 群組（如 IKE 22、23、24）與配對密碼學；NIST 同日公布新過渡表：小於 384 位橢圓曲線（含 P-256、Ed25519）即時棄用、2027 年 12 月 31 日後禁用（簽章驗證等例外），2028 年底後 RSA 等棄用，2032 年底後一般禁用；目標為 ML-KEM（FIPS 203）、ML-DSA（FIPS 204）、SLH-DSA（FIPS 205）。為何重要：加密算法退場時間表正式提前。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/news/usg-follow-joint-statement-post-quantum-cryptography)（類型：官方；查證：已抽原文；多來源）

- **CISA 新增四項 KEV：GLPI、CAREL boss、Nu.Validator 均已被利用**：12 月 29 日入列 CVE-2020-15175（Teclib GLPI 檔案／目錄可被外部存取）、CVE-2026-52728（pluginsGLPI GenericObject 程式碼生成控制不當）、CVE-2026-149358（CAREL boss Supervisors 弱認證）、CVE-2026-161211（Validator Nu.Validator 程式碼生成控制不當），CISA 稱基於確有活躍利用。CVE-ID：見上｜CVSS：公告未列｜受影響版本：公告未列｜已被利用(KEV)：是｜修補版本：依各廠商公告｜HKCERT 級別：未見公告。為何重要：GLPI 與 Nu.Validator 廣泛用於企業與開發流程。來源：[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）

- **Ledger Atom 實機上手：899 美元硬件簽署器以獨立安全晶片核批 AI 代理交易**：報道指 Atom 定價 899 美元（約 HK$7,050），預計 2027 年夏季出貨；機內可跑 Android 應用，批核時由獨立安全晶片上的 Ledger OS 接管觸控螢幕供核對簽署；Agent Intent 測試版會執行真實交易，官方建議先以小額資金試行，撤銷授權須先在 Ledger Wallet 取消該代理的帳戶存取權。為何重要：AI 代理付款要有可核對的實體批核點。來源：[來源：unwire.hk](https://unwire.hk/2026/12/31/ledger-atom-ai-agent-payment-approval/tech-secure)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **openbmb/MiniCPM-o-5_5**：36B 參數 any-to-any 多模態模型，熱門清單顯示 702 次下載、763 讚，近日剛更新。為何重要：36B 級全模態模型持續上榜。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）

- **Qwen/Qwen4-35B-A3B**：57B 圖像文字轉文字模型，清單顯示約 62 萬次下載、1.25 萬讚。為何重要：大型開源多模態模型需求居高不下。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **KeygraphHQ/shannon**：網頁應用與 API 的 AI 滲透測試工具，會分析原始碼、找出攻擊向量並實際執行利用以證明漏洞。為何值得留意：AI 自動化漏洞驗證工具直接打入每日熱榜。來源：[來源：github.com](https://github.com/trending?since=daily)（類型：社群；查證：已抽原文）

- **GyulyVGC/sniffnet**：Rust 寫的網絡流量監察工具，44,489 星、單日 70 星。為何值得留意：輕量流量可視化仍是日常自查主力。來源：[來源：github.com](https://github.com/trending?since=daily&spoken_language_code=en)（類型：社群；查證：已抽原文）

- **NVIDIA/Megatron-LM**：分散式預訓練與後訓練框架，18,941 星。為何值得留意：訓練基建熱度反映自建模型需求。來源：[來源：github.com](https://github.com/trending?since=daily&spoken_language_code=en)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **維珍尼亞州福利系統遭攻擊，州政府宣布網絡緊急狀態**：州社會服務部（VDSS）12 月 31 日更新稱，攻擊影響多個系統，包括 CommonHelp 與 Virginia Case Management System，存取到 SNAP EBT 卡資料及部分居民個人資料；CommonHelp 已恢復，其餘網上服務未恢復，1 月 TANF 款項延遲一日發放，當局仍在核實被存取紀錄。為何重要：州級福利系統被攻入，直接影響發款與糧食援助。來源：[來源：dss.virginia.gov](https://www.dss.virginia.gov/security/)（類型：官方；查證：已抽原文）

- **Circle Health Group 遭網絡事故，部分 IT 基建停機**：BBC 報道，該英國私營醫療集團（營運 Ridgeway Hospital、Bath Clinic 等）為保護病人及合作機構關閉部分 IT，醫院照常運作、請病人按原定時間就診，系統恢復無時間表，公司稱仍在了解受影響範圍。為何重要：醫療集團 IT 停機直接威脅預約與病歷供應。來源：[來源：bbc.com](https://www.bbc.com/news/articles/c6rmm38eek9wo)（類型：媒體；查證：已抽原文）

- **（遊戲相關）Thrustmaster 疑遭 WhiteArmor 勒索，涉 34GB、索價 200 萬美元**：組織聲稱由 Guillemot 旗下遊戲周邊品牌 Thrustmaster 的生產及開發平台取得約 34GB 資料，包括 67,462 個客戶帳戶、896 個員工電郵，以及 JWT 簽署金鑰、Azure Blob 儲存金鑰、Dynamics CRM 密鑰與 SendGrid 金鑰；追蹤站 RansomLook 12 月 31 日記錄該條目，限期 2027 年 1 月 19 日公開，公司未有回應，說法未經核實。為何重要：客戶資料與生產密鑰同時外洩風險。來源：[來源：breachnews.com](https://breachnews.com/ransomware/thrustmaster-whitearmor-ransomware-claim)（類型：媒體；查證：已抽原文）

- **Anthropic 預告 2027 年把安全列為首要優先**：行政總裁 Dario Amodei 12 月 31 日表示，公司避過同週攻擊但「誰擋得住誰中招有很大運氣成分」，部分頂尖模型開發人員近月已轉往安全團隊，1 月再擴大；他支持以法律把研究算力與安全標準掛鈎。公司安全路線圖（12 月 18 日更新）要求 7 月 1 日前至少 60% 防護措施完全或近乎完全到位、至少 80% 大致到位，自評只有「中等信心」。為何重要：前沿實驗室把安全排於模型進度之前。來源：[來源：thenextweb.com](https://thenextweb.com/news/amodei-anthropic-security-top-priority-2027)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **香港警察招募 App 約 540 個帳戶遭未經授權登入，警方即時暫停 App**：警方 12 月 30 日下午發現事件，正逐一聯絡用戶核實個人資料，未公布涉及資料種類、發生時段、成因或是否外洩；網絡安全及科技罪案調查科調查中，未發現其他系統受影響，投考人仍可經公務員事務局網站申請。為何重要：政府 App 帳戶被撞入，涉投考者身分與聯絡資料。來源：[來源：unwire.hk](https://unwire.hk/2026/12/31/hong-kong-police-recruit-app-unauthorised-logins/tech-secure/)（類型：媒體；查證：已抽原文）

- **HKTVmall 澄清暗網兜售的逾 200 萬筆「客戶資料」屬偽造**：賣家在地下論壇以 1,100 美元（加密貨幣）叫售，聲稱含姓名、電郵、電話、地址與訂單紀錄；HKTVmall 12 月 31 日比對樣本後指訂單編號、送貨時段、商戶名稱、膠袋收費、客戶等級與免運費門檻均與平台運作不符，公司沒有該些訂單，資料並非源自系統，呼籲勿買勿轉發。為何重要：借品牌名義賣假資料同樣損害公眾信任。來源：[來源：unwire.hk](https://unwire.hk/2026/12/31/hktvmall-fake-customer-data-dark-web/tech-secure)（類型：媒體；查證：已抽原文）

- **HKCERT 今日未見新保安公告**：最新更新仍為 12 月 24 日，最新一筆為 12 月 1 日發布的 Red Hat Enterprise Linux 核心多個漏洞（高度風險），其次為 SUSE Linux 內核（中度風險）與 Ubuntu Linux 核心（高度風險）；最新發布日期為 12 月 23 日的 Microsoft Edge、IBM WebSphere（均中度風險）。為何重要：假期未見新公告，核心漏洞仍待修補。來源：[來源：hkcert.org](https://hkcert.org/tc/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **智賦香江—AI 智能體應用大賽**：日期：報名至 2027-01-03，1 月 3 至 29 日入圍評審、2 月 22 至 28 日復賽、3 月決賽｜地點：香港（決賽場地未公布）｜形式：線上報名及提案評審，設金融商業、醫療健康、教育文創與開放賽道｜報名狀態：接受報名，1 月 3 日截止；特等獎 10 萬港元（1 隊）、一等獎 5 萬（5 隊）。為何重要：本地 AI 智能體公開賽，評分 30% 看重技術創新與安全。來源：[來源：cyberport.hk](https://www.cyberport.hk/file/news/hong-kong-ai-agent-challenge-agents-in-actions/)（類型：官方；查證：已抽原文）

- **AiSP SVRP Awards Ceremony**：日期：2027-01-19｜地點：新加坡 Temasek Polytechnic｜形式：頒獎典禮｜報名狀態：日曆有列，未列費用及截止日期。為何重要：區內安全從業員表揚活動。來源：[來源：aisp.sg](https://aisp.sg/events_2027.html)（類型：社群；查證：已抽原文）

- **ASEAN Bug Bounty**：日期：2027-02-27 至 02-28｜地點：新加坡 Punggol Digital District｜形式：漏洞賞金活動｜報名狀態：日曆有列，未列費用及截止日期。為何重要：東南亞區域性賞金活動。來源：[來源：aisp.sg](https://aisp.sg/events_2027.html)（類型：社群；查證：已抽原文）

- **PDD Cybersecurity Industry Day**：日期：2027-03-01｜地點：新加坡 Punggol Digital District｜形式：業界日｜報名狀態：日曆有列，詳情未列。為何重要：新數碼園區的保安業界聚會。來源：[來源：aisp.sg](https://aisp.sg/events_2027.html)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **WhiteArmor 產業化運作**：BreachNews 引 CloudSEK 報告指，該組織以 Tor 上的附屬面板運作，並為每個受害者建立獨立 Rust 加密器；12 月 25 日對 CSX 的聲明同樣索價 200 萬美元。為何重要：勒索集團模組化分工降低入門門檻。來源：[來源：breachnews.com](https://breachnews.com/ransomware/thrustmaster-whitearmor-ransomware-claim)（類型：媒體；查證：已抽原文）

- **VDSS 提醒市民**：當局表明永遠不會要求民眾提供 EBT 卡號或 PIN，收到索取卡號、PIN 的來電、短訊或電郵不應回應。為何重要：攻擊後針對持卡人的第二波釣魚。來源：[來源：dss.virginia.gov](https://www.dss.virginia.gov/security/)（類型：官方；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

無
:::

<div class="ns-footer">
<p>資料截至 2027-01-01 05:30（HKT）</p>
</div>
