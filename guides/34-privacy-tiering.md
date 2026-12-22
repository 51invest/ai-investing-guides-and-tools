---
slug: privacy-tiering
category: tooling
order: 34
updated: 2026-12-22
titleZh: 隐私分级：把资料分成四级再选工具
titleEn: Privacy Tiering: Classify Data Before Choosing Tools
summaryZh: 把资料按公开、内部、机密与个人敏感四级分类，对应不同的工具与脱敏要求。
summaryEn: Classify material into public, internal, confidential and personal-sensitive tiers, each with its own tool and redaction rules.
tools: T5
---
## 中文

### 四级分类
1. **公开**：已发布数据、公开文章；仍不要混入账户信息。
2. **内部**：未公开经营数据、内部报告；使用机构批准环境，检查留存/训练条款。
3. **机密/受限**：合同、未公开交易、客户信息；默认不上传公共在线 AI。
4. **个人敏感**：账户、持仓明细、身份证件；只使用本地/离线或机构批准环境。

### 脱敏方法
去掉姓名、账号、精确金额、可识别公司名；用比例、区间与类别代替；只上传最小必要片段。

### 边界
脱敏不能保证完全匿名；组合多个字段仍可能识别个人或机构，需谨慎评估。

## English

### Four tiers
1. **Public**: published data and articles; still no account data.
2. **Internal**: non-public operating data or reports; use approved environments and check retention/training terms.
3. **Confidential/restricted**: contracts, unannounced deals, customer data; no public online AI by default.
4. **Personal sensitive**: accounts, position details, IDs; local/offline or institution-approved only.

### Redaction
Remove names, account numbers, exact amounts and identifiable companies; use percentages, ranges and categories; upload only the minimum snippet.

### Boundaries
Redaction is not guaranteed anonymity; combining fields can still identify a person or firm.
