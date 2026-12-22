# 模板 40 · 跨市场传导与风险偏好表（Cross-Market Transmission Sheet）

## 使用场景

把美元、实际利率、商品价格、信用利差与风险资产放在同一框架，区分共同冲击、传导渠道与伪相关。 变量说明：{{跨市场主题}}＝研究对象；{{时间窗口}}＝当前结论或问题；{{共同宏观因子}}＝关键数据与假设；{{主要传导资产}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{跨市场主题}}。当前问题或结论：{{时间窗口}}。关键数据与假设：{{共同宏观因子}}；补充材料：{{主要传导资产}}。

请完成任务：
1. 列出跨市场共同因子：全球增长、通胀、政策利率、实际利率、美元流动性和风险偏好。
2. 对每个市场写传导渠道、符号、时滞与可能的抵消机制，例如美元走强同时压低商品价格和紧缩全球金融条件。
3. 用统一币种和频率比较，注明汇率对冲与否，并拆分本币收益、汇率收益与对冲成本。
4. 选择代表性事件或工具变量做检验，报告不同样本和情景下的稳定性，不把单次相关性当结构。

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
1. List common factors: global growth, inflation, policy rates, real rates, dollar liquidity and risk appetite.
2. For each market write channel, sign, lag and offsetting mechanism, such as a stronger dollar lowering commodity prices while tightening global financial conditions.
3. Compare in a common currency and frequency, note whether FX is hedged, and split local return, currency return and hedge cost.
4. Test with representative events or instruments, report stability across samples and scenarios and do not turn one correlation into structure.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Place the dollar, real rates, commodities, credit spreads and risk assets in one framework to separate common shocks, transmission and spurious correlation. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

同样美元走强，如果源于美国增长超预期，商品和出口型新兴市场可能仍有需求支撑；如果源于避险，信用利差扩大和风险资产下跌更明显。必须先判断冲击来源，再讨论跨市场方向。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{跨市场主题}} = research subject; {{时间窗口}} = current conclusion or question; {{共同宏观因子}} = key data and assumptions; {{主要传导资产}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。只看相关系数，不区分美元走强来自美国增长强劲还是全球避险。 忽略汇率标价法、对冲成本和时区差异，把不同币种资产直接比较。

## 核验提示

- 是否识别了共同冲击来源？
- 各市场时期和币种是否统一？
- 汇率对冲与成本是否计入收益？
- 结论是否注明样本期与条件？
- 对照指南 50《跨市场联动：汇率、商品与风险偏好》：用 T1 明确跨市场问题与时间窗口，T2 质询共同冲击与替代解释，T4 统一汇率、实际价与频率口径。模板 40 帮助建立跨市场传导表。
