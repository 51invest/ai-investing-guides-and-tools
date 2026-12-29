# 模板 52 · 回测稳健性复核表（Backtest Robustness Review）

## 使用场景

在回测看起来“有效”之后，复核样本外稳定性、多重检验、参数敏感性与交易成本，避免把过拟合、数据窥探或低估成本当成策略优势。

## English use case

Use after a backtest looks promising to review out-of-sample stability, multiple testing, parameter sensitivity and trading costs before drawing conclusions.

## 中文模板

```text
请对以下回测做稳健性复核（策略假设：{{描述}}；数据与阶段：{{来源/起止}}；核心结果：{{年化/Sharpe/回撤/换手}}）：
1. 假设与数据结构：明确样本内、样本外与滚动窗口切分；是否存在前视、幸存者或数据修订偏差？列出每个阶段的起止日期与资产数。
2. 参数敏感性：核心参数（窗口、阈值、持仓数、再平衡频率）在合理范围内变动时，收益与回撤是否稳定？依据是参数高原还是孤立尖峰？
3. 多重检验：一共尝试了多少策略、参数或资产组合？是否报告 Deflated Sharpe、PBO 或类似校正？如果没有，指出乐观偏差的方向。
4. 交易与现实约束：佣金、滑点、冲击、税费、借券费、涨跌停/停牌与容量限制是否计入？换手率与容量上限是多少？
5. 样本外与情景：滚动或走步验证结果如何？在利率上行、波动放大或流动性枯竭等至少两个历史/假设情景下表现如何？
6. 结论与反例：列出至少三条会推翻“策略有效”的具体证据或阈值；区分事实、推算与假设；不要输出收益承诺、目标价或买卖建议。
输出一张“检查项—证据/数字—通过/不通过/待补—改进动作”表，并给出一段不超过 150 字的审慎结论。
```

## English template

```text
You are a skeptical quantitative reviewer. Stress-test this backtest (strategy thesis: {{description}}; data and periods: {{source/dates}}; headline results: {{CAGR/Sharpe/drawdown/turnover}}):
1. Design and data: specify in-sample, out-of-sample and rolling windows; look-ahead, survivorship or revision bias? List dates and universe size for each stage.
2. Parameter sensitivity: do core parameters (window, threshold, holdings, rebalance frequency) produce a stable plateau or an isolated spike? Give evidence.
3. Multiple testing: how many strategies, parameter sets or portfolios were tried? Is Deflated Sharpe, PBO or an equivalent correction reported? If not, state the direction of optimistic bias.
4. Trading and constraints: commissions, slippage, impact, taxes, borrow fees, trading limits/suspensions and capacity? Report turnover and capacity ceiling.
5. Out-of-sample and scenarios: what do walk-forward results show? How does it behave in at least two stress scenarios (e.g. rising rates, volatility spike, liquidity drought)?
6. Verdict and falsifiers: list at least three concrete pieces of evidence or thresholds that would overturn the "it works" claim; separate facts, estimates and assumptions; no return promises, target prices or trade recommendations.
Return a table with columns check, evidence/number, pass/fail/open, next action, plus a cautious conclusion under 120 words.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- 所有回测数字需回到代码、数据与日志复算；本模板不构成投资建议。