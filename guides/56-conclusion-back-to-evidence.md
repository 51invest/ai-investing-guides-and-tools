---
slug: conclusion-back-to-evidence
category: verification
order: 56
updated: 2026-12-22
titleZh: 从结论倒推证据：反例、分母与遗漏变量
titleEn: Backward Evidence Audit: Counterexamples, Denominators and Omitted Variables
summaryZh: 从一句结论出发反向追问分母、样本、反例和遗漏变量，找出 AI 论证中最容易被跳过的环节。
summaryEn: Start from a conclusion and work backward through denominators, sample, counterexamples and omitted variables to expose skipped links in AI reasoning.
tools: T2,T3
---
## 中文

### 为什么重要

AI 善于写出一段看似完整的论证，但结论往往依赖未说明的分母、样本或假设。比如“某指标增长说明需求强劲”可能忽略了价格、基数或统计口径变化；“某政策有效”可能只比较了受益群体而没看对照组。

从结论倒推证据，是检验论证最直接的方法：把结论改写成可观察的数量陈述，追问分母是什么、样本覆盖谁、如果结论不成立还会看到什么现象，再逐项核对来源。

### 常见失败模式

- 结论使用“大幅增长”却没有说明绝对值、分母和时期，无法判断重要性。
- 只引用成功样本或处理组，缺少对照、失败案例和反事实。
- 用同一来源的不同表述互相证明，没有独立数据。

### 操作步骤

1. 把结论改写成“在哪个时期、对哪个总体、以什么指标衡量、变化多少”的精确句。
2. 列出分母与样本检查：计数基础、排除标准、权重、缺失与幸存者偏差。
3. 写至少两个反例或反事实：如果结论错误，数据应呈现什么模式？现有材料能否区分？
4. 寻找可能同时影响原因和结果的遗漏变量或共同冲击，并说明需要什么识别策略或额外数据。

### 示例

若报告称“数字支付让小微企业收入提高”，反推应检查收入是总额还是同店、样本是否只含活跃商户、是否分为使用前后同一商户比较、同期是否有消费补贴等共同冲击。

### 与工具和模板配合

用 T2 从结论生成攻击性问题，用 T3 建立分母、样本与反例核对表。模板 46 将结论反向拆成可验证证据清单。

### 最小检查清单

- 结论中的数量是否有明确分母？
- 样本是否覆盖目标总体并包含失败案例？
- 是否列出至少两个反例或反事实？
- 遗漏变量与共同冲击是否被讨论？

## English

### Why it matters

AI is good at producing complete-sounding arguments whose conclusions rest on unstated denominators, samples or assumptions. “This metric grew, so demand is strong” may ignore prices, bases or definition changes; “the policy worked” may compare beneficiaries without a control group.

Working backward from the conclusion is a direct audit: rewrite it as an observable quantitative statement, ask what the denominator is, whom the sample covers and what would be seen if the claim were false, then check each item against sources.

### Common failure modes

- Using “grew sharply” without absolute size, denominator or period, making significance unclear.
- Citing only successes or treated units without controls, failures or counterfactuals.
- Using different phrasings of one source to confirm each other without independent data.

### Steps

1. Rewrite the conclusion precisely: in which period, for which population, measured how and how much it changed.
2. Check denominator and sample: counting base, exclusions, weights, missing data and survivorship.
3. Write at least two counterexamples or counterfactuals: if the claim were false, what pattern would data show, and can current material distinguish it?
4. Identify omitted variables or common shocks that affect both cause and effect, and state which identification strategy or extra data would help.

### Example

If a report says digital payments raised small-business revenue, work backward on whether revenue is total or same-store, whether the sample contains only active merchants, whether the same merchants are compared before and after and whether consumption subsidies acted as a common shock.

### How it pairs with tools and templates

Use T2 to generate attacks from the conclusion and T3 to build a denominator, sample and counterexample table. Template 46 decomposes a conclusion into verifiable evidence checks.

### Minimum checklist

- Does every quantity have an explicit denominator?
- Does the sample cover the target population and include failures?
- Are at least two counterexamples or counterfactuals listed?
- Are omitted variables and common shocks discussed?
