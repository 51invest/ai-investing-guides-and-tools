# 模板 34 · 损失厌恶与持有期自查表（Loss-Aversion and Holding-Period Check）

## 使用场景

理解为什么人们急于卖出盈利资产、长期抱着亏损资产，以及如何用预先规则和机会成本校正持有决策。 变量说明：{{持仓资产}}＝研究对象；{{资金用途与期限}}＝当前结论或问题；{{当前盈亏}}＝关键数据与假设；{{退出条件}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{持仓资产}}。当前问题或结论：{{资金用途与期限}}。关键数据与假设：{{当前盈亏}}；补充材料：{{退出条件}}。

请完成任务：
1. 先写明这笔投资的资金用途和最低持有期，区分可承受的账面波动与真实流动性需求。
2. 定期用同一套估值与基本面指标复盘，不论当前是盈利还是亏损；把买入成本从决策依据中移除。
3. 设置基于证据的退出规则，如关键假设失效、估值显著过高或需要现金，而非基于盈亏颜色。
4. 在卖出前比较税后机会成本、交易成本和组合再平衡需求，避免为消除不适感而交易。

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
1. State the money’s purpose and minimum holding period first, separating tolerable paper volatility from real liquidity needs.
2. Review periodically with the same valuation and fundamental checklist whether the position shows a gain or loss, and remove purchase price from the decision inputs.
3. Set evidence-based exit rules such as a broken thesis, extreme valuation or cash need rather than the colour of profit and loss.
4. Before selling, compare after-tax opportunity cost, trading costs and rebalancing needs so the trade is not simply relief from discomfort.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Understand why investors sell winners too early and hold losers too long, and how pre-set rules and opportunity cost improve holding decisions. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

两只资产一只浮盈、一只浮亏，若盈利资产的未来预期回报低于亏损资产且基本面更好，继续因为成本价卖出盈利资产反而降低组合质量；应以未来现金流和风险贡献重新排序。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{持仓资产}} = research subject; {{资金用途与期限}} = current conclusion or question; {{当前盈亏}} = key data and assumptions; {{退出条件}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。仅因为“已经赚钱”就卖出，没有重新比较未来预期回报与替代机会。 用“回本再说”替代基本面复盘，忽略机会成本和持续恶化的现金流。

## 核验提示

- 卖出理由是否与买入成本无关？
- 这笔资金的真实使用期限是否匹配资产？
- 继续持有相比卖出再配置的机会成本是多少？
- 是否把税务、费用和再平衡纳入比较？
- 对照指南 44《损失厌恶、处置效应与持有期错配》：用 T1 定义目标和持有期，T2 质询“等待回本”的理由是否站得住，T6 做去除盈亏颜色的组合复盘。模板 34 提供持有期与处置效应自查。
