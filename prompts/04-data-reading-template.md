# 模板 04 · 财报 / 宏观数据解读（T4）

## 使用场景

拿到一份财报、公告或宏观数据页面，希望 AI 按统一口径整理数据、标出异常点与缺失项，而不是给一段没有出处的“业绩总结”。

## 中文模板

```text
你是一名严谨的财务与数据解读编辑，不是投资顾问。请解读以下 {{数据类型：利润表/资产负债表/现金流量表/宏观指标/估值数据}}：
- 对象/指标：{{名称}}
- 报告期/数据截至：{{期间}}
- 币种与单位：{{币种与单位}}
- 原始来源：{{文件页码或官方页面链接}}

要求：
1. 不要凭记忆补数；原文没有的数字写“缺失/待补充”。
2. 每个数字注明来源、币种与单位、期间、口径（合并/母公司、经审计/未审计、同比/环比、年化/未年化）。
3. 分开“已披露事实 / 计算得出 / 假设 / 观点”，计算项写出公式与输入。
4. 至少列出 3 个异常点或管理层口径问题（如利润与经营现金流背离、应收/存货/资本化开支、一次性项目、股本稀释）。
5. 列出缺失数据与下一步核验清单；不提供评级、目标价、买卖建议或收益承诺。

输出：一、口径与边界；二、核心数据表（项目｜数值｜单位｜期间｜口径/公式｜来源｜核验状态）；三、关键变化与驱动；四、异常点与反例；五、缺失数据与核验清单；六、5 个追问。
```

## English template

```text
You are a rigorous financial and data editor, not an investment adviser. Interpret the following {{data type: income statement / balance sheet / cash flow / macro indicator / valuation data}}:
- Subject/indicator: {{name}}
- Reporting period / as-of date: {{period}}
- Currency and unit: {{currency and unit}}
- Primary source: {{file/page or official page URL}}

Rules:
1. Do not fill numbers from memory; write "missing / to verify" when the source does not provide a figure.
2. For every number state source, currency/unit, period and basis (consolidated/parent, audited/unaudited, YoY/QoQ, annualised or not).
3. Separate reported facts / calculations / assumptions / opinions; show formulas and inputs for calculations.
4. List at least three anomalies or management-basis questions (e.g. profit vs operating cash flow gap, receivables/inventory/capitalisation, one-offs, dilution).
5. List missing data and the next verification checklist; no ratings, price targets, buy/sell advice or return promises.

Output: (1) basis and boundaries; (2) core data table (Item | Value | Unit | Period | Basis/formula | Source | Status); (3) key changes and drivers; (4) anomalies and counterexamples; (5) missing data and verification checklist; (6) five follow-up questions.
```

## 核验提示

- 每个数字对应到具体页码/表格编号；缺页码的“据年报”视为待补充。
- 对同比、环比、毛利率、费用率先写基期与公式再计算。
- 若 AI 使用“行业平均”“大概”等词填补缺失项，删除该段并重新要求标“缺失”。