---
slug: sec-filing-verification
category: verification
order: 63
updated: 2026-12-29
titleZh: SEC 原文核对：把模型摘要逐条拉回报表
titleEn: SEC Filing Verification: Trace Every Model Summary Back to the Filing
summaryZh: 用 10-K/10-Q/8-K 原文、XBRL 标签与附注逐条核对收入、利润、现金流和口径，避免把 AI 摘要当作事实。
summaryEn: Verify revenue, profit, cash flow and definitions against 10-K/10-Q/8-K filings, XBRL tags and footnotes so an AI summary never passes as fact.
tools: T3,T5
---
## 中文

### 为什么重要

AI 很擅长把一份 10-K 概括成流畅的几段话，但流畅不等于准确：它可能混淆 GAAP 与调整后口径、把财年与自然年混用、漏掉一次性收益，或把“同比”写成“环比”。SEC 原文核对的目标不是逐字重读几百页，而是把模型中每个关键数字和主张固定到具体报表、附注与 XBRL 标签，能追溯到出处。

### 常见失败模式

一是只核对营收与净利润，忽略稀释每股收益、经营现金流与资本开支之间的勾稽关系；二是把 XBRL 标签当成唯一真相，不检查公司是否换了收入确认标签（例如从 Revenues 改为 RevenueFromContractWithCustomerExcludingAssessedTax）；三是用 10-Q 的季度数与 10-K 全年数直接拼接；四是忽略附注中的分部、客户集中度、诉讼、表外义务与后续 8-K 更新。

### 操作步骤

第一步，从 SEC EDGAR 找到公司 10-K/10-Q 原文与提交日期，记录 CIK、表单元、报告期。第二步，把 AI 摘要拆成“数字 / 事实主张 / 因果或判断”三类：数字逐个回到利润表、资产负债表、现金流量表；事实主张回到 MD&A 与附注；判断类句子单独标注为观点。第三步，核对口径：GAAP 还是 non-GAAP、财年截止日、汇率、是否重述、一次性项目与分部口径。第四步，用 XBRL companyfacts 交叉检查标签与数值，遇到标签差异或缺失，回到原始报表人工确认。第五步，检查报告日之后的 8-K/10-Q 是否披露了重大变化，并在笔记中写明证据页码或章节、核对日期与仍未确认的问题。

### 示例

模型写道“公司 2025 年营收增长 12%，利润率提升”。回到 10-K：营收数字来自利润表，需确认与上年口径一致且不是 10-Q 季度数；利润率若指毛利率、经营利润率还是净利率要写明；若增长来自并购或一次性资产出售，需要回到附注确认并标注不可外推。最后把结论降级为“在 GAAP 口径下，2025 年营收同比 +12%，其中并购贡献 X 个百分点（附注 Y）”。

### 与工具和模板配合

T3 用于拆分主张并生成来源核验表；T5 用于组合复盘时检查持仓逻辑是否基于经核对的数字。模板 53 SEC 原文核对表覆盖提交文件、报表行、XBRL 标签、附注与后续披露五栏；Terminal 的 30 家公司页只作为 SEC 数据的紧凑浏览入口，最终以 SEC 原文为准。

### 最小检查清单

- 是否记录 CIK、表单元、报告期与提交日期？
- 每个关键数字是否对应具体报表行或 XBRL 标签？
- 是否区分 GAAP/non-GAAP、财年/自然年、同比/环比？
- 是否检查附注中的一次性项目、分部、风险与后续披露？
- 是否保留核对日期与未解决问题清单？

## English

### Why it matters

AI is good at turning a 10-K into fluent paragraphs, but fluency is not accuracy: it may mix GAAP and adjusted figures, confuse fiscal and calendar years, miss one-off gains, or label a year-over-year change as sequential. SEC filing verification does not mean re-reading hundreds of pages word for word; it pins every key number and claim to a specific statement, footnote and XBRL tag so it can be traced.

### Common failure modes

First, checking only revenue and net income while ignoring diluted EPS, operating cash flow and capex linkages. Second, treating XBRL tags as the only truth without checking whether the company switched revenue tags (for example from Revenues to RevenueFromContractWithCustomerExcludingAssessedTax). Third, stitching quarterly 10-Q figures onto annual 10-K figures. Fourth, ignoring footnotes on segments, customer concentration, litigation, off-balance-sheet obligations and subsequent 8-K updates.

### Steps

Step one: locate the 10-K/10-Q and filing date on SEC EDGAR; record CIK, form type and period. Step two: split the AI summary into numbers, factual claims and causal/judgement statements — trace numbers to the income statement, balance sheet and cash-flow statement; factual claims to MD&A and footnotes; mark judgement sentences as opinions. Step three: check the basis — GAAP or non-GAAP, fiscal year-end, currency, restatements, one-off items and segment definitions. Step four: cross-check tags and values against XBRL companyfacts; when tags differ or are missing, go back to the original statements. Step five: check subsequent 8-K/10-Q filings for material changes, and note the evidence page or section, verification date and open questions.

### Example

A model writes “revenue grew 12% in 2025 and margins improved.” Going back to the 10-K: the revenue figure comes from the income statement — confirm it is comparable with the prior year and not a 10-Q quarter; state whether margin means gross, operating or net; if growth came from acquisitions or a one-off asset sale, check the footnotes and flag that it may not extrapolate. Downgrade the conclusion to: “On a GAAP basis, 2025 revenue rose 12% year over year, of which acquisitions contributed X percentage points (Note Y).”

### How it pairs with tools and templates

Use T3 to split claims and build a source-verification table; use T5 in portfolio reviews to check whether holding theses rest on verified numbers. Template 53 (SEC filing verification checklist) covers filing, statement line, XBRL tag, footnote and subsequent disclosure columns. The Terminal's 30-company pages are only a compact browsing entry for SEC data; the original filing remains authoritative.

### Minimum checklist

- Are CIK, form type, period and filing date recorded?
- Does every key number map to a statement line or XBRL tag?
- Are GAAP/non-GAAP, fiscal/calendar and YoY/QoQ distinctions explicit?
- Are one-off items, segments, risks and subsequent filings checked?
- Are verification dates and open questions kept in the notes?