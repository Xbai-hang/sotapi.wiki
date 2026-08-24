# 项目介绍

> An LLM API, powered by actual humans.

## 项目定义

SotAPI 是一个开源、自部署的 Human-as-a-Model Gateway。它把真人放在 LLM API 接口之后，让应用能够通过熟悉的模型调用方式获得真人回答。

名称来自 **State-of-the-Art API**：当任务需要经验、语境、判断或责任感时，真人本身就是一种值得被软件调用的智能资源。SotAPI 既是一个可以运行的工具，也是一场关于“模型接口背后可以是谁”的趣味实验。

## Human-as-a-Model 如何工作

一次请求经历以下过程：

1. 调用方提交模型名称和完整消息上下文。
2. SotAPI 根据模型、用户池与真人配置解析投递目标。
3. Channel 将任务转换为真人易读的消息并投递到 Telegram。
4. 真人使用 Telegram 的“回复”功能提交最终答案。
5. SotAPI 将答案编码为 Chat Completions JSON 或 SSE，返回原调用方。

调用方使用统一 API；部署者掌握参与者、路由、超时、鉴权和通信渠道。这个分工让真人能力可以直接进入现有 LLM 客户端、Agent 和自动化工作流。

## 核心价值

### 标准接口

OpenAI-compatible 端点让现有客户端只需配置 `base_url`、API Key 和模型名称即可接入。普通响应与流式响应采用相同的请求生命周期。

### 显式路由

模型名称由部署者定义，并映射到用户池与具体真人。业务侧看到的是稳定的模型标识，SotAPI 负责把请求送到正确的 Channel 地址。

### 真人判断

真人能够综合经验、上下文和现实约束，适合处理需要审慎判断、事实确认或明确责任人的任务。

### 自部署控制

部署者控制 API Key、Telegram Bot、真人参与者、请求超时和运行环境。配置文件清晰描述整个运行图谱，便于审计和迁移。

### 清晰的请求生命周期

每个请求拥有独立标识和等待状态。完成、超时、取消与投递失败都会进入明确的终态，并释放回复关联。

## 典型场景

| 场景 | SotAPI 提供的连接方式 |
| --- | --- |
| 专家咨询 | 把领域专家映射为特定模型名称，供应用按需调用 |
| 人工确认 | 在发布、审批或高风险动作之前获取真人结论 |
| 事实核验 | 将需要现实世界确认的问题投递给指定参与者 |
| 内容审核 | 让真人通过标准 Completion 接口返回审核意见 |
| 客服响应 | 把现有 AI 客户端连接到实际服务人员 |
| Agent 协作 | 让自动化流程把关键节点升级给真人处理 |

这些场景共享同一个核心：软件发出结构化请求，真人通过日常通信工具回答，结果再回到原工作流。

## 当前交付基线

| 维度 | 当前实现 |
| --- | --- |
| LLM 协议 | OpenAI Chat Completions 与 Models |
| 内容类型 | 文本消息 |
| 响应方式 | 普通 JSON、SSE 流式响应、等待期 keep-alive |
| 思考字段 | DeepSeek-style `reasoning_content`，内容由部署者配置 |
| Channel | Telegram Bot API |
| 更新接收 | `getUpdates` 长轮询或 HTTPS webhook |
| 路由 | 模型 → 单真人用户池 → Telegram 会话 |
| 运行状态 | 进程内 Pending、回复关联与统计 |
| 部署方式 | Go 进程或 Docker Compose |

下一阶段将沿协议、Channel、多用户调度、在线状态、fallback、结构化输出和多模态等方向扩展，详见[开发路线](Development-Roadmap.md)。

## 数据与信任边界

SotAPI 会把每次请求的完整文本上下文发送到配置的 Telegram 会话。部署者应选择可信参与者，评估请求中的敏感信息，并保护以下凭证：

- SotAPI Bearer API Key；
- Telegram Bot Token；
- webhook secret token；
- 包含上述值的本地配置文件与备份。

公网入口使用 HTTPS，反向代理与客户端超时应覆盖真人响应所需的等待时间。具体配置见[部署指南](Deployment.md)。

## 设计方向

SotAPI 围绕三个稳定边界持续演进：

- **Protocol**：理解外部 LLM API，并转换协议无关的 Completion Contract。
- **Completion**：管理路由、投递、等待、回复和终态统计。
- **Channel**：连接真人使用的通信系统，并维护传输消息与请求的关联。

这三个边界让新协议、新 Channel 和新调度策略可以独立加入。完整结构见[架构设计](Architecture.md)。
