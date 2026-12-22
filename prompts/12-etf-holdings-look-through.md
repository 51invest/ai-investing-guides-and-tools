# 模板 12 · ETF 持仓穿透提问（ETF Holdings Look-Through）

## 使用场景

分析 ETF 的前十大、行业、地区、权重规则与重叠持仓，不只看基金名称。

## 中文模板

```text
请对 ETF {{代码/名称}} 做持仓穿透分析（我提供：{{前十大/行业/地区/费率/跟踪误差}}；没有的写“待补”）：
1. 前十大权重合计与最大单一持仓占比。
2. 行业与地区集中度；是否与 {{现有持仓类别}} 重叠。
3. 指数权重规则、再平衡频率、单只上限与换手。
4. 费率、流动性、折溢价、跟踪误差与证券借贷/衍生品使用。
5. 至少两条反例：指数集中导致的风险或标签与持仓不符。
不要推荐买卖；所有数据注明来源与日期。
```

## English template

```text
Run a holdings look-through for ETF {{ticker/name}} (I provide: {{top ten/sectors/countries/fees/tracking}}; write "to verify" if missing):
1. Top-ten total weight and largest single holding.
2. Sector and country concentration; overlap with {{existing exposure categories}}.
3. Index weighting rules, rebalance frequency, caps and turnover.
4. Fees, liquidity, premium/discount, tracking difference and securities lending/derivatives.
5. At least two counterexamples: concentration risk or label-holdings mismatch.
Do not recommend trades; cite source and date for every figure.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- 所有数字与引文需回到原始文件核对；本模板不构成投资建议。
