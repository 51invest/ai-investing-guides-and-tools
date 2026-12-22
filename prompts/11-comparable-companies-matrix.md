# 模板 11 · 可比公司矩阵（Comparable Companies Matrix）

## 使用场景

按统一口径整理可比公司，避免把不同会计、币种和业务结构的公司直接排名。

## 中文模板

```text
请为 {{公司/行业}} 建立可比公司矩阵。候选公司：{{列表}}。
列：公司｜业务描述｜报告币种｜市值日期｜PE(TTM)｜EV/EBITDA｜收入增速｜毛利率｜净债务/EBITDA｜来源与口径｜核验状态。
要求：
1. 先说明每家业务可比性，不要为了凑数纳入不可比公司。
2. 所有倍数注明 TTM/静态/预测、是否调整、是否稀释。
3. 标出至少三处口径差异（财年、租赁、少数股东、非经常项目）。
4. 不做“最便宜”排名，不给投资建议；无法找到的数字写“待补”。
```

## English template

```text
Build a comparable-companies matrix for {{company/industry}}. Candidates: {{list}}.
Columns: Company | Business | Reporting currency | Market-cap date | P/E (TTM) | EV/EBITDA | Revenue growth | Gross margin | Net debt/EBITDA | Source/basis | Status.
Rules:
1. Explain business comparability first; do not pad the list with non-comparable firms.
2. Label every multiple as TTM/static/forward, adjusted or not, diluted or not.
3. Flag at least three basis differences (fiscal year, leases, minorities, non-recurring items).
4. No "cheapest" ranking and no investment advice; write "to verify" for missing figures.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- 所有数字与引文需回到原始文件核对；本模板不构成投资建议。
