---
slug: company-case-apple
category: workflow
order: 64
updated: 2026-12-29
titleZh: 苹果公司：硬件现金流、回购与估值边界
titleEn: Apple: hardware cash flow, buybacks and valuation limits
summaryZh: 以 SEC 10-K XBRL 年报为数据，用一张表看懂Apple Inc.（AAPL）最新三年的营收、利润、利润率与现金流，并列出需要回到原文核对的口径与风险；这是研究案例，不是投资建议。
summaryEn: A research case built from SEC 10-K XBRL annual data, reading the latest three years of revenue, profit, margins and cash flow for Apple Inc. (AAPL) and listing the definitions and risks to verify in the filing; not investment advice.
tools: T3,T5
---
## 中文

### 商业模式与收入来源

以消费电子硬件（iPhone、Mac、可穿戴）与服务收入为核心，依靠品牌、生态与供应链管理获取高毛利，并用大额经营现金流进行回购与分红。 本案例使用 Terminal Lab 的 SEC EDGAR 紧凑快照（2026-12-29），最新财年营收约 478.83B 美元，同比 15.1%；净利率约 27.6%，营业利润率约 33.0%。这些数字只是研究的起点，不能替代 10-K 的分部、地区与产品拆解。

### 财务表：最近三个财年

| 财年 | 营业收入 | 营业利润 | 净利润 | 稀释 EPS | 经营现金流 | 资本开支 |
| --- | --- | --- | --- | --- | --- | --- |
| FY2026 (2026-09-26) | 478.83B | 158.06B | 132.18B | 8.98 | 145.10B | 9.04B |
| FY2025 (2025-09-27) | 416.16B | 133.05B | 112.01B | 7.46 | 111.48B | 12.71B |
| FY2024 (2024-09-28) | 391.04B | 123.22B | 93.74B | 6.08 | 118.25B | 9.45B |

最新财年自由现金流（经营现金流 − 资本开支）约为 136.06B。金融类公司（如银行）的营业利润与资本开支口径不适用时以 — 表示，不能与其他行业直接横比。

### 怎么读这些数字

先看增长与利润率是否来自核心业务：营收增长可能来自提价、并购或一次性资产出售，利润率提升也可能来自成本削减或会计口径变化。再看现金流与利润是否匹配：若净利润增长但经营现金流没有跟上，需要检查应收账款、存货与预收款项；反之，大额资本开支可能压低自由现金流但支持未来增长。

### 风险与口径边界

- 收入高度依赖 iPhone 产品周期与换机节奏。
- 服务业务毛利率高但受监管（应用商店、反垄断）与地区政策影响。
- 供应链集中在中国与亚洲，关税、地缘与汇率会改变利润率。

数据说明：营收按 `RevenueFromContractWithCustomerExcludingAssessedTax` 等 XBRL 标签从最近 10-K 年报提取，未做拆股调整、重述调整或非 GAAP 调整；财年结束日以公司财年为准（最新财年截至 2026-09-26）。模型摘要可能混淆 GAAP 与 non-GAAP、季度与年度，或忽略附注中的一次性项目。请回到 SEC EDGAR 原文逐条核对，不要用单一比率替代完整研究。

### 核对清单

- 打开 AAPL 最新 10-K 与 10-Q，确认营收标签、币种、财年截止日与分部数据。
- 核对净利润、经营现金流与资本开支之间的勾稽；检查一次性项目与会计政策变化。
- 与同行业 2–3 家公司做归一化对比（最早共同财年 = 100），并写出一条证伪条件。
- 明确区分数据事实、解释与不确定项；不给出目标价、买卖建议或收益承诺。

## English

### Business model and revenue mix

Consumer-electronics hardware (iPhone, Mac, wearables) plus services, built on brand, ecosystem and supply-chain management, with large operating cash flow funding buybacks and dividends. This case uses the Terminal Lab compact SEC EDGAR snapshot (2026-12-29). Latest fiscal-year revenue is about $478.83B, up 15.1% year over year; net margin is about 27.6% and operating margin about 33.0%. These numbers are only a starting point — read the 10-K segments, geography and product breakdowns before drawing conclusions.

### Financial table: latest three fiscal years

| Fiscal year | Revenue | Operating income | Net income | Diluted EPS | Operating cash flow | Capex |
| --- | --- | --- | --- | --- | --- | --- |
| FY2026 (2026-09-26) | 478.83B | 158.06B | 132.18B | 8.98 | 145.10B | 9.04B |
| FY2025 (2025-09-27) | 416.16B | 133.05B | 112.01B | 7.46 | 111.48B | 12.71B |
| FY2024 (2024-09-28) | 391.04B | 123.22B | 93.74B | 6.08 | 118.25B | 9.45B |

Latest fiscal-year free cash flow (operating cash flow minus capex) is about 136.06B. For financial firms such as banks, operating income and capex definitions may not apply (shown as —) and should not be compared mechanically with other industries.

### How to read the numbers

First ask where growth and margins come from: revenue growth can reflect pricing, M&A or one-off asset sales, while margin expansion can come from cost cuts or accounting changes. Then check whether cash flow matches earnings: if net income grows faster than operating cash flow, inspect receivables, inventory and deferred revenue; conversely, heavy capex can depress free cash flow while funding future growth.

### Risks and definition limits

- Revenue depends heavily on iPhone cycles and upgrade timing.
- Services carry high margins but face app-store regulation and regional policy risk.
- Concentrated Asian supply chains expose margins to tariffs, geopolitics and FX.

Data note: revenue is extracted from the latest 10-K using XBRL tags such as `RevenueFromContractWithCustomerExcludingAssessedTax`; figures are not split-adjusted, restated or converted to non-GAAP, and fiscal year-end follows the company (latest year ended 2026-09-26). Model summaries can mix GAAP and non-GAAP, quarterly and annual figures, or omit one-off items in footnotes. Verify line by line against the SEC EDGAR filing; no single ratio is a substitute for full research.

### Verification checklist

- Open AAPL’s latest 10-K and 10-Q; confirm revenue tags, currency, fiscal year-end and segment data.
- Reconcile net income, operating cash flow and capex; inspect one-off items and accounting-policy changes.
- Compare with 2–3 industry peers on a normalised basis (first common fiscal year = 100) and state one falsification condition.
- Separate facts, interpretation and uncertainty; no price targets, buy/sell advice or return promises.
