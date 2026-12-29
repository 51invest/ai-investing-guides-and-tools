# 提示词与模板库 · 总览

> 本目录提供可复制到任意合规 AI 工具的中文/英文提示词模板。模板只规定任务结构、证据要求和输出格式，不承诺结果正确，也不构成投资建议。

当前共 **54 份双语模板**（`01`—`54`）。`core` 的 `npm run sync:ai-templates`（构建前自动执行）会读取本目录并生成模板库页面数据；`01`—`06` 对应本地工具 T1—T6，`07`—`50` 为任务模板，`51`—`54` 为新增的数据源合规、回测稳健性、SEC 原文核对与 DCF 假设复核模板（不与指南编号一一对应），均由模板库页面 `/tools/templates/` 展示。

## 编号索引

| 编号 | 模板 | 文件 |
| --- | --- | --- |
| 01 | 投研提问包（T1） | `01-research-prompt-pack.md` |
| 02 | 投资假设红队质询（T2） | `02-thesis-red-team.md` |
| 03 | AI 输出逐条核验（T3） | `03-verify-ai-output.md` |
| 04 | 财报 / 宏观数据解读（T4） | `04-data-reading-template.md` |
| 05 | AI 工具类别选择与任务边界（T5） | `05-ai-tool-selector.md` |
| 06 | 组合复盘与行为检查（T6） | `06-portfolio-review.md` |
| 07 | 宏观数据速读（Macro Data Quick Read） | `07-macro-data-quick-read.md` |
| 08 | 财报电话会摘要（Earnings Call Summary） | `08-earnings-call-summary.md` |
| 09 | 年报风险变化对比（Filing Risk-Factor Diff） | `09-filing-risk-factor-diff.md` |
| 10 | 估值假设压力测试（Valuation Assumption Stress Test） | `10-valuation-assumption-stress-test.md` |
| 11 | 可比公司矩阵（Comparable Companies Matrix） | `11-comparable-companies-matrix.md` |
| 12 | ETF 持仓穿透提问（ETF Holdings Look-Through） | `12-etf-holdings-look-through.md` |
| 13 | 债券久期与凸性说明（Bond Duration & Convexity Explainer） | `13-bond-duration-convexity-explainer.md` |
| 14 | 央行声明逐句对比（Central Bank Statement Diff） | `14-central-bank-statement-diff.md` |
| 15 | 通胀分项拆解（Inflation Component Breakdown） | `15-inflation-component-breakdown.md` |
| 16 | 回测偏差检查（Backtest Bias Checklist） | `16-backtest-bias-checklist.md` |
| 17 | 情景矩阵模板（Scenario Matrix Template） | `17-scenario-matrix-template.md` |
| 18 | 来源笔记表（Source Notes Table） | `18-source-notes-table.md` |
| 19 | 数据字典生成（Data Dictionary Builder） | `19-data-dictionary-builder.md` |
| 20 | 图表批评清单（Chart Critique Checklist） | `20-chart-critique-checklist.md` |
| 21 | 加密资产反方质询（Crypto Thesis Red-Team） | `21-crypto-thesis-red-team.md` |
| 22 | 组合归因提问（Portfolio Attribution Questions） | `22-portfolio-attribution-questions.md` |
| 23 | 再平衡政策草案（Rebalancing Policy Draft） | `23-rebalancing-policy-draft.md` |
| 24 | 行为日志复盘（Behaviour Journal Review） | `24-behaviour-journal-review.md` |
| 25 | 风险暴露核对清单（Risk Exposure Checklist） | `25-risk-exposure-checklist.md` |
| 26 | 研究备忘录提纲（Research Memo Outline） | `26-research-memo-outline.md` |
| 27 | 会议纪要转研究问题（Meeting Notes to Research Questions） | `27-meeting-notes-to-research-questions.md` |
| 28 | 表格公式审计（Spreadsheet Formula Audit） | `28-spreadsheet-formula-audit.md` |
| 29 | 汇率暴露提问（FX Exposure Questions） | `29-fx-exposure-questions.md` |
| 30 | 研究审计记录摘要（Research Audit Summary） | `30-research-audit-summary.md` |
| 31 | 确认偏误反证清单（Counter-Evidence Checklist） | `31-confirmation-bias-counterevidence.md` |
| 32 | 过度自信与交易频率检查表（Overconfidence and Trading-Frequency Check） | `32-overconfidence-trading-frequency.md` |
| 33 | 周期叙事与历史情景对照表（Cycle Narrative and Historical Scenario Sheet） | `33-recency-bias-cycle-narratives.md` |
| 34 | 损失厌恶与持有期自查表（Loss-Aversion and Holding-Period Check） | `34-loss-aversion-disposition-effect.md` |
| 35 | 社媒热度与信息瀑布核验表（Attention and Information-Cascade Verification） | `35-herding-social-media-information-cascades.md` |
| 36 | 投资叙事审计三栏表（Three-Column Narrative Audit） | `36-narrative-audit-story-data-counterexample.md` |
| 37 | 估值假设压力测试表（Valuation Assumption Stress Test） | `37-valuation-assumption-stress-test.md` |
| 38 | 三表联动与应计质量检查表（Three-Statement and Accrual Quality Check） | `38-three-statement-accrual-quality.md` |
| 39 | 宏观情景表（Macro Scenario Table） | `39-macro-scenario-table.md` |
| 40 | 跨市场传导与风险偏好表（Cross-Market Transmission Sheet） | `40-cross-market-fx-commodities-risk-appetite.md` |
| 41 | REIT 现金流与债务核对表（REIT Cash-Flow and Debt Check） | `41-reits-cash-flow-metrics.md` |
| 42 | 研究日志与决策复盘模板（Research Journal and Decision Review） | `42-research-journal-decision-review.md` |
| 43 | 多来源冲突处理表（Conflicting-Source Resolution Log） | `43-conflicting-sources-primary-evidence.md` |
| 44 | 图表误导发布前检查表（Pre-Publication Chart Integrity Check） | `44-chart-visualization-misleading-check.md` |
| 45 | 模型与检索时间戳记录表（Model and Retrieval Timestamp Log） | `45-model-version-retrieval-timestamps.md` |
| 46 | 结论倒推证据审计表（Backward Evidence Audit） | `46-conclusion-back-to-evidence.md` |
| 47 | AI 智能体权限与审批矩阵（Agent Permission and Approval Matrix） | `47-ai-agent-workflow-least-privilege.md` |
| 48 | 本地离线投研工具链清单（Local and Offline Toolchain Checklist） | `48-local-offline-research-toolchain.md` |
| 49 | 结构化追问脚本（Structured Follow-Up Script） | `49-structured-follow-up-assumptions-uncertainty.md` |
| 50 | 研究更新与作废规则表（Research Update and Retirement Rules） | `50-research-update-rerun-retirement.md` |
| 51 | 数据源合规检查表（Data Source Compliance Checklist） | `51-data-source-compliance-checklist.md` |
| 52 | 回测稳健性复核表（Backtest Robustness Review） | `52-backtest-robustness-review.md` |
| 53 | SEC 原文核对表（SEC Filing Original-Text Verification Checklist） | `53-sec-filing-verification-checklist.md` |
| 54 | DCF 假设与敏感性复核表（DCF Assumptions and Sensitivity Review） | `54-dcf-assumptions-sensitivity-review.md` |

## 使用顺序

1. 先用 T1 生成提问包，把一个研究问题问完整；行为自查与工作流模板可从 31—50 中选择对应场景。
2. 拿到初稿后，用 T2 做反方质询，补出否证指标与历史/制度边界。
3. 把 AI 给出的关键段落或数字放进 T3，逐条核对来源、单位、期间与反例。
4. 将最终人工核验结果写回自己的研究笔记；不要把 AI 输出直接当作尽调结论。

## 通用约束

- 明确要求区分“事实 / 推算 / 假设 / 观点”，每个数字注明来源、单位/币种、报告期。
- 明确要求列出至少一条反例或证伪条件，禁止目标价、买卖建议、收益承诺。
- 任何工具生成的文本都需要人工打开原始来源核对；不要输入账户、持仓明细、客户或未公开资料。
- 41—60 号指南与 31—50 号模板一一对应；51—54 为新增独立模板；所有模板只生成结构化提问，不代替研究与核验。
