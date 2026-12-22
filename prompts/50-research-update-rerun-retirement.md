# 模板 50 · 研究更新与作废规则表（Research Update and Retirement Rules）

## 使用场景

为研究结论设置触发条件、数据版本与失效规则，知道新数据、模型更新或制度变化后应如何重跑与归档。 变量说明：{{研究文档}}＝研究对象；{{数据截止日与版本}}＝当前结论或问题；{{触发更新事件}}＝关键数据与假设；{{复核周期与负责人}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{研究文档}}。当前问题或结论：{{数据截止日与版本}}。关键数据与假设：{{触发更新事件}}；补充材料：{{复核周期与负责人}}。

请完成任务：
1. 为每篇研究记录数据截止日、版本、关键假设、模型/提示词和负责复核人。
2. 设置定期与事件触发：季度财报、通胀与就业发布、政策决定、利率阈值、模型版本升级或公司重大变化。
3. 触发后按同一脚本重跑，比较新旧结果与假设差异，记录改动原因；只在证据足够时修改结论。
4. 为失效结论保留归档与更正说明，标注停止使用日期和替代文档，避免旧文件被误用。

请遵守以下约束：
- 把回答分成“已确认事实 / 推算 / 假设 / 观点”，不要把假设写成事实。
- 每个关键数字给出原始来源、发布日期、单位/币种、报告期与计算方式。
- 至少列出两条反例、替代解释或证伪条件，并指出信息缺口。
- 不提供评级、目标价、买卖建议或收益承诺，不编造来源。

输出结构：一、问题界定与关键变量；二、事实与数据（带来源、单位、期间）；三、步骤与计算；四、反方与反例；五、信息缺口与下一步核验清单；六、需要我补充回答的问题。
```

## English template

```text
You are a cautious investment research assistant, not an investment adviser. Subject: {{subject}}. Current question or conclusion: {{question}}. Key data and assumptions: {{data}}; supporting material: {{material}}.

Task:
1. Record data cutoff, vintage, key assumptions, model or prompt and reviewer for each study.
2. Set calendar and event triggers: quarterly results, inflation and jobs releases, policy decisions, rate thresholds, model upgrades or major corporate changes.
3. On trigger, rerun with the same script, compare old and new results and assumption changes, log reasons for edits and revise conclusions only when evidence supports it.
4. Archive retired conclusions with a correction note, date of discontinuation and replacement link so old files are not misused.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Set triggers, data versions and retirement rules for conclusions so new data, model updates or institutional changes lead to reruns and archival rather than stale claims. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

当统计机构发布年度基准修订，原本依赖季度增速的研究必须重跑并对比修订前后的结论；若利润率和政策判断改变，应更新正文与图表，而不是只改一个摘要数字。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{研究文档}} = research subject; {{数据截止日与版本}} = current conclusion or question; {{触发更新事件}} = key data and assumptions; {{复核周期与负责人}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。永远引用首次发表的结论，不检查数据修订、公司变化或政策更新。 每次新数据都全部重做，却没有版本记录，导致不同报告互相矛盾。

## 核验提示

- 每个结论是否有数据截止日与版本？
- 是否列出定期和事件触发条件？
- 重跑是否使用同一脚本并记录差异？
- 作废结论是否有归档和替代链接？
- 对照指南 60《研究结果更新机制：何时重跑、何时作废》：用 T1 定义研究范围与复核周期，T3 保留来源、版本与变更记录，T5 选择可重复运行的本地脚本与数据管道。模板 50 帮助建立研究更新与作废规则。
