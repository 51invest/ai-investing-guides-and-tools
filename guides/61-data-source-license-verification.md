---
slug: data-source-license-verification
category: verification
order: 61
updated: 2026-12-29
titleZh: 数据源与许可核对：先确认能不能用，再谈画什么图
titleEn: Data-Source and Licence Verification: Confirm Permitted Use Before You Chart
summaryZh: 给每个数据源建立来源、口径、许可与再分发边界的核对流程，区分“可以看”与“可以下载、再分发、商用”。 
summaryEn: A repeatable workflow to record each source's provenance, definition, licence and redistribution limits — separating “can view” from “can download, redistribute or use commercially”.
tools: T3,T5
---
## 中文

### 为什么重要

一个数字能不能进入图表、文章或工具，不取决于它在网页上是否公开可见，而取决于发布机构的条款是否允许展示、下载、再分发与商用。很多宏观网站可以免费浏览，但批量抓取或原样再分发原始数据需要另行许可；国际组织的开放数据通常要求署名，并注明是否修改。把许可核对放在画图之前，可以避免“图做完了才发现不能用”的返工。

### 常见失败模式

第一种是把“免费查看”当成“可自由再分发”；第二种是只写网站名，不写具体数据集、指标代码和版本；第三种是把聚合平台（如行情门户、FRED 页面）当成原始发布方，忽略上游机构的署名要求；第四种是照抄旧项目的许可字段，不核对条款是否已更新。

### 操作步骤

第一步，确定原始发布方与聚合渠道：例如 FRED 页面上要同时记录 FRED 序列代码和原始机构（BLS、美联储、财政部等）。第二步，找到许可或使用条款原文链接，记录署名要求、是否允许商业使用、是否允许再分发原始值、是否要求注明修改。第三步，写清口径：指标代码、单位、频率、季节调整、观察期、缺失值处理与是否派生。第四步，按“网页展示 / 原始下载 / 再分发 / 商业使用”四列逐项判断，任何一项不确定就标成待核而不是默认可。第五步，把来源、许可、快照日期与抓取时间写进注册表和页面来源区，让读者能追溯到原始页面。

### 示例

以美国财政部 Daily Treasury Par Yield Curve 为例：原始发布方是美国财政部，属美国政府作品，按 17 U.S.C. §105 记录为公共领域；快照保存原始 CSV 的字节数与 SHA-256，页面注明来源但不暗示财政部背书。再看 World Bank WDI：CC BY 4.0 允许再分发与商业使用，但必须署名 World Bank 并注明是否修改，因此图表页与数据卡都要保留署名和来源链接。

### 与工具和模板配合

用 T3 输出核验表时，把“来源—许可—口径—日期”作为固定列；T5 组合复盘时只使用已核对许可的数据。配套模板 51 数据源合规检查表、53 SEC 原文核对表可直接复制到研究笔记中逐项打勾。

### 最小检查清单

- 是否写明原始发布方、数据集名、指标代码与版本？
- 是否有条款原文链接与访问日期？
- 网页展示、下载、再分发、商用四项是否逐项判断？
- 是否保留署名与“不构成背书”声明？
- 是否记录快照日期、抓取时间与原始文件摘要？

## English

### Why it matters

Whether a number can go into a chart, article or tool is not decided by public visibility on a web page, but by whether the publisher's terms permit display, download, redistribution and commercial use. Many macro websites are free to browse, yet bulk scraping or redistributing raw data requires separate permission; open data from international organisations usually requires attribution and a note on whether changes were made. Checking the licence before charting avoids rework after the chart is finished.

### Common failure modes

First, treating “free to view” as “free to redistribute”. Second, naming only the website without the dataset, series code and version. Third, treating an aggregator (a market portal or a FRED page) as the original publisher and ignoring the upstream agency's attribution requirement. Fourth, copying old licence fields without checking whether the terms changed.

### Steps

Step one: identify the original publisher and the aggregation channel — on a FRED page, record both the FRED series code and the originating agency (BLS, Federal Reserve, Treasury and so on). Step two: find the licence or terms-of-use link and record attribution requirements, whether commercial use is permitted, whether raw values may be redistributed, and whether changes must be noted. Step three: state the definition — series code, unit, frequency, seasonal adjustment, observation window, missing-value treatment and whether a series is derived. Step four: judge four columns separately — web display, raw download, redistribution, commercial use — and mark anything uncertain as pending rather than defaulting to allowed. Step five: record source, licence, snapshot date and retrieval time in the register and page source section so readers can trace back to the original page.

### Example

For the U.S. Treasury Daily Treasury Par Yield Curve, the original publisher is the U.S. Department of the Treasury, a U.S. Government work recorded as public domain under 17 U.S.C. §105; the snapshot stores raw CSV byte counts and SHA-256 hashes, and the page cites the source without implying Treasury endorsement. For World Bank WDI, CC BY 4.0 permits redistribution and commercial use but requires attribution to the World Bank and a note on modifications, so charts and data cards must keep attribution and the source link.

### How it pairs with tools and templates

Use T3 to produce the verification table with fixed columns for source, licence, definition and date; T5 portfolio reviews should only use data whose licence has been checked. Templates 51 (data-source compliance checklist) and 53 (SEC filing verification checklist) can be copied into research notes and ticked item by item.

### Minimum checklist

- Are the original publisher, dataset name, series code and version stated?
- Is there a link to the terms and an access date?
- Are web display, download, redistribution and commercial use judged separately?
- Are attribution and a “no endorsement” note preserved?
- Are snapshot date, retrieval time and raw-file digests recorded?