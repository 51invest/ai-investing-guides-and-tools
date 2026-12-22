# 模板 46 · 结论倒推证据审计表（Backward Evidence Audit）

## 使用场景

从一句结论出发反向追问分母、样本、反例和遗漏变量，找出 AI 论证中最容易被跳过的环节。 变量说明：{{待检验结论}}＝研究对象；{{数量与时期}}＝当前结论或问题；{{目标样本}}＝关键数据与假设；{{反例与遗漏变量}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{待检验结论}}。当前问题或结论：{{数量与时期}}。关键数据与假设：{{目标样本}}；补充材料：{{反例与遗漏变量}}。

请完成任务：
1. 把结论改写成“在哪个时期、对哪个总体、以什么指标衡量、变化多少”的精确句。
2. 列出分母与样本检查：计数基础、排除标准、权重、缺失与幸存者偏差。
3. 写至少两个反例或反事实：如果结论错误，数据应呈现什么模式？现有材料能否区分？
4. 寻找可能同时影响原因和结果的遗漏变量或共同冲击，并说明需要什么识别策略或额外数据。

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
1. Rewrite the conclusion precisely: in which period, for which population, measured how and how much it changed.
2. Check denominator and sample: counting base, exclusions, weights, missing data and survivorship.
3. Write at least two counterexamples or counterfactuals: if the claim were false, what pattern would data show, and can current material distinguish it?
4. Identify omitted variables or common shocks that affect both cause and effect, and state which identification strategy or extra data would help.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Start from a conclusion and work backward through denominators, sample, counterexamples and omitted variables to expose skipped links in AI reasoning. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

若报告称“数字支付让小微企业收入提高”，反推应检查收入是总额还是同店、样本是否只含活跃商户、是否分为使用前后同一商户比较、同期是否有消费补贴等共同冲击。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{待检验结论}} = research subject; {{数量与时期}} = current conclusion or question; {{目标样本}} = key data and assumptions; {{反例与遗漏变量}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。结论使用“大幅增长”却没有说明绝对值、分母和时期，无法判断重要性。 只引用成功样本或处理组，缺少对照、失败案例和反事实。

## 核验提示

- 结论中的数量是否有明确分母？
- 样本是否覆盖目标总体并包含失败案例？
- 是否列出至少两个反例或反事实？
- 遗漏变量与共同冲击是否被讨论？
- 对照指南 56《从结论倒推证据：反例、分母与遗漏变量》：用 T2 从结论生成攻击性问题，用 T3 建立分母、样本与反例核对表。模板 46 将结论反向拆成可验证证据清单。
