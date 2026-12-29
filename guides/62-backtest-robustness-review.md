---
slug: backtest-robustness-review
category: verification
order: 62
updated: 2026-12-29
titleZh: 回测稳健性复核：别让一次漂亮曲线替你做决定
titleEn: Backtest Robustness Review: Do Not Let One Pretty Curve Decide for You
summaryZh: 用样本外检验、滚动前推、多重检验意识、交易成本与制度变化检查一条回测曲线到底有多可信。
summaryEn: Check how credible a backtest really is using out-of-sample tests, walk-forward evaluation, multiple-testing awareness, trading costs and regime changes.
tools: T2,T3,T5
---
## 中文

### 为什么重要

回测是把规则放进历史数据里重放，而不是未来收益的证明。只要尝试足够多的参数、资产或起止日期，总能找到一条“看起来很好”的曲线；如果没有事先固定规则、成本和样本外检验，这条曲线很可能只是过拟合或数据挖掘的产物。把回测当作假设检验，而不是宣传材料，才能避免把随机噪声当成稳定优势。

### 常见失败模式

常见问题包括：只在全样本上报告夏普比率与年化收益，不报告最大回撤与换手；忽略佣金、买卖价差、冲击成本、税与借券费；参数是在看过结果后反复微调的；用未来数据（前视偏差）或在幸存者样本上做检验；在多个策略中挑出最好的一个，却不调整多重检验带来的偶然性。

### 操作步骤

第一步，先写下规则再跑数据：交易信号、调仓频率、持仓上限、成本假设、基准与样本起止，全部冻结。第二步，划分样本内与样本外，或做滚动前推（walk-forward）：用前一段估计参数、后一段检验，记录每一折的表现与参数漂移。第三步，加入现实摩擦：按成交额设置佣金与价差，换手越高成本越重；测试成本翻倍或延迟一天成交后是否仍成立。第四步，做参数与样本稳健性网格：起止日期前后平移、参数小幅扰动，观察结果是否断崖式变化。第五步，做多重检验记录：报告一共尝试了多少个变体，最好结果与中位数、分布的关系，必要时使用留出样本或 Deflated Sharpe 一类校正思路，而不是只报告冠军。

### 示例

假设某均线策略在 2015—2024 年回测年化 15%、夏普 1.3。把样本切成 2015—2019 与 2020—2024 后，若后半段夏普降到 0.3，或把交易成本从 5 个基点提到 15 个基点后收益消失，就说明结果对样本与成本高度敏感。此时应把它记为“待验证假设”，而不是“可跟单策略”。

### 与工具和模板配合

用 T2 对策略假设做反方质询，要求写出证伪条件；T3 核对每个指标的定义、样本与来源；模板 52 回测稳健性复核表可作为逐项检查清单。课程中的模拟脚本与数据实验仅用于教学，不代表真实交易结果。

### 最小检查清单

- 规则是否在跑数据前冻结？是否报告样本外结果？
- 成本、换手、延迟成交后是否仍成立？
- 参数与起止日期小幅变化是否导致结论翻转？
- 是否记录尝试过的变体数量与选择过程？
- 是否区分相关、统计显著与经济上可解释？

## English

### Why it matters

A backtest replays rules on historical data; it is not proof of future returns. Try enough parameters, assets or start dates and a “good-looking” curve will always appear. Without pre-registered rules, costs and out-of-sample checks, that curve is likely overfitting or data mining. Treating a backtest as a hypothesis test rather than marketing material keeps random noise from being mistaken for a durable edge.

### Common failure modes

Typical problems: reporting only Sharpe ratio and annualised return on the full sample, without drawdown or turnover; ignoring commissions, bid–ask spreads, market impact, taxes and borrow fees; tweaking parameters after seeing results; look-ahead bias or survivorship-biased samples; picking the best of many strategies without adjusting for multiple testing.

### Steps

First, write the rules before running data: signal, rebalancing frequency, position limits, cost assumptions, benchmark and sample dates — freeze them. Second, split in-sample and out-of-sample, or run walk-forward evaluation: estimate parameters on one window, test on the next, and record each fold's performance and parameter drift. Third, add realistic frictions: commissions and spreads scaled to turnover; test whether the result survives doubled costs or one-day execution delay. Fourth, run a parameter and sample robustness grid: shift start and end dates, perturb parameters slightly, and check whether performance falls off a cliff. Fifth, document multiple testing: report how many variants were tried and how the best result compares with the median and distribution; use holdout samples or correction ideas such as the Deflated Sharpe Ratio instead of reporting only the winner.

### Example

Suppose a moving-average strategy backtests at 15% annualised and a 1.3 Sharpe over 2015–2024. If split into 2015–2019 and 2020–2024 the second half Sharpe falls to 0.3, or if raising costs from 5 to 15 basis points wipes out the return, the result is highly sensitive to sample and costs. Label it a hypothesis to verify, not a strategy to copy.

### How it pairs with tools and templates

Use T2 to red-team the strategy assumptions and demand falsification conditions; T3 to check every metric's definition, sample and source; template 52 (backtest robustness review) as a tick-box checklist. Simulation scripts and data labs in the courses are for teaching only and do not represent live trading results.

### Minimum checklist

- Were rules frozen before running data? Are out-of-sample results reported?
- Does it survive costs, turnover and delayed execution?
- Do small changes in parameters or sample dates flip the conclusion?
- Is the number of variants tried and the selection process documented?
- Are correlation, statistical significance and economic explanation kept separate?