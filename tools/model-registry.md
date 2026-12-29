# 工具 / 模型登记表（52 条）

> 用途：给 `ai.51invest.com` 的工具选择向导与读者提供一份**类别级登记**，说明每类工具的适用任务、隐私提示与官方入口。**本表不是产品评测、报价或推荐**，不按品牌排序，不包含联盟链接；产品功能、价格与数据条款以官方页面为准。AI-only 整理，最后核对入口日期：2026-12-29（v2 新增开源参考项目组 E31—E46）。许可证最终确认仍由权利人完成；如官方入口或条款变化，保留更新或下架条目。

## A. 本地工具（6 条）

| ID | 名称 | 类别 | 适用任务 | 隐私 / 边界 | 入口 |
| --- | --- | --- | --- | --- | --- |
| T1 | AI 投研提问包生成器 | 本地模板 | 研究问题结构化、来源与反例约束 | 浏览器本地运行，不上传、不保存 | `/tools/prompt-pack/` |
| T2 | 投资假设红队 / 反方质询器 | 本地模板 | 反方问题、否证指标、历史与会计边界 | 浏览器本地运行，不评价对错 | `/tools/red-team/` |
| T3 | AI 输出核验与来源检查表 | 本地扫描 | 主张—来源—单位—时间—反例表 | 浏览器本地运行，不判断真伪 | `/tools/output-verifier/` |
| T4 | 财报 / 宏观数据解读模板 | 本地模板 | 口径、异常点、缺失数据与核验清单 | 浏览器本地运行，不抓取数据 | `/tools/data-template/` |
| T5 | AI 工具 / 模型选择向导 | 本地规则 | 按任务/敏感度/计算需求选类别 | 不按品牌排序，不保存输入 | `/tools/tool-selector/` |
| T6 | 组合复盘与行为检查清单 | 本地计算 | 集中度/流动性/杠杆/行为偏差检查 | 仅比例与类别，不保存持仓 | `/tools/portfolio-review/` |

## B. 通用对话 / 检索类（类别示例，12 条）

| ID | 名称（官方产品/类别） | 类别 | 适合任务 | 隐私 / 边界提示 | 官方入口 |
| --- | --- | --- | --- | --- | --- |
| E01 | ChatGPT（OpenAI） | 通用对话 AI | 提问、提纲、改写、代码解释；联网检索需核对来源 | 上传前脱敏；检查数据控制与历史记录设置 | https://chatgpt.com/ |
| E02 | Claude（Anthropic） | 通用对话 AI | 长文阅读、结构化写作、文档对比 | 不上传机密/个人持仓；核对保留与训练条款 | https://claude.ai/ |
| E03 | Gemini（Google） | 通用对话 AI | 检索、文档/表格辅助、多模态整理 | 注意 Workspace 与个人账号的数据条款差异 | https://gemini.google.com/ |
| E04 | Microsoft Copilot | 通用/办公 AI | Office 文档与表格辅助、会议整理 | 企业版与个人版条款不同；敏感资料先脱敏 | https://copilot.microsoft.com/ |
| E05 | Perplexity | 检索型 AI | 带引用的主题检索与线索整理 | 引用必须逐条打开原文核对，不把摘要当来源 | https://www.perplexity.ai/ |
| E06 | NotebookLM（Google） | 文档阅读 AI | 基于上传资料的摘要、问答与提纲 | 只上传可给该服务的材料；核对页码/引文 | https://notebooklm.google.com/ |
| E07 | DeepSeek | 通用对话 AI | 推理、代码、文字整理 | 不上传未公开财务数据；核对服务条款 | https://www.deepseek.com/ |
| E08 | 通义千问 Qwen | 通用对话 AI | 中英写作、表格与代码辅助 | 区分个人版/企业版；敏感资料脱敏 | https://chat.qwen.ai/ |
| E09 | Kimi | 通用对话 AI | 长文本阅读、中文资料整理 | 不上传合同、持仓、账户与身份信息 | https://kimi.moonshot.cn/ |
| E10 | Le Chat（Mistral AI） | 通用对话 AI | 写作、翻译、欧洲数据合规场景评估 | 仍按机构合规要求核对数据条款 | https://chat.mistral.ai/ |
| E11 | GitHub Copilot | 编程 AI 助手 | 代码补全、测试、脚本与数据处理 | 不上传专有密钥/生产数据；审查生成代码 | https://github.com/features/copilot |
| E12 | Cursor | 代码编辑器 AI | 跨文件代码理解、重构与调试 | 只对已授权仓库启用；检查索引与隐私设置 | https://cursor.com/ |

## C. 表格 / 文档 / 本地运行类（6 条）

