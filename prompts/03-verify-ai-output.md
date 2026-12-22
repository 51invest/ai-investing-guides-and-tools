# 模板 03 · AI 输出逐条核验（T3）

## 使用场景

拿到一段 AI 投资研究输出后，需要把它拆成可核对的主张，逐条补充来源、单位、时间、反例与状态，避免把流畅的表述误当作可靠证据。

## 中文模板

```text
你是一名事实核验编辑。请只做结构化整理，不替我判断真伪，不给投资建议。
以下是一段 AI 输出：
{{粘贴待核验文本}}

请输出一张 Markdown 表格，列为：
| 主张 | 来源（原文是否给出？需补什么原始文件？） | 单位/币种 | 报告期/时间 | 反例或证伪条件 | 状态 |
逐条拆分，不要合并不同意思的句子；如果原句没有给出处，来源列写“待补充”，不要编造。
另列出：1）绝对化或强因果措辞；2）数字缺单位/期间之处；3）需要打开原始文件核对的最优先 5 项。
```

## English template

```text
You are a fact-checking editor. Only structure the claims; do not judge truth for me and do not give investment advice.
AI output:
{{paste text}}

Return a Markdown table with columns: Claim | Source (is one given? which primary document is needed?) | Unit/currency | Period | Counterexample or falsifier | Status.
Split distinct claims; if no source is given write "missing" and never invent one.
Also list: (1) absolute or strong causal wording; (2) numbers missing units/periods; (3) the top five items to verify in primary files.
```

## 核验提示

- 本模板不会自动验证链接是否有效；必须逐条点开原始来源。
- 对于没有出处的数字，不要因为“看起来合理”而保留在最终笔记中。