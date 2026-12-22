---
slug: exit-and-falsifier-criteria
category: workflow
order: 33
updated: 2026-12-22
titleZh: 退出与证伪条件：交易前先写“什么证明我错了”
titleEn: Exit and Falsifier Criteria: Write “What Proves Me Wrong” Before Acting
summaryZh: 把退出条件写成可观测指标与时间窗口，区分逻辑失效、估值变化与单纯价格波动。
summaryEn: Write exit conditions as observable metrics and time windows; separate thesis breakage, valuation change and mere price moves.
tools: T2
---
## 中文

### 三种不同触发
- **逻辑失效**：关键假设被证伪（如收入增速、毛利、审批、竞争格局）。
- **估值/机会成本**：价格远超合理区间，或出现风险调整后更优的选择。
- **组合约束**：仓位超过上限、流动性需求变化或杠杆触发。

### 写法示例
“如果连续两个季度核心产品收入同比低于 X%，且渠道库存高于 Y，则视为逻辑失效并复核。”避免写“跌了就走”这种无法复盘的条件。

### 边界
退出规则不能保证盈利；它是减少事后找理由的工具，具体阈值需要你自己设定并定期复核。

## English

### Three different triggers
- **Thesis break**: key assumptions falsified (growth, margin, approval, competition).
- **Valuation/opportunity cost**: price far above a reasonable range or a better risk-adjusted option.
- **Portfolio constraint**: weight above cap, liquidity need changes or leverage trigger.

### Example
“If core product revenue YoY is below X% for two consecutive quarters and channel inventory is above Y, treat the thesis as broken and review.” Avoid unverifiable rules like “sell if it falls”.

### Boundaries
Exit rules do not guarantee profit; they reduce post-hoc excuses. Set thresholds yourself and review them periodically.