| ID | 名称 | 类别 | 适合任务 | 隐私 / 边界提示 | 官方入口 |
| --- | --- | --- | --- | --- | --- |
| E13 | Microsoft Excel（Copilot/公式） | 表格工具 | 公式、透视表、数据清洗 | AI 生成公式需抽样复算；敏感表脱敏 | https://www.microsoft.com/microsoft-365/excel |
| E14 | Google Sheets（Gemini 辅助） | 表格工具 | 协作表格、公式与数据整理 | 检查共享权限与工作区数据条款 | https://workspace.google.com/products/sheets/ |
| E15 | Python / pandas（本地脚本） | 本地计算 | 可复算指标、回测检查、CSV 处理 | 完全本地；保留脚本、输入与版本 | https://www.python.org/ |
| E16 | Node.js（本地脚本） | 本地计算 | 数据抓取、校验、站点构建 | 完全本地；不把密钥写入脚本或前端 | https://nodejs.org/ |
| E17 | Ollama（本地模型运行器） | 本地/离线模型 | 脱敏文本整理、离线问答 | 确认模型许可与网络行为；仍需人工核验 | https://ollama.com/ |
| E18 | Hugging Face（模型与数据集目录） | 模型/数据目录 | 查找开放模型、数据集与许可信息 | 逐项核对模型卡、数据许可与安全限制 | https://huggingface.co/ |

## D. 官方数据与披露来源（12 条）

| ID | 名称 | 类别 | 适合任务 | 隐私 / 边界提示 | 官方入口 |
| --- | --- | --- | --- | --- | --- |
| E19 | FRED（圣路易斯联储） | 官方数据库 | 美国宏观、利率、信用利差序列 | 按引用条款署名；核对序列 ID 与发布日期 | https://fred.stlouisfed.org/ |
| E20 | SEC EDGAR | 官方披露 | 美股年报/10-K/10-Q/8-K 原始文件 | 以原始文件页码为准，不用二手摘要替代 | https://www.sec.gov/edgar/search/ |
| E21 | World Bank Data | 官方数据库 | 全球发展、商品价格（Pink Sheet） | 核对 CC BY 4.0 署名与版本日期 | https://data.worldbank.org/ |
| E22 | BIS Statistics | 官方数据库 | 跨境银行、信贷、房地产与长期序列 | 核对口径、单位与发布说明 | https://www.bis.org/statistics/ |
| E23 | ECB Data Portal | 官方数据库 | 欧元区利率、汇率、HICP | 核对季调、口径与更新时间 | https://data.ecb.europa.eu/ |
| E24 | 美国财政部（Treasury） | 官方数据 | 国债收益率曲线、拍卖与债务数据 | 市场收盘口径与来源日期 | https://home.treasury.gov/ |
| E25 | 美国劳工统计局（BLS） | 官方统计 | CPI、就业、工资与生产率 | 注意季调、修订与基准调整 | https://www.bls.gov/ |
| E26 | 美国经济分析局（BEA） | 官方统计 | GDP、PCE、个人收入与消费 | 注意实际/名义与年化口径 | https://www.bea.gov/ |
| E27 | 国家统计局（中国） | 官方统计 | 中国 CPI、PPI、GDP、就业与工业数据 | 核对同比/环比、季调与修订说明 | https://www.stats.gov.cn/ |
| E28 | 香港交易所披露易 HKEXnews | 官方披露 | 港股公告、年报与权益披露 | 以原始公告页码为准 | https://www.hkexnews.hk/ |
| E29 | 巨潮资讯 CNINFO | 官方披露 | A 股公告、年报与招股文件 | 核对公告日期与版本 | http://www.cninfo.com.cn/ |
| E30 | 中国货币网 / 全国银行间同业拆借中心 | 官方数据 | 人民币汇率、利率与债券信息 | 核对发布时点与口径 | https://www.chinamoney.com.cn/ |

## E. 开源参考项目与工具库（16 条）

> 用于调研与借鉴方法、界面、数据管线或教学素材；**不在本站部署其代码**。AGPL-3.0、source-available 与 Commons Clause 项目只借鉴公开方法/设计思想，不复制或改写其代码；所有项目的许可证与第三方数据条款以官方仓库最新 LICENSE 与 README 为准。

