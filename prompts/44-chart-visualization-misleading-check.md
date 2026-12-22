# 模板 44 · 图表误导发布前检查表（Pre-Publication Chart Integrity Check）

## 使用场景

系统检查坐标轴、截断、基线、双轴、分组、色彩和样本选择，避免图表夸大或隐藏不确定性。 变量说明：{{图表主题}}＝研究对象；{{数据来源}}＝当前结论或问题；{{图形类型}}＝关键数据与假设；{{图注与样本期}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{图表主题}}。当前问题或结论：{{数据来源}}。关键数据与假设：{{图形类型}}；补充材料：{{图注与样本期}}。

请完成任务：
1. 检查坐标轴：是否从零开始，范围是否针对数据，单位与币种是否明确，双轴是否必要。
2. 检查时间与样本：起止日期是否覆盖完整周期，频率是否统一，是否存在缺失值、幸存者或样本选择偏差。
3. 检查图形编码：颜色是否可区分且不依赖单一线条，柱状堆叠是否误导，排序与分组是否改变了结论。
4. 写清图注：来源、样本、单位、频率、季调、计算方式与假设；请他人只看图复述结论，验证是否读到同一含义。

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
1. Check axes: whether zero is shown, range fits the data, units and currency are explicit and dual axes are necessary.
2. Check time and sample: whether dates cover a full cycle, frequency is aligned and missing values, survivorship or selection bias exist.
3. Check visual encoding: colours are distinguishable without relying on one hue, stacked bars do not mislead and sorting or grouping does not change the message.
4. Write the caption with source, sample, unit, frequency, seasonal treatment, calculation and assumptions; ask another reader to state the takeaway from the chart alone to test shared meaning.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Systematically check axes, truncation, baselines, dual axes, grouping, colour and sample selection so charts do not exaggerate or hide uncertainty. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

把两段不同起点的增长曲线叠在一起，看起来一条领先另一条，但统一时间轴后二者可能同步；先把横轴对齐，再讨论领先滞后关系。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{图表主题}} = research subject; {{数据来源}} = current conclusion or question; {{图形类型}} = key data and assumptions; {{图注与样本期}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。用双轴把不同单位、不同波动幅度的曲线叠在一起，暗示不存在的相关或因果。 只展示选定起点后的指数走势，隐藏此前的大跌或长期横盘。

## 核验提示

- 坐标轴与单位是否诚实？
- 样本窗口是否覆盖关键周期？
- 颜色与图形是否易读且不夸大？
- 图注能否支持标题结论？
- 对照指南 54《图表与数据可视化误导检查》：用 T3 提取图表中的主张、单位与来源并检查文本一致性，用 T4 准备统一口径的数据表供重绘。模板 44 提供发布前图表误导检查清单。
