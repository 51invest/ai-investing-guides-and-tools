---
slug: research-update-rerun-retirement
category: tooling
order: 60
updated: 2026-12-22
titleZh: 研究结果更新机制：何时重跑、何时作废
titleEn: Research Update Rules: When to Rerun and When to Retire a Conclusion
summaryZh: 为研究结论设置触发条件、数据版本与失效规则，知道新数据、模型更新或制度变化后应如何重跑与归档。
summaryEn: Set triggers, data versions and retirement rules for conclusions so new data, model updates or institutional changes lead to reruns and archival rather than stale claims.
tools: T1,T3,T5
---
## 中文

### 为什么重要

研究报告不是发布后就永久有效的静态文件。宏观数据会修订，公司会换会计政策或业务结构，模型和提示词会更新，市场制度也会改变。没有更新机制，旧结论会在新环境里被错误引用，甚至支持过时决策。

更新机制的核心是提前定义触发条件：哪些数据发布、指标阈值、模型版本变化或政策事件需要重跑；重跑时使用什么数据版本与脚本；结果改变到什么程度需要修改正文、撤回结论或归档。

### 常见失败模式

- 永远引用首次发表的结论，不检查数据修订、公司变化或政策更新。
- 每次新数据都全部重做，却没有版本记录，导致不同报告互相矛盾。
- 模型更换或工具停用后仍引用旧输出，无法确认当时使用了什么输入。

### 操作步骤

1. 为每篇研究记录数据截止日、版本、关键假设、模型/提示词和负责复核人。
2. 设置定期与事件触发：季度财报、通胀与就业发布、政策决定、利率阈值、模型版本升级或公司重大变化。
3. 触发后按同一脚本重跑，比较新旧结果与假设差异，记录改动原因；只在证据足够时修改结论。
4. 为失效结论保留归档与更正说明，标注停止使用日期和替代文档，避免旧文件被误用。

### 示例

当统计机构发布年度基准修订，原本依赖季度增速的研究必须重跑并对比修订前后的结论；若利润率和政策判断改变，应更新正文与图表，而不是只改一个摘要数字。

### 与工具和模板配合

用 T1 定义研究范围与复核周期，T3 保留来源、版本与变更记录，T5 选择可重复运行的本地脚本与数据管道。模板 50 帮助建立研究更新与作废规则。

### 最小检查清单

- 每个结论是否有数据截止日与版本？
- 是否列出定期和事件触发条件？
- 重跑是否使用同一脚本并记录差异？
- 作废结论是否有归档和替代链接？

## English

### Why it matters

A research report is not permanently valid once published. Macro data revise, companies change accounting policies or business mix, models and prompts update and market rules change. Without update rules, old conclusions get cited in a new setting and support stale decisions.

The core is predefined triggers: which data releases, indicator thresholds, model versions or policy events require a rerun; which data vintages and scripts to use; and how large a change requires editing, retracting or archiving the conclusion.

### Common failure modes

- Citing the first published conclusion indefinitely without checking data revisions, company changes or policy updates.
- Redoing everything on every new data point without version control, leaving reports inconsistent.
- Citing old outputs after a model change or tool retirement without knowing which inputs produced them.

### Steps

1. Record data cutoff, vintage, key assumptions, model or prompt and reviewer for each study.
2. Set calendar and event triggers: quarterly results, inflation and jobs releases, policy decisions, rate thresholds, model upgrades or major corporate changes.
3. On trigger, rerun with the same script, compare old and new results and assumption changes, log reasons for edits and revise conclusions only when evidence supports it.
4. Archive retired conclusions with a correction note, date of discontinuation and replacement link so old files are not misused.

### Example

When a statistical agency publishes a benchmark revision, a study resting on quarterly growth must rerun and compare conclusions before and after; if margins or policy judgements change, update text and charts rather than one headline number.

### How it pairs with tools and templates

Use T1 to define scope and review cycle, T3 to keep sources, versions and change logs, and T5 to choose repeatable local scripts and data pipelines. Template 50 sets update and retirement rules.

### Minimum checklist

- Does each conclusion carry a data cutoff and vintage?
- Are calendar and event triggers listed?
- Do reruns use the same script and log differences?
- Do retired conclusions have an archive and replacement link?
