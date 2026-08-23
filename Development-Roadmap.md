# SotAPI Development Roadmap

> 状态：初步共识<br>
> 更新日期：2026-08-22

## 开发原则

SotAPI 是一个多协议 LLM API Gateway。开发阶段只表示功能的实现顺序，不表示架构也按阶段临时扩张。

在开始实现之前，需要基于已经确认的完整范围完成架构设计。第一阶段即使只实现一种协议和一种 Channel，架构也必须为后续的多协议、多 Channel、在线状态和 fallback 留出扩展能力。

项目中的运行行为应当可配置，并提供可以直接使用的默认值，避免将策略写死。

## 第一阶段：完成核心功能

第一阶段完成后，SotAPI 应当已经具备完整、可用的核心流程，可以由一个人自部署并交给朋友实际使用。第二阶段用于扩展能力和优化体验，而不是补齐无法运行的基本功能。

### API 协议

- 实现 OpenAI Chat Completions API。
- 实现 `GET /v1/models`，允许兼容客户端发现部署者配置的模型。
- 同时支持 `stream=false` 和 `stream=true`。
- 支持文本消息。
- 支持 DeepSeek-style `reasoning_content` 扩展。
- 思考内容使用部署者可配置的固定模板。
- 非流式响应通过 `message.reasoning_content` 返回思考模板，通过 `message.content` 返回真人的正式回答。
- 流式响应通过 `delta.reasoning_content` 返回思考模板，通过 `delta.content` 返回真人的正式回答。
- 第一阶段不实现多模态、Structured Output 和 Tool Calling。

第一阶段只实现 Chat Completions 是开发取舍，不是 SotAPI 的最终协议边界。

### 模型池、用户池与路由

- 支持模型池与真人用户池的多对多映射。
- 多个模型可以映射到同一个用户。
- 第一阶段的每个用户池只包含一个实际回答的 `HumanUser`，因此请求可以直接路由给该用户。
- 第一阶段不实现多用户调度与粘性路由。
- 记录用户的响应、未响应和响应时间等统计信息。
- 单次请求超时后直接结束，不在该请求内部重新选择用户。
- 真人在请求结束后给出的迟到回复无法再交付给原调用方。

### Channel

- 实现 Telegram Channel。
- Telegram 是 SotAPI 长期维护的核心支持渠道，不是临时过渡实现。
- Telegram 负责将请求投递给真人，并将真人回答返回 Gateway。
- Telegram 更新接收支持可切换的 `getUpdates` 长轮询与 HTTPS webhook；本地开发默认使用前者，正式部署推荐后者。
- 第一阶段只实现 Telegram，但 Channel 的项目范围不局限于 IM。

### 使用与部署

- 项目开源并支持自部署。
- 部署者配置 SotAPI 的 `base_url` 和一个或多个 API Key，再将它们提供给朋友使用；也可显式关闭鉴权。
- 调用方可以在兼容的 LLM 客户端或程序中填写 `base_url` 和 API Key 后调用。
- 模型、用户、映射、未响应阈值、超时、思考模板和 Telegram 等运行行为均可配置。
- 第一阶段不实现在线时间、主动上下线状态和 LLM fallback。

### 第一阶段完成标准

一个人能够自部署 SotAPI，将一个或多个模型映射到包含一个 `HumanUser` 的用户池，并把 `base_url` 与 API Key 提供给其他朋友。兼容客户端能够发现模型，并通过 OpenAI Chat Completions 协议发起普通或流式文本请求；请求被投递到该用户的 Telegram，真人回答后，调用方获得兼容的 Chat Completions 响应。

## 第二阶段：扩展性与用户体验优化

第二阶段在完整核心流程之上扩展协议、Channel 和交互能力。

### 多协议

- 增加 OpenAI Responses API 支持。
- 增加 Anthropic Messages API 支持。
- 增加 Gemini 原生 API 支持。
- 继续允许扩展其他 LLM API 协议。
- 为每种协议明确具体的能力兼容范围，而不是笼统宣称完全兼容。

### 多 Channel

- 增加其他 IM Channel。
- 允许不同真人用户使用不同 Channel。
- 允许一个 SotAPI 实例同时使用多个 Channel。
- Web 作为后期辅助 Channel，不属于优先核心流程。
- CLI 属于 SotAPI 的控制面，不是 Channel。

### 多用户调度

- 允许一个用户池包含多个 `HumanUser`。
- 用户选择策略可配置，默认使用随机策略。
- 粘性路由属于调度策略的一部分，不侵入协议层和 Channel。
- 粘性策略可以在真人成功回复后记录已完成上下文的摘要，通过最长前缀匹配将连续请求优先交给同一个用户。
- 前缀匹配失败时直接执行默认选择策略，不为 LLM API 引入有状态会话要求。
- 连续未响应达到可配置阈值后，可以解除粘性并重新选择用户。

### 在线状态与 fallback

- 支持配置真人在线时间。
- 支持用户上线和下线机制。
- 支持无人可用时直接返回不可用。
- 支持 fallback 到部署者配置的 LLM。
- 在线状态、超时和 fallback 行为均可配置。

### 协议能力与交互优化

- 增加常见 AI 厂商模型的预设目录，记录思考、多模态等能力的默认配置。
- 允许部署者覆盖模型预设，或配置任意自定义模型及其能力。
- 增加 Structured Output 支持，降低真人手动遵循输出结构的负担。
- 增加 Tool Calling 支持，降低真人手动组织工具调用格式的负担。
- 增加图片、PDF 等多模态内容支持。
- 多模态能力不能假定所有 Channel 具有相同能力。
- 媒体存储、生命周期、访问方式、大小限制和 Channel 能力差异在架构设计阶段统一考虑。

## 架构设计约束

以下内容是后续架构设计必须覆盖的范围，但本文不规定具体实现：

- 核心流程不能与 Chat Completions 协议强绑定。
- 核心流程不能与 Telegram 强绑定。
- LLM API 协议需要能够独立扩展。
- Channel 需要能够独立扩展。
- 模型池、用户池和调度策略需要支持配置与演进。
- 第一阶段未实现的能力不能因为架构限制而要求整体重写。
