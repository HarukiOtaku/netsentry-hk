---
title: "今日摘要"
date: 2026-12-21
---

# 每日科技與資安摘要 — 2026-12-21（星期一）

<p class="ns-lead">今日重點 · 永久連結 <a href="/digests/2026-12-21">/digests/2026-12-21</a> · <a href="/digests/">全部存檔</a></p>

<div class="ns-summary">
<p><strong>📌 今日總結</strong>：OpenAI 推出平價模型 GPT-6.1 Terra，Mistral 同 MiniMax 接力發布 95B 至 428B 開源模型；NemesIIS 蠕蟲攻陷逾 1,400 間機構並升級勒索軟件，香港單月資料外洩影響人次突破 750 萬，當局加快免費保安掃描。</p>
</div>

::: section tldr 今日速覽
## 今日速覽

- OpenAI 推 GPT-6.1 Terra，API 價錢較前代低一半
- NemesIIS 蠕蟲波及 1,400 間機構，升級勒索軟件
- 香港 12 月網安事故超越 11 月，累計 750 萬人次受影響
:::

::: section products 產品與發布會
## 產品與發布會

- **OpenAI 推出 GPT-6.1 Terra**：標準 API 每百萬 token 輸入 1 美元、輸出 5 美元，較 GPT-5.6 Terra 同 GPT-6.1 Sol 低 50%；Terminal-Bench 4.0 最高推理解題 50.3%（前代 21.5%），低推理錯誤率由 53.6% 降至 16.7%；已登陸 ChatGPT Work、Codex 同 API（gpt-6.1-terra）。為何重要：中階代理模型打價格戰。來源：[來源：openai.com](https://openai.com/index/introducing-gpt-6-1-terra/)（類型：官方；查證：已抽原文）
- **Mistral 5 Nano／Flash 開源預覽細節**：Nano 95B（7B 活躍）、Flash 422B（24B 活躍），1M 上下文，同 NVIDIA 合作；Flash 於 AA 智能指數得 40.4，官方稱 AA 網絡指數為開源最高；授權為修改版 MIT 的 Mistral Ecosystem Open-Weight 5；預覽價 Flash 每百萬輸入 0.21、輸出 0.60 美元。為何重要：單張 GPU 亦跑得動。來源：[來源：mistral.ai](https://mistral.ai/news/mistral-5/)（類型：官方；查證：已抽原文）
- **MiniMax M3.1 Flash 開源上架 Hugging Face**：428B 總參數、每 token 激活 23B，原生多模態、1M 上下文；模型卡列 CyberGym 82.2、DeepSWE v1.1 73.7、OSWorld 61.7，單月下載 63,174。為何重要：大模型主打資安代理能力。來源：[來源：huggingface.co](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash)（類型：官方；查證：已抽原文）
:::

::: section ai AI 模型與開源趨勢
## AI 模型與開源趨勢

- **Qwen4-35B-A3B 續踞熱榜前列**：57B 參數，424k 下載、10.8k like（前一日 10.7k）。為何重要：量化衍生版本熱度不減。來源：[來源：huggingface.co](https://huggingface.co/models?sort=trending)（類型：官方；查證：已抽原文）
- **熱榜其他面孔**：Relic-Y2K-20B-Chat 20B（1.15k／266）、語音合成 caramel-2 1B（4.6k／326）。為何重要：小模型與語音成新流量。來源：同上
- **論文熱榜**：360°-JEPA 以 278 讚居首（GitHub 1.14k），微軟 FreeHand 116 讚、Google Harness² 83 讚。為何重要：代理框架與 3D 研究升溫。來源：[來源：huggingface.co](https://huggingface.co/papers/trending)（類型：社群；查證：已抽原文）
:::

::: section github GitHub 值得關注
## GitHub 值得關注

- **antirez/ds4**：以 C 寫成的 DeepSeek 4 Flash／PRO 本地推理引擎，支援 Metal、CUDA、ROCm；24,920 星、單日 +77。為何值得留意：本地推理工具鏈成形。來源：[來源：githubtrending.today](https://githubtrending.today/archive/2026-12-20/)（類型：社群；查證：已抽原文）
- **seemoo-lab/openhaystack**：借 Apple Find My 網絡自製藍牙追蹤器，15,072 星、+128。為何值得留意：追蹤網絡易被濫用。來源：同上
- **NVIDIA/physicsnemo**：物理 AI 研究與部署框架，4,200 星、+304。為何值得留意：模擬與訓練開源化。來源：同上
- **commaai/openpilot**：改造 300 多款車輔助駕駛系統的機械人作業系統，66,278 星、+382。為何值得留意：車載 AI 更新涉行車安全。來源：同上
:::

::: section global 全球重點新聞
## 全球重點新聞

- **NemesIIS 蠕蟲升級勒索軟件**：CVE-2026-142748｜CVSS：來源未列｜受影響：對外 IIS／ASP.NET｜已被利用：是，12 月 8 日起｜逾 1,400 間機構、近 1,600 部伺服器遭命令執行，研究員指單一 HTTP 請求可竊取 IIS machine key｜HKCERT：未見。為何重要：單一漏洞連環攻陷多組織。來源：[來源：secureresearch.com](https://secureresearch.com/briefings/2026-12-20.html)（類型：媒體；查證：已抽原文）
- **日本 Don Quijote 電子錢包 majica 外洩 748,515 人**：12 月 16 日偵測伺服器未授權存取，涉姓名 261,457、電話 566,967、電郵 124,181 件，另 547 個信用卡號、582 個銀行帳號、169 個護照號；645 間供應商聯絡人亦外洩。為何重要：客服查詢紀錄成重災區。來源：[來源：watch.impress.co.jp](https://www.watch.impress.co.jp/docs/news/2166345.html)（類型：媒體；查證：已抽原文）
- **韓國水力核電 16,993 名職員資料外洩**：12 月 12 日經電子採購網認證漏洞被查閱姓名、員工編號、部門同舊內線，12 月 17 日才發現；核電控制網物理隔離未受影響。為何重要：周邊系統左右隔離成效。來源：[來源：koreatimes.co.kr](https://www.koreatimes.co.kr/business/companies/20261220/personal-info-of-khnp-employees-leaked-but-data-on-nuclear-power-plants-secure)（類型：媒體；查證：已抽原文）
- **GitHub 假修正誘開發者貼指令**：36 個帳戶在 45 個 repo（含 OpenAI Codex、Anthropic Claude Code）貼出為該 bug 度身訂造的假修正，誘貼一行 PowerShell 指令載入惡意程式，至少一人照做。為何重要：AI 開發者成直接目標。來源：[來源：bleepingcomputer.com](https://www.bleepingcomputer.com/news/security/github-fixes-in-openai-codex-claude-code-bug-reports-push-malware/)（類型：媒體；查證：已抽原文）
- **Keycloak 身分驗證繞過**：CVE-2026-127227｜CVSS 9.6｜受影響：使用外部身分代理的 Keycloak 26.8.2、Red Hat 版 26.4／26.6、Red Hat SSO 7.6｜已被利用：未見｜修補：CERT-EU 促盡快更新｜HKCERT：未見。持合法代理帳戶者可毋須密碼同 MFA 登入任何本地帳戶，包括 realm 管理員。為何重要：單一登入入口可被冒充。來源：[來源：cert.europa.eu](https://cert.europa.eu/publications/security-advisories/2026-029/)（類型：官方；查證：已抽原文）
- **Cisco ASA／FTD VPN 漏洞疑遭活躍利用**：CVE-2026-131524｜CVSS 10.0｜受影響：啟用 SSL VPN 或 IKEv2 遠端存取的 ASA／FTD｜已被利用：是，CERT-SE 同 WaterISAC 通報｜修補：Cisco 12 月 16 日公告｜HKCERT：未見。為何重要：邊界防火牆失守即整機接管。來源：[來源：secureresearch.com](https://secureresearch.com/briefings/2026-12-20.html)（類型：媒體；查證：已抽原文）
:::

::: section hk 香港本地
## 香港本地

- **12 月網安事故遠超上月**：生產力促進局指 11 月錄 25 宗，本月至今遠超並持續上升，累計逾 750 萬人次受資料外洩影響；免費 AI 保安掃描接獲 850 宗申請，目標 3 個月內完成 3,000 間中小企同 NGO，約佔全港中小企 1%。為何重要：輔導同事故同步上升。來源：[來源：hk.on.cc](https://hk.on.cc/hk/bkn/cnt/news/20261220/bkn-20261220095943419-1220_00822_001.html)（類型：媒體；查證：已抽原文）
- **醫務衞生局研究基金系統遭入侵**：12 月 2 日偵測異常登入即斷網；外部顧問 12 月 17 日確認約 5,000 帳戶個資（姓名、辦公室地址、電郵、電話，不含身分證號）同約 2,600 名非本地評審員收款資料（約 1,000 筆含銀行帳號）被查閱；系統 12 月 14 日恢復。為何重要：外判系統成政府資料缺口。來源：[來源：news.gov.hk](https://www.news.gov.hk/eng/2026/12/20261218/20261218_215102_774.html)（類型：官方；查證：已抽原文）
- **HKCERT 12 月 18 日公告**：PHP 多個漏洞列高度風險，影響 PHP 8.6.1、8.5.14、8.4.29、8.3.38、8.2.37 之前版本；Google Chrome、Node.js 遠端代碼執行、VMware 產品多個漏洞列中度風險。為何重要：外露 PHP 站點須即刻升級。來源：[來源：hkcert.org](https://www.hkcert.org/security-bulletin/php-multiple-vulnerabilities_20261218)（類型：官方；查證：已抽原文）
:::

::: section events 活動與展會
## 活動與展會

- **Hong Kong Cyber Trust & Future Readiness Seminar 2027**｜日期：2027-01-07｜地點：香港會議展覽中心 S222-S225｜形式：實體｜報名狀態：免費，截止 2027-01-05 中午。來源：[來源：hkcert.org](https://www.hkcert.org/event/hong-kong-cyber-trust-and-future-readiness-seminar-2027)（類型：官方；查證：已抽原文）
- **GCACBDT 2027**｜日期：2027-01-22 至 23｜地點：香港（場地未公布）｜形式：實體｜報名狀態：論文截止 2026-12-26，主辦資料未經第三方核實。來源：[來源：conferencealert.com](https://conferencealert.com/eventdetail/2635115)（類型：社群；查證：已抽原文）
- **Global IT Security & Cyber Resilience Summit Asia 2027**｜日期：2027-01-18 至 19｜地點：新加坡｜形式：實體｜報名狀態：門票由 990 歐元起。來源：[來源：getonsite.dev](https://getonsite.dev/events/global-it-security-and-cyber-resilience-summit-asia-2027)（類型：社群；查證：已抽原文）
- **ICCRPPIA 2027**｜日期：2027-02-05 至 06｜地點：香港｜形式：實體或線上｜報名狀態：投稿及報名開放。來源：[來源：scienceglobe.org](https://scienceglobe.org/conferences/international-conference-on-cyber-risk-post-quantum-protocols-and-information-assurance-hong-kong-5th-february-2027)（類型：社群；查證：已抽原文）
:::

::: section misc 其他要點
## 其他要點

- **1Password 公布 11 月事故根因**：11 月 14 日假招聘「即場編程考核」感染開發者個人電腦，經 SSH 轉入公司 Linux 裝置竊取 GitHub CLI OAuth token；11 月 19 日惡意代碼進入生產後端並下載美國環境部分用戶帳戶紀錄，24 分鐘內回滾；無證據顯示加密 vault 被取。為何重要：招聘社交工程直達 CI/CD。來源：[來源：1password.com](https://1password.com/blog/security-incident-root-cause-remediation-nov-2026)（類型：官方；查證：已抽原文）
- **（遊戲相關）遊戲重編譯項目同遭假修正**：同類手法亦出現於遊戲重編譯項目，以假 GPU 修正名義貼 PowerShell 指令。為何重要：玩家同 mod 社群同樣中招。來源：BleepingComputer 同上（類型：媒體；查證：已抽原文）
- **Google DeepMind 可解釋性主管離職**：Neel Nanda 稱發展速度超越安全研究，轉投 METR，為本月第二位離開 Google 的 AI 安全研究員。為何重要：前線安全人手流失。來源：[來源：apjone.uk](https://apjone.uk/daily-briefing-20-december-2026)（類型：媒體；查證：已抽原文）
:::

::: section followup 昨日跟進
## 昨日跟進

- **波蘭 Orlen／Tauron**：國有資產部長同特種服務協調員 12 月 21 日與國企開會制定額外網絡安全要求；Tauron 指 12 月 17 日兩間零售子公司系統遭未授權存取，促客戶封鎖 PESEL 號碼；官方稱未掌握兩事關聯，波蘭媒體指調查懷疑 Akira（未經證實）。來源：[來源：cyberwaypoint.io](https://cyberwaypoint.io/brief/2026-12-20-poland-orlen-ransomware-tauron-breach)（類型：媒體；查證：已抽原文）
- **0x4m4/hexstrike-ai**：15,667 升至 15,895 星，單日 +299。來源：[來源：githubtrending.today](https://githubtrending.today/archive/2026-12-20/)（類型：社群；查證：已抽原文）
:::

<div class="ns-footer">
<p>資料截至 2026-12-21 05:30（HKT）；部分條目回溯至 2026-12-18（覆蓋 72 小時）</p>
</div>
