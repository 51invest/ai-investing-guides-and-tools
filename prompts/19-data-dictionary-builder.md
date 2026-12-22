# 模板 19 · 数据字典生成（Data Dictionary Builder）

## 使用场景

为表格或数据集生成数据字典，明确字段定义、单位、缺失值与口径。

## 中文模板

```text
请为以下数据表生成数据字典（列名与示例：{{我提供的表头/样例}}）：
列：字段名｜中文含义｜类型｜单位/币种｜口径/公式｜允许值或范围｜缺失值处理｜来源｜备注。
要求：
1. 不确定的字段标“待确认”，不要猜测。
2. 指出可能的单位不一致、日期格式、重复行与异常值风险。
3. 给出三条数据质量检查规则（可用公式/SQL 思路描述）。
不要输出虚构的数据行。
```

## English template

```text
Create a data dictionary for this table (headers/sample: {{headers/sample I provide}}):
Columns: Field | Meaning | Type | Unit/currency | Definition/formula | Allowed values/range | Missing-value rule | Source | Notes.
Rules:
1. Mark uncertain fields "to confirm"; do not guess.
2. Flag potential unit mismatches, date formats, duplicate rows and outlier risks.
3. Provide three data-quality check rules (formula or SQL logic).
Do not output fabricated data rows.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- 所有数字与引文需回到原始文件核对；本模板不构成投资建议。
