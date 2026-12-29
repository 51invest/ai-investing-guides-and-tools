# 模板 53 · SEC 原文核对表（SEC Filing Original-Text Verification Checklist）

## 使用场景

当文章、AI 摘要或公司分析引用了 10-K、10-Q、8-K、代理声明或 XBRL 财务数字时，用这张表逐条回到 SEC EDGAR 原文核对日期、口径、单位与措辞，不把二手摘要当来源。

## English use case

Use when an article, AI summary or company note cites a 10-K, 10-Q, 8-K, proxy statement or XBRL figure: verify the original SEC EDGAR text for date, definition, unit and wording instead of trusting a secondary summary.

## 中文模板

```text
请把以下公司披露主张整理成一张“原文核对表”（公司：{{名称/代码}}；主张或摘要：{{待核对文本}}；拟引用文件：{{10-K/10-Q/8-K/年份}}）：
1. 文件定位：每条主张对应的 accession number、form type、filing date、报告期（period of report）与原文 URL/页码或段落定位。
2. 数字与单位：把每个数字对应到 XBRL tag 或在原文中的表格位置，写明单位（千/百万/美元/股/百分比）、是否年化或同比、是否为 GAAP/非 GAAP、是否重述或拆股调整。
3. 口径差异：核对 revenue、operating income、net income、EPS、diluted shares、free cash flow 等常用指标的标签与定义；不同 tag 不可直接混用。
4. 措辞核对：把“风险因素”“管理层讨论与分析”“流动性”中的关键句与原文逐字比对；区分事实陈述、管理层展望、分析师推算与观点。
5. 时间与版本：核对 10-K 与 10-Q、8-K 后续更新、修订文件（10-K/A）和最新申报；注明是否存在更晚更正。
6. 结论：输出“主张—原文证据—是否一致—差异说明—风险等级（高/中/低）—还需补的证据”六列表；找不到原文的写“未在原文中定位到”，不要补造。
最后列出至少两条可能推翻摘要的反证或遗漏风险；本表不构成投资建议或法律意见。
```

## English template

```text
You are a disclosure-verification analyst. Turn the following claims into an original-source checklist (company: {{name/ticker}}; claim or summary: {{text to verify}}; intended filing: {{10-K/10-Q/8-K/year}}):
1. Locate the filing: for each claim, give the accession number, form type, filing date, period of report and exact section/page/paragraph or URL on SEC EDGAR.
2. Numbers and units: map each figure to its XBRL tag or original table location; state units (thousands/millions/USD/shares/percent), whether annualised or year-over-year, GAAP vs non-GAAP, and any restatement or split adjustment.
3. Definition gaps: compare common measures such as revenue, operating income, net income, EPS, diluted shares and free cash flow; do not mix different tags as if they were identical.
4. Wording check: compare key sentences from risk factors, MD&A and liquidity sections with the original text word by word; separate facts, management outlook, analyst estimates and opinions.
5. Time and versions: check the 10-K against 10-Qs, later 8-Ks, amendments (10-K/A) and subsequent filings; note any newer correction.
6. Output a six-column table: claim, original-source evidence, consistent yes/no, explanation of differences, risk level (high/medium/low), missing evidence. If the original text cannot be located, write "not located in the filing" and do not invent it.
Finish with at least two counterexamples or omissions that could overturn the summary; this is not investment or legal advice.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料；不要粘贴未公开信息、账户或持仓。
- SEC 原文以 EDGAR 页面和 XBRL 为准；本模板不构成投资建议或法律意见。