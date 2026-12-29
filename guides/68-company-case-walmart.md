---
slug: company-case-walmart
category: workflow
order: 68
updated: 2026-12-29
titleZh: 沃尔玛：零售规模、薄利与现金流
titleEn: Walmart: retail scale, thin margins and cash flow
summaryZh: 以 SEC 10-K XBRL 年报为数据，用一张表看懂Walmart Inc.（WMT）最新三年的营收、利润、利润率与现金流，并列出需要回到原文核对的口径与风险；这是研究案例，不是投资建议。
summaryEn: A research case built from SEC 10-K XBRL annual data, reading the latest three years of revenue, profit, margins and cash flow for Walmart Inc. (WMT) and listing the definitions and risks to verify in the filing; not investment advice.
tools: T3,T5
---
## 中文

### 商业模式与收入来源

全球最大实体零售与杂货零售商，依靠规模采购、物流网络与低价定位获得稳定客流；净利率很薄，利润对成本、工资与供应链效率高度敏感。 本案例使用 Terminal Lab 的 SEC EDGAR 紧凑快照（2026-12-29），最新财年营收约 706.41B 美元，同比 4.7%；净利率约 3.1%，营业利润率约 4.2%。这些数字只是研究的起点，不能替代 10-K 的分部、地区与产品拆解。

### 财务表：最近三个财年

| 财年 | 营业收入 | 营业利润 | 净利润 | 稀释 EPS | 经营现金流 | 资本开支 |
| --- | --- | --- | --- | --- | --- | --- |
| FY2026 (2026-01-31) | 706.41B | 29.82B | 21.89B | 2.73 | 41.56B | 26.64B |
| FY2025 (2025-01-31) | 674.54B | 29.35B | 19.44B | 2.41 | 36.44B | 23.78B |
| FY2024 (2024-01-31) | 642.64B | 27.01B | 15.51B | 1.91 | 35.73B | 20.61B |

最新财年自由现金流（经营现金流 − 资本开支）约为 14.92B。金融类公司（如银行）的营业利润与资本开支口径不适用时以 — 表示，不能与其他行业直接横比。

### 怎么读这些数字

先看增长与利润率是否来自核心业务：营收增长可能来自提价、并购或一次性资产出售，利润率提升也可能来自成本削减或会计口径变化。再看现金流与利润是否匹配：若净利润增长但经营现金流没有跟上，需要检查应收账款、存货与预收款项；反之，大额资本开支可能压低自由现金流但支持未来增长。

### 风险与口径边界

- 同店销售、客单价与消费降级/升级影响收入。
- 工资、运费与关税推高成本，净利率对 1% 成本变动很敏感。
- 电商投入与自动化资本开支影响自由现金流。

数据说明：营收按 `RevenueFromContractWithCustomerExcludingAssessedTax` 等 XBRL 标签从最近 10-K 年报提取，未做拆股调整、重述调整或非 GAAP 调整；财年结束日以公司财年为准（最新财年截至 2026-01-31）。模型摘要可能混淆 GAAP 与 non-GAAP、季度与年度，或忽略附注中的一次性项目。请回到 SEC EDGAR 原文逐条核对，不要用单一比率替代完整研究。

### 核对清单

- 打开 WMT 最新 10-K 与 10-Q，确认营收标签、币种、财年截止日与分部数据。
- 核对净利润、经营现金流与资本开支之间的勾稽；检查一次性项目与会计政策变化。
- 与同行业 2–3 家公司做归一化对比（最早共同财年 = 100），并写出一条证伪条件。
- 明确区分数据事实、解释与不确定项；不给出目标价、买卖建议或收益承诺。

## English

### Business model and revenue mix

The largest physical retailer and grocer, built on purchasing scale, logistics and low-price positioning; net margins are thin and profit is highly sensitive to costs, wages and supply-chain efficiency. This case uses the Terminal Lab compact SEC EDGAR snapshot (2026-12-29). Latest fiscal-year revenue is about $706.41B, up 4.7% year over year; net margin is about 3.1% and operating margin about 4.2%. These numbers are only a starting point — read the 10-K segments, geography and product breakdowns before drawing conclusions.

### Financial table: latest three fiscal years

| Fiscal year | Revenue | Operating income | Net income | Diluted EPS | Operating cash flow | Capex |
| --- | --- | --- | --- | --- | --- | --- |
| FY2026 (2026-01-31) | 706.41B | 29.82B | 21.89B | 2.73 | 41.56B | 26.64B |
| FY2025 (2025-01-31) | 674.54B | 29.35B | 19.44B | 2.41 | 36.44B | 23.78B |
| FY2024 (2024-01-31) | 642.64B | 27.01B | 15.51B | 1.91 | 35.73B | 20.61B |

Latest fiscal-year free cash flow (operating cash flow minus capex) is about 14.92B. For financial firms such as banks, operating income and capex definitions may not apply (shown as —) and should not be compared mechanically with other industries.

### How to read the numbers

First ask where growth and margins come from: revenue growth can reflect pricing, M&A or one-off asset sales, while margin expansion can come from cost cuts or accounting changes. Then check whether cash flow matches earnings: if net income grows faster than operating cash flow, inspect receivables, inventory and deferred revenue; conversely, heavy capex can depress free cash flow while funding future growth.

### Risks and definition limits

- Comparable sales, basket size and trade-down/up behaviour drive revenue.
- Wages, freight and tariffs raise costs; thin net margins are highly sensitive.
- E-commerce and automation capex affect free cash flow.

Data note: revenue is extracted from the latest 10-K using XBRL tags such as `RevenueFromContractWithCustomerExcludingAssessedTax`; figures are not split-adjusted, restated or converted to non-GAAP, and fiscal year-end follows the company (latest year ended 2026-01-31). Model summaries can mix GAAP and non-GAAP, quarterly and annual figures, or omit one-off items in footnotes. Verify line by line against the SEC EDGAR filing; no single ratio is a substitute for full research.

### Verification checklist

- Open WMT’s latest 10-K and 10-Q; confirm revenue tags, currency, fiscal year-end and segment data.
- Reconcile net income, operating cash flow and capex; inspect one-off items and accounting-policy changes.
- Compare with 2–3 industry peers on a normalised basis (first common fiscal year = 100) and state one falsification condition.
- Separate facts, interpretation and uncertainty; no price targets, buy/sell advice or return promises.
