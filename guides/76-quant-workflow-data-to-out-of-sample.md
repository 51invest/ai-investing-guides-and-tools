---
slug: quant-workflow-data-to-out-of-sample
category: workflow
order: 76
updated: 2026-12-30
titleZh: 量化研究工作流：从数据到样本外
titleEn: A Quant Research Workflow: From Data to Out-of-Sample
summaryZh: 把量化研究拆成数据、信号、组合、风险、执行、回测与样本外七步，讲清前视偏差、交易成本、过拟合与回测不等于预测；只做方法教育，不做收益预测。
summaryEn: Split quantitative research into seven steps—data, signal, portfolio, risk, execution, backtesting and out-of-sample—and explain look-ahead bias, trading costs, overfitting and why a backtest is not a forecast; method education only, no return forecasts.
tools: T1,T2,T3,T5
---
## 中文

### 1. 数据：先问“它从哪里来、什么时候被修订”

量化研究的第一行代码不是算因子，而是登记数据来源、许可、单位、频率、覆盖范围、发布滞后与修订规则。以 51invest 数据观象台为例，每条指标都保留原始文件哈希、快照、来源 URL、抓取方式与限制说明；这不是形式主义，而是为了回答三个会直接毁掉回测的问题：第一，数据在当天是否真实可得（发布滞后与初值 vs 修订值）；第二，不同来源的同一概念是否同口径（例如 CPI 同比、失业率、政府债务 %GDP 各有定义）；第三，缺失值与异常值是原始缺失、口径变更还是录入错误。

**前视偏差（look-ahead bias）**往往在数据阶段就埋下：用修订后的终值回填到当时不可见的日期、用财年结束日而不是公告日、用“最新国家分类”重排历史国家组。正确做法是保留 vintage（发布版本）或在无法获得 vintage 时明确写成研究限制，而不是假装当时已知。数据清洗的每个决定（去极值、插值、对齐、货币换算）都要记录在方法说明里，并接受“换一种合理处理后结论是否还成立”的检验。

### 2. 信号：把假设写成可证伪的规则

信号不是“看起来能赚钱的图”，而是一条可复现的规则：输入哪些指标、如何对齐（同期、滞后 k 期、滚动窗口）、在什么阈值触发、何时失效。先写假设与反例，再看数据。常见错误是把共同趋势当成预测力：两个都随时间上升的年度序列，相关系数可以很高，但对下一期变化没有信息。应至少做差分/去趋势、分段检验和滚动窗口，并注意多重检验——测试过的组合越多，最好的那个越可能只是运气。

信号阶段还要区分“解释”与“预测”：政府债务与增长同期相关，不代表高债务能预测低增长；失业率与通胀的当期关系，在不同政策制度与供给冲击下会漂移。任何声称“领先”的结果都应写明领先滞后约定、样本长度、是否控制其他变量，以及是否在样本外仍然存在。本仓的研究笔记与奇趣对照明确使用“同期相关 / 仅描述 / 有领先迹象（探索性）”三级，而不是把相关写成因果。

### 3. 组合：权重来自规则而不是直觉

从信号到组合要回答四个问题：选哪些资产、权重如何决定（等权、风险平价、波动率目标、均值—方差或其他规则）、再平衡频率与阈值、约束条件（单资产上限、资产类别与地区敞口、流动性）。组合层最容易出现的偏差是“用未来信息选样本”：只在存活到今天的资产里回测、用事后知道表现最好的资产、或者用全样本估计风险再在同一段样本上优化权重。

一个可复用的纪律是：所有参数只在训练窗口估计，在验证窗口选择，在样本外保持不动；权重规则要能写成公式并在文档中复述；如果规则在简单等权基准上都没有稳定改善，就不值得增加复杂度。组合不是个性化建议：教学模拟应写明资产假设、交易成本、再平衡假设与不接券商账户的边界。

### 4. 风险：先看组合会怎么亏

风险层不是只算一个波动率。至少要同时检查：历史波动与最大回撤、收益率分布偏度与尾部、资产间相关性与在危机期的相关性上升、集中度（单资产/单类别/单地区）、流动性、杠杆与期限错配。X-ray 式检查的价值在于把“看起来分散”的组合拆开：四只资产可能有三只都暴露于同一个美元或商品周期；名义上 25% 的权重可能对应 50% 以上的外汇敞口。

压力测试应写明情景来源与假设：利率上行 200bp、商品价格腰斩、本币贬值 15%、相关性向 1 收敛等，并展示组合在这些情景下的粗略损失。压力测试不是预测，而是检查“如果发生，我们是否理解损失来源”。若无法量化损失，至少要写下“不知道”和需要补充的数据。

### 5. 执行：成本、时点与可交易性

回测中“按收盘价全额成交”几乎从不成立。执行层要建模：佣金与平台费、买卖价差、冲击成本（尤其小盘股、商品期货展期与外汇点差）、税费、成交延迟（信号在收盘后生成，只能次日开盘成交）、停牌/涨跌停、最小交易单位与再平衡阈值。换手率越高，成本假设越重要；很多策略在零成本下漂亮，在扣掉合理成本后优势消失。

