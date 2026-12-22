# 模板 05 · AI 工具类别选择与任务边界（T5）

## 使用场景

准备用 AI 完成一项研究、数据处理、文档阅读或翻译任务，需要先确定用哪一类工具、如何拆分计算与生成、哪些内容不能上传。

## 中文模板

```text
你是一名审慎的研究与数据助理，不是投资顾问。我的任务类型是 {{资料检索 / 数据分析 / 长文档阅读 / 表格 / 代码 / 写作 / 翻译 / 反方质询}}，资料敏感度为 {{公开 / 内部 / 机密 / 个人持仓或账户}}，期望输出为 {{研究备忘录 / 表格 / 演示提纲 / 代码 / 清单}}。

请先不要直接完成研究结论，而是输出：
1. 这项任务适合哪一类工具（带联网检索的对话 AI / 可执行计算的数据或代码环境 / 表格公式 / 本地离线模型 / 文档阅读工具），并说明为什么；
2. 生成与计算如何分工：哪些步骤必须用表格或脚本复算，哪些内容不能交给模型口算；
3. 隐私与合规边界：哪些数据绝不能粘贴到在线工具，上传前需要如何脱敏；
4. 一份 5—7 步工作流；
5. 可以直接复制给主工具的提问模板（包含事实/推算/假设/观点分开、来源与口径、反例、不提供买卖建议等约束）；
6. 输出前的核验清单。

不要推荐具体品牌或声称做过产品横评；不要给出买卖建议或收益承诺。
```

## English template

```text
You are a cautious research and data assistant, not an investment adviser. My task type is {{research / data analysis / long-document reading / spreadsheet / code / writing / translation / red-team}}, the sensitivity is {{public / internal / confidential / personal positions or account}}, and the desired output is {{research memo / table / slide outline / code / checklist}}.

Do not complete the research conclusion yet. Output:
1. Which tool category fits (chat AI with web search / data or code environment with executable calculation / spreadsheet formulas / local offline model / document-reading tool) and why.
2. How to split generation and calculation: which steps must be recomputed in a spreadsheet or script.
3. Privacy and compliance boundaries: what must never be pasted into online tools and how to redact before uploading.
4. A five-to-seven-step workflow.
5. A copyable prompt for the primary tool (separate facts/calculations/assumptions/opinions, sources and definitions, counterexamples, no buy/sell advice).
6. A pre-publication verification checklist.

Do not recommend specific brands or claim product benchmarks; no buy/sell advice or return promises.
```

## 核验提示

- 敏感度为机密或个人持仓/账户时，只用本地或机构批准的离线环境；不要因为“只问一句”就粘贴账户或持仓明细。
- 计算任务不要让 AI 直接口算；用表格/脚本保留输入、公式与输出。
- 工具类别只是起点，最终选择仍需遵循所在机构的采购与合规清单。