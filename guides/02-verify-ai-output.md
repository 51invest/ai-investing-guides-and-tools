---
slug: verify-ai-output
category: verification
order: 2
updated: 2026-12-22
titleZh: 如何核验 AI 给出的数字、来源与结论
titleEn: How to Verify AI Numbers, Sources and Conclusions
summaryZh: 一份可重复执行的核验流程：拆主张、补来源、统一单位与期间、找反例，并识别 AI 常见的六种结构性风险。
summaryEn: A repeatable verification workflow: split claims, fix sources, align units and periods, find counterexamples, and spot six common structural risks in AI output.
tools: T3,T2
---
## 中文

### 先区分“结构问题”和“真假问题”

AI 输出最容易骗过人不是因为结论大胆，而是因为结构完整、语气确定。核验的第一步不是逐句判断真假，而是检查结构：这句话是事实、推算、假设还是观点？数字有没有来源、单位/币种、报告期和公式？因果句有没有机制与反例？

结构检查可以机械化，因此适合用本地工具先跑一遍；真假判断则必须回到原始来源。不要指望任何工具（包括本页提到的 T3）自动告诉你“这是真的”。

### 六种常见结构性风险

1. **数字缺来源**：“据测算”“业内普遍认为”“数据显示”不是来源。要求给出文件名称、页码/表格、发布机构与发布日期。
2. **数字缺单位或币种**：把 25% 的增速与 25 亿元的收入混在一起，或者把美元与人民币直接比较。
3. **数字缺期间**：同比、环比、年化、财年与自然年混用；没有报告期就无法复算。
4. **绝对化措辞**：“必然”“稳赚”“保证”“不可能”“always”“guaranteed”通常意味着把概率判断伪装成确定事实。
5. **强因果表述**：“因为 A 所以 B”“A 导致 B”需要机制、时序、排除替代解释；相关性本身不能证明因果。
6. **没有反例**：只列支持结论的证据，不写什么数据会推翻它，说明这只是论证的一半。

### 操作流程：把段落贴进 T3

1. 把需要核验的 AI 输出段落贴进 T3（不要包含账户、持仓数量或隐私信息）。
2. 查看摘要计数：缺来源、缺单位、缺期间、绝对化措辞、强因果各有多少条。
3. 逐行补全表格：来源列写明原始文件；单位/币种与报告期如实填写；反例列写出一个可观测的证伪条件。
4. 对“结构风险”行，优先回到原始文件核对；无法找到来源的数字删除或明确标为“假设”。
5. 下载 Markdown 或 CSV，作为研究底稿附件；不要把核验表本身当作事实认证。

### 来源核验的优先顺序

- 第一优先：原始披露文件与官方页面（年报、招股书、监管公告、统计机构、央行、交易所）。
- 第二优先：明确说明口径与更新时间的官方数据库（如 FRED、World Bank、BIS、ECB）。
- 第三优先：有署名和方法的行业研究或新闻报道，仍需回溯其引用的原始材料。
- 不采用的“来源”：AI 自己生成的链接、没有日期的截图、只写“公开资料”的二手总结。

### 计算核验

凡是同比、环比、毛利率、复合增速、估值倍数，都要求写出公式与输入。把输入放进表格或脚本复算，抽样手算核对。若 AI 的输出包含“预测”“目标价”或“胜率”，不要尝试验证其准确性，直接标记为超出边界并删除。

### 一个最小核验例子

原句：“2025 年公司收入增长 25%，主要因为新产品放量，未来必然继续提升利润率。”

核验后至少拆成三条：① 2025 年收入增长 25%——来源与报告期待补；② 增长主要来自新产品——需要分产品收入与毛利数据，属于因果解释；③ “必然继续提升利润率”——绝对化预测，删除或改为“若新产品收入占比上升且毛利率高于现有业务，可能对综合毛利率产生正向影响，需核对产能与费用”。

## English

### Separate structural problems from truth

AI output misleads less through bold conclusions than through complete-looking structure and confident tone. The first verification step is not judging each sentence true or false; it is checking structure: is this a fact, calculation, assumption or opinion? Does a number have a source, unit/currency, period and formula? Does a causal sentence offer a mechanism and a counterexample?

Structural checks can be partly automated, so run them locally first. Truth still requires opening primary sources. No tool — including T3 — can tell you something is true automatically.

### Six common structural risks

1. **Number without a source**: "estimates suggest", "the market believes" or "data shows" are not sources. Ask for document name, page/table, publisher and date.
2. **Missing unit or currency**: mixing 25% growth with CNY 2.5bn revenue, or comparing USD and CNY without conversion.
3. **Missing period**: YoY, QoQ, annualised, fiscal year and calendar year mixed together; without a period you cannot recompute.
4. **Absolute wording**: "guaranteed", "always", "never", "must" usually dress a probability judgment as certainty.
5. **Strong causal claims**: "because A, therefore B" needs a mechanism, timing and ruling out alternatives; correlation alone is not causation.
6. **No counterexample**: listing only supporting evidence is half an argument. State what data would overturn the claim.

### Workflow: paste the passage into T3

1. Paste the AI passage to verify into T3 (do not include accounts, position sizes or private data).
2. Read the summary counts: missing sources, units, periods, absolute wording and causal claims.
3. Fill the table row by row: primary document in the source column; unit/currency and period as reported; one observable falsifier in the counterexample column.
4. For "structural risk" rows, open the primary document first; delete numbers you cannot source or label them explicitly as assumptions.
5. Download Markdown or CSV as a research appendix. Do not treat the verification table itself as certification of truth.

### Source priority

- First: primary filings and official pages (annual reports, prospectuses, regulatory notices, statistics offices, central banks, exchanges).
- Second: official databases with definitions and update dates (FRED, World Bank, BIS, ECB).
- Third: signed research or journalism with methodology — still trace back to the primary material.
- Not a source: AI-invented links, undated screenshots, or second-hand summaries citing "public information".

### Recompute calculations

Require formulas and inputs for every YoY, QoQ, margin, CAGR or multiple. Put inputs into a spreadsheet or script, recompute, and hand-check a sample. If the AI output contains forecasts, price targets or "win rates", do not try to validate their accuracy — mark them out of scope and remove them.

### A minimal example

Original: "In 2025 revenue grew 25% mainly because of the new product, so margins will certainly keep expanding."

Split into at least three claims: (1) 2025 revenue grew 25% — source and period missing; (2) growth came mainly from the new product — requires segment revenue and margin data; causal interpretation; (3) "margins will certainly keep expanding" — absolute forecast; delete or rewrite as "if the new product's revenue mix rises and its gross margin exceeds the existing business, it could lift blended margin; check capacity and costs".