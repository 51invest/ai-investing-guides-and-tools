---
slug: prompt-table-output
category: workflow
order: 21
updated: 2026-12-22
titleZh: 让 AI 输出可复核表格：列、单位与缺失值约定
titleEn: Prompting Verifiable Tables: Columns, Units and Missing-Value Rules
summaryZh: 规定列名、排序、单位与缺失值标记，把叙述段落转成可逐行核验的结构。
summaryEn: Define columns, sorting, units and missing-value markers to turn prose into row-by-row verifiable structure.
tools: T1,T3
---
## 中文

### 表格约定
- 每行一个主张/数据点，不合并不同含义。
- 单列标明来源与页码；没有写“待补”。
- 数字列统一单位与期间；避免把百分比和小数混用。
- 状态列只用固定枚举：已核验 / 待核验 / 缺失 / 有冲突。

### 拿到表后
不要只看合计或结论，先检查空值、异常单位与来源列；把“待核验”项填进 T3 的核验表。

### 边界
表格看起来整齐不等于可靠；结构只帮助发现问题，不替代原始来源。

## English

### Table conventions
- One claim/data point per row; do not merge distinct meanings.
- Separate source and page column; write “to verify” if absent.
- Unify unit and period in numeric columns; never mix percent and decimal.
- Status column uses a fixed enum only: verified / to verify / missing / conflicting.

### After receiving it
Do not look only at totals; scan blanks, unit anomalies and source cells first. Move “to verify” rows into T3.

### Boundaries
A tidy table is not reliable by itself; structure surfaces problems but does not replace primary sources.
