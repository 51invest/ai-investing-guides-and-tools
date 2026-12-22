---
slug: recompute-numbers
category: verification
order: 17
updated: 2026-12-22
titleZh: 数字复算：把 AI 的口算换成可复现的表格与公式
titleEn: Recomputing Numbers: Replace AI Mental Math with Reproducible Formulas
summaryZh: 为同比、毛利率、CAGR、估值倍数等派生指标建立复算流程，保留输入、公式与结果。
summaryEn: Build a recomputation routine for YoY, margins, CAGR and multiples, keeping inputs, formulas and outputs.
tools: T3,T4
---
## 中文

### 复算步骤
1. 找到原始输入（收入、成本、期初期末值、股本等）与页码。
2. 写出公式，例如毛利率 =（收入 − 成本）/ 收入；CAGR =（末值/初值）^(1/年数) − 1。
3. 在表格或脚本中计算，保留中间列与单位。
4. 至少手算抽查一个数字；检查四舍五入、负值与基数效应。
5. 若与 AI 给出的数值不同，先检查口径再修正结论。

### 边界
公式正确不代表输入正确；输入本身仍需回到原始文件核对。复算结果不构成投资建议。

## English

### Steps
1. Find raw inputs (revenue, cost, opening/closing values, shares) with page references.
2. Write the formula, e.g. gross margin = (revenue − cost) / revenue; CAGR = (end/start)^(1/years) − 1.
3. Compute in a spreadsheet or script; keep intermediate columns and units.
4. Hand-check at least one number; check rounding, negatives and base effects.
5. If your result differs from the AI figure, verify the definition before revising the conclusion.

### Boundaries
Correct formulas do not guarantee correct inputs; verify inputs against primary files. Recomputed numbers are not investment advice.
