---
slug: ai-research-loop
category: workflow
order: 1
updated: 2026-12-22
titleZh: 用 AI 做投研：提问—质询—核验三步闭环
titleEn: AI Investment Research: An Ask–Red-Team–Verify Loop
summaryZh: 把 AI 从“给结论的机器”变成可复核的研究助手：先写完整提问包，再做反方质询，最后逐条核验来源与口径。
summaryEn: Turn AI from a conclusion machine into an auditable research assistant: write a full prompt pack, red-team the thesis, then verify claims and sources.
tools: T1,T2,T3
---
## 中文

### 为什么单次提问不够

多数人用 AI 做投研的方式是问一句“这个公司/资产怎么样”，然后从流畅的回答里挑自己喜欢的部分。问题不在模型是否聪明，而在于一次提问同时承担了四个互相冲突的任务：界定问题、收集证据、提出反方、核验来源。结果通常是：范围不清、数字没有口径、只找到支持自己的材料、看起来完整但无法复核。

三步闭环把任务拆开：T1 负责把问题问完整，T2 负责攻击结论与假设，T3 负责把数字和主张变成核验表。每一步都保留可复制、可下载的 Markdown，方便回到自己的研究笔记而不是留在聊天窗口里。

### 第一步：把问题问完整（T1 提问包）

先写清楚四件事：研究对象（股票/ETF/债券/宏观/行业/组合）、任务类型（理解商业模式、财报、宏观、估值假设、反方论证等）、时间视角（短期 0—6 个月 / 中期 6—24 个月 / 长期 2 年以上）、你不想要什么（不要目标价、不要买卖建议、不要无来源数字）。

把工具生成的结构化 Prompt 复制到你把关的 AI 工具中，并保留页面的“数据与来源核验清单”。如果写不出研究对象的具体名称，可以先用描述性主题（例如“中国新能源车行业”），但不要填写账户、持仓数量或身份信息。

### 第二步：先攻击自己（T2 红队质询）

拿到初稿后，不要直接总结，而是把核心逻辑压缩成 3—6 条关键假设，连同催化剂与已识别风险填入 T2。工具会把每条假设改写成“可观测指标 + 阈值 + 时间窗口”，并对催化剂追加“延期 12 个月 / 力度减半 / 完全落空”的压力测试。

重点不是得到“对/错”的判断，而是找到两类问题：一是你无法写成指标的观点（说明还只是叙事）；二是需要回到原始文件核验的缺口（年报页码、监管文件、官方统计、历史失败案例）。把回答不了的问题留在清单里，而不是让下一轮 AI 帮你“补全”。

### 第三步：逐条核验输出（T3 来源检查表）

把 AI 给出的关键段落、数字与引用贴进 T3。它会在浏览器本地拆出主张，生成“主张—来源—单位—时间—反例/证伪—状态”表，并扫描数字缺来源、缺单位/币种、缺报告期、绝对化措辞与强因果表述。

核验时坚持三条：第一，至少点开一次原始文件或官方页面；第二，计算项自己用表格或脚本复算并保留公式；第三，任何“必然”“稳赚”“保证”类措辞要么删除，要么改成有来源、有条件、有反例的表述。

### 什么时候不该用 AI

- 你需要的是实时行情、交易执行或个性化资产配置：这类任务超出静态研究助手的边界。
- 资料属于机密、未公开或包含个人持仓/账户信息：不要粘贴到在线工具；只使用本地或机构批准的离线环境。
- 你还没有能力判断答案的基本对错：先把问题缩小到可验证的事实与口径，而不是让 AI 替你下结论。

### 最小纪律

1. 每个关键数字至少具备：来源、单位/币种、报告期、计算口径。
2. 每个强结论至少配一条反例或证伪条件。
3. 区分事实、推算、假设、观点；不要把推算写成事实。
4. 工具输出只是结构，不是投资建议；最终判断与后果由你自己承担。

## English

### Why one-shot prompting fails

Most AI investment research starts with "what do you think of this company/asset?" and then picks the parts of a fluent answer we like. The problem is not whether the model is smart: one prompt is asked to frame the question, gather evidence, argue the bear case and verify sources at the same time. The usual result is vague scope, numbers without definitions, evidence that only supports the original view, and a polished answer nobody can audit.

A three-step loop splits these jobs. T1 frames the question completely; T2 attacks the thesis and its assumptions; T3 turns claims and numbers into a verification table. Each step produces copyable, downloadable Markdown so the work lives in your research notes rather than a chat window.

### Step 1: frame the question (T1 Prompt Pack)

Specify four things: the subject (stock/ETF/bond/macro/industry/portfolio), task type (business model, filings, macro, valuation assumptions, bear case), time horizon (0–6 months, 6–24 months, 2+ years) and what you do not want (no price targets, no buy/sell advice, no unsourced numbers).

Paste the generated structured prompt into your approved AI tool and keep the data/source verification checklist. Do not enter accounts, position sizes or identity data.

### Step 2: attack your own thesis (T2 Red-Team)

Do not summarise the first draft. Compress the thesis into 3–6 key assumptions and enter them with catalysts and known risks into T2. The tool rewrites each assumption as an observable metric + threshold + time window, and stress-tests catalysts against a 12-month delay, a halved impact or a complete miss.

The goal is not a right/wrong verdict. Look for two things: opinions you cannot turn into indicators (still narrative), and gaps that require primary documents (filing pages, regulatory records, official statistics, historical failures). Leave unanswerable questions on the checklist instead of asking the next AI turn to fill them in.

### Step 3: verify the output (T3 Output Verifier)

Paste key paragraphs, numbers and citations into T3. It splits claims locally in your browser into a claim–source–unit–period–counterexample–status table and flags numbers missing a source, unit/currency or period, plus absolute wording and strong causal claims.

Follow three rules: open at least one primary document or official page per key claim; recompute calculations in a spreadsheet or script and keep the formulas; and rewrite or delete any "guaranteed", "always" or "must" wording into a sourced, conditional statement with a counterexample.

### When not to use AI

- You need live prices, trade execution or personalised allocation: outside the scope of a static research assistant.
- Material is confidential, non-public or contains personal positions/account data: never paste it into online tools; use local or institution-approved offline environments.
- You cannot yet judge whether the answer is roughly right: narrow the question to verifiable facts and definitions instead of asking AI for a conclusion.

### Minimum discipline

1. Every key number has a source, unit/currency, period and calculation basis.
2. Every strong conclusion has a counterexample or falsification condition.
3. Separate facts, calculations, assumptions and opinions.
4. Tool output is structure, not investment advice; decisions and consequences remain yours.