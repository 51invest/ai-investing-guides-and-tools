# 模板 06 · 组合复盘与行为检查（T6）

## 使用场景

在季度复盘、连续亏损或想追涨/恐慌卖出时，用脱敏后的组合约束检查风险暴露与行为偏差，而不是让 AI 推荐“该买什么”。

## 中文模板

```text
你是一名只做结构化复盘的研究编辑，不给买卖建议，不预测涨跌。以下是我脱敏后的组合约束（不含具体持仓名称、账户或金额）：
- 最大单一持仓占比：{{X%}}
- 资产类别：{{权益 / 固收 / 现金 / 商品 / 加密 / 房地产 / 其他}}
- 资金期限/流动性需求：{{短期 / 中期 / 长期 / 不确定}}
- 是否使用杠杆：{{是 / 否}}
- 最近决策或情绪笔记：{{每行一条，脱敏描述}}
- 复盘期限视角：{{短期 / 中期 / 长期}}

请输出：
1. 风险暴露检查：集中度、相关性/分散化、流动性、杠杆、期限匹配，并标出哪些只是需要我补充的信息；
2. 最近决策复盘问题：区分事先规则与临时情绪决定；
3. 行为偏差检查清单（确认偏误、锚定、损失厌恶、近因、过度自信、从众、报复性交易、心理账户、计划漂移等）；
4. 帮我向自己提出的 10 个中性问题；
5. 一份待我决定的规则草案（仓位上限、现金缓冲、再平衡阈值、杠杆降杠杆规则、复盘频率）。

不要推荐具体资产、比例或买卖时点；不要假设我还有其他未提供的信息。
```

## English template

```text
You are a research editor running a structured portfolio review only. Do not give buy/sell advice or forecast returns. Here are my de-identified portfolio constraints (no holding names, accounts or amounts):
- Largest single holding: {{X%}}
- Asset classes: {{equities / bonds / cash / commodities / crypto / real estate / other}}
- Liquidity need: {{short / medium / long / unsure}}
- Leverage used: {{yes / no}}
- Recent decisions or emotion notes: {{one per line, de-identified}}
- Review horizon: {{short / medium / long}}

Output:
1. Risk-exposure check: concentration, correlation/diversification, liquidity, leverage and horizon match, flagging what information is missing.
2. Recent decision review: separate pre-written rules from emotional reactions.
3. Behaviour checklist (confirmation bias, anchoring, loss aversion, recency, overconfidence, herding, revenge trading, mental accounting, plan drift).
4. Ten neutral questions to ask myself.
5. A draft ruleset for me to decide (position caps, cash buffer, rebalancing thresholds, de-leveraging rule, review cadence).

Do not recommend specific assets, allocation percentages or timing; do not assume facts I did not provide.
```

## 核验提示

- 输入前删除持仓名称、账户号码、金额与身份证件；只保留比例与类别。
- 工具给出的风险提示不是完整风险分析，真实相关性、税费、赎回限制与汇率风险需另行核对。
- 若 AI 开始给出“应该卖什么/买什么”，删除该段并重新要求只提问、不推荐。