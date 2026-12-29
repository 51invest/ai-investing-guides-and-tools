---
slug: walk-forward-backtest
category: verification
order: 70
updated: 2026-12-29
titleZh: 为什么不是单次样本内外切分,一次性把 2015—2019 当样本内、2020—2024 当样本外，只能得到一次检验；如果策略在 2022 年失效，切分点会误导。滚动前推按时间顺序反复“用过去 N 年估计、下一年检验、向前滚动”，得到多条样本外记录，更接近真实投资中只能使用当时信息的约束。,怎么做,先固定规则族与再估计频率（如每 12 个月重估），每次都只用截至当时的观察值选择参数，记录每折的参数、样本外收益、换手与回撤。把所有折的样本外结果首尾相接，形成一条没有前视偏差的净值曲线；同时记录参数在相邻折之间是否大幅跳动。,读法与常见陷阱,如果样本外整体远差于样本内，说明过拟合或结构变化；如果参数频繁跳变，说明规则不稳定；如果只有少数几折贡献全部收益，需要检查是否依赖某个单一事件。滚动前推不能消除多重检验问题：试过很多规则族后仍要报告尝试次数。,与本库配合,用模板 52 回测稳健性复核表记录每折结果，用课程 LAB-28 的玉米/WTI 月度样本做最小练习；任何结论都只作为待验证假设，不构成投资建议。
titleEn: Why not one in-sample/out-of-sample split,A single 2015–2019 in-sample and 2020–2024 out-of-sample split gives one test; if the strategy broke in 2022, the cut-off misleads. Walk-forward repeatedly estimates on the past N years, tests on the next period and rolls forward, producing many out-of-sample records and respecting the real constraint that only information available at the time could be used.,How to do it,Fix the rule family and re-estimation frequency (e.g. every 12 months); each time choose parameters using only data up to that point, and record parameters, out-of-sample returns, turnover and drawdown per fold. Chain all out-of-sample folds into a net-value curve free of look-ahead bias, and note whether parameters jump sharply between folds.,Reading and pitfalls,If out-of-sample performance is far below in-sample, suspect overfitting or regime change; frequent parameter jumps suggest instability; if a few folds produce all the return, check dependence on one event. Walk-forward does not solve multiple testing: after trying many rule families, still report how many were tried.,How it pairs with this library,Use template 52 to record each fold and course LAB-28’s corn/WTI monthly sample for a minimal exercise; treat any conclusion as a hypothesis to verify, not investment advice.
summaryZh: 解释滚动前推（walk-forward）如何用过去估计、未来检验来逼近真实决策，以及窗口长度、再估计频率与参数漂移的读法。
summaryEn: How walk-forward evaluation estimates on the past and tests on the future, and how to read window length, re-estimation frequency and parameter drift.
tools: T2,T3
---
## 中文

### 为什么不是单次样本内外切分

一次性把 2015—2019 当样本内、2020—2024 当样本外，只能得到一次检验；如果策略在 2022 年失效，切分点会误导。滚动前推按时间顺序反复“用过去 N 年估计、下一年检验、向前滚动”，得到多条样本外记录，更接近真实投资中只能使用当时信息的约束。

### 怎么做

先固定规则族与再估计频率（如每 12 个月重估），每次都只用截至当时的观察值选择参数，记录每折的参数、样本外收益、换手与回撤。把所有折的样本外结果首尾相接，形成一条没有前视偏差的净值曲线；同时记录参数在相邻折之间是否大幅跳动。

### 读法与常见陷阱

如果样本外整体远差于样本内，说明过拟合或结构变化；如果参数频繁跳变，说明规则不稳定；如果只有少数几折贡献全部收益，需要检查是否依赖某个单一事件。滚动前推不能消除多重检验问题：试过很多规则族后仍要报告尝试次数。

### 与本库配合

用模板 52 回测稳健性复核表记录每折结果，用课程 LAB-28 的玉米/WTI 月度样本做最小练习；任何结论都只作为待验证假设，不构成投资建议。

## English

### Why not one in-sample/out-of-sample split

A single 2015–2019 in-sample and 2020–2024 out-of-sample split gives one test; if the strategy broke in 2022, the cut-off misleads. Walk-forward repeatedly estimates on the past N years, tests on the next period and rolls forward, producing many out-of-sample records and respecting the real constraint that only information available at the time could be used.

### How to do it

Fix the rule family and re-estimation frequency (e.g. every 12 months); each time choose parameters using only data up to that point, and record parameters, out-of-sample returns, turnover and drawdown per fold. Chain all out-of-sample folds into a net-value curve free of look-ahead bias, and note whether parameters jump sharply between folds.

### Reading and pitfalls

If out-of-sample performance is far below in-sample, suspect overfitting or regime change; frequent parameter jumps suggest instability; if a few folds produce all the return, check dependence on one event. Walk-forward does not solve multiple testing: after trying many rule families, still report how many were tried.

### How it pairs with this library

Use template 52 to record each fold and course LAB-28’s corn/WTI monthly sample for a minimal exercise; treat any conclusion as a hypothesis to verify, not investment advice.
