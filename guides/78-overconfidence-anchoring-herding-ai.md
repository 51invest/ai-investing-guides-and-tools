---
slug: overconfidence-anchoring-herding-ai
category: behavior
order: 78
updated: 2026-12-31
titleZh: AI 辅助下的过度自信、锚定与羊群
titleEn: Overconfidence, Anchoring and Herding with AI
summaryZh: AI 让答案更快、更像样，也更容易放大三种偏差：过度自信、锚定和羊群。给出可操作的校准、反方质询与独立基准规则。
summaryEn: AI makes answers faster and more polished, which can amplify overconfidence, anchoring and herding. Practical rules for calibration, red-teaming and independent benchmarks.
tools: T2,T6
---
## 中文

### 流畅回答不是置信度

大语言模型的语气通常平稳、结构完整，这会制造“已经想清楚了”的错觉。模型不会因为你不确定而自动调低语气，也不会主动告诉你哪些数字没有来源。把流畅度与正确性分开，是使用 AI 做投研的第一条纪律。

### 三种常见偏差

- **过度自信**：用 AI 生成一堆支持理由后，只挑选最漂亮的几条写进备忘录；把生成速度误当成研究深度。
- **锚定**：先让 AI 给出一个目标价或估值倍数，之后所有分析都围绕这个数字找理由；换一个提示词也仍被第一次输出牵着走。
- **羊群**：把社交媒体与行业报告的热门叙事贴给 AI 总结，得到“市场都在这么看”的回声，却缺少独立的一手数据。

### 校准与反方规则

第一，先写自己的判断与概率，再让 AI 回答；顺序反过来会被首轮输出锚定。第二，要求 AI 给出反方最强论证与至少两条否证指标，而不是只给平衡列表。第三，关键数字必须回到原始数据复算，并让第二个独立对话或工具从原始资料重新做一遍，不看第一份答案。

可以把 AI 当作“反方质询器”而不是“结论生成器”：让它追问“当前价格隐含了什么假设”“哪些历史类比在制度或会计口径上不成立”“如果 12 个月后证明我错了，最可能错在哪”。输出只作为待核验清单，不是决策依据。

### 最小纪律

- 先写判断再看 AI；对同一问题保留两次独立回答并比较差异来源。
- 任何目标价与概率区间必须写明假设、期限与失效条件。
- 不把社交媒体热度当作证据；至少核对一份官方数据或原始文件。

## English

### Fluent answers are not confidence

Language models usually sound steady and well structured, creating an illusion that the question has been settled. A model does not automatically lower its tone because you are uncertain, nor volunteer which figures lack a source. Separating fluency from correctness is the first rule when using AI in investment research.

### Three common biases

- **Overconfidence**: generate a pile of supporting arguments with AI, keep the prettiest few for the memo, and mistake generation speed for research depth.
- **Anchoring**: ask AI for a target price or multiple first, then seek reasons around that number; even a new prompt stays pulled by the first answer.
- **Herding**: paste popular social-media and sell-side narratives into AI and get an echo of "everyone sees it this way", without independent primary data.

### Calibration and counter-case rules

First, write your own view and probability before asking AI; reversing the order anchors you on its first output. Second, require the strongest counter-case and at least two falsifying indicators, not a balanced summary. Third, recompute key numbers from primary data, and have a second independent chat or tool redo the analysis from source documents without seeing the first answer.

Treat AI as a red-team questioner rather than a conclusion generator: ask what assumptions the current price embeds, which historical analogies fail on institutions or accounting definitions, and where you are most likely to be wrong in 12 months. Use the output as a verification list, not a decision.

### Minimum discipline

- Write your view before using AI; keep two independent answers and explain the source of differences.
- Every target price or probability range must state assumptions, horizon and invalidation conditions.
- Never treat social-media heat as evidence; check at least one official release or primary document.
