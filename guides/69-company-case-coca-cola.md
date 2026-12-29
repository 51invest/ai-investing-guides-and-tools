---
slug: company-case-coca-cola
category: workflow
order: 69
updated: 2026-12-29
titleZh: 可口可乐：品牌特许、汇率与利润率
titleEn: Coca-Cola: brand franchise, FX and margins
summaryZh: 以 SEC 10-K XBRL 年报为数据，用一张表看懂COCA COLA CO（KO）最新三年的营收、利润、利润率与现金流，并列出需要回到原文核对的口径与风险；这是研究案例，不是投资建议。
summaryEn: A research case built from SEC 10-K XBRL annual data, reading the latest three years of revenue, profit, margins and cash flow for COCA COLA CO (KO) and listing the definitions and risks to verify in the filing; not investment advice.
tools: T3,T5
---
## 中文

### 商业模式与收入来源

以浓缩液与品牌授权为核心的饮料公司，装瓶业务多为特许经营，收入对全球销量、定价与汇率高度敏感；品牌与分销网络是护城河。 本案例使用 Terminal Lab 的 SEC EDGAR 紧凑快照（2026-12-29），最新财年营收约 47.94B 美元，同比 1.9%；净利率约 27.3%，营业利润率约 28.7%。这些数字只是研究的起点，不能替代 10-K 的分部、地区与产品拆解。

### 财务表：最近三个财年

| 财年 | 营业收入 | 营业利润 | 净利润 | 稀释 EPS | 经营现金流 | 资本开支 |
| --- | --- | --- | --- | --- | --- | --- |
| FY2025 (2025-12-31) | 47.94B | 13.76B | 13.11B | 3.04 | 7.41B | 2.11B |
| FY2024 (2024-12-31) | 47.06B | 9.99B | 10.63B | 2.46 | 6.80B | 2.06B |
| FY2023 (2023-12-31) | 45.75B | 11.31B | 10.71B | 2.47 | 11.60B | 1.85B |

最新财年自由现金流（经营现金流 − 资本开支）约为 5.30B。金融类公司（如银行）的营业利润与资本开支口径不适用时以 — 表示，不能与其他行业直接横比。

### 怎么读这些数字

先看增长与利润率是否来自核心业务：营收增长可能来自提价、并购或一次性资产出售，利润率提升也可能来自成本削减或会计口径变化。再看现金流与利润是否匹配：若净利润增长但经营现金流没有跟上，需要检查应收账款、存货与预收款项；反之，大额资本开支可能压低自由现金流但支持未来增长。

### 风险与口径边界

- 美元走强会压低海外收入折算与利润率。
- 含糖饮料税、健康趋势与新兴市场汇率。
- 原材料（糖、铝、PET）价格与供应链波动。

数据说明：营收按 `Revenues` 等 XBRL 标签从最近 10-K 年报提取，未做拆股调整、重述调整或非 GAAP 调整；财年结束日以公司财年为准（最新财年截至 2025-12-31）。模型摘要可能混淆 GAAP 与 non-GAAP、季度与年度，或忽略附注中的一次性项目。请回到 SEC EDGAR 原文逐条核对，不要用单一比率替代完整研究。

### 核对清单

- 打开 KO 最新 10-K 与 10-Q，确认营收标签、币种、财年截止日与分部数据。
- 核对净利润、经营现金流与资本开支之间的勾稽；检查一次性项目与会计政策变化。
- 与同行业 2–3 家公司做归一化对比（最早共同财年 = 100），并写出一条证伪条件。
- 明确区分数据事实、解释与不确定项；不给出目标价、买卖建议或收益承诺。

## English

### Business model and revenue mix

A beverage company built on concentrate and brand licensing, with much bottling franchised; revenue is sensitive to global volumes, pricing and FX, while brand and distribution are the moat. This case uses the Terminal Lab compact SEC EDGAR snapshot (2026-12-29). Latest fiscal-year revenue is about $47.94B, up 1.9% year over year; net margin is about 27.3% and operating margin about 28.7%. These numbers are only a starting point — read the 10-K segments, geography and product breakdowns before drawing conclusions.

### Financial table: latest three fiscal years

| Fiscal year | Revenue | Operating income | Net income | Diluted EPS | Operating cash flow | Capex |
| --- | --- | --- | --- | --- | --- | --- |
| FY2025 (2025-12-31) | 47.94B | 13.76B | 13.11B | 3.04 | 7.41B | 2.11B |
| FY2024 (2024-12-31) | 47.06B | 9.99B | 10.63B | 2.46 | 6.80B | 2.06B |
| FY2023 (2023-12-31) | 45.75B | 11.31B | 10.71B | 2.47 | 11.60B | 1.85B |

Latest fiscal-year free cash flow (operating cash flow minus capex) is about 5.30B. For financial firms such as banks, operating income and capex definitions may not apply (shown as —) and should not be compared mechanically with other industries.

### How to read the numbers

First ask where growth and margins come from: revenue growth can reflect pricing, M&A or one-off asset sales, while margin expansion can come from cost cuts or accounting changes. Then check whether cash flow matches earnings: if net income grows faster than operating cash flow, inspect receivables, inventory and deferred revenue; conversely, heavy capex can depress free cash flow while funding future growth.

### Risks and definition limits

- A stronger dollar cuts reported overseas revenue and margins.
- Sugar taxes, health trends and emerging-market currencies.
- Input costs (sugar, aluminium, PET) and supply-chain swings.

Data note: revenue is extracted from the latest 10-K using XBRL tags such as `Revenues`; figures are not split-adjusted, restated or converted to non-GAAP, and fiscal year-end follows the company (latest year ended 2025-12-31). Model summaries can mix GAAP and non-GAAP, quarterly and annual figures, or omit one-off items in footnotes. Verify line by line against the SEC EDGAR filing; no single ratio is a substitute for full research.

### Verification checklist

- Open KO’s latest 10-K and 10-Q; confirm revenue tags, currency, fiscal year-end and segment data.
- Reconcile net income, operating cash flow and capex; inspect one-off items and accounting-policy changes.
- Compare with 2–3 industry peers on a normalised basis (first common fiscal year = 100) and state one falsification condition.
- Separate facts, interpretation and uncertainty; no price targets, buy/sell advice or return promises.
