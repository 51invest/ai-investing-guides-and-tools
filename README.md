# 51invest · AI 投资指南与工具内容源

> 对应 GitHub 仓库：`51invest/ai-investing-guides-and-tools`。本地目录为工作区 `content/ai-investing-guides-and-tools/`（2026-12-28 起；核心/UI 仓在 `core/`）。
> 许可证：CC BY 4.0（可免费商用，必须署名来源 51Invest 并注明修改）；第三方图片与数据遵循各仓台账登记的原始许可。本仓已公开。

本仓承载 AI 投资工具站 `ai.51invest.com` 的内容源。当前已完成：6 个已上线本地工具（T1—T6）、1 个模板库页面（T7）、54 份中英提示词模板、76 篇中英双语指南、1 条研究闭环工作流、2 份方法/评测文档、1 份 52 条工具/模型登记表；均已同步到 `site-ai`（含模板库与指南栏目）。

- `guides/`（75 篇双语指南 + README）— 覆盖研究流程、来源核验、工具与隐私、行为与偏差、投研数据解读、组合复盘等；`01`—`60` 见 `guides/README.md`。
- `prompts/`（54 份中英提示词模板 + README）— `01`—`06` 对应 T1—T6 工具，`07`—`50` 覆盖宏观、财报、年报、估值、ETF、债券、情景、风险、行为、核验与智能体工作流等任务，41—60 号指南与 31—50 号模板一一配对，51—54 为新增独立模板；由模板库页面 `/tools/templates/` 读取。
- `tools/`（工具/模型登记 + README）— `01`—`06` 六个本地工具登记，`model-registry.md` 类别级登记 52 条（6 个本地工具 + 30 个通用/表格/本地/官方来源类别示例 + 16 个开源参考项目，含许可/可借鉴点/不拷代码边界；非评测、非推荐）。
- `workflows/`（投资场景工作流）— `ai-investment-research-loop.md`。
- `method/`（方法、评测与风险边界）— `principles-and-boundaries.md`、`evaluation-rubric.md`。
- 不放入：API Key、用户数据、UI/核心代码、未经核验的收益承诺、编造的评测或价格。
- 关联部署仓：`51invest/ai`（暂名）

本仓内容由本地 `core` 的 `npm run sync:content` 汇总读取；AI 站页面文案与工具逻辑位于 `core/src/modules/ai/`，本仓保存可复用的 Markdown 模板、指南、登记与评测标准。

## 当前内容清单（共约 111 份 Markdown，含各目录 README）

- `guides/`：`README.md` + `01`—`60` 共 75 篇双语指南
- `prompts/`：`README.md` + `01`—`54` 共 54 份双语模板
- `tools/`：`README.md`、`01`—`06` 本地工具登记、`model-registry.md`
- `workflows/ai-investment-research-loop.md`
- `method/principles-and-boundaries.md`、`method/evaluation-rubric.md`
- 根 `README.md`

## 复核与边界

- 所有指南与模板为 AI-only 编写与校核（作者/校核为 AI；不冒充人工签字或外部同行评议）；数字、链接、产品入口与条款须在发布前逐条打开原始来源核对。
- 指南与模板面向研究方法与流程，不提供个性化买卖建议、目标价、收益承诺或产品评测排名。
- 原创文本、模板与编排采用 [CC BY 4.0](LICENSE)（可免费商用，必须署名 51Invest 并链接到本仓或 https://51invest.com/，注明是否修改）；`model-registry.md` 仅登记官方入口与类别，不转载第三方页面内容，第三方名称与商标归各自权利人。