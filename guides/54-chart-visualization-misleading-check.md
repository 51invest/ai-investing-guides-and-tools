---
slug: chart-visualization-misleading-check
category: verification
order: 54
updated: 2026-12-22
titleZh: 图表与数据可视化误导检查
titleEn: Chart and Data-Visualisation Misleading Checks
summaryZh: 系统检查坐标轴、截断、基线、双轴、分组、色彩和样本选择，避免图表夸大或隐藏不确定性。
summaryEn: Systematically check axes, truncation, baselines, dual axes, grouping, colour and sample selection so charts do not exaggerate or hide uncertainty.
tools: T3,T4
---
## 中文

### 为什么重要

图表比表格更容易影响读者判断，也更容易无意中制造误导：纵轴不从零开始会放大微小变化，双轴能让不相关曲线看起来同步，截取短时间窗口会隐藏周期变化，堆叠面积图会掩盖单项下降。AI 生成图表或解释图表时也可能忽略这些结构问题。

好的图表不是装饰，而是证据的一部分。它应该让读者看见比较基准、单位、样本范围与不确定性，知道数据来自哪里、经过什么处理，并能回到原始数字复算。

### 常见失败模式

- 用双轴把不同单位、不同波动幅度的曲线叠在一起，暗示不存在的相关或因果。
- 只展示选定起点后的指数走势，隐藏此前的大跌或长期横盘。
- 在图表标题写确定结论，却不在图注说明样本、频率、季调和修订版本。

### 操作步骤

1. 检查坐标轴：是否从零开始，范围是否针对数据，单位与币种是否明确，双轴是否必要。
2. 检查时间与样本：起止日期是否覆盖完整周期，频率是否统一，是否存在缺失值、幸存者或样本选择偏差。
3. 检查图形编码：颜色是否可区分且不依赖单一线条，柱状堆叠是否误导，排序与分组是否改变了结论。
4. 写清图注：来源、样本、单位、频率、季调、计算方式与假设；请他人只看图复述结论，验证是否读到同一含义。

### 示例

把两段不同起点的增长曲线叠在一起，看起来一条领先另一条，但统一时间轴后二者可能同步；先把横轴对齐，再讨论领先滞后关系。

### 与工具和模板配合

用 T3 提取图表中的主张、单位与来源并检查文本一致性，用 T4 准备统一口径的数据表供重绘。模板 44 提供发布前图表误导检查清单。

### 最小检查清单

- 坐标轴与单位是否诚实？
- 样本窗口是否覆盖关键周期？
- 颜色与图形是否易读且不夸大？
- 图注能否支持标题结论？

## English

### Why it matters

Charts shape judgement more than tables and can mislead unintentionally: a truncated vertical axis magnifies small changes, dual axes make unrelated series look synchronised, a short window hides the cycle and stacked areas conceal a declining component. AI-generated charts or chart commentary can also miss these structural issues.

A good chart is part of the evidence, not decoration. It shows comparison baseline, units, sample and uncertainty, identifies the source and transformation, and lets readers return to the underlying numbers.

### Common failure modes

- Using dual axes to overlay series with different units and volatility, implying correlation or causation that is not there.
- Showing an index from a selected start date that hides an earlier crash or long flat period.
- Putting a definite conclusion in the title without stating sample, frequency, seasonal treatment and vintage in the caption.

### Steps

1. Check axes: whether zero is shown, range fits the data, units and currency are explicit and dual axes are necessary.
2. Check time and sample: whether dates cover a full cycle, frequency is aligned and missing values, survivorship or selection bias exist.
3. Check visual encoding: colours are distinguishable without relying on one hue, stacked bars do not mislead and sorting or grouping does not change the message.
4. Write the caption with source, sample, unit, frequency, seasonal treatment, calculation and assumptions; ask another reader to state the takeaway from the chart alone to test shared meaning.

### Example

Overlaying two growth curves from different start dates can make one look like a leading indicator, while aligning the timeline may show them moving together; align the axis before discussing leads and lags.

### How it pairs with tools and templates

Use T3 to extract chart claims, units and sources and check consistency with text, and T4 to prepare a harmonised data table for redrawing. Template 44 provides a pre-publication misleading-chart checklist.

### Minimum checklist

- Are axes and units honest?
- Does the window cover the relevant cycle?
- Are colours and encodings readable without exaggeration?
- Does the caption support the headline claim?
