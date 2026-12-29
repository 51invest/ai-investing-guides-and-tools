# 模板 54 · DCF 假设与敏感性复核表（DCF Assumptions and Sensitivity Review）

## 使用场景

当 DCF（现金流折现）估值结果被用于文章、作业或研究笔记时，逐项复核收入增速、利润率、税率、再投资、WACC 与永续增长假设，并用敏感性表说明结果对假设的依赖，而不是把单点估值当作“内在价值”。

## English use case

Use when a DCF result appears in an article, assignment or research note: audit revenue growth, margin, tax, reinvestment, WACC and terminal-growth assumptions, and show how the value depends on inputs through sensitivity tables instead of treating one number as intrinsic value.

## 中文模板

```text
请对以下 DCF 估值做假设与敏感性复核（公司/资产：{{名称}}；基准年自由现金流：{{数值}}；预测期：{{5/10 年}}；当前结果：{{每股价值/企业价值}}）：
1. 口径检查：基准现金流是 FCFF 还是 FCFE？是否扣除/加回净现金与债务？单位与股数是否与财报一致？基准年是否为正常化年份（剔除一次性项目）？
2. 收入与利润假设：逐年收入增速、经营利润率、税率与资本开支/折旧/营运资本占收入比例是否写清？增长是否高于行业与 GDP 的长期约束？给出每个假设的依据或标注“假设”。
3. 折现率：无风险利率、权益风险溢价、Beta/资本结构、债务成本与 WACC 如何得到？WACC 是否高于永续增长？数值来源与日期是否一致？
4. 终值：永续增长是否不高于长期名义 GDP 增速？退出倍数法是否给出可比依据？终值占企业价值比例是否合理（过高说明依赖终值）？
5. 敏感性：至少给出 WACC ±1–2 个百分点 × 永续增长 ±0.5–1 个百分点的二维表；再对收入增速/利润率做一组情景（悲观/基准/乐观）；标出结果区间。
6. 反证与边界：列出至少三条会显著降低估值或推翻假设的证据；区分事实、推算与假设；不输出目标价、买卖建议或收益承诺。
输出一张“假设—取值—依据/来源—敏感性方向—风险等级—复核动作”表，并给出一段不超过 150 字的审慎结论。
```

## English template

```text
You are a valuation reviewer. Audit the assumptions and sensitivity of this DCF (company/asset: {{name}}; base-year free cash flow: {{value}}; forecast horizon: {{5/10 years}}; current result: {{per-share/enterprise value}}):
1. Definitions: is base cash flow FCFF or FCFE? Are net cash and debt reconciled? Do units and share count match the financial statements? Is the base year normalised for one-off items?
2. Operating assumptions: list year-by-year revenue growth, operating margin, tax rate and capex/depreciation/working-capital ratios; is growth consistent with industry and long-run GDP constraints? Give the basis for each assumption or label it "assumption".
3. Discount rate: how are risk-free rate, equity risk premium, beta/capital structure, cost of debt and WACC derived? Is WACC above terminal growth? Are sources and dates consistent?
4. Terminal value: is perpetual growth no higher than long-run nominal GDP growth? If using an exit multiple, give comparables; is terminal value a reasonable share of enterprise value?
5. Sensitivity: provide a two-way table of WACC ±1–2 pp × terminal growth ±0.5–1 pp; add bear/base/bull scenarios for revenue growth and margin; state the value range.
6. Counterevidence and limits: list at least three pieces of evidence that would materially lower the value or invalidate assumptions; separate facts, estimates and assumptions; no target price, trade recommendation or return promise.
Return a table with columns assumption, value, basis/source, sensitivity direction, risk level and review action, plus a cautious conclusion under 120 words.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料；不要填写账户、持仓或身份信息。
- DCF 是教学测算，不是目标价或投资建议；所有数字需回到财报与明确公式复算。