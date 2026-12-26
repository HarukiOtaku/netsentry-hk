---
title: "今日摘要"
date: 2026-12-27
---

# 每日科技與資安摘要 — 2026-12-27（星期日）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-27">/digests/2026-12-27</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：AI 代理攻擊成主線，Orlando Health 遭 ARTEX 攻擊後宣布受控，Frappe Cloud 疑遭自動化入侵竊走 AI 憑證；Coinbase 確認聖誕日漏洞令鏈上流出逾 8,600 萬美元；HKCERT 指蘋果漏洞正被精準利用。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- Orlando Health 遭 AI 工具 ARTEX 攻擊，12 月 26 日宣布受控
- Coinbase 確認聖誕日漏洞，鏈上流出逾 8,600 萬美元
- Kali Linux 2026.4 推出 5 個新工具與 GNOME 51
:::

::: section products 產品與發布會
## 產品與發布會

- **Kali Linux 2026.4 推出**：新增 5 個工具（cryptolyzer、koi、rekono、scrappy、zeditor），升級 GNOME 51，內核由 7.1.5 升至 7.2.15，共 148 項套件更新；NetHunter 新增圓形錶面支援。為何重要：滲透測試主力發行版年度收尾更新。來源：[來源：kali.org](https://www.kali.org/blog/kali-linux-2026.4-release/)（類型：官方；查證：已抽原文）
- **GitHub 秘密掃描加入 Anthropic、Baseten 偵測器**：12 月 26 日生效，可偵測 Anthropic OAuth 存取／刷新 token 與 client secret、Baseten API key、LogicMonitor SCIM token 等；啟用推送保護後默認攔截 Anthropic 密鑰，公開庫發現 Baseten 金鑰會代為通報供應商。為何重要：AI 工具憑證外洩可在推送前攔下。來源：[來源：github.blog](https://github.blog/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/)（類型：官方；查證：已抽原文）
- **Check Point 把 AI 保安政策擴至自研桌面 AI 應用**：12 月 26 日公布，機構可登記內部開發的桌面 AI 應用並取得專屬 App ID，經 Workforce AI Security API 取得 allow／deny／redact 判定並逐筆記錄事件，與第三方 AI 工具共用同一政策框架。為何重要：自建 AI 工具不再在監管範圍外。來源：[來源：blog.checkpoint.com](https://blog.checkpoint.com/product-updates/extend-ai-security-policies-to-your-in-house-desktop-ai-applications/)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **meta-models/Muse-Glimmer-1.5-30B**：Meta Superintelligence Labs 出品，Apache 2.0，約 29.6B 參數，支援 1M+ token 上下文及圖像／視頻輸入，月下載 54,301、讚 1,801。為何重要：30B 級本地部署代理模型。來源：[來源：huggingface.co](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)（類型：官方；查證：已抽原文）
- **zai-org/GLM-5.4**：754B 參數、Loop Transformer 架構，官方稱智力水平可比 2T–3T 參數模型；月下載 11,852、讚 931，授權屬「other」（非 OSI）。為何重要：旗艦開源權重續攻代理編碼。來源：[來源：huggingface.co](https://huggingface.co/zai-org/GLM-5.4)（類型：官方；查證：已抽原文）
- **inclusionAI/Ling-3.3-flash**：560B 總參數／25B 活躍 MoE，支援文字、圖像與視頻輸入、1M token 上下文，官方稱 Artificial Analysis 智能指數由 30 升至 41。為何重要：低活躍參數多模態模型競爭加劇。來源：[來源：huggingface.co](https://huggingface.co/inclusionAI/Ling-3.3-flash)（類型：官方；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **（遊戲相關）0x0funky/agent-sprite-forge**：AI 代理技能把需求轉成 2D 遊戲角色動作、地圖，1.0 版更加入可於瀏覽器玩的遊戲；MIT，共 7,556 星。為何值得留意：把生成美術變成遊戲可用資產。來源：[來源：github.com](https://github.com/0x0funky/agent-sprite-forge)（類型：社群；查證：已抽原文）
- **ccch1mneyyy/dsh-Go**：以手機本機運行 DeepSeek Harness 等編碼代理或遙控電腦，單一介面切換 Claude Code、Codex、Gemini CLI、OpenCode；AGPL-3.0，單日 +2,375 星、共 78,386 星。為何值得留意：非官方 App，iOS／HarmonyOS 版未簽名。來源：[來源：github.com](https://github.com/ccch1mneyyy/dsh-Go)（類型：社群；查證：已抽原文）
- **Gamer92000/echo-dot-assist**：把舊 Amazon Echo 改成本地 Home Assistant 語音衛星，保留 Amazon 喚醒字引擎但阻斷 Alexa 雲端；MIT，單日 +281 星、共 3,850 星。為何值得留意：README 自稱未經審核、安裝須解鎖 bootloader，屬高風險改機。來源：[來源：github.com](https://github.com/Gamer92000/echo-dot-assist)（類型：社群；查證：已抽原文）
- **pingdotgg/t3code**：從任何電腦或手機控制 Claude Code、Codex，新增內建 GitHub Copilot 支援；共 112,557 星，較 12 月 25 日 +1,223。為何值得留意：代理控制面正向手機入口集中。來源：[來源：github.com](https://github.com/pingdotgg/t3code)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **Orlando Health 確認遭 AI 工具 ARTEX 攻擊**：12 月 20 日晚主動下線系統，12 月 26 日稱相信攻擊已受控，須待顧問核實才規劃恢復（含 Epic 電子病歷）；期間醫護改用紙筆、獲准用水印紙處方，Epic 提供 400 部 Chromebook。FBI 11 月曾警告 ARTEX 被用於政府、醫療、科技等行業，12 月再呼籲自動化事故應變。為何重要：AI 代理攻擊足以令醫院停擺數日。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/orlando-health-confirms-ai-powered-artex-cyberattack/)（類型：媒體；查證：已抽原文）
- **Nexi 支付卡資料外洩**：意大利支付集團 Nexi 12 月 10 日偵測到未授權存取，涉約 42,000 宗交易的卡資料，小部分含 CVV；Nexi 稱佔集團全年約 420 億宗交易 0.0001%，已通知意大利私隱監管機構。為何重要：支付商內網被入可直達卡資料。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/nexi-breach-exposes-card-data-from.html)（類型：媒體；查證：已抽原文）
- **Frappe Cloud 跨區憑證被盜**：12 月 23 日入侵雲端伺服器與客戶站點，可能外洩 GitHub token、AI 服務商 API key 等；12 月 26 日大部分儀表板功能恢復，但限制刪除伺服器／站點／備份，客戶須到發證方撤銷憑證。12 月 25 日更新稱自動化行為疑由 AI 代理所致。為何重要：AI 金鑰外洩可被橫向重用。來源：[來源：cyberunfold.com](https://cyberunfold.com/news/frappe-cloud-credential-compromise-december-2026)（類型：媒體；查證：已抽原文）
- **IBM Verify Access 修補 5 個嚴重漏洞**：CVE-2026-17205（CVSS 9.8）影響 Security Verify Access 10.0 至 10.0.9.4 IF1（修於 10.0.9.5）及 Verify Identity Access 11.0 至 11.0.3.2 IF1（修於 11.0.4），另有 CVE-2026-16820（CVSS 9.1）。CVE-ID：CVE-2026-17205、CVE-2026-16820｜CVSS：9.8／9.1｜受影響版本：上述版本範圍｜已被利用(KEV)：未見｜修補：10.0.9.5、11.0.4｜HKCERT：未見公告。為何重要：認證與聯邦登入層可被繞過。來源：[來源：cyberunfold.com](https://cyberunfold.com/news/ibm-verify-access-bulletin-fixes-five-critical-identity-and-authentication-vulnerabilities)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **HKCERT 蘋果產品多個漏洞（高度風險）**：12 月 22 日公告，CVE-2026-145459 正被利用作零星攻擊，Apple 指 iOS 27.3 前版本可能已被用於針對特定個人的極精密攻擊；受影響包括 iOS／iPadOS 27.3.1 前版本、macOS Golden Gate 27.3.1 前版本等。CVE-ID：CVE-2026-114015、CVE-2026-145443、CVE-2026-145459｜CVSS：未列｜已被利用(KEV)：是（零星針對性攻擊）｜修補：iOS／iPadOS 27.3.1 等｜HKCERT 級別：高度風險。為何重要：流動裝置零日已被實戰使用。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin/apple-products-multiple-vulnerabilities_20261222)（類型：官方；查證：已抽原文）
- **保險業至少 7 家資料外洩**：12 月 26 日報導引保險業監管局，截至 12 月初至少 7 家保險公司發生外洩，其中一間醫療表格提交應用影響約 68,000 名客戶及 6,500 名經紀，另一間約 7,200 名客戶的姓名、身份證、健康及索償資料外洩；八達通經轉數快被取得約 60 萬項收款人資料，另有 700 名客戶身份證副本被讀取。報道亦指修例建議違者最高罰款 800 萬元或一成營業額。為何重要：外洩資料直餵精準詐騙。來源：[來源：eastweek.stheadline.com](https://eastweek.stheadline.com/finance/200127/)（類型：媒體；查證：已抽原文）
- **GovCERT 保安警報 A26-12-56：F5 BIG-IP DNS 漏洞**：12 月 24 日發出，CVE-2026-19941｜受影響 17.1.0 至 17.1.3、17.5.0 至 17.5.1｜影響：篡改｜已被利用(KEV)：未見｜修補已推出｜警報級別：保安警報。為何重要：DNS 設備被改可導向流量。來源：[來源：govcert.gov.hk](https://govcert.gov.hk/tc/alerts_detail.php?id=2277)（類型：官方；查證：已抽原文）
- **HKCERT 保安公告：IBM WebSphere 多個漏洞（中度風險）**：12 月 23 日發佈，遠端攻擊者可觸發阻斷服務、繞過保安限制及敏感資料洩露。為何重要：企業應用伺服器假期仍須補丁。來源：[來源：hkcert.org](https://hkcert.org/tc/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **Cybersec Asia 2027**：日期 2027-01-20 至 2027-01-21｜地點：泰國曼谷 Queen Sirikit National Convention Centre｜形式：實體會議與展覽，免費入場｜報名狀態：參觀登記開放。為何重要：主打 CLMVT 與亞太市場。來源：[來源：cybersec-asia.net](https://cybersec-asia.net/visit/)（類型：官方；查證：已抽原文）
- **Maritime Cyber Resilience Summit APAC 2027**：日期 2027-01-13 至 2027-01-14（09:00–17:00 GMT+8）｜地點：新加坡 PARKROYAL on Beach Road｜形式：實體兩日，設港口勒索桌面演練 Operation TIDEBREAK｜報名狀態：1 月 11 日 17:00 截止，票價 US$600–750（另加服務費）。為何重要：海事 OT 保安少有亞太專場。來源：[來源：mtsisac.org](https://mtsisac.org/event-details/maritime-cyber-resilience-summit-in-the-asia-pacific-region-january-13-14-presented-by-the-mts-isac-1)（類型：官方；查證：已抽原文）
- **SECCON 15 電脳会議**：日期 2027-02-20 至 2027-02-21｜地點：日本東京 浅草橋ヒューリックホール＆カンファレンス｜形式：實體 CTF 賽事與工作坊（Day1 10:00–19:00、Day2 10:00–17:00）｜報名狀態：活動頁已開，多數講題與工作坊講者為 TBA，未見公開報名截止。為何重要：日本最大級 CTF 社群年度會師。來源：[來源：seccon.jp](https://www.seccon.jp/15/ep270220.html)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **CISA KEV 窗口內無新增**：目錄顯示共 1,867 項，最新加入仍為 12 月 23 日 4 項（Quantum CatDV 兩項、Movable Type 兩項），修補期限 12 月 26 日已屆滿。為何重要：清單停滯但期限照走。來源：[來源：cisa.gov](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
- **AI 公司官方頁窗口內無新公布**：OpenAI 新聞頁最新為 12 月 23 日、Anthropic 為 12 月 21 日，DeepSeek API 更新最新仍為 12 月 25 日圖像搜尋。為何重要：假期公布節奏明顯放慢。來源：[來源：openai.com](https://openai.com/news/)、[來源：anthropic.com](https://www.anthropic.com/news)（類型：官方；查證：已抽原文）
- **本港外洩通報急升**：私隱專員公署今年首 11 個月接獲 339 宗資料外洩通報，較去年同期增逾五成，其中黑客入侵 165 宗。為何重要：通報量反映事故常態化。來源：[來源：eastweek.stheadline.com](https://eastweek.stheadline.com/finance/200127/)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **48 小時強制通報修例**：12 月 26 日立法會議員在電台表態，科技創新界議員稱 48 小時屬「中間落墨」（歐盟 72 小時、關鍵基礎設施條例 12 小時、內地即時）；批發及零售界議員指部分公司經外判商一周仍未確認受影響客戶。來源：[來源：portal.sina.com.hk](https://portal.sina.com.hk/news-hongkong/news-realtime/rthk/2026/12/26/2025848/)（類型：媒體；查證：已抽原文）
- **Coinbase 漏洞**：Coinbase 確認聖誕日存款處理漏洞被利用取走「小量」公司現金，稱已修補、不影響客戶資金；鏈上分析見 40 個錢包提走逾 8,600 萬美元（含逾 8,000 萬 USDC 及 115.5 cbBTC），研究員稱約 604,095 美元 USDC 轉入 Bybit 地址後已協調凍結。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/coinbase-confirms-christmas-day-exploit-after-80-million-in-crypto-withdrawals/)（類型：媒體；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-27 05:30（HKT）</p>
</div>
