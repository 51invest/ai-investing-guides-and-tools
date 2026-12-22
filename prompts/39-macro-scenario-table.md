# 模板 39 · 宏观情景表（Macro Scenario Table）

## 使用场景

用一致的增长、通胀、政策利率、收益率曲线和汇率假设搭情景表，检查跨资产影响与触发指标。 变量说明：{{研究范围}}＝研究对象；{{核心宏观变量}}＝当前结论或问题；{{情景设定}}＝关键数据与假设；{{触发指标与复盘时间}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{研究范围}}。当前问题或结论：{{核心宏观变量}}。关键数据与假设：{{情景设定}}；补充材料：{{触发指标与复盘时间}}。

请完成任务：
1. 选定少量核心变量：实际增长、通胀、政策利率、长短端收益率、主要汇率和信用利差，注明频率与口径。
2. 为基准、软着陆、滞胀、衰退或再通胀等情景写内部一致的变量组合与政策反应。
3. 把每个情景映射到资产现金流、折现率、汇率换算和信用损失，列出最敏感的行业与资产。
4. 为每个情景设置观察指标与更新频率，例如通胀分项、就业、央行声明或信用利差，并规定何时切换主情景。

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
1. Choose a few core variables—real growth, inflation, policy rate, short and long yields, major FX and credit spreads—with frequency and definitions.
2. Write internally consistent combinations and policy reactions for base, soft landing, stagflation, recession or reflation scenarios.
3. Map each scenario to asset cash flow, discount rates, FX translation and credit losses, listing the most sensitive sectors and assets.
4. Assign monitoring indicators and update frequency—inflation components, jobs, central-bank statements or spreads—and say when the main scenario switches.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Build a consistent scenario table across growth, inflation, policy rates, yield curves and FX, then map cross-asset effects and triggers. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

滞胀情景下，增长走弱但通胀和短端利率偏高，长久期债券与高估值成长资产承压，能源和部分实物资产相对受益；若增长下滑同时带动通胀回落，政策宽松可能支持债券。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{研究范围}} = research subject; {{核心宏观变量}} = current conclusion or question; {{情景设定}} = key data and assumptions; {{触发指标与复盘时间}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。情景之间只改增长一个变量，却让通胀、利率和汇率保持相同。 没有写触发条件和概率判断依据，把情景当成预测。

## 核验提示

- 变量之间是否逻辑一致？
- 政策反应和汇率制度是否显式写出？
- 每项资产影响是否区分盈利、估值与汇率？
- 是否设置了触发指标和复盘时间？
- 对照指南 49《宏观情景表：增长—通胀—利率—汇率》：用 T1 确定研究期限和组合对象，T2 质询情景内部一致性和政策反应，T4 统一宏观数据单位、频率与修订口径。模板 39 输出可编辑的宏观情景表。
