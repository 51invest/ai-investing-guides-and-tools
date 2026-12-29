# 模板 51 · 数据源合规检查表（Data Source Compliance Checklist）

## 使用场景

在把某个宏观、市场或公司数据源用于公开图表、文章或工具之前，逐项核对来源层级、获取方式、许可边界与再分发限制，避免“能搜到就当成能用”。

## English use case

Use before publishing a macro, market or company data source in charts, articles or tools to check provenance, access method, licence terms and redistribution limits.

## 中文模板

```text
请对以下数据源做发布前合规核对（数据源：{{名称/链接}}；拟展示内容：{{指标/图表/文章}}；来源地区：{{国家/地区}}）：
1. 来源层级：原始发布机构是谁？聚合平台（如 FRED、交易所门户）是谁？两者链接分别是什么？
2. 获取方式：官方 API、公开网页、付费终端还是二手转载？抓取频率与服务条款/robots 是否允许？
3. 许可与署名：许可名称、是否要求署名与链接、是否限制商业使用、再分发或缓存？写出页面必须展示的署名文本。
4. 发布边界：计划展示原始序列、派生指标还是仅摘要？是否提供 CSV 下载？对 web display / raw download / redistribution 逐项标注“允许 / 需许可 / 禁止 / 待确认”。
5. 数据质量：单位、频率、季调、修订与 vintage、缺失值处理、最后更新时间和下次复核日期。
6. 风险与替代：若许可变化或接口失效，替代来源是什么？哪些字段必须在页面显著位置披露？
输出一张“字段—结论—证据链接—风险等级—待办”表；无法确认的条目标注“待确认”，不要猜许可，不构成法律意见。
```

## English template

```text
You are a data-licensing and provenance reviewer. Check this data source before publication (source: {{name/link}}; intended use: {{indicator/chart/article}}; jurisdiction: {{country/region}}):
1. Provenance: who is the original publisher? Which aggregator (e.g. FRED, an exchange portal) is used? Give both links.
2. Access: official API, public web page, paid terminal or secondary copy? Are crawl rate, terms and robots rules compatible?
3. Licence and attribution: licence name; attribution and link requirements; restrictions on commercial use, redistribution or caching. Write the exact attribution text that must appear on the page.
4. Publication boundary: raw series, derived metric or summary only? Will a CSV download be offered? For web display / raw download / redistribution, mark each as allowed / requires permission / prohibited / unconfirmed.
5. Data quality: unit, frequency, seasonal adjustment, revisions and vintages, missing-value handling, last update and next review date.
6. Risk and fallback: what is the fallback source if terms change or the endpoint breaks? Which disclosures must be prominent on the page?
Return a table with columns field, conclusion, evidence link, risk level and action. Mark unknown items as "unconfirmed"; do not guess licences; this is not legal advice.
```

## 核验提示

- 替换 {{变量}} 为你的实际材料，不要填写账户、持仓或身份信息。
- “许可名称”必须回到权利人页面核对；本模板只生成核查表，不构成法律意见或投资建议。