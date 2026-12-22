---
slug: structured-follow-up-assumptions-uncertainty
category: tooling
order: 59
updated: 2026-12-22
titleZh: 结构化追问：让 AI 暴露假设与不确定性
titleEn: Structured Follow-Up: Make AI Expose Assumptions and Uncertainty
summaryZh: 用分层追问代替一次问答，要求 AI 列出假设、敏感性、反例和未知，把模糊回答变成可检验清单。
summaryEn: Replace one-shot answers with layered follow-up that asks AI to list assumptions, sensitivities, counterexamples and unknowns, turning vague replies into a testable checklist.
tools: T1,T2,T3
---
## 中文

### 为什么重要

一次性提问往往得到一个“看起来很全面”的答案，却不知道它采用了什么假设、哪些数据缺失、结论对什么变量敏感。继续问“你确定吗”通常只会得到更肯定的措辞，而不是更有信息量的回答。

结构化追问要求模型按固定维度自查：把答案拆成事实、推算、假设和观点；对关键结论做敏感性分析；写出反例和未知；说明需要什么数据才能提高置信度。它把 AI 从结论机器变成研究辅助。

### 常见失败模式

- 连续追问“还有其他风险吗”，得到一长串泛泛条目，没有排序和可验证指标。
- 让模型用同一份错误前提不断补充细节，越追问越精细却越偏离事实。
- 把模型自评“置信度高”当作事实正确，缺少外部来源与复算。

### 操作步骤

1. 先要求回答分栏：已确认事实、基于数据的推算、尚未验证的假设、作者观点，并给每项标来源或“待核”。
2. 挑选最关键的一到两个结论，要求列出成立条件、可能失效的情景与最敏感变量。
3. 继续追问反方：最有力的反驳是什么、哪些反例能推翻结论、需要什么数据或实验。
4. 最后让 AI 生成一份“未知与下一步核验清单”，由研究者去查原始文件，不把追问本身当作证据。

### 示例

对“某行业需求将增长”的回答，追问它假设的价格弹性、替代品和样本期；若模型承认关键假设缺乏数据，下一步应查官方统计或行业报告，而不是继续要求它预测。

### 与工具和模板配合

用 T1 提出结构化问题，T2 专责反方追问，T3 把未知项转为来源核对任务。模板 49 提供分层追问脚本。

### 最小检查清单

- 回答是否区分事实、推算、假设与观点？
- 关键结论是否做了敏感性分析？
- 是否得到可检验反例与未知清单？
- 下一步是否落到原始来源而非继续问模型？

## English

### Why it matters

One-shot prompts often return a comprehensive-looking answer whose assumptions, missing data and sensitivities remain hidden. Asking “are you sure” usually yields more confident wording rather than more information.

Structured follow-up asks the model to self-audit along fixed dimensions: split facts, calculations, assumptions and opinions; test sensitivity of key conclusions; list counterexamples and unknowns; state what data would raise confidence. It turns AI from a conclusion machine into a research aid.

### Common failure modes

- Repeatedly asking “any other risks?” produces a long generic list without ranking or testable indicators.
- Letting the model elaborate on one wrong premise, adding detail that becomes more precise yet farther from truth.
- Treating a model’s self-rated high confidence as factual proof without sources and recomputation.

### Steps

1. Ask for a structured reply: confirmed facts, data-based calculations, unverified assumptions and opinions, each with source or a to-verify label.
2. Pick the one or two most important conclusions and ask for conditions of validity, failure scenarios and the most sensitive variables.
3. Follow up adversarially: what is the strongest objection, which counterexamples would overturn it and what data or tests are needed.
4. Finally ask for an unknowns and next-verification list, then have the researcher check primary documents; the follow-up itself is not evidence.

### Example

For an answer saying industry demand will grow, ask about assumed price elasticity, substitutes and sample period; if the model admits the key assumption lacks data, next check official statistics or industry reports instead of asking for another forecast.

### How it pairs with tools and templates

Use T1 for structured questions, T2 for dedicated bear-case follow-up and T3 to turn unknowns into source-check tasks. Template 49 provides a layered follow-up script.

### Minimum checklist

- Does the answer separate facts, calculations, assumptions and opinions?
- Are key conclusions tested for sensitivity?
- Did it yield testable counterexamples and unknowns?
- Do next steps go to primary sources rather than another model turn?
