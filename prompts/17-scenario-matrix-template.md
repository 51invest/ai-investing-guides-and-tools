# 模板 17 · 情景矩阵模板（Scenario Matrix Template）

## 使用场景

用利率、增长、汇率与流动性情景检查假设和组合脆弱点。

## 中文模板

```text
请为 {{对象/组合}} 建立情景矩阵（我提供的约束：{{比例/期限/杠杆}}）。
列：情景｜触发条件｜受影响的假设｜最先观察到的指标｜组合/逻辑的脆弱点｜事先写好的应对规则。
情景至少包含：利率 ±100—200bp、增长低于预期、汇率大幅波动、流动性收紧。
要求：
1. 不写概率预测，不写目标价或买卖建议。
2. 每个情景给出至少一条反例（为什么可能不传导）。
3. 列出需要补充的数据与核验项。
```

## English template

```text
Build a scenario matrix for {{subject/portfolio}} (constraints I provide: {{weights/horizon/leverage}}).
Columns: Scenario | Trigger | Assumptions affected | First observable indicator | Fragility | Pre-written response rule.
Include at least: rates ±100–200bp, growth below expectations, large FX move, liquidity tightening.
Rules:
1. No probability forecasts, price targets or trading advice.
2. For each scenario give at least one counterexample (why transmission may fail).
3. List data and verification items to add.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- 所有数字与引文需回到原始文件核对；本模板不构成投资建议。
