---
slug: confirmation-bias-counterevidence
category: behavior
order: 41
updated: 2026-12-22
titleZh: 确认偏误：如何主动寻找相反证据
titleEn: Confirmation Bias: Actively Searching for Counter-Evidence
summaryZh: 把寻找反证写进研究流程，用反方问题、独立来源和可证伪条件抵消“只看支持自己的材料”。
summaryEn: Build counter-evidence into the research process with bear-case questions, independent sources and falsifiable conditions instead of collecting only supportive material.
tools: T1,T2,T3
---
## 中文

### 为什么重要

确认偏误不是“故意不看反方”，而是人在形成初步观点后，会不自觉地优先搜索、记住和解释支持自己的信息。AI 也会放大这种偏差：提示词里如果只写看多理由，模型往往顺着叙事补证据，把零散事实组织成看似完整的论证。

主动寻找反证的目的不是自我否定，而是让研究结论更接近可检验的条件判断。把反方问题提前写进流程，可以发现原始假设中缺失的机制、被忽略的样本和被低估的风险。

### 常见失败模式

- 只要求 AI“列出风险”，得到的是泛泛而谈的通用警告，而不是针对核心假设的反证。
- 把反方意见当成需要辩倒的对手，只准备反驳话术，没有记录哪些证据会真正改变自己的判断。
- 搜索来源集中于同一立场或同一数据供应商，看起来引用了多篇文章，实际共享同一批原始材料。

### 操作步骤

1. 把当前结论压缩成三四条可检验假设，逐条写出支持证据和最强反证。
2. 要求 AI 只从反方视角回答：哪些事实与假设冲突，哪些替代解释能产生同样现象，哪些指标会让判断失效。
3. 为每条反证寻找独立来源，优先使用原始文件、监管披露和官方统计，并记录检索日期与出处。
4. 把无法核实的反证列入信息缺口，不要求下一轮 AI 编答案；在结论中写明发生什么会下调或退出。

### 示例

假设“某公司新工厂投产后利润率会提升”，反证清单应追问：行业产能是否同步扩张、原料成本是否锁定、客户是否要求降价、现金流是否足以支撑爬坡；如果同业新增产能使价格下降，利润率假设就需要重算。

### 与工具和模板配合

先用 T1 把研究问题、时间视角和反例要求写完整，再用 T2 逐条攻击关键假设，最后用 T3 检查反证是否被来源与数据支持。模板 31 给出可复制的反证清单提示词。

### 最小检查清单

- 是否写出了会让核心判断失效的具体条件？
- 反证来源是否独立于支持证据？
- 是否把“风险很多”改写成可观察指标与阈值？
- 结论是否因反证而调整，或明确说明为何维持？

## English

### Why it matters

Confirmation bias is not deliberate refusal to hear the other side. Once an initial view forms, people search, recall and interpret information that supports it more readily. AI can amplify the bias: a prompt asking only for the bull case invites the model to organise scattered facts into a coherent narrative.

Seeking counter-evidence is not self-denial; it turns a conclusion into a testable conditional claim. Writing bear-case questions into the workflow exposes missing mechanisms, ignored samples and underestimated risks before capital is committed.

### Common failure modes

- Asking AI only to “list risks” yields generic warnings rather than counter-evidence aimed at the core assumption.
- Treating the bear case as an opponent to defeat with rhetoric, without recording what evidence would change the view.
- Citing several articles that share the same broker, vendor or underlying dataset, creating an illusion of independent confirmation.

### Steps

1. Compress the current view into three or four testable assumptions and write supporting evidence plus the strongest counter-evidence for each.
2. Ask AI for a bear-only response: which facts conflict with the assumption, which alternative explanations fit the same observation, and which indicators would falsify the view.
3. Look for independent sources for each challenge, preferring primary filings, regulatory records and official statistics, and log search dates and citations.
4. Keep unverified challenges as information gaps instead of asking another AI turn to fill them; state what would downgrade or exit the position.

### Example

For the thesis that a new plant will lift margins, the counter-evidence list asks whether industry capacity is expanding at the same time, feedstock costs are locked, customers demand price cuts and cash flow can fund the ramp. If peer capacity lowers prices, the margin assumption must be recalculated.

### How it pairs with tools and templates

Use T1 to frame the question, horizon and counter-evidence requirements, T2 to attack each key assumption and T3 to verify whether challenges are supported by sources and data. Template 31 provides a reusable counter-evidence prompt.

### Minimum checklist

- Is there a specific condition that would invalidate the thesis?
- Are counter-sources independent of supporting sources?
- Are generic risks converted into observable indicators and thresholds?
- Did the conclusion change, or is the reason for keeping it stated explicitly?
