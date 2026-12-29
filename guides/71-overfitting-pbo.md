---
slug: overfitting-pbo
category: verification
order: 71
updated: 2026-12-29
titleZh: 问题从哪里来,当候选规则或参数组合很多时，样本内冠军很可能只是拟合了噪声。即使所有策略都没有真实优势，只要尝试足够多组，总会有一条曲线看起来漂亮。PBO 的思路是：把历史切成多段，比较每个候选在各段中的排名；如果样本内最优在样本外经常落到后半区，就说明选择过程本身在过拟合。,计算方法（直觉版）,构造候选集合（不同参数或规则）与时间分段；每一段用一部分数据选最优、在另一部分检验，统计“样本内最优在样本外排名位于后 50%”的组合比例；比例越接近 50% 越差，越接近 0 说明选择越稳定。实际计算可用组合对称交叉验证（CSCV）等实现，关键是候选集合与分段要事先固定。,怎么用,PBO 高时，应减少候选数量、降低参数自由度、延长样本或改用更简单的规则；不要通过删除表现差的候选来“降低 PBO”，那会制造新的选择偏差。PBO 只是一个诊断，不能证明策略未来有效。,与本库配合,配合 LAB-28 用 35 个月样本演示候选网格与分段；不要用 PBO 低作为交易理由，它只是稳健性证据之一。
titleEn: Where the problem comes from,With many candidate rules or parameter sets, the in-sample winner may simply fit noise. Even if no strategy has a real edge, trying enough variants produces a pretty curve. PBO compares each candidate’s rank across time slices: if the in-sample best often lands in the bottom half out-of-sample, the selection process itself is overfitting.,Intuition behind the calculation,Build the candidate set and time splits; in each split select the best on one part and evaluate on the other, then compute the share of combinations where the in-sample best ranks in the bottom 50% out-of-sample. Near 50% is bad; near 0% is more stable. Implementations include combinatorially symmetric cross-validation (CSCV); the key is fixing the candidate set and splits in advance.,How to use it,High PBO calls for fewer candidates, fewer degrees of freedom, longer samples or simpler rules. Do not delete poor candidates to “reduce PBO” — that creates fresh selection bias. PBO is a diagnostic, not proof a strategy will work.,How it pairs with this library,Use LAB-28’s 35-month sample to demonstrate a candidate grid and splits; low PBO is not a trading reason, only one piece of robustness evidence.
summaryZh: 介绍回测过拟合概率（PBO）的直觉与用途：在多个策略/参数组合中选出样本内最优时，它有多大可能在样本外落到后半区。
summaryEn: The intuition and use of the Probability of Backtest Overfitting (PBO): when picking the in-sample best among many candidates, how likely it is to land in the bottom half out-of-sample.
tools: T2,T3
---
## 中文

### 问题从哪里来

当候选规则或参数组合很多时，样本内冠军很可能只是拟合了噪声。即使所有策略都没有真实优势，只要尝试足够多组，总会有一条曲线看起来漂亮。PBO 的思路是：把历史切成多段，比较每个候选在各段中的排名；如果样本内最优在样本外经常落到后半区，就说明选择过程本身在过拟合。

### 计算方法（直觉版）

构造候选集合（不同参数或规则）与时间分段；每一段用一部分数据选最优、在另一部分检验，统计“样本内最优在样本外排名位于后 50%”的组合比例；比例越接近 50% 越差，越接近 0 说明选择越稳定。实际计算可用组合对称交叉验证（CSCV）等实现，关键是候选集合与分段要事先固定。

### 怎么用

PBO 高时，应减少候选数量、降低参数自由度、延长样本或改用更简单的规则；不要通过删除表现差的候选来“降低 PBO”，那会制造新的选择偏差。PBO 只是一个诊断，不能证明策略未来有效。

### 与本库配合

配合 LAB-28 用 35 个月样本演示候选网格与分段；不要用 PBO 低作为交易理由，它只是稳健性证据之一。

## English

### Where the problem comes from

With many candidate rules or parameter sets, the in-sample winner may simply fit noise. Even if no strategy has a real edge, trying enough variants produces a pretty curve. PBO compares each candidate’s rank across time slices: if the in-sample best often lands in the bottom half out-of-sample, the selection process itself is overfitting.

### Intuition behind the calculation

Build the candidate set and time splits; in each split select the best on one part and evaluate on the other, then compute the share of combinations where the in-sample best ranks in the bottom 50% out-of-sample. Near 50% is bad; near 0% is more stable. Implementations include combinatorially symmetric cross-validation (CSCV); the key is fixing the candidate set and splits in advance.

### How to use it

High PBO calls for fewer candidates, fewer degrees of freedom, longer samples or simpler rules. Do not delete poor candidates to “reduce PBO” — that creates fresh selection bias. PBO is a diagnostic, not proof a strategy will work.

### How it pairs with this library

Use LAB-28’s 35-month sample to demonstrate a candidate grid and splits; low PBO is not a trading reason, only one piece of robustness evidence.
