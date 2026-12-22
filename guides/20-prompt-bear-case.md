---
slug: prompt-bear-case
category: workflow
order: 20
updated: 2026-12-22
titleZh: 反方提示词：让 AI 只攻击，不重复看多理由
titleEn: Bear-Case Prompts: Make AI Attack, Not Repeat the Bull Case
summaryZh: 通过角色约束、问题清单和输出禁令，让 AI 专注于最强反方、否证指标与信息缺口。
summaryEn: Use role constraints, question lists and output bans so AI focuses on the strongest bear case, falsifiers and information gaps.
tools: T2
---
## 中文

### 角色与禁令
明确写：“你只做反方质询，不判断对错，不给买卖建议，不重复我的看多理由。”要求先写出最强反方版本，再列问题。

### 问题清单
- 当前价格已经隐含了什么假设？
- 哪个关键假设最脆弱？用什么指标、阈值和时间窗口证伪？
- 历史上有哪些类似逻辑失败？制度与会计环境有何不同？
- 哪些信息我还没有，却会影响结论？

### 边界
反方回答也是候选观点，需要回到 T3 核验；不要因为 AI 语气强硬就把它当成事实。

## English

### Role and bans
State: “You only run the bear case. Do not judge right/wrong, give trading advice or repeat my bull arguments.” Ask for the strongest bear version first, then questions.

### Question list
- What assumptions are already priced in?
- Which key assumption is most fragile? What metric, threshold and time window would falsify it?
- Which similar theses failed historically, and how were institutions/accounting different?
- What information do I lack that could change the conclusion?

### Boundaries
Bear-case output is still a candidate view; verify it in T3. Do not treat a forceful tone as fact.
