# 模板 30 · 研究审计记录摘要（Research Audit Summary）

## 使用场景

把一次研究的工具输入、来源、假设、计算与未决项汇总成可交接的审计记录。

## 中文模板

```text
请把以下研究过程整理成审计记录（我提供：问题、来源、假设、计算、反例、未决项）：
1. 研究问题与边界（时间视角、研究对象、不包含内容）。
2. 来源清单（原始文件/数据库/链接、发布日期、抓取日期、许可）。
3. 关键假设与证伪条件（指标+阈值+时间窗口）。
4. 计算记录（公式、输入、单位、期间、复算方式）。
5. 已知冲突与未决问题（谁与谁冲突、需要什么文件）。
6. 结论状态：已核验/待核验/证据不足；最后更新日期。
不要填造缺失信息，不写买卖建议；输出 Markdown。
```

## English template

```text
Compile these research notes into an audit record (I provide: question, sources, assumptions, calculations, counterexamples, open items):
1. Question and scope (horizon, subject, exclusions).
2. Source list (primary file/database/link, publication date, retrieval date, licence).
3. Key assumptions and falsifiers (metric + threshold + time window).
4. Calculation log (formula, inputs, unit, period, recomputation method).
5. Known conflicts and open questions (what conflicts, which document is needed).
6. Status: verified / to verify / insufficient evidence; last update date.
Do not invent missing info or give trading advice; output Markdown.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- 所有数字与引文需回到原始文件核对；本模板不构成投资建议。
