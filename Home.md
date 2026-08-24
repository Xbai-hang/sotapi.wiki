# SotAPI

> An LLM API, powered by actual humans.

SotAPI 将真人的判断力接入 OpenAI-compatible API。应用照常发起 Chat Completions 请求，SotAPI 把完整文本上下文投递到 Telegram；真人回复后，调用方收到标准 JSON 或 SSE 响应。

```mermaid
sequenceDiagram
    participant App as LLM Client
    participant API as SotAPI
    participant TG as Telegram
    participant Human as Human

    App->>API: POST /v1/chat/completions
    API->>TG: 投递模型名称与消息上下文
    TG->>Human: 展示待回答任务
    Human->>TG: 回复任务消息
    TG->>API: 回传真人答案
    API-->>App: Chat Completion JSON / SSE
```

## 现在可以做什么

- 通过 `POST /v1/chat/completions` 发起普通或流式文本请求。
- 通过 `GET /v1/models` 发现部署者配置的模型名称。
- 使用一个或多个 Bearer API Key 保护模型目录与 Completions 接口。
- 将多个模型映射到各自的真人与 Telegram 会话。
- 在 `polling` 与 `webhook` 两种 Telegram 更新模式之间选择。
- 为响应、超时、取消和投递结果记录进程内统计。
- 使用 Go、Docker Compose 和 HTTPS 反向代理完成自部署。

当前实现聚焦文本 Chat Completions：支持 `system`、`developer`、`user`、`assistant` 消息，以及 DeepSeek-style `reasoning_content`。协议、Channel、调度和多模态能力的演进计划集中记录在[开发路线](Development-Roadmap.md)中。

## 适合探索的场景

- 把专家判断嵌入现有 AI 应用或自动化流程。
- 为高价值请求建立人工确认节点。
- 让真人参与内容审核、事实确认、客服响应与决策辅助。
- 研究 Human-as-a-Model 的产品形态与交互体验。

## 开始使用

1. 阅读[项目介绍](Project-Introduction.md)，了解 Human-as-a-Model 的工作方式。
2. 按照[部署指南](Deployment.md)创建 Telegram Bot、配置路由并启动 SotAPI。
3. 在客户端中填写部署地址、API Key 和模型名称。
4. 从客户端发起请求，再由真人直接回复 Telegram 中对应的任务消息。

## Wiki 导航

| 页面 | 内容 |
| --- | --- |
| [项目介绍](Project-Introduction.md) | 项目定位、核心价值、使用场景与信任边界 |
| [部署指南](Deployment.md) | Telegram、配置、Docker Compose、HTTPS 与运维 |
| [架构设计](Architecture.md) | C4 视图、组件职责、请求生命周期与状态模型 |
| [开发路线](Development-Roadmap.md) | 已交付基线、后续里程碑与验收目标 |

项目源码与问题跟踪位于 [Xbai-hang/sotapi](https://github.com/Xbai-hang/sotapi)。
