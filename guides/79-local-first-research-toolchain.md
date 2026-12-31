---
slug: local-first-research-toolchain
category: tooling
order: 79
updated: 2026-12-31
titleZh: 离线与本地优先的投研工具链
titleEn: Local-First, Offline-Friendly Research Toolchain
summaryZh: 在不依赖在线模型的前提下，搭建可复算、可留痕、保护隐私的本地研究流程：原始资料、表格复算、版本记录与离线检查。
summaryEn: Build a reproducible, traceable and privacy-preserving local research workflow without relying on online models: primary files, spreadsheet checks, version records and offline checks.
tools: T4,T5,T1
---
## 中文

### 为什么本地优先

投研资料里常含未公开信息、个人持仓或客户数据；只要粘贴到在线工具，就可能产生无法撤回的泄露。本地优先不是拒绝 AI，而是先明确哪些步骤必须在本地完成：原始资料存储、数值复算、版本记录和权限隔离。只有去标识化、不涉密的任务才交给在线生成工具。

### 四层本地工具链

1. **资料层**：按来源保存 PDF、HTML、CSV 快照与下载日期，文件名包含来源、期间与版本；不要只保存摘要或截图。
2. **复算层**：用本地表格或脚本重做增长率、毛利率、久期、汇率换算等关键数字，保留公式而不是只保留结果。
3. **版本层**：用本地 Git 或带时间戳的目录记录每次修订，注明数据截止日与改动原因；原始文件只读，派生文件另存。
4. **检查层**：断网后仍能打开报告与数据，检查数值对账、来源链接、单位、币种和缺失值清单。

### 哪些任务留在本地

涉及账户、持仓数量、身份信息、未公开合同或客户名单的任务全部本地处理；需要外部模型时，先做最小化和匿名化，只粘贴回答问题所必需的字段。数值计算尽量用表格、脚本或确定性工具完成，AI 只负责拆解问题、生成检查清单或改写非敏感文字。

### 离线检查清单

- 断网打开最终报告，确认图表、数据表与引用链接不依赖临时接口。
- 任一关键数字都能在原始文件或本地快照中找到对应单元格或页码。
- 记录使用的模型、提示词版本与日期；换模型或数据更新后重新运行关键检查。
- 删除临时导出与带隐私的中间文件，不把密钥、账户信息写进脚本或日志。

## English

### Why local-first

Research files often contain non-public information, personal holdings or client data; pasting them into an online tool can create a leak that cannot be undone. Local-first does not reject AI; it specifies which steps must stay on the machine: primary-file storage, numerical recomputation, version records and access separation. Only de-identified, non-confidential tasks go to online generation tools.

### A four-layer local toolchain

1. **Documents**: store original PDFs, HTML pages, CSV snapshots and retrieval dates with source, period and version in the filename; do not keep only summaries or screenshots.
2. **Recomputation**: redo growth rates, margins, duration and FX conversions in a local spreadsheet or script, keeping formulas rather than only results.
3. **Versioning**: record each revision with local Git or timestamped folders, noting the data cut-off and reason; keep raw files read-only and derived files separate.
4. **Verification**: open reports and data offline and check reconciliations, source links, units, currencies and missing-value lists.

### What stays local

Any task involving accounts, position sizes, identity, unpublished contracts or client lists stays local. When an external model is needed, minimise and anonymise first, pasting only the fields required to answer the question. Prefer spreadsheets, scripts or deterministic tools for calculations; let AI break down questions, draft checklists or edit non-sensitive prose.

### Offline checklist

- Open the final report offline and confirm charts, tables and links do not rely on temporary endpoints.
- Every key number can be traced to a cell or page in a primary file or local snapshot.
- Record the model, prompt version and date used; rerun key checks when the model or data changes.
- Remove temporary exports and private intermediates; never write keys or account details into scripts or logs.
