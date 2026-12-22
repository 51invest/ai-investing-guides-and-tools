# 模板 22 · 组合归因提问（Portfolio Attribution Questions）

## 使用场景

在不知道具体持仓的情况下，生成收益/风险归因的复盘问题与数据清单。

## 中文模板

```text
请只生成组合归因的提问清单，不要求我提供持仓名称或账户（已知约束：{{期限/资产类别/流动性}}）：
1. 收益来自资产配置、证券选择、行业/地区暴露还是择时？分别需要什么数据？
2. 风险来自集中度、相关性、久期、汇率还是杠杆？
3. 基准选得是否合理？税与交易成本如何影响？
4. 列出至少五条“可能只是运气/风格”的反例。
5. 输出需要向数据提供方/自己的 10 个问题与核验清单。
不给买卖建议，不预测收益。
```

## English template

```text
Generate a portfolio attribution question list only; do not ask for holding names or accounts (known constraints: {{horizon/asset classes/liquidity}}):
1. Did returns come from allocation, selection, sector/country exposure or timing? What data is needed for each?
2. Did risk come from concentration, correlation, duration, FX or leverage?
3. Is the benchmark appropriate? How do taxes and trading costs affect results?
4. List at least five counterexamples where results may just be luck/style.
5. Output ten questions for your data provider/yourself plus a verification checklist.
No trading advice or return forecasts.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- 所有数字与引文需回到原始文件核对；本模板不构成投资建议。
