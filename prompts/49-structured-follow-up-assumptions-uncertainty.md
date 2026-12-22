# 模板 49 · 结构化追问脚本（Structured Follow-Up Script）

## 使用场景

用分层追问代替一次问答，要求 AI 列出假设、敏感性、反例和未知，把模糊回答变成可检验清单。 变量说明：{{待追问的回答}}＝研究对象；{{关键结论}}＝当前结论或问题；{{隐含假设}}＝关键数据与假设；{{希望补充的数据}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{待追问的回答}}。当前问题或结论：{{关键结论}}。关键数据与假设：{{隐含假设}}；补充材料：{{希望补充的数据}}。

请完成任务：
1. 先要求回答分栏：已确认事实、基于数据的推算、尚未验证的假设、作者观点，并给每项标来源或“待核”。
2. 挑选最关键的一到两个结论，要求列出成立条件、可能失效的情景与最敏感变量。
3. 继续追问反方：最有力的反驳是什么、哪些反例能推翻结论、需要什么数据或实验。
4. 最后让 AI 生成一份“未知与下一步核验清单”，由研究者去查原始文件，不把追问本身当作证据。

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
1. Ask for a structured reply: confirmed facts, data-based calculations, unverified assumptions and opinions, each with source or a to-verify label.
2. Pick the one or two most important conclusions and ask for conditions of validity, failure scenarios and the most sensitive variables.
3. Follow up adversarially: what is the strongest objection, which counterexamples would overturn it and what data or tests are needed.
4. Finally ask for an unknowns and next-verification list, then have the researcher check primary documents; the follow-up itself is not evidence.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Replace one-shot answers with layered follow-up that asks AI to list assumptions, sensitivities, counterexamples and unknowns, turning vague replies into a testable checklist. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

对“某行业需求将增长”的回答，追问它假设的价格弹性、替代品和样本期；若模型承认关键假设缺乏数据，下一步应查官方统计或行业报告，而不是继续要求它预测。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{待追问的回答}} = research subject; {{关键结论}} = current conclusion or question; {{隐含假设}} = key data and assumptions; {{希望补充的数据}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。连续追问“还有其他风险吗”，得到一长串泛泛条目，没有排序和可验证指标。 让模型用同一份错误前提不断补充细节，越追问越精细却越偏离事实。

## 核验提示

- 回答是否区分事实、推算、假设与观点？
- 关键结论是否做了敏感性分析？
- 是否得到可检验反例与未知清单？
- 下一步是否落到原始来源而非继续问模型？
- 对照指南 59《结构化追问：让 AI 暴露假设与不确定性》：用 T1 提出结构化问题，T2 专责反方追问，T3 把未知项转为来源核对任务。模板 49 提供分层追问脚本。
