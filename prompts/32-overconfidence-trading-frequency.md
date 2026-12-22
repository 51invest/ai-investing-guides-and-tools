# 模板 32 · 过度自信与交易频率检查表（Overconfidence and Trading-Frequency Check）

## 使用场景

识别过度自信如何提高换手率、集中度和交易成本，用冷却期、决策日志与组合检查约束冲动。 变量说明：{{交易想法}}＝研究对象；{{触发消息}}＝当前结论或问题；{{当前仓位}}＝关键数据与假设；{{止损与退出条件}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{交易想法}}。当前问题或结论：{{触发消息}}。关键数据与假设：{{当前仓位}}；补充材料：{{止损与退出条件}}。

请完成任务：
1. 给自己设冷却期：非计划交易至少等待一个预设时段，写下与昨天观点相比发生了什么新事实。
2. 把交易理由写成三句话：估值差异来自哪里、需要什么证据验证、什么条件会证明错误。
3. 在查看行情前先做组合检查，计算单笔最大损失、相关性和现有暴露，不因一笔新想法突破风险预算。
4. 记录每次交易前后的判断与结果，按月复盘“高信心交易”和“冲动交易”的准确率与成本。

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
1. Set a cooling-off period: pause unplanned trades for a predefined interval and write what new fact changed since yesterday.
2. State the trade in three sentences: where the valuation gap comes from, what evidence is needed and what would prove the thesis wrong.
3. Run a portfolio check before looking at prices, computing maximum loss, correlation and existing exposure so one idea does not breach the risk budget.
4. Log judgement and outcome around every trade, then review accuracy and costs of high-conviction versus impulsive trades monthly.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

See how overconfidence raises turnover, concentration and trading costs, then constrain impulse with cooling-off periods, decision logs and portfolio reviews. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

看到一条行业涨价消息后想加仓，先等待一段时间并回答：涨价是否已在合同中体现、对手是否也在扩产、当前仓位是否已超过单一行业上限。若三问没有新证据，交易冲动就应回到观察清单。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{交易想法}} = research subject; {{触发消息}} = current conclusion or question; {{当前仓位}} = key data and assumptions; {{止损与退出条件}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。把每次消息都当作需要立即交易的信号，没有区分信息变化与噪声。 只列买入理由，不写什么价格或证据出现时卖出，导致亏损后不断改故事。

## 核验提示

- 这次交易基于新事实还是价格波动？
- 是否写下了退出条件和最大可承受损失？
- 仓位是否超过预定风险预算？
- 过去同类交易的准确率与成本是否支持这次加仓？
- 对照指南 42《过度自信与交易频率：把冲动变成检查表》：用 T1 把买入假设写完整，用 T5 区分哪些工作应由生成式模型完成、哪些必须用表格复算，用 T6 做去标识化的组合与行为复盘。模板 32 帮助把交易念头转成检查表。
