# 模板 42 · 研究日志与决策复盘模板（Research Journal and Decision Review）

## 使用场景

设计可检索的投资日志，记录假设、证据、反方、仓位与结果，用过程复盘减少后见之明。 变量说明：{{投资标的}}＝研究对象；{{决策日期与期限}}＝当前结论或问题；{{核心假设}}＝关键数据与假设；{{仓位与退出条件}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{投资标的}}。当前问题或结论：{{决策日期与期限}}。关键数据与假设：{{核心假设}}；补充材料：{{仓位与退出条件}}。

请完成任务：
1. 建立固定模板：日期、资产、决策、期限、估值/赔率、关键假设、反方证据、最大损失、退出条件与信息来源。
2. 在决策前完成日志，把事实、推算、假设和观点分开，并记录“什么会让我改变主意”。
3. 按预设频率复盘：比较实际结果与基准、检查哪条假设被证实或推翻，区分过程错误与运气。
4. 把复盘结论转成下一次检查清单或监控指标，并保留版本方便团队检索。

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
1. Create a fixed template: date, asset, decision, horizon, valuation or odds, key assumptions, counter-evidence, maximum loss, exit conditions and sources.
2. Complete the entry before deciding, separating facts, calculations, assumptions and opinions and writing what would change the view.
3. Review on a preset schedule: compare outcome with benchmark, examine which assumptions were confirmed or broken, and separate process error from luck.
4. Turn lessons into the next checklist or monitoring indicators and keep versions searchable for the team.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Design a searchable investment journal recording thesis, evidence, bear case, sizing and outcomes so process reviews reduce hindsight bias. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

一笔投资盈利后，日志显示主要来自一次未预期的行业事件，而原始假设并未涉及该变量；复盘应记为运气而非预测能力，并补上该变量的监测指标。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{投资标的}} = research subject; {{决策日期与期限}} = current conclusion or question; {{核心假设}} = key data and assumptions; {{仓位与退出条件}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。事后补写理由，把新信息混进当时的判断，破坏复盘价值。 只记结论和目标价，不记估值假设、反方证据和仓位大小。

## 核验提示

- 日志是否在决策前写好？
- 事实、推算、假设和观点是否分开？
- 是否记录最大损失与退出条件？
- 复盘是否同时检查过程与结果？
- 对照指南 52《研究日志与决策复盘：把过程变成可复用资产》：用 T1 生成结构化日志字段，T2 在决策前攻击假设，T3 核对来源，T6 做去标识化组合复盘。模板 42 输出可复用的研究日志与复盘表。