| ID | 名称（官方项目） | 类型 / 可借鉴点 | 许可与复用边界 | 官方入口 |
| --- | --- | --- | --- | --- |
| E31 | OpenBB | 开源投研数据平台；连接器抽象、统一数据模型、研究界面与扩展机制 | Apache-2.0（以仓库 LICENSE 为准）；自身不提供交易所行情，数据源需逐项核对许可 | https://github.com/OpenBB-finance/OpenBB |
| E32 | Fincept Terminal | C++/Qt 桌面金融终端；DCF、债券/衍生品、组合风险、SEC 文件与宏观指标的功能拆解 | AGPL-3.0（自由版）；商业/咨询/SaaS 使用需另核商业许可，不拷代码、不沿用品牌 | https://github.com/Fincept-Corporation/FinceptTerminal |
| E33 | QuantDinger | 自托管 AI 交易 OS；Factor Lab、walk-forward、PBO/Deflated Sharpe、证据冻结与回测防过拟合思路 | 仓库根标 Apache-2.0；前端/企业功能另有 source-available 条款（以仓库为准）；不接实盘、不拷代码 | https://github.com/OpenByteInc/QuantDinger |
| E34 | Ghostfolio | 开源财富/组合追踪；资产配置、持仓归因、隐私边界与自托管架构参考 | AGPL-3.0；只借鉴功能与信息架构，不复制代码 | https://github.com/ghostfolio/ghostfolio |
| E35 | edgartools | Python SEC EDGAR 工具箱；10-K/10-Q/8-K、XBRL companyfacts、申报列表与实体解析 | MIT；遵循 SEC 公平访问（声明 UA、≤10 req/s、无 CORS 需服务端取数） | https://github.com/dgunning/edgartools |
| E36 | FinanceDatabase | 开源证券/ETF/基金/指数/货币等基础目录；代码—名称—交易所—行业映射与筛选 | MIT；目录元数据不替代实时行情与原始披露 | https://github.com/JerBouma/FinanceDatabase |
| E37 | QuantStats | Python 投资组合业绩与风险报告；收益/回撤/Sharpe/Sortino/滚动指标与 HTML 报告 | Apache-2.0；浏览器端指标实现可参考其定义，仍须自行复算校验 | https://github.com/ranaroussi/quantstats |
| E38 | PyPortfolioOpt | Python 组合优化；均值—方差、Black-Litterman、协方差收缩、有效前沿与约束 | MIT；教学演示需注明假设与估计误差，不输出个股买卖建议 | https://github.com/robertmartin8/PyPortfolioOpt |
| E39 | Riskfolio-Lib | Python 组合优化与风险度量库；CVaR、CDaR、HRP/HERC、风险预算与约束 | BSD-3-Clause；算法说明可借鉴，作为教学 LAB 参考而非收益承诺 | https://github.com/dcajasn/Riskfolio-Lib |
| E40 | skfolio | scikit-learn 风格组合优化；交叉验证、风险度量、约束与管线化建模 | BSD-3-Clause；适合参考“防数据窥探”的验证设计 | https://github.com/skfolio/skfolio |
| E41 | vectorbt | Python 向量化回测与参数扫描；向量化信号、组合回测、热力图与性能分析 | Apache-2.0 + Commons Clause（source-available，不得售卖其功能）；只借鉴方法，不拷代码 | https://github.com/polakowo/vectorbt |
| E42 | TradingAgents | 多智能体投研框架；分析师/研究员/交易员/风控角色分工与辩论流程 | Apache-2.0；只借鉴研究流程与角色边界，不把 LLM 输出当事实或交易信号 | https://github.com/TauricResearch/TradingAgents |
| E43 | ai-hedge-fund | 多角色 AI 投资研究示例；巴菲特/格雷厄姆等风格代理、组合决策演示 | MIT；仅作流程与教育示例，不拷贝其“AI 选股”结论或收益叙事 | https://github.com/virattt/ai-hedge-fund |
| E44 | lightweight-charts | TradingView 开源图表库；轻量 K 线/面积图、交互与性能优化思路 | Apache-2.0，使用须保留 TradingView 署名声明；本站图表当前以自有 SVG/ECharts 方案为准 | https://github.com/tradingview/lightweight-charts |
| E45 | yfinance | Yahoo Finance 非官方 Python 数据接口；快速原型与教学数据抓取 | Apache-2.0（代码）；Yahoo 数据条款限制再分发，不可用作公开站数据源或商业再分发 | https://github.com/ranaroussi/yfinance |
| E46 | AKShare | 开源中文金融数据接口库；A 股/港股/宏观/另类数据接口索引 | MIT（代码）；各接口来自公开网页，数据许可与稳定性需逐项核对，不批量再分发 | https://github.com/akfamily/akshare |

## 使用规则

- 需要最新数据或原始来源时，优先打开 D 组官方页面，再回到对话 AI 做整理；E 组开源项目用于了解方法与工具生态，不在本站直接部署。
- 涉及个人持仓、账户或机密材料时，按 `method/principles-and-boundaries.md` 与 T5 的隐私分级处理；不要上传到公共在线工具。
- 任何登记条目都不构成投资建议、产品推荐或法律意见；机构采购与合规审查不可省略。