---
slug: transaction-costs-turnover
category: verification
order: 73
updated: 2026-12-29
titleZh: 成本从哪里来,回测里的每一次调仓都要付出代价：显性佣金与交易所费用、买卖价差、大单冲击成本、融券费用与税费；换手越高，这些成本越像持续的负收益。小盘或流动性差的资产价差尤其大，研究时必须按成交额与参与率估计。,怎么建模,至少设定三档成本：乐观（低佣金、小价差）、基准、悲观（成本翻倍或加入冲击成本）。回测中按每笔交易额扣减，并测试延迟一天成交；如果策略在基准成本下勉强盈利、在悲观成本下亏损，就不应称为稳健。,换手与容量,高换手策略还面临容量约束：资金规模越大，越难在不推动价格的情况下成交。报告年化换手率、平均持仓期与最大单日成交占比；把换手限制纳入规则比事后解释更可靠。,与本库配合,在 LAB-28 中按 10/25 个基点做成本网格，记录换手与延迟；回测仅用于教学，不提供交易建议。
titleEn: Where costs come from,Every rebalance costs money: explicit commissions and exchange fees, bid–ask spreads, market impact for large orders, borrow fees and taxes. Higher turnover turns these into a steady negative return. Small-cap or illiquid assets have wider spreads; estimate costs from turnover and participation rate.,How to model them,Set at least three cost levels: optimistic (low fees, tight spreads), base and pessimistic (double costs or add impact). Deduct per trade in the backtest and test one-day delayed execution. If a strategy barely makes money at base costs and loses at pessimistic costs, it is not robust.,Turnover and capacity,High-turnover strategies also face capacity limits: larger capital is harder to trade without moving prices. Report annualised turnover, average holding period and maximum daily participation; a turnover cap in the rules is more reliable than ex-post excuses.,How it pairs with this library,Use LAB-28 with a 10/25 bp cost grid and record turnover and delays; backtests are for teaching, not trading advice.
summaryZh: 系统说明佣金、买卖价差、冲击成本、借券费与税如何随换手累积，并给出成本敏感性测试与换手上限的做法。
summaryEn: How commissions, bid–ask spreads, market impact, borrow fees and taxes accumulate with turnover, with cost-sensitivity tests and turnover caps.
tools: T2,T3
---
## 中文

### 成本从哪里来

回测里的每一次调仓都要付出代价：显性佣金与交易所费用、买卖价差、大单冲击成本、融券费用与税费；换手越高，这些成本越像持续的负收益。小盘或流动性差的资产价差尤其大，研究时必须按成交额与参与率估计。

### 怎么建模

至少设定三档成本：乐观（低佣金、小价差）、基准、悲观（成本翻倍或加入冲击成本）。回测中按每笔交易额扣减，并测试延迟一天成交；如果策略在基准成本下勉强盈利、在悲观成本下亏损，就不应称为稳健。

### 换手与容量

高换手策略还面临容量约束：资金规模越大，越难在不推动价格的情况下成交。报告年化换手率、平均持仓期与最大单日成交占比；把换手限制纳入规则比事后解释更可靠。

### 与本库配合

在 LAB-28 中按 10/25 个基点做成本网格，记录换手与延迟；回测仅用于教学，不提供交易建议。

## English

### Where costs come from

Every rebalance costs money: explicit commissions and exchange fees, bid–ask spreads, market impact for large orders, borrow fees and taxes. Higher turnover turns these into a steady negative return. Small-cap or illiquid assets have wider spreads; estimate costs from turnover and participation rate.

### How to model them

Set at least three cost levels: optimistic (low fees, tight spreads), base and pessimistic (double costs or add impact). Deduct per trade in the backtest and test one-day delayed execution. If a strategy barely makes money at base costs and loses at pessimistic costs, it is not robust.

### Turnover and capacity

High-turnover strategies also face capacity limits: larger capital is harder to trade without moving prices. Report annualised turnover, average holding period and maximum daily participation; a turnover cap in the rules is more reliable than ex-post excuses.

### How it pairs with this library

Use LAB-28 with a 10/25 bp cost grid and record turnover and delays; backtests are for teaching, not trading advice.
