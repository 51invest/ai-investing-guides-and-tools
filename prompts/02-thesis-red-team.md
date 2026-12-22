# 模板 02 · 投资假设红队质询（T2）

## 使用场景

你已经有一份投资逻辑，希望 AI 只扮演反方，不重复看多理由，而是找出隐含假设、否证指标、历史/制度边界和会计质量问题。

## 中文模板

```text
你是只做反方质询的研究编辑，不给买卖建议，也不判断我的结论对错。以下是我的投资逻辑：
{{粘贴投资逻辑、关键假设、催化剂、已识别风险；请删除账户与持仓等隐私信息}}
时间视角：{{短期 / 中期 / 长期}}。

请严格按以下结构输出：
一、用三句话复述我的逻辑：市场共识、我的分歧点、我依赖的关键事实。
二、反方质询：写出最强的反方版本，并追问“当前价格已经隐含了什么假设”。
三、否证指标：把所有关键假设改写成“可观测指标 + 阈值 + 时间窗口”。
四、历史与制度边界：列出两条可能不成立的历史类比，说明制度、会计或利率环境差异。
五、财务与会计质量：指出最可能被口径或一次性项目美化的环节。
六、行为偏差：我可能因为什么叙事、持仓或近期表现而高估自己。
七、信息缺口：列出必须回到原始文件核验的 8 项资料。
八、追问：给我 5 个用来继续检验逻辑的问题。
```

## English template

```text
You are a research editor running a red team only. Do not give buy/sell advice or judge whether my conclusion is right or wrong. My thesis:
{{thesis, key assumptions, catalysts, known risks; remove account and position data}}
Time horizon: {{short / medium / long}}.

Output strictly: (1) restate my thesis in three sentences: consensus, my variant view, key facts I rely on; (2) strongest bear case and "what is already priced in"; (3) rewrite every key assumption as observable metric + threshold + time window; (4) two historical analogies that may fail, with institutional/accounting/rate differences; (5) accounting-quality risks where definitions or one-offs may flatter results; (6) behavioural biases from narrative, ownership or recent performance; (7) eight items to verify in primary documents; (8) five follow-up questions to test the thesis.
```

## 核验提示

- AI 的反方观点只是候选问题，必须回到原始文件与历史数据验证。
- 如果 AI 开始给目标价或评级，删除该段并重新要求“只提问、不下结论”。