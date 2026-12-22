# 模板 48 · 本地离线投研工具链清单（Local and Offline Toolchain Checklist）

## 使用场景

比较本地模型、本地脚本与云端工具的适用边界，设计数据分类、离线计算与可审计导出流程。 变量说明：{{研究任务}}＝研究对象；{{数据分类}}＝当前结论或问题；{{本地工具/模型}}＝关键数据与假设；{{导出与备份要求}}＝需要核验或输出的内容。

## 中文模板

```text
你是一名审慎的投研研究助理，不是投资顾问。研究主题：{{研究任务}}。当前问题或结论：{{数据分类}}。关键数据与假设：{{本地工具/模型}}；补充材料：{{导出与备份要求}}。

请完成任务：
1. 先把数据分为公开、内部、保密和受监管四类，为每类指定可用工具、存储位置、脱敏规则与审批。
2. 公开数据可用本地脚本抓取清洗；保密与个人数据只在本地或批准的离线环境处理，模型使用经批准的本地方案。
3. 将所有计算结果写入带版本号的表格或报告，附数据源、脚本、运行日期和校验值；AI 只整理文字摘要并明确标注。
4. 定期导出研究记录为开放格式，审查云服务日志与保留策略，删除不再需要的临时文件并按规则备份。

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
1. Classify data as public, internal, confidential or regulated, assigning permitted tools, storage, de-identification rules and approvals for each.
2. Fetch and clean public data with local scripts; process confidential and personal data only locally or in an approved offline environment using approved local models.
3. Write calculations into versioned spreadsheets or reports with data source, script, run date and checksum; AI only drafts text summaries with clear labels.
4. Export research records in open formats regularly, review cloud logs and retention, delete unnecessary temporary files and back up under policy.

Constraints:
- Separate confirmed facts, calculations, assumptions and opinions; do not present assumptions as facts.
- For every key number give the original source, publication date, unit/currency, period and formula.
- Include at least two counterexamples, alternative explanations or falsification conditions and identify information gaps.
- No ratings, price targets, buy/sell advice or return promises; do not invent sources.

Output: (1) question framing and key variables; (2) facts and data with source, unit, period; (3) steps and calculations; (4) counterarguments and counterexamples; (5) information gaps and verification checklist; (6) follow-up questions for me.
```

## English use case

Compare local models, local scripts and cloud tools, then design data classification, offline computation and auditable exports. Variables: {{subject}} = research subject; {{question}} = current conclusion or question; {{data}} = key data and assumptions; {{material}} = evidence or output to verify.

## 示例输入

分析个人持仓时，可以在本机用脚本读取券商导出的脱敏 CSV 计算暴露与相关性，只把不含账户信息的汇总结果用于讨论；不需要把原始交易明细发给任何在线模型。 可把示例中的对象替换为你的实际研究主题，并填入数据期间、来源和已知假设；Variable guide: {{研究任务}} = research subject; {{数据分类}} = current conclusion or question; {{本地工具/模型}} = key data and assumptions; {{导出与备份要求}} = material to verify or produce.

## 失效边界与禁止事项

适用于研究与核验准备，不提供估值结论、评级、目标价、买卖建议或收益承诺。遇到无法核实的来源、冲突数据或缺失期间，应列入信息缺口而不是要求模型补全。不要输入账户、持仓数量、客户信息、未公开资料或个人身份信息。用在线工具处理包含客户姓名、账户号或未公开交易的数据，却没有脱敏或授权。 把本地脚本结果与模型编造数字混在一张表里，不记录来源。

## 核验提示

- 数据分类与工具权限是否匹配？
- 是否避免把账户或持仓明细粘贴到在线服务？
- 计算结果是否附来源、脚本和版本？
- 是否有可执行的备份、导出与删除规则？
- 对照指南 58《本地/离线投研工具链：数据留在本机》：用 T1 明确任务范围，T4 按口径整理本地数据，T5 比较本地脚本、表格与受控模型的能力和隐私边界。模板 48 帮助制定本地工具链与数据分类表。
