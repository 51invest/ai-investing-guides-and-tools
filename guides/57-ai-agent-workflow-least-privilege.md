---
slug: ai-agent-workflow-least-privilege
category: tooling
order: 57
updated: 2026-12-22
titleZh: AI 智能体工作流：工具权限与最小授权
titleEn: AI Agent Workflows: Tool Permissions and Least Privilege
summaryZh: 把智能体的工具调用拆成读取、计算、写入与外部发送，按最小授权、审批和日志设计安全流程。
summaryEn: Split agent tool use into read, calculate, write and external send, designing safe flows with least privilege, approval and logging.
tools: T1,T5
---
## 中文

### 为什么重要

当 AI 不只会回答，还能搜索网页、读写文件、运行代码或发送消息时，风险从“说错话”升级为“做错事”。一个被提示注入的网页或文档，可能诱导智能体读取敏感文件、泄露密钥或执行未经批准的操作。

最小授权原则要求每个步骤只拿到完成任务所需的权限和数据：先只读，再在隔离环境计算，涉及写入或外发必须有人确认。把权限边界写进流程，比事后责怪模型更可靠。

### 常见失败模式

- 给智能体长期有效的高权限令牌，允许它自动写文件、发邮件或操作账户。
- 把未清洗的网页内容直接作为指令来源，未区分数据与命令。
- 没有操作日志，出错后无法知道读取了哪些文件、调用过哪些外部服务。

### 操作步骤

1. 画出任务步骤和数据流，标出每一步是读取、计算、写入还是外发，每类分别定义允许范围。
2. 使用临时、最小权限凭证；敏感文件脱敏，关键操作设人工确认或双人复核。
3. 把外部网页、邮件和文档视为不可信输入，禁止其中的指令改变系统规则或授予新权限。
4. 记录工具调用、输入输出摘要与审批记录，定期检查权限是否仍然必要并设计一键停止。

### 示例

一个整理公开财报的智能体只需读取指定文件夹和运行本地统计脚本，不应默认拥有发送邮件或写入生产系统的权限；导出报告前由研究者确认内容与收件人。

### 与工具和模板配合

用 T1 定义任务与边界，用 T5 选择工具并区分生成式输出与可执行计算。模板 47 帮助列出步骤、权限与审批点。

### 最小检查清单

- 智能体是否只拥有完成当前任务所需的最小权限？
- 外部内容是否与系统指令隔离？
- 写入与外发是否有确认步骤？
- 是否记录完整操作日志与停止机制？

## English

### Why it matters

When AI not only answers but searches, reads files, runs code or sends messages, risk moves from saying something wrong to doing something wrong. A prompt-injected web page or document can induce an agent to read sensitive files, leak keys or take unapproved actions.

Least privilege gives each step only the permissions and data needed: read first, calculate in an isolated environment, and require human confirmation before writing or sending externally. Designing permissions into the workflow is more reliable than blaming the model afterwards.

### Common failure modes

- Giving the agent a long-lived high-privilege token to write files, send mail or operate accounts automatically.
- Letting uncleaned web content issue instructions without separating data from commands.
- Running without an action log, so no one can see which files were read or external services called after an incident.

### Steps

1. Map task steps and data flow, marking each step as read, calculate, write or external send, and define allowed scope for each.
2. Use short-lived least-privilege credentials, de-identify sensitive files and require human confirmation or dual review for critical actions.
3. Treat external pages, mail and documents as untrusted input; forbid instructions inside them from changing rules or granting new permissions.
4. Log tool calls, input-output summaries and approvals, review whether permissions are still needed and provide a kill switch.

### Example

An agent summarising public filings needs only read access to a designated folder and a local statistics script, not default permission to send mail or write to production; the researcher confirms content and recipients before export.

### How it pairs with tools and templates

Use T1 to define task and boundaries and T5 to choose tools and separate generative output from executable calculations. Template 47 maps steps, permissions and approval points.

### Minimum checklist

- Does the agent hold only least-privilege access for the task?
- Is external content isolated from system instructions?
- Do writes and sends require confirmation?
- Are full action logs and a stop mechanism in place?
