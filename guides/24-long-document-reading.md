---
slug: long-document-reading
category: tooling
order: 24
updated: 2026-12-22
titleZh: 长文档阅读：让 AI 给页码，不给你一段“总结”
titleEn: Long-Document Reading: Ask for Page Anchors, Not Just a Summary
summaryZh: 用页码定位、逐条引文和待核验清单阅读年报、合同或监管文件，避免摘要脱离原文。
summaryEn: Read annual reports, contracts or regulatory files with page anchors, short quotes and a verification list; do not let a summary drift from the source.
tools: T5,T3
---
## 中文

### 提问方式
先提供文件版本与页码范围，要求每条结论后附“页码 + 原文短句”，没有找到就写“未找到”。将输出分为：关键条款、数字、变化、待核对项。

### 复核步骤
1. 打开同一版本 PDF/页面，定位页码。
2. 对照短句是否逐字一致。
3. 核对数字的单位、期间与定义。
4. 把“未找到”项补进信息缺口清单。

### 边界
长文档工具可能截断或摘错段落；关键法律/会计条款需阅读原文全段，必要时咨询专业人士。

## English

### How to prompt
Give the document version and page range; require “page + short quote” after each finding, and “not found” when absent. Structure output as key clauses, numbers, changes and items to check.

### Verification
1. Open the same version and locate the page.
2. Check the quote word-for-word.
3. Check unit, period and definition of numbers.
4. Add “not found” items to the gap list.

### Boundaries
Long-document tools can truncate or misread passages; key legal/accounting clauses need the full original paragraph and professional advice where needed.
