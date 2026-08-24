# 架构设计

> 文档基线：当前核心闭环<br>
> 更新日期：2026-08-24

本文使用 [C4 Model](https://c4model.com/) 描述 SotAPI 的运行边界与组件职责。当前系统是一个自部署的 Go 应用，Protocol、Completion、Routing、Channel 和 Statistics 在同一进程中协作。

## 系统上下文

```mermaid
flowchart LR
    Client["LLM Client<br/>应用、Agent 或兼容客户端"]
    Human["Human<br/>Telegram 用户"]
    Telegram["Telegram Bot API<br/>External System"]

    subgraph Host["Self-hosted Environment"]
        Gateway["SotAPI Gateway<br/>Go Application"]
        Config[("YAML Configuration<br/>Environment Overrides")]
    end

    Client <-->|"OpenAI-compatible<br/>HTTP JSON / SSE"| Gateway
    Config -->|"启动时加载"| Gateway
    Gateway <-->|"sendMessage · getUpdates / webhook"| Telegram
    Human <-->|"任务与回复"| Telegram
```

| 边界 | 职责 |
| --- | --- |
| LLM Client | 提交模型名称与完整消息上下文，消费普通或流式响应 |
| SotAPI Gateway | 鉴权、协议转换、路由、投递、等待、回复关联与统计 |
| YAML Configuration | 定义服务、鉴权、超时、Telegram、模型、用户池与真人 |
| Telegram Bot API | 在 SotAPI 与真人之间传输任务和回复 |
| Human | 阅读任务上下文，并通过回复目标消息提交最终答案 |

## 容器架构

C4 中的 Container 表示可独立运行的应用或数据边界。SotAPI 当前包含一个应用进程和三类进程内状态。

```mermaid
flowchart TB
    subgraph Process["SotAPI · Single Go Process"]
        HTTP["HTTP Server<br/>healthz · models · chat completions · webhook"]
        Core["Completion Core<br/>request lifecycle"]
        Route["Routing Registry<br/>models · pools · users"]
        Channel["Telegram Channel<br/>delivery · updates · correlation"]
        Pending[("Pending Requests")]
        Stats[("Runtime Statistics")]

        HTTP --> Core
        Core --> Route
        Core --> Channel
        Core --> Pending
        Core --> Stats
        Channel --> Core
    end
```

当前运行拓扑为单进程单实例。Pending、Telegram 回复关联和用户统计保存在内存中；进程重启会结束在途请求并重新开始统计。一个 Telegram Bot 对应一个 SotAPI 实例，可以保持更新消费与 webhook 配置的唯一归属。

## 组件架构

```mermaid
flowchart TB
    Bootstrap["Composition Root<br/>cmd/sotapi"]
    Config["Configuration<br/>internal/config"]
    Chat["OpenAI Chat Completions<br/>internal/protocol/openai/chatcompletions"]
    Models["OpenAI Models<br/>internal/protocol/openai/models"]
    Auth["OpenAI Auth<br/>internal/protocol/openai/auth"]
    Completion["Completion<br/>internal/completion"]
    Routing["Routing<br/>internal/routing"]
    Telegram["Telegram<br/>internal/channel/telegram"]
    Stats["Statistics<br/>internal/stats"]

    Bootstrap --> Config
    Bootstrap -.->|"构造与注入"| Chat
    Bootstrap -.->|"构造与注入"| Models
    Bootstrap -.->|"构造与注入"| Completion
    Bootstrap -.->|"构造与注入"| Telegram
    Bootstrap -.->|"构造与注入"| Stats
    Bootstrap -.->|"从配置构建"| Routing

    Chat --> Auth
    Models --> Auth
    Chat --> Completion
    Completion --> Routing
    Telegram -.->|"实现 Deliverer"| Completion
    Stats -.->|"实现 Recorder"| Completion
    Telegram --> Routing
```

### 组件职责

| 组件 | 核心职责 |
| --- | --- |
| Composition Root | 加载配置，构造依赖，注册 HTTP 路由，启动服务并完成优雅退出 |
| Config | 合并默认值、YAML 与 `SOTAPI_*` 环境变量，校验配置和派生 webhook URL |
| OpenAI Auth | 校验 Bearer API Key 或执行显式匿名模式 |
| OpenAI Models | 返回部署者配置的公开模型目录 |
| OpenAI Chat Completions | 校验 HTTP 请求、转换协议 DTO、编码 JSON 与 SSE |
| Completion | 编排路由、Pending 注册、Channel 投递、等待、回复、终态清理与统计 |
| Routing | 保存模型、用户池和真人的不可变映射，并解析请求目标 |
| Telegram | 格式化与分片任务、调用 Bot API、接收更新并解析真人回复 |
| Statistics | 聚合响应、超时、取消、投递失败、连续未响应与平均响应时间 |

`completion` 定义协议无关的请求、响应、流式分片，以及由 Channel 和 Statistics 实现的最小契约。具体协议与具体 Channel 只在 Composition Root 汇合。

## 请求生命周期

```mermaid
sequenceDiagram
    participant Client as LLM Client
    participant Protocol as OpenAI Protocol
    participant Core as Completion
    participant Router as Routing
    participant Channel as Telegram Channel
    participant Human as Human

    Client->>Protocol: Chat Completions request
    Protocol->>Protocol: 鉴权、JSON 与协议范围校验
    Protocol->>Core: 协议无关 Request
    Core->>Router: 按 model 解析真人
    Router-->>Core: Target
    Core->>Core: 注册 Pending request ID
    Core->>Channel: 投递完整文本上下文
    Channel->>Human: 一条或多条任务消息
    opt stream=true
        Core-->>Protocol: reasoning_content
        Protocol-->>Client: SSE reasoning delta
    end
    Human->>Channel: 回复任一任务消息
    Channel->>Core: SubmitReply(request ID, content)
    Core->>Core: 消费一次回复并记录终态
    Core-->>Protocol: Completion Response
    Protocol-->>Client: JSON 或 SSE content + [DONE]
    Core->>Core: 释放 Pending 与 Channel correlation
```

生命周期具有以下稳定语义：

- 每次调用都携带本次处理所需的完整消息上下文。
- 内部请求标识连接 API 等待者与 Telegram 回复。
- 请求完成、超时、客户端取消和投递失败都会进入一个终态。
- 回复以 exactly-once 方式消费；请求关联在终态后释放。
- 超过 Telegram 单条消息长度的任务会按 Unicode 字符分片，每个分片都携带请求标识并可作为回复目标。
- 流式请求在任务投递成功后发送配置的 `reasoning_content`，等待期间发送 SSE keep-alive，真人答案随后作为 `content` 返回。

## 状态模型

Pending 与 Telegram correlation 服务于不同层次：

| 状态 | Key → Value | 生命周期 | 用途 |
| --- | --- | --- | --- |
| Pending Broker | request ID → reply waiter | 单次 Completion 请求 | 唤醒等待中的 API 调用 |
| Telegram Correlation | chat/message ID 或消息页脚 → request ID | 从投递成功到请求终态 | 把 Telegram 回复还原为内部请求 |
| Statistics Store | user ID → outcome counters/latency | 进程生命周期 | 输出真人响应与运行结果统计 |

Telegram 消息会保留在会话历史中；SotAPI 释放的是进程内关联。真人仍可看到任务与回复记录，而已经结束的 API 调用保持终态稳定。

## 编译期依赖方向

主要 Go package 的依赖关系如下：

```text
cmd/sotapi
    -> internal/config
    -> internal/completion
    -> internal/routing
    -> internal/protocol/openai/*
    -> internal/channel/telegram
    -> internal/stats

internal/protocol/openai/chatcompletions
    -> internal/protocol/openai/auth
    -> internal/completion

internal/protocol/openai/models
    -> internal/protocol/openai/auth

internal/channel/telegram
    -> internal/completion
    -> internal/routing

internal/stats
    -> internal/completion

internal/completion
    -> internal/routing
```

依赖规则：

- `cmd/sotapi` 是认识所有具体实现的 Composition Root。
- Protocol DTO 保存在所属协议 package，Channel DTO 保存在所属 Channel package。
- `completion` 通过 `Deliverer` 和 `Recorder` 契约接收外部能力。
- Protocol 与 Channel 分别连接 Completion Contract，并各自演进。
- Go package 按业务能力组织，C4 组件保持逻辑职责表达。
- 共享抽象在第二个真实实现带来共同机制时提取。
- 当前代码使用一个 Go module，部署产物保持为一个进程。

## 配置与路由图谱

配置加载顺序为：

```text
SotAPI defaults < YAML configuration < SOTAPI_* environment overrides
```

启动时会完成两层验证：

1. Config 验证地址、超时、鉴权、Telegram 模式和基础字段。
2. Routing 验证 model → pool → user 引用关系与唯一性。

当前路由图谱允许多个公开模型指向同一个用户池，每个用户池对应一个实际回答的真人。Router 在启动后保持不可变，因此并发请求可以稳定解析到配置目标。

## 演进接口

架构为以下扩展方向保留了明确落点：

- 新 LLM 协议在 `internal/protocol/<name>` 中转换 Completion Contract。
- 新 Channel 实现 Completion 的投递契约，并独立维护传输关联。
- 多用户选择、粘性路由与在线状态进入 Routing Policy。
- fallback 作为 Completion 生命周期中的可配置决策。
- 持久化 Pending、统计和调度状态后，可形成多实例运行拓扑。
- 多模态内容通过协议能力、内部内容模型与 Channel 能力共同协商。

具体里程碑见[开发路线](Development-Roadmap.md)。

## 参考资料

- [C4 Model](https://c4model.com/)
- [C4 Container Diagram](https://c4model.com/diagrams/container)
- [C4 Component Diagram](https://c4model.com/diagrams/component)
