---
slug: company-case-microsoft
category: workflow
order: 65
updated: 2026-12-29
titleZh: 微软：云订阅、资本开支与利润率
titleEn: Microsoft: cloud subscriptions, capex and margins
summaryZh: 以 SEC 10-K XBRL 年报为数据，用一张表看懂MICROSOFT CORP（MSFT）最新三年的营收、利润、利润率与现金流，并列出需要回到原文核对的口径与风险；这是研究案例，不是投资建议。
summaryEn: A research case built from SEC 10-K XBRL annual data, reading the latest three years of revenue, profit, margins and cash flow for MICROSOFT CORP (MSFT) and listing the definitions and risks to verify in the filing; not investment advice.
tools: T3,T5
---
## 中文

### 商业模式与收入来源

以企业软件订阅（Microsoft 365）、Azure 云服务与 Windows/游戏为支柱，收入具有较高经常性与客户黏性，但云与 AI 基础设施需要持续高额资本开支。 本案例使用 Terminal Lab 的 SEC EDGAR 紧凑快照（2026-12-29），最新财年营收约 331.84B 美元，同比 17.8%；净利率约 40.3%，营业利润率约 46.8%。这些数字只是研究的起点，不能替代 10-K 的分部、地区与产品拆解。

### 财务表：最近三个财年

| 财年 | 营业收入 | 营业利润 | 净利润 | 稀释 EPS | 经营现金流 | 资本开支 |
| --- | --- | --- | --- | --- | --- | --- |
| FY2026 (2026-06-30) | 331.84B | 155.24B | 133.75B | 17.95 | 182.94B | 115.95B |
| FY2025 (2025-06-30) | 281.72B | 128.53B | 101.83B | 13.64 | 136.16B | 64.55B |
| FY2024 (2024-06-30) | 245.12B | 109.43B | 88.14B | 11.80 | 118.55B | 44.48B |

最新财年自由现金流（经营现金流 − 资本开支）约为 66.99B。金融类公司（如银行）的营业利润与资本开支口径不适用时以 — 表示，不能与其他行业直接横比。

### 怎么读这些数字

先看增长与利润率是否来自核心业务：营收增长可能来自提价、并购或一次性资产出售，利润率提升也可能来自成本削减或会计口径变化。再看现金流与利润是否匹配：若净利润增长但经营现金流没有跟上，需要检查应收账款、存货与预收款项；反之，大额资本开支可能压低自由现金流但支持未来增长。

### 风险与口径边界

- Azure 增速与 AI 资本开支回报周期是估值核心变量。
- 大规模数据中心资本开支会压低自由现金流与折旧后利润。
- 反垄断、隐私与数据跨境监管。

数据说明：营收按 `RevenueFromContractWithCustomerExcludingAssessedTax` 等 XBRL 标签从最近 10-K 年报提取，未做拆股调整、重述调整或非 GAAP 调整；财年结束日以公司财年为准（最新财年截至 2026-06-30）。模型摘要可能混淆 GAAP 与 non-GAAP、季度与年度，或忽略附注中的一次性项目。请回到 SEC EDGAR 原文逐条核对，不要用单一比率替代完整研究。

### 核对清单

- 打开 MSFT 最新 10-K 与 10-Q，确认营收标签、币种、财年截止日与分部数据。
- 核对净利润、经营现金流与资本开支之间的勾稽；检查一次性项目与会计政策变化。
- 与同行业 2–3 家公司做归一化对比（最早共同财年 = 100），并写出一条证伪条件。
- 明确区分数据事实、解释与不确定项；不给出目标价、买卖建议或收益承诺。

## English

### Business model and revenue mix

Enterprise software subscriptions (Microsoft 365), Azure cloud and Windows/gaming; revenue is recurring and sticky, but cloud and AI infrastructure demand heavy ongoing capex. This case uses the Terminal Lab compact SEC EDGAR snapshot (2026-12-29). Latest fiscal-year revenue is about $331.84B, up 17.8% year over year; net margin is about 40.3% and operating margin about 46.8%. These numbers are only a starting point — read the 10-K segments, geography and product breakdowns before drawing conclusions.

### Financial table: latest three fiscal years

| Fiscal year | Revenue | Operating income | Net income | Diluted EPS | Operating cash flow | Capex |
| --- | --- | --- | --- | --- | --- | --- |
| FY2026 (2026-06-30) | 331.84B | 155.24B | 133.75B | 17.95 | 182.94B | 115.95B |
| FY2025 (2025-06-30) | 281.72B | 128.53B | 101.83B | 13.64 | 136.16B | 64.55B |
| FY2024 (2024-06-30) | 245.12B | 109.43B | 88.14B | 11.80 | 118.55B | 44.48B |

Latest fiscal-year free cash flow (operating cash flow minus capex) is about 66.99B. For financial firms such as banks, operating income and capex definitions may not apply (shown as —) and should not be compared mechanically with other industries.

### How to read the numbers

First ask where growth and margins come from: revenue growth can reflect pricing, M&A or one-off asset sales, while margin expansion can come from cost cuts or accounting changes. Then check whether cash flow matches earnings: if net income grows faster than operating cash flow, inspect receivables, inventory and deferred revenue; conversely, heavy capex can depress free cash flow while funding future growth.

### Risks and definition limits

- Azure growth and the payback on AI capex are central valuation variables.
- Large data-centre capex weighs on free cash flow and depreciation.
- Antitrust, privacy and cross-border data regulation.

Data note: revenue is extracted from the latest 10-K using XBRL tags such as `RevenueFromContractWithCustomerExcludingAssessedTax`; figures are not split-adjusted, restated or converted to non-GAAP, and fiscal year-end follows the company (latest year ended 2026-06-30). Model summaries can mix GAAP and non-GAAP, quarterly and annual figures, or omit one-off items in footnotes. Verify line by line against the SEC EDGAR filing; no single ratio is a substitute for full research.

### Verification checklist

- Open MSFT’s latest 10-K and 10-Q; confirm revenue tags, currency, fiscal year-end and segment data.
- Reconcile net income, operating cash flow and capex; inspect one-off items and accounting-policy changes.
- Compare with 2–3 industry peers on a normalised basis (first common fiscal year = 100) and state one falsification condition.
- Separate facts, interpretation and uncertainty; no price targets, buy/sell advice or return promises.
