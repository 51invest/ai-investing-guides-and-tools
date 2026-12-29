---
slug: deflated-sharpe
category: verification
order: 72
updated: 2026-12-29
titleZh: 夏普的诱惑,夏普比率把平均收益除以波动，看起来标准化、易比较；但如果你试了 100 个策略再报告最好的那个，它的夏普期望会被选择效应显著抬高。样本越短、尝试越多、收益分布越偏，抬高越明显。,校正思路,Deflated Sharpe Ratio（Bailey 与 López de Prado）在比较时引入三个因素：尝试的独立策略数量、收益分布的偏度与峰度（非正态会改变极大值的分布）、样本长度。它给出的不是“策略一定有效”，而是“在尝试了这么多次后，观察到这个夏普仍然有多大概率只是运气”。,操作建议,提前记录所有尝试过的候选数量（包括删除的）；报告最好结果的夏普、收益分布偏度/峰度与样本长度；若无法统计尝试次数，就保守假设一个范围做敏感性分析。不要只报告冠军，至少给出候选分布的中位数与四分位。,与本库配合,配合模板 52 与 LAB-28，把尝试次数与候选分布写进复核表；Deflated Sharpe 不是买入信号。
titleEn: The allure of Sharpe,Sharpe ratio divides average return by volatility, making strategies look standardised and comparable. But if you try 100 strategies and report the best, selection noticeably inflates its expected Sharpe. Shorter samples, more trials and skewed returns make the inflation worse.,The adjustment idea,The Deflated Sharpe Ratio (Bailey and López de Prado) accounts for the number of independent trials, return skewness and kurtosis (non-normality changes the distribution of the maximum), and sample length. It does not say the strategy works; it asks how likely this Sharpe is merely luck after so many tries.,Practical suggestions,Record all candidates tried in advance, including discarded ones; report the best Sharpe, skewness/kurtosis and sample length; if trial count is unknown, run sensitivity bounds. Do not report only the winner — show the median and quartiles of the candidate distribution.,How it pairs with this library,With template 52 and LAB-28, write trial counts and candidate distributions into the review sheet; a Deflated Sharpe is not a buy signal.
summaryZh: 解释多重检验为什么抬高“最佳回测”的夏普，以及 Deflated Sharpe Ratio 如何用尝试次数、偏度、峰度与样本长度校正。
summaryEn: Why multiple testing inflates the best backtest Sharpe, and how the Deflated Sharpe Ratio adjusts for number of trials, skewness, kurtosis and sample length.
tools: T2,T3
---
## 中文

### 夏普的诱惑

夏普比率把平均收益除以波动，看起来标准化、易比较；但如果你试了 100 个策略再报告最好的那个，它的夏普期望会被选择效应显著抬高。样本越短、尝试越多、收益分布越偏，抬高越明显。

### 校正思路

Deflated Sharpe Ratio（Bailey 与 López de Prado）在比较时引入三个因素：尝试的独立策略数量、收益分布的偏度与峰度（非正态会改变极大值的分布）、样本长度。它给出的不是“策略一定有效”，而是“在尝试了这么多次后，观察到这个夏普仍然有多大概率只是运气”。

### 操作建议

提前记录所有尝试过的候选数量（包括删除的）；报告最好结果的夏普、收益分布偏度/峰度与样本长度；若无法统计尝试次数，就保守假设一个范围做敏感性分析。不要只报告冠军，至少给出候选分布的中位数与四分位。

### 与本库配合

配合模板 52 与 LAB-28，把尝试次数与候选分布写进复核表；Deflated Sharpe 不是买入信号。

## English

### The allure of Sharpe

Sharpe ratio divides average return by volatility, making strategies look standardised and comparable. But if you try 100 strategies and report the best, selection noticeably inflates its expected Sharpe. Shorter samples, more trials and skewed returns make the inflation worse.

### The adjustment idea

The Deflated Sharpe Ratio (Bailey and López de Prado) accounts for the number of independent trials, return skewness and kurtosis (non-normality changes the distribution of the maximum), and sample length. It does not say the strategy works; it asks how likely this Sharpe is merely luck after so many tries.

### Practical suggestions

Record all candidates tried in advance, including discarded ones; report the best Sharpe, skewness/kurtosis and sample length; if trial count is unknown, run sensitivity bounds. Do not report only the winner — show the median and quartiles of the candidate distribution.

### How it pairs with this library

With template 52 and LAB-28, write trial counts and candidate distributions into the review sheet; a Deflated Sharpe is not a buy signal.
