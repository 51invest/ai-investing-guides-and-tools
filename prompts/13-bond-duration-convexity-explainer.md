# 模板 13 · 债券久期与凸性说明（Bond Duration & Convexity Explainer）

## 使用场景

解释利率变化对债券价格的影响，区分久期、凸性、信用利差与收益率曲线。

## 中文模板

```text
请解释 {{债券/组合}} 的利率敏感性（我提供：{{久期、凸性、票息、到期日、收益率}}）。
1. 用公式说明修正久期与凸性对价格变化的近似影响，并举例 ±100bp。
2. 区分利率风险、信用利差风险、流动性风险与再投资风险。
3. 指出凸性在利率大幅变动时为何重要，给出一个反例说明仅看久期的误差。
4. 列出需要核对的数据与口径（收益率类型、应计利息、期权条款）。
5. 不预测利率，不提供买卖建议；缺失数据写“待补”。
```

## English template

```text
Explain the rate sensitivity of {{bond/portfolio}} (I provide: {{duration, convexity, coupon, maturity, yield}}).
1. Show formulas for modified duration and convexity approximations, with a ±100bp example.
2. Separate rate risk, credit-spread risk, liquidity risk and reinvestment risk.
3. Explain why convexity matters for large rate moves; give a counterexample where duration alone is misleading.
4. List data and definitions to verify (yield type, accrued interest, embedded options).
5. Do not forecast rates or give trading advice; write "to verify" for missing data.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- 所有数字与引文需回到原始文件核对；本模板不构成投资建议。
