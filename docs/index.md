---
title: "今日摘要"
date: 2026-12-13
---

# 每日科技與資安摘要 — 2026-12-13（星期日）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-13">/digests/2026-12-13</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：港府向立法會披露今年首 11 個月資料外洩通報 345 宗、按年升 53%，HKCERT 處理 15,278 宗事故；Fortinet 管理平台被在野利用漏洞，Vite 開發伺服器 RCE 新入 KEV。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- 首 11 月外洩通報 345 宗，黑客入侵佔一半
- Fortinet 管理平台遭在野利用，須升級
- Vite 開發伺服器 RCE 新入 CISA KEV
:::

::: section products 產品與發布會
## 產品與發布會

- **Gemini Live 改版可同時打字與語音**：12 月 12 日起 Android 與 iOS 陸續推送，對話介面改為與輸入框同款膠囊形，可在中間「Ask Gemini」打字，同時保持語音待命，文字回覆唸出時可用語音打斷。為何重要：語音與文字介面不再需要切換。來源：[來源：9to5google.com](https://9to5google.com/2026/12/12/gemini-live-redesign-type-talk/)（類型：媒體；查證：已抽原文）
- **Gemini Notebook 聊天升級 Gemini 4**：12 月 12 日向 Google AI 訂閱者推送，官方 NotebookBench 指幻覺減少 93%、引用頻率升 21%，複雜提問可拆成多條查詢、支援最多 600 份來源；另新增可完全關閉網頁搜尋的開關，所有用戶即時可用。為何重要：可查證性成為研究工具賣點。來源：[來源：testingcatalog.com](https://www.testingcatalog.com/gemini-notebook-gets-gemini-4-with-93-fewer-hallucinations/)（類型：媒體；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Qwen/Qwen4-35B-A3B 續踞第一**：57B 圖文模型，215k 下載、8.23k like，3 日前更新。為何重要：Qwen4 系佔據榜單多個位置。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **unsloth/Qwen4-35B-A3B-GGUF**：56B 量化版，22.1M 下載、3.3k like。為何重要：可本地運行的版本才是實際需求。來源：同上
- **google/medgemma-2-26B-A4B-it**：26B 醫療圖文模型，9.91k 下載、829 like，8 日前更新。為何重要：專科模型需求穩定。來源：同上
- **CohereLabs/cohere-transcribe-2.0**：2B 語音辨識，15k 下載、805 like，約 1 小時前更新。為何重要：轉錄模型競爭升溫。來源：同上
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **BitterSecurity/Decepticon**：自主紅隊攻擊代理，本週 +3,760 星、總 11.3k。為何值得留意：攻擊自動化是最熱開源題材。來源：[來源：upstar.dev](https://upstar.dev/t/security)（類型：社群；查證：已抽原文）
- **BaaRai/ARTEX**：自架、模型無關的 AI 自主滲透測試系統，AGPL-3.0，本週 +6.1k、總 39k。為何值得留意：同一框架已被指用於真實入侵。來源：同上
- **ThreatDefence/agentic-attack-detections**：為 11 種代理攻擊框架（含 ARTEX、Strix、Agent Zero）提供 KQL／Sigma／YARA 規則與雲端誘餌，一週 +815、總 2k。為何值得留意：防守方改以框架為單位布防。來源：同上
- **DrCintas/quantum-safe**：把程式庫遷移到後量子密碼（ML-KEM、ML-DSA、SLH-DSA）的代理 skill，一週 +283、總 320。為何值得留意：PQC 遷移開始工具化。來源：同上
:::

::: section global 全球重點新聞
## 全球重點新聞

- **Vite 開發伺服器遠端執行程式碼漏洞入 KEV**：CVE-2026-140097｜CVSS 9.1｜受影響：vite 4.0.0–6.4.5、7.0.0–7.3.7、8.0.0–8.1.6、8.2.0–8.2.4、8.3.0–8.3.6，vite-plus ≤1.5.0｜已被利用(KEV)？是（12 月 11 日列入）｜修補：8.3.7／8.2.5／8.1.7／7.3.8／6.4.6，vite-plus 1.5.1｜HKCERT 級別：未見公告。11 月 10 日已修；注入的模組 ID 未經轉義，可讀取 allow list 以外檔案並在伺服器求值，前提是 dev server 以 --host 對外開放。為何重要：開發機常成內網跳板。來源：[來源：github.com](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7) 、[來源：cisa.gov](https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog)（類型：官方；查證：已抽原文；多來源）
- **Fortinet FortiManager／FortiAnalyzer 認證繞過**：CVE-2026-147577｜CVSS 9.6｜受影響：8.0.1–8.0.2、7.6.8（含 Cloud 版）｜已被利用？是，Fortinet 確認在野利用並列出 IoC｜修補：8.0.3／7.6.9，無虛擬補丁｜HKCERT 級別：12 月 10 日 Fortinet 多重漏洞公告列中度風險，未見針對本 CVE 的專門公告。未認證者可經管理介面執行任意指令；11 月剛升上這批版本的單位要再升級。為何重要：管理平台是憑證總庫。來源：[來源：fortiguard.fortinet.com](https://fortiguard.fortinet.com/psirt/FG-IR-26-290)（類型：官方；查證：已抽原文）
- **Ledger 簽名隨機數缺陷危及私鑰**：SDK 隨機數 API 問題，Taproot（bc1p）帳戶若曾用 2.6.0 以前 Bitcoin app 轉出，簽名足夠多次後私鑰可被推導；另涉 Kaspa、Qtum、Acre、Babylon Vault、Core、Hashi、Solar 共 8 款 app。Ledger 稱找到約 1 BTC 交易「與潛在利用相符」，外部公司指本週已有數百個 Taproot 地址被清空。修法：先更新 Bitcoin app 至 2.6.0（必要時先更新 Ledger OS），再轉走到新助記詞地址；助記詞本身不受影響。為何重要：硬體錢包弱點在簽名隨機性。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html)（類型：媒體；查證：已抽原文）
- **Turla 用 ShadowWraith 後門在記憶體內編譯 C#**：微軟 12 月 11 日指代號 Storm-2453（中度信心為 Secret Blizzard 子群）以 64-bit .NET 樣本運作，可把收到的 C# 原始碼編譯成常駐記憶體模組重用，亦可改輪詢間隔、加減 C2、自我刪除；主要針對亞洲與中東網絡。無對應 CVE，靠偵測：Defender 偵測名 Backdoor:Win64/ShadowWraith.A!dha。為何重要：無檔案攻擊更難事後追。來源：[來源：thehackernews.com](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **政府向立法會交網絡安全文件**：截至 11 月底資料外洩通報 345 宗（去年同期 225 宗，升 53%），黑客入侵 171 宗佔半；HKCERT 首 11 個月處理 15,278 宗事故；警方錄 3,310 萬項威脅情報（升 13.3%），167 萬項針對香港；10 至 11 月本港 30 宗網安事故。數字辦本月起為政府系統做 AI 保安掃描，目標 2027 年 2 月完成高風險系統滲透測試；「社區 AI 保安掃描計劃」截至 12 月 7 日約 350 宗申請；政府 SOC 的 AI 輔助 2027 年首季實施。私隱公署檢視 60 間機構，95% 日常用 AI，僅 38% 就 AI 外洩訂立專門應變計劃。為何重要：AI 使用與應變能力落差明顯。來源：[來源：wenweipo.com](https://wenweipo.com/a/202612/12/AP6b1c6134e4b028ec0197ba2d.html)（類型：媒體；查證：已抽原文）
- **HKCERT 12 月 10 日連環公告全屬中度風險**：ChromeOS 遠端執行程式碼、Cisco Secure Email Gateway RCE、Fortinet 多重漏洞、GitLab、MongoDB、Mozilla 多重漏洞。為何重要：同一日六個平台要修。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin)（類型：官方；查證：已抽原文）
- **GovCERT.HK 12 月 11 日三項高威脅通告**：Citrix NetScaler 漏洞、F5 多重漏洞、Microsoft 多重漏洞；12 月 10 日另有 Fortinet 漏洞高威脅通告。為何重要：政府內部同列最高級。來源：[來源：govcert.gov.hk](https://www.govcert.gov.hk/en/alerts.php)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **第五屆大灣區大數據與人工智能大會暨廣東省計算機學會 2026 學術年會**｜2027-01-15 至 2027-01-17｜深圳 深圳大學粵海校區｜實體｜網上報名，註冊費會員 1000 元、非會員 1500 元｜議程涵蓋網絡安全、低空經濟、大數據。來源：[來源：scholat.com](https://www.scholat.com/org/orgPost.html?id=25181)（類型：社群；查證：已抽原文）
- **香港**：HKCERT 兩項 2027-01-07 活動（未來應變研討會、CTF 決賽）今日無新報名公布，狀態與昨日相同。
:::

::: section misc 其他要點
## 其他要點

- **安全類倉庫增星連續放緩**：12 月 6 至 12 日，319 個上榜倉庫合共 +57,001 星，較上週少 16%。
- **量化版與原模型下載差距擴大**：Qwen4-35B-A3B 原模型 215k，unsloth GGUF 22.1M，相差約 103 倍。
- **代理框架偵測倉庫一週 +815 星**：以框架名單建偵測規則已成防守常規。
:::

::: section followup 昨日跟進
## 昨日跟進

無
:::

<div class="ns-footer">
<p>資料截至 2026-12-13 05:30（HKT）</p>
</div>
