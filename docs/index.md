---
title: "今日摘要"
date: 2026-12-15
---

# 每日科技與資安摘要 — 2026-12-15（星期二）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-15">/digests/2026-12-15</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：DeepSeek 推出以 NVIDIA 與華為晶片混合訓練的 V4.1-Flash-1214；Etherscan 承認因 IIS 漏洞被入侵；Vite 開發伺服器漏洞已入 KEV；香港資料外洩通報按年升逾五成。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- DeepSeek V4.1-Flash-1214 上線，NVIDIA 與 Ascend 950DT 共同訓練
- Etherscan 部分伺服器遭 NemesIIS 等兩漏洞利用，已輪換金鑰
- Vite 開發伺服器 RCE 已入 CISA KEV，修補期限 12 月 14 日
:::

::: section products 產品與發布會
## 產品與發布會

- **DeepSeek 推出 V4.1-Flash-1214**：12 月 14 日更新，官方稱與 NVIDIA 及華為 Ascend 950DT GPU 聯合訓練；Web、App 與 API 同步，模型名與價格不變（deepseek-flash）；Terminal-Bench 4.1 由 39.2 升至 61.1、OSWorld V2.1 由 74.9 升至 83.3、THU-ResearchMath 由 42.7 升至 65.7；加入並行工具呼叫與長時間電腦操作，支援 DeepSeek Harness、Codex、Claude Code、OpenCode；Hugging Face 版本 763B 參數、MIT 授權、1M 上下文。為何重要：開源旗艦改用雙供應商訓練。來源：[來源：api-docs.deepseek.com](https://api-docs.deepseek.com/updates/) 、[來源：huggingface.co](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)（類型：官方；查證：已抽原文；多來源）
- **OpenAI 今起停止接受自助微調新工作**：官方把截止日由 2027 年 1 月 6 日提前至 2026 年 12 月 15 日，現有微調模型可繼續推論至基礎模型退役；另 12 月 11 日已關閉 gpt-5 與 o3 系列，tts-1 系列 2027 年 1 月 6 日、GPT-4o 與 GPT-4.1 系列 1 月 14 日到期。為何重要：開發者遷移時程被壓縮。來源：[來源：developers.openai.com](https://developers.openai.com/api/docs/deprecations)（類型：官方；查證：已抽原文）
- **Ideogram-4.6-dev 上榜**：圖生圖模型，9B，約 1 日前更新，1.48k 下載、720 like。為何重要：開發版權重提前公開。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Qwen/Qwen4-35B-A3B**：圖文模型 57B，3 日前更新，215k 下載、8.23k like。為何重要：Qwen4 系續居趨勢首位。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **unsloth/Qwen4-35B-A3B-GGUF**：56B 量化版，2 日前更新，22.1M 下載、3.3k like。為何重要：本地部署需求遠超原模型。
- **CohereLabs/cohere-transcribe-2.0-nano**：0.5B 語音辨識，約 1 小時前更新，12.5k 下載、432 like。為何重要：輕量轉錄模型加入競爭。
- **12 月 14 日 Hugging Face 每日論文**：包括 inclusionAI 的 LingSante-3.1-flash（醫療智能）、RLinf 的 Lento 1.0（機械人操作代理）、香港大學的 Action-Conditioned Video World Model 及 GoogleDeepMind 的 MAGE。為何重要：醫療與機械人數據成焦點。（以上三條來源同上）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **BitterSecurity/Decepticon**：自主紅隊攻擊代理，一週 +3.7k、總 11.3k。為何值得留意：連續兩週居安全類首位。來源：[來源：upstar.dev](https://upstar.dev/t/security)（類型：社群；查證：已抽原文）
- **AabyssZG/NemesIIS-CVE-2026-142748**：針對該 IIS 漏洞的利用程式碼倉庫，一週 +295、總 296（新倉）。為何值得留意：公開 PoC 加速掃描。
- **BaaRai/ARTEX**：自架、模型無關的自主滲透測試系統（AGPL-3.0），一週 +6.3k、總 39.5k。為何值得留意：與真實入侵個案並提。
- **DrCintas/quantum-safe**：把程式碼庫遷移至後量子密碼（混合 ML-KEM、ML-DSA、SLH-DSA）的代理技能，一週 +246、總 322。為何值得留意：PQC 遷移工具化。
:::

::: section global 全球重點新聞
## 全球重點新聞

- **Vite 開發伺服器遠端執行程式碼**：CVE-2026-140097｜CVSS 9.1（4.0）｜受影響：Vite 4.0.0–6.4.5、7.0.0–7.3.7、8.0.0–8.1.6、8.2.0–8.2.4、8.3.0–8.3.6 及 vite-plus 1.5.0 或之前，僅限以 --host 對外開放的開發伺服器｜已被利用：是，CVE 11 月 30 日公布後不足 24 小時即見利用，CISA 12 月 11 日列入 KEV、期限 12 月 14 日｜修補：6.4.6、7.3.8、8.1.7、8.2.5、8.3.7、vite-plus 1.5.1｜HKCERT 級別：未見獨立公告。VulnCheck 指逾 700 個 IP 針對 OpenAI、Anthropic、Gemini 金鑰及 Claude、Codex 憑證檔、AWS／GCP／Kubernetes／GitHub 權杖；Unit 42 見注入 Havoc 植入程式。為何重要：AI 開發憑證成主要目標。來源：[來源：securityweek.com](https://www.securityweek.com/critical-vite-vulnerability-exploited-before-cve-publication)（類型：媒體；查證：已抽原文）
- **Etherscan 承認伺服器遭兩漏洞利用**：12 月 14 日公告稱審查後發現部分伺服器被利用 NemesIIS（CVE-2026-142748，CVSS 9.8）及 IIS2Bleed（CVE-2026-145705，CVSS 7.5，可洩漏 web.config 的 machineKey）；已修補、輪換金鑰與憑證，未確認有用戶資料外洩，平台不持有用戶資金。為何重要：修補後仍須輪換金鑰。來源：[來源：onchainbeat.com](https://onchainbeat.com/news/2026/12/etherscan-security-incident-servers-hit-by-nemesiis-flaw) 、[來源：blockwest.co](https://blockwest.co/etherscan-nemesiis-microsoft-iis-exploit-servers)（類型：媒體／社群；查證：已抽原文；多來源）
- **Deloitte 披露員工薪酬資料外洩**：12 月 14 日報道指 9 月 21 日發現未經授權人士存取美國分公司內部薪酬紀錄，資料含姓名、社會安全號碼、出生日期、銀行帳號與路由號碼、企業信用卡號（不含有效期與安全碼）及薪酬資料；公司稱不涉客戶或客戶系統，未公布受影響人數。為何重要：顧問巨頭薪酬系統亦失守。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/deloitte-discloses-data-breach-affecting-employee-payroll-info/)（類型：媒體；查證：已抽原文）
- **F5 多個產品漏洞，部分暫無修補**：CVE-2026-3731、CVE-2026-32316｜CVSS：來源未列｜受影響：BIG-IP（多模組）17.1.0–17.1.3、17.5.0–17.5.1、21.1.0，F5OS 2.0.0，F5OS-A 1.5.1–1.5.4 及 1.8.0–1.8.4，F5OS-C 1.8.0–1.8.3，BIG-IQ 8.4.0–8.4.2｜已被利用：公告未列｜修補：CVE-2026-32316、CVE-2026-59996 至 59998、CVE-2026-60001 暫無修補｜HKCERT 級別：高度風險（12 月 14 日）。影響為阻斷服務、資訊洩露及資料操控；緩解包括封鎖經自 IP 及管理介面的 SSH、限制管理介面來源 IP，及避免以 jq 處理不可信 JSON。為何重要：未修補漏洞要靠設定繞開。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/f5-products-multiple-vulnerabilities_20261214)（類型：官方；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **資料外洩通報按年升逾五成**：私隱專員公署截至 11 月 29 日接獲 339 宗通報，較去年同期升近 50.7%，其中 122 宗在 10 月或之後接獲，佔近 36%；港交所稱上市公司企業管治中，網絡安全風險須納入內部監控。為何重要：事故集中在下半年爆發。來源：[來源：stheadline.com](https://www.stheadline.com/realtime-finance/3647750/%E5%AD%96%E5%A3%AB%E6%89%93%E6%96%99AI%E6%88%90%E7%B6%B2%E7%B5%A1%E8%A5%B2%E6%93%8A%E5%B9%95%E5%BE%8C%E6%8E%A8%E6%89%8B-%E9%BB%91%E5%AE%A2%E6%9A%97%E7%B6%B2%E8%B3%A3%E8%B3%87%E6%96%99%E8%B3%BA%E4%BD%8F%E5%85%88-%E5%8B%92%E7%B4%A2%E8%8B%A6%E4%B8%BB%E6%9A%AB%E4%B8%8D%E5%A4%9A)（類型：媒體；查證：已抽原文）
- **累計 56 宗外洩、涉 658 萬人次**：評論文章 12 月 14 日統計，包括城市售票網約 130 萬人；孫東稱社區 AI 保安掃描接獲 600 間企業申請，並要求各政策局建立加密資產清單準備過渡後量子密碼學。為何重要：自願計劃覆蓋率仍低。來源：[來源：hk01.com](https://www.hk01.com/01%E8%A7%80%E9%BB%9E/60417017) （類型：媒體；查證：已抽原文）
- **HKCERT 更新 Linux 核心漏洞**：SUSE 與 Ubuntu Linux Kernel 多重漏洞 12 月 14 日更新，HKCERT 級別：中度風險；可致阻斷服務、權限提升、繞過保安限制、資訊洩露及遠端執行程式碼。為何重要：伺服器核心修補易被忽略。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **網絡安全技術論壇及高峰會 2026**｜2026-12-17 至 2026-12-18｜香港 灣仔 香港會議展覽中心（首日會議廳、次日 S221）｜實體｜報名狀態：官網設網上報名表格，兩日議程已公布，數字辦、HKPC 及 HKIRC 合辦，孫東致開幕辭。來源：[來源：csss.hk](https://csss.hk/cybersecurity-symposium-summit-2026-hk)（類型：官方；查證：已抽原文）
- **Microsoft Defender XDR 線上研討會（台灣）**｜2027-01-15 14:00–17:00｜線上｜報名狀態：免費，需預先網上報名，2027-01-08 前報名可獲 5 科微軟線上教材。來源：[來源：ithome.com.tw](https://ithome.com.tw/pr/181123)（類型：媒體；查證：已抽原文）
- **Cybersec Asia 2027**｜2027-01-20 至 2027-01-21｜泰國 曼谷 Queen Sirikit 國家會議中心 Plenary Hall 1-4｜實體｜報名狀態：官網報名，主題「Shield Your Core」。來源：[來源：cybereventsapac.com](https://cybereventsapac.com/conference/cybersec-asia-2027-bangkok-2027-01)（類型：社群；查證：已抽原文）
- **JSAC 2027**｜2027-01-21 至 2027-01-22（19–20 日另有日語培訓）｜日本 東京 Akasaka Intercity Conference｜實體｜報名狀態：JPCERT/CC 主辦，免費但須預先登記，限 400 位。來源：[來源：cybereventsapac.com](https://cybereventsapac.com/conference/jsac-2027-tokyo-2027-01)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **Operation-Phantom32 冒起**：一體式 ESP32 無線安全固件，支援 13 款開發板、1,400+ 工具，一週 +368、總 369。為何值得留意：硬件攻防工具門檻下降。來源：[來源：upstar.dev](https://upstar.dev/t/security)（類型：社群；查證：已抽原文）
- **Google medgemma-2-26B-A4B-it 上榜**：26B 多模態模型，8 日前更新，9.91k 下載、829 like。為何值得留意：醫療開源模型需求穩定。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- NemesIIS：出現首個公開具名受害者 Etherscan；另一 IIS 漏洞 IIS2Bleed（CVE-2026-145705）被點名，研究指修補後仍須輪換 machine key。
- HKCERT 高風險公告：12 月 13 日後新增 F5 一項，多個 CVE 暫無修補。
- 安全類倉庫增星：連續第三週錄得 -16%（12 月 7–13 日、322 倉、+55,960 星）。
:::

<div class="ns-footer">
<p>資料截至 2026-12-15 05:30（HKT）</p>
</div>
