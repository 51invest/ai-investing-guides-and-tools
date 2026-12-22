# 模板 25 · 风险暴露核对清单（Risk Exposure Checklist）

## 使用场景

用脱敏约束生成风险暴露检查清单，覆盖集中度、相关性、流动性、杠杆与期限。

## 中文模板

```text
请根据以下脱敏约束生成风险暴露检查清单（最大单一持仓比例：{{X%}}；资产类别：{{类别}}；流动性需求：{{期限}}；是否杠杆：{{是/否}}）：
1. 集中度：单一持仓、前五大合计、行业/地区重叠。
2. 相关性：哪些资产可能在压力情景下同向波动？
3. 流动性：现金缓冲、锁定期、赎回安排。
4. 杠杆：回撤放大、利息、保证金与强平。
5. 期限匹配与汇率暴露。
每项给出“需要补充的数据”和“可观测预警指标”；不要给出配置比例或买卖建议。
```

## English template

```text
Generate a risk-exposure checklist from these de-identified constraints (top holding: {{X%}}; asset classes: {{classes}}; liquidity need: {{horizon}}; leverage: {{yes/no}}):
1. Concentration: single holding, top-five total, sector/country overlap.
2. Correlation: which assets may move together under stress?
3. Liquidity: cash buffer, lockups, redemption terms.
4. Leverage: drawdown amplification, interest, margin calls, forced selling.
5. Horizon match and FX exposure.
For each item give "data to add" and "observable early-warning indicator"; no allocation percentages or trading advice.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- 所有数字与引文需回到原始文件核对；本模板不构成投资建议。
