# SEO 審核 SEO Audit

網站 SEO 審核：技術健康、索引、頁面內容、本地搜尋、Core Web Vitals 同結構化資料，證據優先、按影響排序。

## 用途
俾 AI 助手用嘅 Skill（`SKILL.md`）：助手按流程做 SEO 審核，發現分清已核實／推測／待數據，唔估排名流量，唔做黑帽手法。

## 適用場景
- 新站上線前檢查、流量下跌診斷、定期 SEO 覆盤。
- 需要可重複、可核實、講清限制嘅交付。

## 點裝
1. 將 `SKILL.md`（同 `skill.yaml`）複製到你助手嘅 custom-skills 目錄下新資料夾，例如 `custom-skills/seo_audit/`。
2. 重新載入助手，確認技能清單搵到。
3. 唔需要額外 API Key；涉及第三方服務會先問你。

> 唔同平台技能目錄位置可能唔同，請跟平台文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我審核呢個網站點解新頁唔入索引，逐層俾證據。」
- "Audit our site's technical SEO and prioritise fixes by impact, with evidence for each finding."

## 限制同安全邊界
- 只審核自己擁有或獲授權網站；數據取唔到標未取得，唔估數。
- 唔買連結、唔堆砌關鍵字、唔抄襲內容；改站同提交索引先經用戶批准。

## 授權
MIT，見 [LICENSE](LICENSE)。本地原創版：只借鑑 coreyhaines31/marketingskills（MIT）用途概念致謝，內容自行撰寫，唔複製原文。

---

## English

Evidence-first SEO audit: technical health, indexing, on-page content, local search, Core Web Vitals and structured data, prioritised by impact.

**Install:** copy `SKILL.md` (and `skill.yaml`) into a new folder under your assistant's custom-skills directory, then reload. No extra API key required.

**Use:** "Audit our site's technical SEO and prioritise fixes by impact, with evidence for each finding."

**Limits:** only audit sites you own or are authorised to review; missing data is labelled, never estimated; no black-hat tactics.

**License:** MIT. Original writing; concept source (coreyhaines31/marketingskills, MIT) credited in `SKILL.md`, no copied text.
