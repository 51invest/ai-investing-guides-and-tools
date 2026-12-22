# 模板 41 · REIT 现金流与债务核对表（REIT Cash-Flow and Debt Check）

## 使用场景

梳理出租率、租金、同店增长、净营业收入、FFO/AFFO、债务期限与资本开支，避免把会计利润当现金流。 变量说明：{{REIT/公司名称}}＝研究对象；{{分析期间}}＝当前结论或问题；{{关键物业指标}}＝关键数据与假设；{{债务与派息数据}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{REIT/公司名称}}。当前问题或结论：{{分析期间}}。关键数据与假设：{{关键物业指标}}；补充材料：{{债务与派息数据}}。

请完成任务：
1. 把损益表调整为 NOI：租金收入减物业运营费用，区分同店与新增/处置资产，并注明出租率与租金口径。
2. 核对 FFO/AFFO：折旧摊销、处置损益、维护性资本开支、租户改造与债务费用逐项对账。
3. 画出债务到期表与利率对冲表，计算浮动利率暴露、再融资需求和利息覆盖。
4. 检查租约细节与资产质量：剩余租期、续租价差、租户信用、资产集中度和物业维护需求。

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
1. Bridge the income statement to NOI: rental revenue minus property operating expenses, separating same-store from acquisitions and disposals and noting occupancy and rent definitions.
2. Reconcile FFO/AFFO: depreciation, disposal gains, maintenance capex, tenant improvements and debt costs item by item.
3. Draw the debt maturity ladder and hedge schedule, computing floating-rate exposure, refinancing needs and interest coverage.
4. Check lease and asset detail: remaining term, renewal spreads, tenant credit, asset concentration and maintenance needs.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Review occupancy, rents, same-store growth, NOI, FFO/AFFO, debt maturity and capex so accounting profit is not mistaken for cash flow. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

某物业出租率很高但即将有主力租户到期，若续租租金下降、免租期延长，同时债务在未来两年集中到期，当前派息可能无法持续；应把三项现金流影响合并测算。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{REIT/公司名称}} = research subject; {{分析期间}} = current conclusion or question; {{关键物业指标}} = key data and assumptions; {{债务与派息数据}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。把净利润或每股收益当作可分配现金，忽略折旧加回与维持性资本开支。 只看出租率，不核对免租期、租户结构和前几大租户到期时间。

## 核验提示

- NOI、FFO、AFFO 的定义是否一致？
- 同店增长是否排除收购处置影响？
- 维持性资本开支是否充分扣除？
- 债务到期与利率对冲缺口是否列明？
- 对照指南 51《房地产/REITs 指标口径与现金流核对》：用 T1 明确资产与期间，T3 核对公告、财报附注与来源，T4 统一物业与会计口径，T5 用本地表格复算 FFO/AFFO 与债务表。模板 41 提供 REIT 现金流核对表。
