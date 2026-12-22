# 模板 28 · 表格公式审计（Spreadsheet Formula Audit）

## 使用场景

检查表格或 AI 生成公式中的引用错误、硬编码、空值与口径风险。

## 中文模板

```text
请审计以下表格公式或结构（我提供：{{公式/列名/样例，已脱敏}}）：
1. 检查相对/绝对引用、跨表引用、硬编码数字与循环引用。
2. 检查空值被当 0、日期/文本格式、单位与币种混用。
3. 列出合计、去重与分组可能出错的三个位置。
4. 给出可执行的复核步骤（抽查哪几行、如何重算）。
5. 用表格输出：位置｜问题｜风险｜建议检查｜状态。
不要编造单元格内容；不确定标“待确认”。
```

## English template

```text
Audit these spreadsheet formulas or structure (I provide: {{formulas/headers/sample, de-identified}}):
1. Check relative/absolute refs, cross-sheet refs, hard-coded numbers and circular refs.
2. Check blanks treated as zero, date/text formats, mixed units and currencies.
3. List three places where totals, deduplication or grouping may fail.
4. Give executable review steps (which rows to sample, how to recompute).
5. Output a table: Location | Issue | Risk | Check | Status.
Do not invent cell contents; mark uncertainty "to confirm".
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- 所有数字与引文需回到原始文件核对；本模板不构成投资建议。
