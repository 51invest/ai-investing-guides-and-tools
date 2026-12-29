---
slug: company-case-nvidia
category: workflow
order: 66
updated: 2026-12-29
titleZh: 英伟达：AI 芯片周期、毛利率与客户集中
titleEn: NVIDIA: AI chip cycle, gross margin and customer concentration
summaryZh: 以 SEC 10-K XBRL 年报为数据，用一张表看懂NVIDIA CORP（NVDA）最新三年的营收、利润、利润率与现金流，并列出需要回到原文核对的口径与风险；这是研究案例，不是投资建议。
summaryEn: A research case built from SEC 10-K XBRL annual data, reading the latest three years of revenue, profit, margins and cash flow for NVIDIA CORP (NVDA) and listing the definitions and risks to verify in the filing; not investment advice.
tools: T3,T5
---
## 中文

### 商业模式与收入来源

以 GPU 与加速计算平台（数据中心、游戏、专业可视化、汽车）为核心，需求由 AI 基础设施投资驱动，周期性与供应链（先进封装、HBM）约束明显。 本案例使用 Terminal Lab 的 SEC EDGAR 紧凑快照（2026-12-29），最新财年营收约 215.94B 美元，同比 65.5%；净利率约 55.6%，营业利润率约 60.4%。这些数字只是研究的起点，不能替代 10-K 的分部、地区与产品拆解。

### 财务表：最近三个财年

| 财年 | 营业收入 | 营业利润 | 净利润 | 稀释 EPS | 经营现金流 | 资本开支 |
| --- | --- | --- | --- | --- | --- | --- |
| FY2026 (2026-01-25) | 215.94B | 130.39B | 120.07B | 4.90 | 102.72B | — |
| FY2025 (2025-01-26) | 130.50B | 81.45B | 72.88B | 2.94 | 64.09B | — |
| FY2024 (2024-01-28) | 60.92B | 32.97B | 29.76B | 1.19 | 28.09B | — |

最新财年自由现金流（经营现金流 − 资本开支）约为 —。金融类公司（如银行）的营业利润与资本开支口径不适用时以 — 表示，不能与其他行业直接横比。

### 怎么读这些数字

先看增长与利润率是否来自核心业务：营收增长可能来自提价、并购或一次性资产出售，利润率提升也可能来自成本削减或会计口径变化。再看现金流与利润是否匹配：若净利润增长但经营现金流没有跟上，需要检查应收账款、存货与预收款项；反之，大额资本开支可能压低自由现金流但支持未来增长。

### 风险与口径边界

- AI 资本开支周期若放缓，营收与毛利率可能同时回落。
- 客户集中于少数超大规模云厂商与主权/企业客户，订单可见度有限。
- 出口管制、地缘政治与竞争对手自研芯片。

数据说明：营收按 `Revenues` 等 XBRL 标签从最近 10-K 年报提取，未做拆股调整、重述调整或非 GAAP 调整；财年结束日以公司财年为准（最新财年截至 2026-01-25）。模型摘要可能混淆 GAAP 与 non-GAAP、季度与年度，或忽略附注中的一次性项目。请回到 SEC EDGAR 原文逐条核对，不要用单一比率替代完整研究。

### 核对清单

- 打开 NVDA 最新 10-K 与 10-Q，确认营收标签、币种、财年截止日与分部数据。
- 核对净利润、经营现金流与资本开支之间的勾稽；检查一次性项目与会计政策变化。
- 与同行业 2–3 家公司做归一化对比（最早共同财年 = 100），并写出一条证伪条件。
- 明确区分数据事实、解释与不确定项；不给出目标价、买卖建议或收益承诺。

## English

### Business model and revenue mix

GPUs and accelerated-computing platforms (data centre, gaming, professional visualisation, auto); demand is driven by AI infrastructure spending with strong cyclicality and supply-chain constraints (advanced packaging, HBM). This case uses the Terminal Lab compact SEC EDGAR snapshot (2026-12-29). Latest fiscal-year revenue is about $215.94B, up 65.5% year over year; net margin is about 55.6% and operating margin about 60.4%. These numbers are only a starting point — read the 10-K segments, geography and product breakdowns before drawing conclusions.

### Financial table: latest three fiscal years

| Fiscal year | Revenue | Operating income | Net income | Diluted EPS | Operating cash flow | Capex |
| --- | --- | --- | --- | --- | --- | --- |
| FY2026 (2026-01-25) | 215.94B | 130.39B | 120.07B | 4.90 | 102.72B | — |
| FY2025 (2025-01-26) | 130.50B | 81.45B | 72.88B | 2.94 | 64.09B | — |
| FY2024 (2024-01-28) | 60.92B | 32.97B | 29.76B | 1.19 | 28.09B | — |

Latest fiscal-year free cash flow (operating cash flow minus capex) is about —. For financial firms such as banks, operating income and capex definitions may not apply (shown as —) and should not be compared mechanically with other industries.

### How to read the numbers

First ask where growth and margins come from: revenue growth can reflect pricing, M&A or one-off asset sales, while margin expansion can come from cost cuts or accounting changes. Then check whether cash flow matches earnings: if net income grows faster than operating cash flow, inspect receivables, inventory and deferred revenue; conversely, heavy capex can depress free cash flow while funding future growth.

### Risks and definition limits

- If AI capex slows, revenue and margins can fall together.
- Customers are concentrated among a few hyperscalers and sovereign/enterprise buyers with limited order visibility.
- Export controls, geopolitics and in-house chips from rivals.

Data note: revenue is extracted from the latest 10-K using XBRL tags such as `Revenues`; figures are not split-adjusted, restated or converted to non-GAAP, and fiscal year-end follows the company (latest year ended 2026-01-25). Model summaries can mix GAAP and non-GAAP, quarterly and annual figures, or omit one-off items in footnotes. Verify line by line against the SEC EDGAR filing; no single ratio is a substitute for full research.

### Verification checklist

- Open NVDA’s latest 10-K and 10-Q; confirm revenue tags, currency, fiscal year-end and segment data.
- Reconcile net income, operating cash flow and capex; inspect one-off items and accounting-policy changes.
- Compare with 2–3 industry peers on a normalised basis (first common fiscal year = 100) and state one falsification condition.
- Separate facts, interpretation and uncertainty; no price targets, buy/sell advice or return promises.
