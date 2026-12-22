# 模板 35 · 社媒热度与信息瀑布核验表（Attention and Information-Cascade Verification）

## 使用场景

识别社交媒体热度、转发链条与群体叙事如何制造信息瀑布，并用原始来源和反向指标核验。 变量说明：{{热点事件}}＝研究对象；{{原始来源}}＝当前结论或问题；{{传播证据}}＝关键数据与假设；{{独立反向指标}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{热点事件}}。当前问题或结论：{{原始来源}}。关键数据与假设：{{传播证据}}；补充材料：{{独立反向指标}}。

请完成任务：
1. 先寻找最早可追溯的原始来源，记录发布时间、主体和原文，而不是转发截图。
2. 拆解传播链：谁在转述、是否添加了未经证实的数字、哪些账号属于同一利益相关方。
3. 找两个独立的反向指标，例如实际交易量、官方数据、公司公告或监管部门记录，检验热度是否对应真实变化。
4. 把结论写成“若数据证实则可能……”，并设置证伪点与观察期限，避免被下一波热度带走。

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
1. Find the earliest traceable primary source and record publication time, author and original text instead of a repost screenshot.
2. Map the transmission chain: who is paraphrasing, whether unverified numbers were added and which accounts share the same interest.
3. Find two independent contrary indicators such as actual volume, official data, company filings or regulatory records to test whether attention matches real change.
4. Write the claim as a conditional and set a falsification point and observation window so the next wave of attention does not reset judgement.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Recognise how social-media attention, repost chains and crowd narratives create information cascades, and verify them with primary sources and contrary indicators. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

某产品在社媒突然爆火时，先核验电商销量、退货率、渠道库存和公司公告是否同步变化；若只有转发和讨论上涨，可能是信息瀑布而非需求改善。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{热点事件}} = research subject; {{原始来源}} = current conclusion or question; {{传播证据}} = key data and assumptions; {{独立反向指标}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。把截图、转述或匿名帖子当作原始数据，不回查发布机构、文件或统计口径。 只看到同温层转发，误以为观点已经形成市场共识。

## 核验提示

- 是否找到了原始文件或数据，而不是只看转述？
- 转发者之间是否存在共同利益或同一来源？
- 价格、销量与基本面数据是否同向验证？
- 是否设定观察期和证伪条件，避免追热度？
- 对照指南 45《从众、社媒与信息瀑布：热度不等于证据》：用 T1 界定事件与时间窗，T3 把社媒说法拆成可核验主张与来源，T5 判断哪些工具适合做可重复的数据核验而非情绪扫描。模板 35 提供热度与证据分离清单。
