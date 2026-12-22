---
slug: valuation-assumption-stress-test
category: workflow
order: 47
updated: 2026-12-22
titleZh: 估值假设压力测试：增长、利润率与折现率
titleEn: Valuation Assumption Stress Test: Growth, Margins and Discount Rates
summaryZh: 把估值拆成可调整的假设，在统一表格中联动测试增长、利润率、资本开支和折现率变化。
summaryEn: Break valuation into adjustable assumptions and test growth, margins, capital spending and discount rates together in a consistent table.
tools: T1,T2,T4,T5
---
## 中文

### 为什么重要

估值争议通常不是“用哪种模型”，而是输入假设的分歧：收入增速能维持多久、利润率能否随规模提升、资本开支和营运资本占用多少、折现率应包含哪些风险。把模型当黑箱，容易只争论目标价而看不见真正敏感的变量。

压力测试的作用是找出估值对哪些假设最敏感，以及哪些变化会同时发生。增长放缓常伴随利润率下降和资本回报走弱，折现率上升也可能来自风险溢价扩大；同步压力测试比单变量微调更接近现实。

### 常见失败模式

- 只调增长率，不调整利润率、资本开支和折现率，得出“影响不大”的伪结论。
- 终值增长率长期高于经济增速，却不解释竞争优势和再投资回报。
- 折现率和现金流名义口径不匹配，例如用名义利率折现实际现金流。

### 操作步骤

1. 把模型输入列成一张表：收入增速、毛利率、费用率、资本开支、营运资本、税率、折现率与终值假设，注明每个数值的来源或判断。
2. 设定基准、乐观、压力三组情景，每组保持内部一致，例如增长下降时同步下调利润率或提高资本成本。
3. 做敏感性矩阵，观察企业价值对增长和折现率的联合变化，并标出会改变结论的临界值。
4. 让 AI 帮忙找遗漏假设和反例，但所有公式与表格在本地复算，并保留版本与来源。

### 示例

若一家公司长期增长率从一定水平下调，且资本回报率同步下降，自由现金流和终值都会变化；只把增长率换小却保留高利润率，会高估压力情景下的价值。

### 与工具和模板配合

用 T1 明确估值对象与时间视角，T2 攻击增长和利润率假设，T4 统一财务与宏观数据口径，T5 选择表格或脚本完成复算。模板 37 帮助生成可审计的估值压力测试表。

### 最小检查清单

- 每个关键假设是否有来源或明确标注为判断？
- 情景内部是否一致？
- 终值假设是否保守且可解释？
- 名义实际口径和币种是否统一？

## English

### Why it matters

Valuation disputes are usually less about which model and more about inputs: how long growth lasts, whether margins rise with scale, how much capital and working capital are needed, and what risks belong in the discount rate. Treating the model as a black box turns the debate into target prices while hiding the sensitive variables.

Stress testing shows which assumptions dominate and which tend to move together. Slower growth often comes with weaker margins and returns, while a higher discount rate can come from a wider risk premium; joint stress is more realistic than tweaking one input at a time.

### Common failure modes

- Changing only growth while holding margins, capex and discount rates fixed, producing a false view that the valuation is insensitive.
- Assuming perpetual terminal growth above the economy without explaining competitive advantage and reinvestment returns.
- Mismatching nominal discount rates with real cash flows or the reverse.

### Steps

1. List model inputs in one table: revenue growth, gross margin, expenses, capex, working capital, tax, discount rate and terminal assumptions, noting whether each is sourced or judged.
2. Define base, optimistic and stress scenarios that are internally consistent, for example cutting growth alongside margins or raising cost of capital.
3. Build a sensitivity matrix showing how value moves with growth and discount rate together, marking critical values where the conclusion changes.
4. Ask AI to find missing assumptions and counterexamples, while recomputing all formulas and tables locally and keeping versions and sources.

### Example

If a company’s long-run growth is cut while returns on capital also fall, both free cash flow and terminal value change; lowering growth but keeping peak margins overstates value in the stress case.

### How it pairs with tools and templates

Use T1 to frame the valuation and horizon, T2 to challenge growth and margin assumptions, T4 to align financial and macro data and T5 to select spreadsheets or scripts for recomputation. Template 37 generates an auditable valuation stress table.

### Minimum checklist

- Is every key assumption sourced or explicitly labelled judgement?
- Are scenarios internally consistent?
- Is the terminal assumption conservative and explainable?
- Are nominal-real conventions and currencies aligned?
