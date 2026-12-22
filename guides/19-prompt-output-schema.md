---
slug: prompt-output-schema
category: workflow
order: 19
updated: 2026-12-22
titleZh: 用输出结构约束回答：表格、字段与拒答条件
titleEn: Constraining Answers with Output Schemas, Fields and Refusal Conditions
summaryZh: 在提示词中规定表格字段、证据标注与“信息不足时先提问”的规则，减少长篇空话与编造。
summaryEn: Specify table fields, evidence labels and “ask when information is missing” rules to reduce rambling and fabrication.
tools: T1
---
## 中文

### 先定结构再要内容
给出固定列，例如：主张｜证据｜来源｜单位｜期间｜反例｜状态。规定每格填什么、没有资料写“缺失”，而不是留空让模型补。

### 三条硬规则
- 信息不足时先列问题，不直接下结论。
- 每个数字必须带来源、单位与期间。
- 输出最后单列“无法核验/未找到”的清单。

### 边界
结构约束能降低幻觉，但不能消除；拿到表格后仍需逐行核验。

## English

### Structure before content
Fix columns such as Claim | Evidence | Source | Unit | Period | Counterexample | Status. State what belongs in each cell; if data is missing write “missing”, not leave it for the model to fill.

### Three hard rules
- If information is missing, list questions first rather than concluding.
- Every number carries source, unit and period.
- End with a separate “could not verify / not found” list.

### Boundaries
Schemas reduce hallucination but do not eliminate it; verify the table row by row.