执行层还要区分“可交易标的”与“价格指数/宏观序列”：纳斯达克指数、布伦特现货价、汇率不是直接可投资资产；用它们做教学组合可以，但必须说明不代表可实际成交的收益。任何成交假设都应写成可审计的规则，例如“信号在月末收盘后计算，按下一交易日开盘价加 5bp 滑点成交”。

### 6. 回测：目标是检验流程，不是找一条最漂亮的曲线

回测应遵守事先登记的规则：样本区间、训练/验证划分、参数搜索空间、评价指标（年化收益、波动、最大回撤、夏普、换手率、胜率与盈亏比不能只看一个）、基准（等权、60/40、买入持有或同资产等权）、多重检验与数据窥探控制。参数搜索次数越多，过拟合概率越高；需要用滚动/步行前推（walk-forward）、样本内 vs 样本外对比、参数稳健性（平原 vs 尖峰）、子样本与不同市场环境（危机、低波动、通胀上行）来检验。

**过拟合**的常见信号包括：参数在很小变化下结果剧烈变差、剔除少数几年或几只资产后失效、策略只在某个特定历史区间有效、交易次数少但夏普极高、回测曲线过于平滑。**交易成本**与前视偏差则会让真实表现比回测更差。稳健的做法是同时报告“扣成本前后”和多组假设下的结果，并承认回测只是对假设的有限检验。

### 7. 样本外：把数据锁起来，把承诺写在前面

样本外（out-of-sample）不是“留最后一年看看”，而是在开始研究前就确定：锁定哪一段数据、什么时候才允许打开、允许调整什么（通常只允许修 bug，不允许改规则）、评价标准是什么。打开样本外后，如果结果变差，正确反应是记录失败并分析原因，而不是回去改参数再“验证”。如果必须重新研究，应把这次样本外视为新的训练数据，另找新的样本外区间。

**回测不等于预测**：回测回答的是“在这段历史与这些假设下，规则会不会亏、亏多少、收益来自哪里”，而不是“未来会怎样”。宏观、利率、政策与技术结构都会变化，历史相关性与溢价可能消失。把回测当作风险沟通与流程检验工具，而不是收益承诺；对外发布时明确写出数据来源、许可、样本区间、成本假设、前视偏差控制、过拟合检查与未解决问题。

### 最小检查清单

1. 每个数据序列有来源、许可、单位、频率、发布滞后与修订说明；保留 raw 与快照哈希。
2. 信号假设可证伪，写明对齐方式、滞后约定与反例；区分同期相关与预测。
3. 权重、再平衡与约束写成规则；参数只在训练集估计，样本外不调参。
4. 风险同时看波动、回撤、尾部、相关性、集中度与压力情景。
5. 执行假设包含成本、时点、滑点与可交易性；不用价格指数冒充可投资组合。
6. 回测报告多重检验、过拟合迹象、换手率与成本敏感性；先登记规则再开样本外。
7. 明确声明：方法教育，不是收益预测或个性化投资建议；历史不代表未来。

## English

### 1. Data: ask where it came from and when it was revised

The first line of quantitative research is not a factor calculation; it is a registry of source, licence, unit, frequency, coverage, publication lag and revision rules. In the 51invest Data Observatory, every indicator keeps a raw-file hash, snapshot, source URL, retrieval method and limits note. This is not bureaucracy: it answers three questions that can silently ruin a backtest. First, was the value actually available on that day (publication lag, first release vs revised vintage)? Second, do two sources measure the same concept consistently (CPI YoY, unemployment and government debt %GDP all differ in definition)? Third, are missing or extreme values genuine gaps, definition changes or data errors?

**Look-ahead bias** often starts at the data stage: backfilling revised final values to dates when they were unknown, using fiscal-year end instead of the release date, or reclassifying historical country groups with today's taxonomy. The right approach is to preserve vintages or, when vintages are unavailable, state this as a research limitation rather than pretending the data was known. Every cleaning decision (winsorising, interpolation, alignment, currency conversion) belongs in the method note and should survive a robustness check under a reasonable alternative.

### 2. Signal: write the hypothesis as a falsifiable rule

A signal is not a pretty chart; it is a reproducible rule: which indicators are inputs, how they are aligned (contemporaneous, lag k, rolling window), what threshold triggers it and when it is invalidated. Write the hypothesis and counterexamples before looking at the data. A common mistake is mistaking a common trend for predictive power: two annual series that both rise over time can correlate strongly while telling us nothing about the next change. At minimum, difference or detrend the series, run sub-period and rolling-window checks, and account for multiple testing—the more combinations tested, the more likely the best one is luck.

The signal stage must separate explanation from prediction: government debt and growth can be contemporaneously correlated without high debt predicting low growth; the current relation between unemployment and inflation drifts across policy regimes and supply shocks. Any claim of "leading" should state the lead-lag convention, sample length, controls and whether it survives out of sample. The guides and research notes in this repository grade pairings as contemporaneous correlation, descriptive only or exploratory lead signal rather than turning correlation into causation.

