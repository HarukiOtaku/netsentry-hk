---
title: "今日摘要"
date: 2026-12-04
---

# 每日科技與資安摘要 — 2026-12-04（星期五）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-04">/digests/2026-12-04</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：保監局確認至少 7 家保險公司客戶資料外洩；CISA 指自主 AI 攻擊框架已打進美國聯邦機構；DeepSeek 為開放權重訂立安全餘量門檻；TeamCity 爆 CVSS 9.1 認證繞過。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 保監局：至少 7 家保險公司客戶資料外洩
- CISA：自主 AI 攻擊框架已入侵美國聯邦機構
- TeamCity 認證繞過 CVSS 9.1，可劫持建置代理
:::

::: section products 產品與發布會
## 產品與發布會

- **Ai2 發布 Molmo 3 視覺語言模型**：4B 與 8B 兩版本，同時釋出權重、訓練資料與代碼，主打 3D 幾何理解及空間定位；官方稱 8B 在 Depth-Eval 得 83.0（Gemini 4 Argon 為 62.0），訓練用 2,232 萬個樣本。為何重要：機械人與 AR 最缺的「距離感」被開源補上。來源：[來源：huggingface.co](https://huggingface.co/blog/allenai/molmo3)（類型：官方；查證：已抽原文）
- **Microsoft 12 月安全更新主打代理式調查**：Perception 的 Triage Agent 依約 800 萬條警報分析、覆蓋約 80% 警報量；Attack Investigation Agent 可拉入 Okta 與 AWS 資料；代碼掃描工具 MDASH 進入預覽。為何重要：SOC 人手不足改由代理補位。來源：[來源：microsoft.com](https://www.microsoft.com/en-us/security/blog/2026/12/03/whats-new-in-microsoft-security-december-2026/)（類型：官方；查證：已抽原文）
- **Anthropic 押後下一代前沿模型**：預訓練延後至少六週，由 11 月改到 1 月，並發表《We Must Pace the Frontier, Part 2》建議限制 AI 協助開發後繼模型。為何重要：前沿實驗室首次自設減速。來源：[來源：theneuron.ai](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-1-2026/)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **baidu/Unlimited-SVG**：3B 參數（每次推理僅 0.5B 激活）、20.1k 下載、1.57k likes，12 月 1 日發布，建於 DeepSeek-OCR，把 2048×2048 圖像壓成 1,024 個視覺 token 再重繪為可編輯 SVG；授權未於模型頁列明。為何重要：向量圖生成不再被長上下文拖死。來源：[來源：huggingface.co](https://huggingface.co/baidu/Unlimited-SVG)（類型：官方；查證：已抽原文）
- **google/cellgemma-e4b**：8B、6.11k 下載、410 likes，建於 Gemma 4 E4B，預測細胞對藥物與基因擾動的反應；授權未於模型頁列明。為何重要：虛擬篩藥前移到單機。來源：[來源：huggingface.co](https://huggingface.co/google/cellgemma-e4b)（類型：官方；查證：已抽原文）
- **mistralai/Mistral-Multimodal-Embed-1B**：1B、5.02k 下載、346 likes，把圖像、視頻與多語文字映射到同一向量空間。為何重要：檢索層開始支援混合模態。來源：[來源：huggingface.co](https://huggingface.co/models)（類型：官方；查證：已抽原文）
- **facebook/sam-3d-body-dinov3**：25.8k 下載、2.28k likes，Meta 的 3D 人體重建模型。為何重要：動作捕捉由專門硬件走向單鏡頭。來源同上
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **cathrynlavery/diagram-design**（HTML）：為 Claude Code、Codex、Copilot 等提供 54 種編輯級圖表，78,485 星、單日 +761。為何值得留意：圖表輸出變成代理標準工序。
- **mjmirza/app-store-compliance**（Shell）：128 種 App Store／Google Play 被拒模式、隱私清單與 Data safety 檢查、117 個合規期限，10,912 星、單日 +399。為何值得留意：上架合規變成可執行檢查。
- **Tracer-Cloud/opensre**（Python）：CI/CD 可靠性開源代理，17,965 星、單日 +366。為何值得留意：交付流程開始自我修復。
- **google-labs-code/stitch-skills**（TypeScript）：Stitch MCP 的 Agent Skills 庫，16,065 星、單日 +493。為何值得留意：代理技能走向跨工具標準。
來源：[來源：gitstock.org](https://gitstock.org/trending)（類型：社群；查證：已抽原文）
:::

::: section global 全球重點新聞
## 全球重點新聞

- **CISA 警告自主 AI 攻擊框架已落地**：點名 ARTEX、Cairn、PentAGI、HexStrike 與 Cyber Strike AI，稱 2026 年 11 月起已在美國聯邦機構、州地方政府及關鍵基建應對多宗事故；FBI 指 ARTEX 令部分入侵在三小時內由初始目標升至特權存取，CIA、ODNI、NGA 及歐盟委員會 EU Academy 的入侵亦被連結到 ARTEX。為何重要：工具化攻擊令規模與速度同步放大。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/)（類型：媒體；查證：已抽原文）
- **JetBrains TeamCity 爆嚴重認證繞過**：未認證者可冒認合法 build agent、截取建置密鑰並篡改產物，下游建置可執行攻擊者代碼。CVE：CVE-2026-136858｜CVSS：9.1｜受影響版本：所有 TeamCity On-Premises（2026.1.7、2026.2.3、2026.3 之前）｜已被利用(KEV)？否｜修補版本：2026.1.7、2026.2.3、2026.3 或安全修補插件｜HKCERT 級別：未見公告。為何重要：CI 伺服器一失守即成供應鏈入口。來源：[來源：helpnetsecurity.com](https://www.helpnetsecurity.com/2026/12/03/teamcity-vulnerability-cve-2026-136858-fixed/)（類型：媒體；查證：已抽原文；多來源）
- **Osaic Wealth 337 萬人資料外洩**：11 月 1 至 9 日被未授權存取，涉帳戶及信用卡號，將提供 12 個月信用監察。為何重要：財富管理客戶名單本身就是釣魚資產。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/osaic-wealth-data-breach-impacts-personal-info-of-33-million-people/)（類型：媒體；查證：已抽原文）
- **easyDNS 外洩波及 AWS 金鑰**：11 月 25 日事故，約 550 名 easyRoute53 用戶 AWS 金鑰恐被取，另有 6,413 個舊 SMTP 密碼及 28,941 個未加鹽 SHA256 郵箱密碼雜湊外洩；信用卡號未被取。為何重要：DNS 商成雲端憑證單點。來源：[來源：securityweek.com](https://www.securityweek.com/easydns-data-breach-impacts-customer-information/)（類型：媒體；查證：已抽原文）
- **DeepSeek 為開放權重設門檻**：政策把網絡攻擊、化生風險、有害操縱與失控列為四領域，模型分 L1／L2／L3；L3 除非有記錄在案的安全餘量，否則不公開權重，審批由至少 7 人組成的 AI 技術倫理委員會負責。為何重要：開源承諾首次附帶可撤回條件。來源：[來源：unite.ai](https://www.unite.ai/zh-cn/deepseek-requires-safety-margin-for-frontier-open-weight-releases/)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **保監局：至少 7 家保險公司資料外洩**：初步以大型公司為主，多涉第三方服務提供者（如醫院接口），已要求業界檢視系統，2 至 3 日後有初步結果，並研究收緊監管要求。為何重要：保險業第三方接口成共同弱點。來源：[來源：hk01.com](https://www.hk01.com/%E8%B2%A1%E7%B6%93%E5%BF%AB%E8%A8%8A/60417638/%E7%B6%B2%E7%B5%A1%E6%94%BB%E6%93%8A%E9%A0%BB%E7%8F%BE-%E4%BF%9D%E7%9B%A3-%E8%87%B3%E5%B0%917%E5%AE%B6%E4%BF%9D%E9%9A%AA%E5%85%AC%E5%8F%B8%E5%80%8B%E4%BA%BA%E8%B3%87%E6%96%99%E5%A4%96%E6%B4%A9-%E5%A4%A7%E5%85%AC%E5%8F%B8%E7%82%BA%E4%B8%BB)（類型：媒體；查證：已抽原文）
- **卓健醫療與醫健通連接恢復**：12 月 3 日起恢復；獨立評估確認涉事資料庫只含部分病人基本資料，醫健通無資料外洩，機構已加實時監察與多層防護。為何重要：停接的代價與風險控制須平衡。來源：[來源：news.gov.hk](https://www.news.gov.hk/eng/2026/12/20261203/20261203_190650_594.html)（類型：官方；查證：已抽原文）
- **樹仁大學兩個網上系統被入侵**：12 月 1 日遭黑客入侵，逾 700 名學生個人資料外洩。為何重要：院校系統成近期高危目標。來源：[來源：hongkongfp.com](https://hongkongfp.com/2026/12/02/hong-kong-plans-mandatory-data-breach-reporting-law-after-wave-of-cyberattacks)（類型：媒體；查證：已抽原文）
- **政府 18 項措施與強制通報修例**：AI 保安掃描 12 月起為政府高風險系統及中小企提供；私隱公署今年接 339 宗外洩通報、按年升 51%，10 月起 112 宗中 77 宗涉黑客；12 月 21 日向立法會諮詢修例。為何重要：通報由自願走向強制。來源：[來源：hongkongfp.com](https://hongkongfp.com/2026/12/02/hong-kong-plans-mandatory-data-breach-reporting-law-after-wave-of-cyberattacks)（類型：媒體；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **香港網絡安全與未來應變研討會 2027**｜2027-01-07｜香港會議展覽中心 2 樓 S222-S225｜實體、免費｜報名截止 2027-01-05 中午 12 時｜7 場主題演講、2 場專題討論，講者包括 AWS 及金管局代表。來源：[來源：hkcert.org](https://www.hkcert.org/tc/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
- **釣魚電郵及短訊演習 2026**｜2026-12 至 2027-01｜線上、免費｜報名截止 2026-12-07｜每機構最多 200 個電郵及 200 個手機號，新增「回電客服」詐騙短訊測試。來源：[來源：cybersec.hkirc.hk](https://cybersec.hkirc.hk/en/programme/ethical-phishing-email-campaign)（類型：官方；查證：已抽原文）
- **BugHunting Campaign 2026**｜2026-09-07 至 2027-02-28｜線上｜活動進行中｜由警方網絡安全及科技罪案調查科與 Cyberbay 合辦。來源：[來源：cybersecurity.hk](https://www.cybersecurity.hk/en/events.php)（類型：官方；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **CISA KEV 新增 Acronis 漏洞**：12 月 3 日加入 CVE-2026-87887，涉 Acronis Backup 的 cPanel／WHM 插件與 Plesk 擴充，錯誤授權可致敏感資料披露，聯邦機構 12 月 17 日前修補；CVSS 及受影響版本未於公告列明。來源：[來源：cisoai.au](https://cisoai.au/brief/cisa-flags-acronis-backup-flaw)（類型：媒體；查證：已抽原文）
- **HKCERT 今日無新增公告**：最新仍為 12 月 1 日四個 Linux 內核公告（Debian、Red Hat、SUSE、Ubuntu），全部列中度風險。為何重要：內核漏洞牽連大量伺服器與容器宿主。來源：[來源：hkcert.org](https://www.hkcert.org/tc/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **八達通外洩範圍擴大**：12 月 2 日更新披露約 700 份個人八達通申請人身份證明文件副本及約 100 份公共交通費用補貼計劃紀錄被非法存取，重申不涉銀行戶口號碼、密碼及資金轉移。來源：[來源：octopus.com.hk](https://www.octopus.com.hk/tc/corporate/media/press-releases/2026/20261202.html)（類型：官方；查證：已抽原文）
- **八間科企聯署支持加速轉後量子加密**：Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 於 12 月 2 日發表聯合聲明，支持盡快遷移至 NIST 的 ML-KEM 與 ML-DSA，同時強調對現行系統無即時威脅。來源：[來源：mlq.ai](https://mlq.ai/news/8-tech-giants-back-us-push-to-accelerate-post-quantum-encryption/)（類型：媒體；查證：已抽原文）
- **HFS 聯邦修補期限屆滿**：CVE-2026-61500 的 FCEB 修補期限為 12 月 3 日，CISA 目錄顯示已到期。來源：[來源：cisa.gov](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)（類型：官方；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-04 05:30（HKT）</p>
</div>
