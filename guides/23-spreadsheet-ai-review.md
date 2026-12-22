---
slug: spreadsheet-ai-review
category: workflow
order: 23
updated: 2026-12-22
titleZh: 表格 AI 结果怎么复核：公式、口径与抽样复算
titleEn: Reviewing Spreadsheet AI Output: Formulas, Definitions and Sampling
summaryZh: 给表格 AI 的输出建立复核流程：检查字段口径、公式引用、单位与空值，再抽样手算。
summaryEn: A review routine for spreadsheet AI output: check field definitions, formula references, units and blanks, then hand-check a sample.
tools: T4,T5
---
## 中文

### 复核清单
- **字段**：列名是否与实际数据一致？日期、币种、单位有没有被改。
- **公式**：是否引用正确行列？有没有硬编码数字、绝对/相对引用错误、循环引用。
- **空值与异常**：缺失被填 0 还是保留空？异常值是否被删除或替换。
- **汇总**：合计、分组、去重是否与原始行数一致；抽样 3—5 行重算。
- **权限与隐私**：是否包含敏感列；共享前是否脱敏。

### 操作建议
先把 AI 生成的公式复制到副本表验证，再应用到主表；关键结果保留原始列与计算列分开。

### 边界
AI 可以写公式和解释错误，但不能替你确认业务含义；口径问题需回到数据字典或原始文件。

## English

### Review checklist
- **Fields**: do column names match the actual data? Were dates, currencies or units altered?
- **Formulas**: correct row/column references? Hard-coded numbers, mixed absolute/relative refs, circular references?
- **Blanks/outliers**: were missing values turned into 0? Were outliers removed or replaced?
- **Totals**: do sums, groups and deduplication reconcile with raw rows? Hand-check 3–5 rows.
- **Access/privacy**: sensitive columns? Redacted before sharing?

### Practice
Test AI-generated formulas in a copy first, then apply to the master sheet; keep raw and calculated columns separate.

### Boundaries
AI can write formulas and explain errors but cannot confirm business meaning; definition issues go back to the data dictionary or source.