### 3. Portfolio: weights come from rules, not intuition

Moving from signal to portfolio requires four answers: which assets, how weights are set (equal weight, risk parity, volatility target, mean-variance or another rule), rebalancing frequency and thresholds, and constraints (single-asset caps, asset-class and regional exposure, liquidity). The classic portfolio-stage bias is selecting the sample with future information: backtesting only assets that survived to today, choosing the ex-post best performer, or estimating risk on the full sample and then optimising weights on that same sample.

A reusable discipline is: estimate parameters only in the training window, select in validation, freeze the rule out of sample; write the weight rule as a formula in the documentation; and if the rule does not improve stably on a simple equal-weight benchmark, it is not worth the complexity. A portfolio is not personalised advice: a teaching simulation should state asset assumptions, costs, rebalancing assumptions and that it does not connect to brokerage accounts.

### 4. Risk: start with how the portfolio loses money

Risk is not a single volatility number. Check historical volatility and maximum drawdown, skewness and tails, correlations (including their rise in crises), concentration by asset/class/region, liquidity, leverage and maturity mismatch. X-ray style checks are useful because they unpack a "diversified" portfolio: three of four assets may share a dollar or commodity cycle, and a nominal 25% weight may carry more than 50% FX exposure.

Stress tests should state their scenario source and assumptions—rates up 200bp, commodity prices halved, a 15% currency depreciation, correlations converging to one—and show a rough loss under each. A stress test is not a forecast; it checks whether we understand where losses come from. If the loss cannot be quantified, write "unknown" and list the data needed.

### 5. Execution: costs, timing and tradability

"Fill at the close for the full size" almost never happens. Execution modelling includes commissions and platform fees, bid-ask spreads, market impact (especially small caps, commodity futures roll and FX spreads), taxes, delays (a signal computed after the close can only trade at the next open), suspensions and price limits, lot sizes and rebalancing thresholds. Higher turnover makes cost assumptions more important; many strategies look attractive at zero cost and lose their edge after realistic costs.

Separate tradable instruments from price indices or macro series: the Nasdaq index, Brent spot and exchange rates are not directly investable assets. They can be used in a teaching portfolio if the note says they do not represent implementable returns. Every execution assumption should be an auditable rule, e.g., "signals are computed after the month-end close and executed at the next open with 5bp slippage".

### 6. Backtest: test the process, not hunt for the prettiest curve

A backtest should follow pre-registered rules: sample period, train/validation split, parameter search space, metrics (annual return, volatility, max drawdown, Sharpe, turnover, hit rate and payoff ratio—never only one), benchmarks (equal weight, 60/40, buy-and-hold or same-asset equal weight), and multiple-testing / data-snooping controls. More parameter search increases overfitting risk; use walk-forward testing, in-sample vs out-of-sample comparison, parameter robustness (plateau vs spike), sub-samples and different regimes (crisis, low volatility, rising inflation).

**Overfitting** shows up as sharp performance deterioration under small parameter changes, a strategy that dies after removing a few years or assets, results confined to one historical window, very high Sharpe on very few trades, or an implausibly smooth equity curve. **Trading costs** and look-ahead bias make live results worse than backtests. Report results before and after costs under multiple assumptions, and admit that a backtest is only a limited test of a hypothesis.

### 7. Out-of-sample: lock the data and write the promise first

Out-of-sample is not "keep the last year to check". Before research begins, decide which data is locked, when it may be opened, what may be adjusted (usually bug fixes only, not the rule) and how it will be judged. If the out-of-sample result is poor, the right response is to record the failure and analyse why—not to change parameters and "validate" again. If research must restart, treat that out-of-sample period as new training data and find a fresh holdout.

**A backtest is not a forecast.** It answers whether a rule would have lost money, how much, and where returns came from under a historical sample and stated assumptions—not what will happen next. Macro regimes, rates, policy and market structure change, and historical correlations or premia can disappear. Use backtests for risk communication and process discipline, not return promises. When publishing, state data sources, licences, sample period, cost assumptions, look-ahead controls, overfitting checks and unresolved problems.

### Minimum checklist

1. Every series has source, licence, unit, frequency, publication lag and revision notes; keep raw files and snapshot hashes.
2. The signal hypothesis is falsifiable with alignment and lag conventions plus counterexamples; separate correlation from prediction.
3. Weights, rebalancing and constraints are written as rules; parameters are estimated in training only and frozen out of sample.
4. Risk covers volatility, drawdowns, tails, correlations, concentration and stress scenarios.
5. Execution includes costs, timing, slippage and tradability; never pass off a price index as an investable portfolio.
6. The backtest reports multiple testing, overfitting signs, turnover and cost sensitivity; pre-register before opening the holdout.
7. State clearly: method education, not a return forecast or personalised investment advice; history is not a guarantee.
