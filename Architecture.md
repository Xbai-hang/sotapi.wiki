# SotAPI Architecture

> 状态：持续设计<br>
> 更新日期：2026-08-23

本文使用 [C4 Model](https://c4model.com/) 表达架构。Container 图展示可运行应用、配置边界与外部系统；Component 图继续拆解 SotAPI Go 应用内部的职责和依赖。这里的 Container 是 C4 架构术语，不特指 Docker。

## Container Architecture

第一阶段采用单体部署：SotAPI 是一个自部署的 Go 应用，而不是一组微服务。Protocol 和 Channel 是进程内的可替换模块。

```mermaid
flowchart LR
    Client["LLM Client<br/>应用或第三方客户端"]
    Human["HumanUser<br/>Telegram Client"]
    Telegram["Telegram Bot API<br/>External System"]

    subgraph Host["Self-hosted Environment"]
        Gateway["SotAPI Gateway<br/>Go Application<br/>HTTP / SSE / Routing / Channel Orchestration<br/>In-memory Pending / Correlation / Statistics"]
        Config[("Configuration<br/>File / Environment")]
    end

    FutureClient["Other LLM Protocol Clients<br/>Phase 2"]
    FutureChannel["Other Channel Systems<br/>Phase 2"]
    Fallback["LLM Provider<br/>Phase 2 Fallback"]

    Client <-->|"OpenAI Models / Chat Completions<br/>HTTP + JSON / SSE"| Gateway
    Config -->|"startup configuration"| Gateway
    Gateway <-->|"sendMessage · getUpdates / webhook"| Telegram
    Human <-->|"messages and replies"| Telegram

    FutureClient -.->|"Anthropic / Gemini / Responses"| Gateway
    Gateway <-.->|"future Channel"| FutureChannel
    Gateway -.->|"future fallback"| Fallback
```

### Container Responsibilities

- **SotAPI Gateway**：暴露 LLM API、完成协议转换、路由真人、调用 Channel、关联等待中的请求并生成普通响应或 SSE。第一阶段的 Pending、Telegram correlation 和用户统计都是该进程内部状态；重启会释放在途请求并清空统计。
- **Configuration**：保存鉴权模式、API Keys、模型、能力配置、模型池、用户池、Channel、模板和策略配置。
- **Telegram Bot API**：SotAPI 与 `HumanUser` 之间的外部通信系统。更新接收可配置为本地开发常用的 `getUpdates` 长轮询，或生产部署常用的 HTTPS webhook；两种模式互斥。

## Component Architecture

下图描述单个 SotAPI Go 进程内部的逻辑组件。C4 Component 用于表达职责，不与 Go package 一一对应，也不要求建立 `domain/app/adapter` 式目录层级。Go package 按业务能力组织，所有具体实现由 `cmd/sotapi` 组装。

```mermaid
flowchart TB
    subgraph Gateway["SotAPI Gateway · Go Process"]
        Bootstrap["Composition Root<br/>cmd/sotapi"]
        ConfigLoader["Config<br/>internal/config"]

        subgraph Protocols["LLM Protocols"]
            OpenAI["OpenAI API<br/>Models · Chat Completions · auth · JSON/SSE<br/>internal/protocol/openai/*"]
            FutureProtocol["Future Protocol Packages"]
        end

        subgraph Capabilities["Business Capabilities"]
            Completion["Completion<br/>contract · lifecycle · pending · reasoning<br/>internal/completion"]
            Routing["Routing<br/>models · users · pools · policies<br/>internal/routing"]
            Stats["Statistics<br/>response · timeout · latency<br/>internal/stats"]
        end

        subgraph Channels["Human Channels"]
            Telegram["Telegram<br/>delivery · polling/webhook updates · correlation · reply parsing<br/>internal/channel/telegram"]
            FutureChannel["Future Channel Packages"]
        end
    end

    Bootstrap --> ConfigLoader
    Bootstrap -.->|"constructs and injects"| Completion
    Bootstrap -.->|"constructs and registers"| OpenAI
    Bootstrap -.->|"constructs and injects"| Telegram
    Bootstrap -.->|"constructs and injects"| Stats
    Bootstrap -.->|"builds from config"| Routing

    OpenAI --> Completion
    FutureProtocol -.-> Completion
    Completion --> Routing
    Telegram -->|"reply callback"| Completion
    FutureChannel -.->|"reply callback"| Completion
    Telegram -.->|"satisfies completion delivery contract"| Completion
    FutureChannel -.->|"satisfies completion delivery contract"| Completion
    Stats -.->|"satisfies completion recorder contract"| Completion
```

### Component Boundaries

- **Completion** 保存协议无关的请求和响应，并编排注册 Pending、路由、投递、等待、回复、超时、取消和统计这一完整生命周期；它不维护聊天会话。
- **Routing** 保存模型能力、真人用户、用户池、模型绑定与选择策略。`completion` 可以直接依赖它的具体类型；只有出现真实替换需求时才抽取接口。
- **Protocol package** 只理解外部 HTTP、认证和协议 DTO，负责转换内部 Completion Contract，并编码普通响应或 SSE。
- **Channel package** 把内部任务格式化为具体 Channel 消息，维护传输侧消息标识与内部请求标识的关联，再把真人回复交回 `completion`。
- **Statistics** 记录响应、未响应和耗时。需要替换存储实现时，由使用方定义最小记录接口。
- **Composition Root** 是唯一同时认识配置、核心能力和所有具体集成的位置。

`completion` 中的 Pending 与 Telegram correlation 不是同一个状态：前者保存请求等待者，后者只保存 Telegram 消息标识到内部请求标识的映射。

## Compile-time Dependency Direction

主要 Go package 的编译期依赖为：

```text
cmd/sotapi
    -> internal/config
    -> internal/completion
    -> internal/routing
    -> internal/protocol/*
    -> internal/channel/*
    -> internal/stats

internal/protocol/openai/chatcompletions
    -> internal/completion

internal/protocol/openai/models
    -> internal/protocol/openai/auth

internal/channel/telegram
    -> internal/completion

internal/stats
    -> internal/completion（仅在实现其记录接口时）

internal/completion
    -> internal/routing

internal/routing
    -> Go standard library only

internal/config
    -> Viper

cmd/sotapi
    -> Cobra
```

约束：

- Protocol 与 Channel package 之间不互相引用。
- `completion` 不引用 OpenAI、Telegram 或具体存储实现。
- 默认使用具体类型；确有替换或测试隔离需求时，接口由使用方定义并保持最小。
- 不创建覆盖所有协议或 Channel 的万能注册接口；第二个实现出现后再提取重复机制。
- OpenAI DTO 只存在于 OpenAI package；Telegram DTO 只存在于 Telegram package。
- `cmd/sotapi` 只负责启动、依赖组装，以及在 webhook 模式挂载回调路径；Telegram package 自己负责更新模式切换、注册和解析，不把 Bot API 细节泄漏给 Protocol 或 Completion。
- 第一阶段使用一个 Go module，不为 Protocol、Channel 或核心能力分拆独立 Go module。
- 不为尚未实现的第二阶段能力创建空 package 占位。
- Pending 与 Telegram correlation 使用内存状态，因此第一阶段不支持多实例水平扩展。

## Sessionless Request Boundary

每次 LLM API 请求携带本次调用所需的消息上下文。SotAPI 不维护聊天会话，但在请求完成前会维护 Pending 等临时状态。系统为尚未结束的请求生成内部请求标识，让 Telegram 回复能够找到对应的等待者；请求完成、断开或超时后，该临时关联必须以 exactly-once 语义释放。

## Model Profiles and Presets

对外模型名称由部署者配置。Model Registry 将显式模型配置、模型预设和系统默认值合并成最终能力描述：

```text
explicit model configuration > model preset > SotAPI default
```

能力描述包括思考内容、多模态、Tool Calling 和 Structured Output 等。第一阶段只使用文本能力，以及可配置的固定思考模板；OpenAI Chat Completions package 将思考内容编码为 DeepSeek-style `reasoning_content`。

## Sticky Routing

粘性路由是 Routing Policy 的可选实现，不是会话系统。阶段一的用户池只有一个实际回答的 `HumanUser`，因此直接路由，不实现粘性。

后续可以在真人成功回复后记录“已完成上下文摘要到 `HumanUser`”的映射。新请求包含既有完整上下文时执行最长前缀匹配；命中则沿用原用户，未命中则执行默认路由策略。客户端裁剪或修改上下文只会导致重新路由，不改变 LLM API 的无会话语义。

## References

- [C4 Model](https://c4model.com/)
- [C4 Container Diagram](https://c4model.com/diagrams/container)
- [C4 Component Diagram](https://c4model.com/diagrams/component)
