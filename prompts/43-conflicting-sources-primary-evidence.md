# 模板 43 · 多来源冲突处理表（Conflicting-Source Resolution Log）

## 使用场景

建立来源优先级、冲突记录和复核流程，遇到二手摘要与原始文件不一致时知道该信谁、如何验证。 变量说明：{{待核验主张}}＝研究对象；{{冲突来源列表}}＝当前结论或问题；{{原始文件}}＝关键数据与假设；{{口径与期间}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{待核验主张}}。当前问题或结论：{{冲突来源列表}}。关键数据与假设：{{原始文件}}；补充材料：{{口径与期间}}。

请完成任务：
1. 为关键主张列出所有来源，标注一手/二手、发布日期、口径和链接，识别是否来自同一底层材料。
2. 检查差异来源：定义、单位、时期、修订版本、样本范围还是计算错误。
3. 回到一手文件核对原句、表格和脚注；无法访问时，用官方电话、监管数据库或公开存档交叉确认。
4. 在笔记中保留冲突、判断依据和仍未解决的信息缺口，结论只引用已核实部分并注明条件。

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
1. List all sources for each key claim with primary/secondary status, date, definition and link, and detect whether they share one underlying document.
2. Diagnose the gap: definition, unit, period, revision vintage, sample coverage or calculation error.
3. Return to the primary document for wording, tables and footnotes; where access is blocked, cross-check via official releases, regulatory databases or archived copies.
4. Keep the conflict, basis for judgement and unresolved gaps in notes; cite only verified content and state conditions.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Set source hierarchy, conflict records and review steps so disagreements between summaries and primary documents are resolved transparently. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

两家媒体对同一财政指标给出不同数值，查原始预算文件后发现一家用年度累计、一家用单月数据；统一期间后差异消失，应在笔记中记录口径而非评判谁“造假”。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{待核验主张}} = research subject; {{冲突来源列表}} = current conclusion or question; {{原始文件}} = key data and assumptions; {{口径与期间}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。把同一篇通稿被多家媒体转载当作多个独立来源。 只比较数字大小，不核对单位、币种、基期、报告期和统计定义。

## 核验提示

- 是否找到原始发布或文件？
- 来源是否共享同一底层材料？
- 单位、期间和口径是否对齐？
- 未解决的冲突是否如实列出？
- 对照指南 53《多来源冲突处理：何时以一手来源为准》：用 T3 把冲突主张转成来源—口径—状态表，用 T4 按统一定义整理数据。模板 43 提供来源优先级与冲突记录表。
