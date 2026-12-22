# 模板 37 · 估值假设压力测试表（Valuation Assumption Stress Test）

## 使用场景

把估值拆成可调整的假设，在统一表格中联动测试增长、利润率、资本开支和折现率变化。 变量说明：{{估值对象}}＝研究对象；{{增长与利润率假设}}＝当前结论或问题；{{折现率与终值}}＝关键数据与假设；{{情景范围}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{估值对象}}。当前问题或结论：{{增长与利润率假设}}。关键数据与假设：{{折现率与终值}}；补充材料：{{情景范围}}。

请完成任务：
1. 把模型输入列成一张表：收入增速、毛利率、费用率、资本开支、营运资本、税率、折现率与终值假设，注明每个数值的来源或判断。
2. 设定基准、乐观、压力三组情景，每组保持内部一致，例如增长下降时同步下调利润率或提高资本成本。
3. 做敏感性矩阵，观察企业价值对增长和折现率的联合变化，并标出会改变结论的临界值。
4. 让 AI 帮忙找遗漏假设和反例，但所有公式与表格在本地复算，并保留版本与来源。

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
1. List model inputs in one table: revenue growth, gross margin, expenses, capex, working capital, tax, discount rate and terminal assumptions, noting whether each is sourced or judged.
2. Define base, optimistic and stress scenarios that are internally consistent, for example cutting growth alongside margins or raising cost of capital.
3. Build a sensitivity matrix showing how value moves with growth and discount rate together, marking critical values where the conclusion changes.
4. Ask AI to find missing assumptions and counterexamples, while recomputing all formulas and tables locally and keeping versions and sources.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Break valuation into adjustable assumptions and test growth, margins, capital spending and discount rates together in a consistent table. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

若一家公司长期增长率从一定水平下调，且资本回报率同步下降，自由现金流和终值都会变化；只把增长率换小却保留高利润率，会高估压力情景下的价值。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{估值对象}} = research subject; {{增长与利润率假设}} = current conclusion or question; {{折现率与终值}} = key data and assumptions; {{情景范围}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。只调增长率，不调整利润率、资本开支和折现率，得出“影响不大”的伪结论。 终值增长率长期高于经济增速，却不解释竞争优势和再投资回报。

## 核验提示

- 每个关键假设是否有来源或明确标注为判断？
- 情景内部是否一致？
- 终值假设是否保守且可解释？
- 名义实际口径和币种是否统一？
- 对照指南 47《估值假设压力测试：增长、利润率与折现率》：用 T1 明确估值对象与时间视角，T2 攻击增长和利润率假设，T4 统一财务与宏观数据口径，T5 选择表格或脚本完成复算。模板 37 帮助生成可审计的估值压力测试表。
