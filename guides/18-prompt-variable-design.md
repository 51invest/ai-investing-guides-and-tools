---
slug: prompt-variable-design
category: workflow
order: 18
updated: 2026-12-22
titleZh: 提示词变量怎么设计：让模板可复用但不含糊
titleEn: Designing Prompt Variables: Reusable Without Ambiguity
summaryZh: 把研究对象、时间视角、数据来源与输出格式写成明确变量，避免模板套用后得到泛泛回答。
summaryEn: Make subject, horizon, sources and output format explicit variables so templates do not produce generic answers.
tools: T1
---
## 中文

### 好变量的四个特征
- **具体**：写“2026 年三季报毛利率”而不是“最新数据”。
- **可验证**：来源、单位、期间留空让用户填，而不是让模型猜。
- **有边界**：明确不想要的内容（不要目标价、不要买卖建议、不要无来源数字）。
- **可枚举**：任务/时间视角/输出形式用选项，减少自由文本带来的漂移。

### 模板结构
任务背景 → 变量清单 → 约束 → 输出结构 → 核验要求。先让 AI 复述变量与缺失信息，再开始分析。

### 边界
变量填得越完整，回答越具体，但不会自动保证正确；仍需来源核验与复算。

## English

### Four traits of good variables
- **Specific**: “Q3 2026 gross margin”, not “latest data”.
- **Verifiable**: leave source, unit and period for the user to fill, not the model to guess.
- **Bounded**: state what you do not want (no price targets, buy/sell advice or unsourced numbers).
- **Enumerable**: use options for task, horizon and output format to reduce drift.

### Structure
Context → variable list → constraints → output schema → verification requirements. Ask AI to restate variables and missing info before analysing.

### Boundaries
Better variables improve specificity, not correctness; source verification and recomputation still apply.
