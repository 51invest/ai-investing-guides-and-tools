---
slug: company-case-jpmorgan
category: workflow
order: 67
updated: 2026-12-29
titleZh: 摩根大通：银行报表、净息差与信用成本
titleEn: JPMorgan: bank statements, net interest margin and credit costs
summaryZh: 以 SEC 10-K XBRL 年报为数据，用一张表看懂JPMORGAN CHASE & CO（JPM）最新三年的营收、利润、利润率与现金流，并列出需要回到原文核对的口径与风险；这是研究案例，不是投资建议。
summaryEn: A research case built from SEC 10-K XBRL annual data, reading the latest three years of revenue, profit, margins and cash flow for JPMORGAN CHASE & CO (JPM) and listing the definitions and risks to verify in the filing; not investment advice.
tools: T3,T5
---
## 中文

### 商业模式与收入来源

全美最大银行之一，收入来自净利息收入、投行与交易手续费、资产管理等；资产负债表庞大，经营现金流与资本开支含义与制造业不同。 本案例使用 Terminal Lab 的 SEC EDGAR 紧凑快照（2026-12-29），最新财年营收约 182.45B 美元，同比 2.8%；净利率约 31.3%，营业利润率约 —%。这些数字只是研究的起点，不能替代 10-K 的分部、地区与产品拆解。

### 财务表：最近三个财年

| 财年 | 营业收入 | 营业利润 | 净利润 | 稀释 EPS | 经营现金流 | 资本开支 |
| --- | --- | --- | --- | --- | --- | --- |
| FY2025 (2025-12-31) | 182.45B | — | 57.05B | 20.02 | -147.78B | — |
| FY2024 (2024-12-31) | 177.56B | — | 58.47B | 19.75 | -42.01B | — |
| FY2023 (2023-12-31) | 158.10B | — | 49.55B | 16.23 | 12.97B | — |

最新财年自由现金流（经营现金流 − 资本开支）约为 不适用（银行经营现金流口径不同）。金融类公司（如银行）的营业利润与资本开支口径不适用时以 — 表示，不能与其他行业直接横比。

### 怎么读这些数字

先看增长与利润率是否来自核心业务：营收增长可能来自提价、并购或一次性资产出售，利润率提升也可能来自成本削减或会计口径变化。再看现金流与利润是否匹配：若净利润增长但经营现金流没有跟上，需要检查应收账款、存货与预收款项；反之，大额资本开支可能压低自由现金流但支持未来增长。

### 风险与口径边界

- 利率曲线、存款成本与信贷损失准备金直接决定净息差与利润。
- 监管资本要求（Basel III 等）限制回购与分红节奏。
- 交易与投行业务受市场波动与并购周期影响。

数据说明：营收按 `Revenues` 等 XBRL 标签从最近 10-K 年报提取，未做拆股调整、重述调整或非 GAAP 调整；财年结束日以公司财年为准（最新财年截至 2025-12-31）。模型摘要可能混淆 GAAP 与 non-GAAP、季度与年度，或忽略附注中的一次性项目。请回到 SEC EDGAR 原文逐条核对，不要用单一比率替代完整研究。

### 核对清单

- 打开 JPM 最新 10-K 与 10-Q，确认营收标签、币种、财年截止日与分部数据。
- 核对净利润、经营现金流与资本开支之间的勾稽；检查一次性项目与会计政策变化。
- 与同行业 2–3 家公司做归一化对比（最早共同财年 = 100），并写出一条证伪条件。
- 明确区分数据事实、解释与不确定项；不给出目标价、买卖建议或收益承诺。

## English

### Business model and revenue mix

One of the largest US banks; revenue comes from net interest income, investment-banking and trading fees, asset management and more. Its huge balance sheet makes operating cash flow and capex mean very different things than for manufacturers. This case uses the Terminal Lab compact SEC EDGAR snapshot (2026-12-29). Latest fiscal-year revenue is about $182.45B, up 2.8% year over year; net margin is about 31.3% and operating margin about —%. These numbers are only a starting point — read the 10-K segments, geography and product breakdowns before drawing conclusions.

### Financial table: latest three fiscal years

| Fiscal year | Revenue | Operating income | Net income | Diluted EPS | Operating cash flow | Capex |
| --- | --- | --- | --- | --- | --- | --- |
| FY2025 (2025-12-31) | 182.45B | — | 57.05B | 20.02 | -147.78B | — |
| FY2024 (2024-12-31) | 177.56B | — | 58.47B | 19.75 | -42.01B | — |
| FY2023 (2023-12-31) | 158.10B | — | 49.55B | 16.23 | 12.97B | — |

Latest fiscal-year free cash flow (operating cash flow minus capex) is about 不适用（银行经营现金流口径不同）. For financial firms such as banks, operating income and capex definitions may not apply (shown as —) and should not be compared mechanically with other industries.

### How to read the numbers

First ask where growth and margins come from: revenue growth can reflect pricing, M&A or one-off asset sales, while margin expansion can come from cost cuts or accounting changes. Then check whether cash flow matches earnings: if net income grows faster than operating cash flow, inspect receivables, inventory and deferred revenue; conversely, heavy capex can depress free cash flow while funding future growth.

### Risks and definition limits

- Yield curve, deposit costs and loan-loss reserves drive net interest margin and profit.
- Regulatory capital rules (Basel III etc.) constrain buybacks and dividends.
- Trading and investment banking track market volatility and deal cycles.

Data note: revenue is extracted from the latest 10-K using XBRL tags such as `Revenues`; figures are not split-adjusted, restated or converted to non-GAAP, and fiscal year-end follows the company (latest year ended 2025-12-31). Model summaries can mix GAAP and non-GAAP, quarterly and annual figures, or omit one-off items in footnotes. Verify line by line against the SEC EDGAR filing; no single ratio is a substitute for full research.

### Verification checklist

- Open JPM’s latest 10-K and 10-Q; confirm revenue tags, currency, fiscal year-end and segment data.
- Reconcile net income, operating cash flow and capex; inspect one-off items and accounting-policy changes.
- Compare with 2–3 industry peers on a normalised basis (first common fiscal year = 100) and state one falsification condition.
- Separate facts, interpretation and uncertainty; no price targets, buy/sell advice or return promises.
