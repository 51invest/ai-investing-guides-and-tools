---
slug: backtest-preregistration
category: verification
order: 75
updated: 2026-12-29
titleZh: 为什么先写再跑,看到结果后再调参数、改样本或加过滤条件，几乎可以让任何策略“变好”。预注册把研究假设与检验方案提前固定，让回测结果成为一次诚实的检验，而不是事后讲故事。,预注册应包含什么,包括：经济机制与可检验假设；入场/出场/仓位规则；参数网格与选择标准；样本内/外时间划分与滚动前推方案；成本与成交假设；主要指标（年化、波动、夏普、最大回撤、换手、胜率）与基准；多重检验记录；什么结果算证伪（例如样本外夏普 < 0.3 或成本翻倍后为负）。,执行与报告,跑完后不要删改预注册内容，只能追加“偏离记录”与解释；同时报告失败的结果与尝试过的候选数量。把预注册与实际结果一起归档，方便复核和复用。,与本库配合,复制本清单到研究笔记，配合模板 52 与课程 LAB-28；回测只作为研究流程，不构成投资建议或收益承诺。
titleEn: Why write before running,Adjusting parameters, changing the sample or adding filters after seeing results can make almost any strategy look better. Pre-registration fixes the hypothesis and test plan in advance so the backtest is an honest test rather than a post-hoc story.,What to include,Economic mechanism and testable hypothesis; entry/exit/position rules; parameter grid and selection criterion; in-sample/out-of-sample dates and walk-forward plan; cost and execution assumptions; primary metrics (annualised return, volatility, Sharpe, max drawdown, turnover, hit rate) and benchmark; multiple-testing log; and what counts as falsification (e.g. out-of-sample Sharpe < 0.3 or negative after doubled costs).,Execution and reporting,Do not edit the pre-registration after running — append a deviations log and explanation. Report failed results and the number of candidates tried. Archive the pre-registration with actual results for review and reuse.,How it pairs with this library,Copy this checklist into your notes with template 52 and course LAB-28; backtests are a research process, not investment advice or a return promise.
summaryZh: 给出一条可执行的回测预注册清单：假设、规则、参数范围、样本划分、成本、评估指标与证伪条件全部先写下来。
summaryEn: An actionable pre-registration checklist: write down hypothesis, rules, parameter ranges, sample splits, costs, metrics and falsification conditions before running data.
tools: T2,T3
---
## 中文

### 为什么先写再跑

看到结果后再调参数、改样本或加过滤条件，几乎可以让任何策略“变好”。预注册把研究假设与检验方案提前固定，让回测结果成为一次诚实的检验，而不是事后讲故事。

### 预注册应包含什么

包括：经济机制与可检验假设；入场/出场/仓位规则；参数网格与选择标准；样本内/外时间划分与滚动前推方案；成本与成交假设；主要指标（年化、波动、夏普、最大回撤、换手、胜率）与基准；多重检验记录；什么结果算证伪（例如样本外夏普 < 0.3 或成本翻倍后为负）。

### 执行与报告

跑完后不要删改预注册内容，只能追加“偏离记录”与解释；同时报告失败的结果与尝试过的候选数量。把预注册与实际结果一起归档，方便复核和复用。

### 与本库配合

复制本清单到研究笔记，配合模板 52 与课程 LAB-28；回测只作为研究流程，不构成投资建议或收益承诺。

## English

### Why write before running

Adjusting parameters, changing the sample or adding filters after seeing results can make almost any strategy look better. Pre-registration fixes the hypothesis and test plan in advance so the backtest is an honest test rather than a post-hoc story.

### What to include

Economic mechanism and testable hypothesis; entry/exit/position rules; parameter grid and selection criterion; in-sample/out-of-sample dates and walk-forward plan; cost and execution assumptions; primary metrics (annualised return, volatility, Sharpe, max drawdown, turnover, hit rate) and benchmark; multiple-testing log; and what counts as falsification (e.g. out-of-sample Sharpe < 0.3 or negative after doubled costs).

### Execution and reporting

Do not edit the pre-registration after running — append a deviations log and explanation. Report failed results and the number of candidates tried. Archive the pre-registration with actual results for review and reuse.

### How it pairs with this library

Copy this checklist into your notes with template 52 and course LAB-28; backtests are a research process, not investment advice or a return promise.
