# 模板 16 · 回测偏差检查（Backtest Bias Checklist）

## 使用场景

在相信一个回测或策略之前，检查前视偏差、幸存者偏差、交易成本与样本外验证。

## 中文模板

```text
请审计以下回测描述（策略：{{描述}}；数据：{{来源/期间}}；结果：{{指标}}）：
1. 数据：是否使用当时可得的数据？有无前视、幸存者、复权或修订偏差？
2. 样本：起止期是否覆盖不同利率/波动环境？参数是否在样本内调优？
3. 交易：是否计入佣金、滑点、冲击成本、税与借券费？
4. 统计：样本量、置信区间、最大回撤与多重检验问题。
5. 样本外与滚动验证是否存在？给出至少三条会推翻结论的反例。
不要因为回测收益高就认可策略；不构成投资建议。
```

## English template

```text
Audit this backtest description (strategy: {{description}}; data: {{source/period}}; results: {{metrics}}):
1. Data: point-in-time? Look-ahead, survivorship, adjustment or revision bias?
2. Sample: covers different rate/volatility regimes? Were parameters tuned in-sample?
3. Trading: commissions, slippage, impact, taxes and borrow costs included?
4. Statistics: sample size, confidence intervals, drawdown and multiple-testing issues.
5. Out-of-sample or walk-forward validation? Give at least three counterexamples that would overturn the conclusion.
Do not endorse a strategy because backtest returns look high; not investment advice.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- 所有数字与引文需回到原始文件核对；本模板不构成投资建议。
