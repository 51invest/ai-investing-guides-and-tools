# 模板 36 · 投资叙事审计三栏表（Three-Column Narrative Audit）

## 使用场景

把投资叙事拆成因果关系、可观察指标、证据支持和反例，避免“好故事”掩盖空洞或不可证伪。 变量说明：{{投资叙事}}＝研究对象；{{核心因果链}}＝当前结论或问题；{{关键指标}}＝关键数据与假设；{{反例与失败样本}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{投资叙事}}。当前问题或结论：{{核心因果链}}。关键数据与假设：{{关键指标}}；补充材料：{{反例与失败样本}}。

请完成任务：
1. 把叙事拆成五栏：核心主张、因果机制、关键假设、可观察指标、当前证据状态。
2. 为每个因果箭头写一个反例或竞争性解释，如替代技术、价格反应、监管阻力或执行失败。
3. 把时间线写清：多久验证、哪些季度或年度指标算成功、什么数据算失败。
4. 删除无法核验的形容词，改为带来源与条件的陈述，并把剩余不确定性列成问题清单。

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
1. Split the narrative into five columns: core claim, causal mechanism, key assumption, observable indicator and current evidence status.
2. For each causal arrow, write a counterexample or rival explanation such as substitute technology, price response, regulatory pushback or execution failure.
3. Put a timeline on it: when to check, which quarterly or annual metrics count as success, and what data counts as failure.
4. Delete unverifiable adjectives, replace them with sourced conditional statements and turn remaining uncertainty into a question list.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Break an investment narrative into causal claims, observable indicators, supporting evidence and counterexamples so a good story cannot hide gaps or unfalsifiability. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

“AI 提升效率”这一叙事应拆成：客户付费意愿、部署成本、数据质量、员工使用率与竞争对手反应；如果只有演示视频而没有续费率或成本数据，故事仍停留在假设阶段。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{投资叙事}} = research subject; {{核心因果链}} = current conclusion or question; {{关键指标}} = key data and assumptions; {{反例与失败样本}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。把“行业空间大”直接推成“公司一定受益”，跳过竞争、价格和资本开支约束。 用一两个成功案例代替行业分布，忽略失败样本和存活偏差。

## 核验提示

- 每条因果箭头是否有独立可观察指标？
- 是否列出失败样本与替代解释？
- 时间窗口和里程碑是否明确？
- 结论是否超出当前证据强度？
- 对照指南 46《叙事审计：故事、数据与反例分开写》：用 T1 组织结构化叙事，T2 从每个环节提出反例，T3 把叙事主张转成来源核对表。模板 36 直接输出“故事—数据—反例”三栏审计。
