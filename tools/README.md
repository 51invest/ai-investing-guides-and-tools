# 工具登记 · 总览

> 本目录登记 `ai.51invest.com` 已上线或规划中的本地工具。每条登记说明输入、输出、隐私边界、已知限制与对应页面，不写收益承诺、不代替原始来源核验，也不构成投资建议。

| 编号 | 工具 | 状态 | 中文页面 | 英文页面 | 类型 |
| --- | --- | --- | --- | --- | --- |
| T1 | AI 投研提问包生成器 | 已上线 | `https://ai.51invest.com/tools/prompt-pack/` | `https://ai.51invest.com/en/tools/prompt-pack/` | 纯前端本地生成 |
| T2 | 投资假设红队 / 反方质询器 | 已上线 | `https://ai.51invest.com/tools/red-team/` | `https://ai.51invest.com/en/tools/red-team/` | 纯前端本地生成 |
| T3 | AI 输出核验与来源检查表 | 已上线 | `https://ai.51invest.com/tools/output-verifier/` | `https://ai.51invest.com/en/tools/output-verifier/` | 纯前端本地结构化扫描 |
| T4 | 财报/宏观数据解读模板 | 已上线 | `https://ai.51invest.com/tools/data-template/` | `https://ai.51invest.com/en/tools/data-template/` | 纯前端本地模板 |
| T5 | AI 工具/模型选择向导 | 已上线 | `https://ai.51invest.com/tools/tool-selector/` | `https://ai.51invest.com/en/tools/tool-selector/` | 纯前端本地向导（不按品牌排序） |
| T6 | 组合复盘与行为检查清单 | 已上线 | `https://ai.51invest.com/tools/portfolio-review/` | `https://ai.51invest.com/en/tools/portfolio-review/` | 纯前端本地计算/清单 |

## 共同边界

- 不要求 API Key，不调用外部模型或统计接口；输入内容只存在于当前浏览器标签页。
- 输出是结构化问题、模板或检查表，不是事实核验结论、评级、目标价或买卖信号。
- 任何数字、引文、历史类比和因果判断，最终必须回到原始文件、官方数据与可复现计算。
- 浏览器不会自动保存用户输入；刷新或关闭页面后内容清空。用户如要留存，可自行复制或下载 Markdown/CSV 到本地。

## 相关文件

- `model-registry.md`：工具 / 模型登记表 v2（52 条：6 个本地工具 + 30 个类别/官方来源示例 + 16 个开源参考项目，非评测、非推荐；开源项目只借鉴方法，不拷代码）。
- `../prompts/`：54 份可复制到任意合规 AI 工具的中英提示词模板（41—60 号指南对应 31—50 号模板，51—54 为数据源合规、回测稳健性、SEC 原文核对与 DCF 假设复核等新增独立模板）。
- `../guides/`：60 篇双语投研方法指南。
- `../workflows/ai-investment-research-loop.md`：T1 → T2 → T3 的研究闭环工作流。
- `../method/principles-and-boundaries.md`：方法原则与风险边界。
- `../method/evaluation-rubric.md`：工具与内容评测标准。