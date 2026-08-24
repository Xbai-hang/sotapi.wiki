# 部署指南

本指南从 Telegram Bot 和路由配置开始，完成一个可由 OpenAI-compatible 客户端调用的 SotAPI 实例。Docker Compose 适合作为默认部署方式；本地开发也可以直接运行 Go 进程。

## 部署拓扑

SotAPI 提供两种 Telegram 更新接收方式：

| 模式 | 网络流向 | 基础设施 | 适用环境 |
| --- | --- | --- | --- |
| `polling` | SotAPI 主动连接 Telegram `getUpdates` | 一台可访问 Telegram Bot API 的主机 | 本地开发、IP 部署、VPN 或内网入口 |
| `webhook` | Telegram 主动调用 SotAPI HTTPS URL | 公网域名、可信 TLS 证书、反向代理 | 已有正式 HTTPS 入口的服务器 |

两种模式提供相同的任务投递与回复体验。`telegram.update_mode` 是唯一切换开关，SotAPI 会在启动时同步 Telegram 端的更新配置。

## 准备工作

### 1. 获取源码

```bash
git clone https://github.com/Xbai-hang/sotapi.git
cd sotapi
cp configs/config.example.yaml configs/config.yaml
```

Docker Compose 部署需要 Docker Engine 与 Docker Compose v2。直接运行源码需要 Go 1.27 或更高版本。

### 2. 创建 Telegram Bot

1. 在 Telegram 打开 [@BotFather](https://t.me/BotFather)。
2. 发送 `/newbot` 并按提示创建 Bot。
3. 保存 BotFather 返回的 Bot Token。
4. 用实际回答者的 Telegram 账号打开新 Bot，并发送 `/start`。

新创建的 Bot 可以通过 `getUpdates` 查询会话的 chat ID。请在受信任的终端中替换 `<BOT_TOKEN>`：

```bash
curl --fail --silent --show-error \
  "https://api.telegram.org/bot<BOT_TOKEN>/getUpdates" |
  jq '.result[] | select(.message != null) | {
    chat_id: .message.chat.id,
    username: .message.chat.username
  }'
```

将输出的 `chat_id` 作为用户配置中的 `recipient`。配置文件使用字符串保存该值，群组 chat ID 可以带负号。

### 3. 生成 API Key

```bash
openssl rand -hex 32
```

把生成值写入 `auth.api_keys`，再把同一个值提供给需要调用 SotAPI 的客户端。

## 最小配置

编辑 `configs/config.yaml`：

```yaml
server:
  listen: ":8080"
  base_url: "http://localhost:8080"
  read_header_timeout: 10s
  idle_timeout: 2m
  shutdown_timeout: 10s
  stream_keep_alive: 15s
  max_body_bytes: 1048576

auth:
  mode: api_key
  api_keys:
    - "replace-with-a-random-secret"

request_timeout: 5m
reasoning_template: "A human is thinking about your request."
unanswered_threshold: 3

telegram:
  bot_token: "replace-with-a-telegram-bot-token"
  api_base_url: "https://api.telegram.org"
  update_mode: polling
  drop_pending_updates: false
  poll_timeout: 30s
  retry_interval: 2s

models:
  - id: "sotapi-human"
    pool: "friends"

pools:
  - id: "friends"
    users:
      - "alice"

users:
  - id: "alice"
    channel: "telegram"
    recipient: "123456789"
```

当前路由基线要求每个用户池包含一个真人；多个模型可以引用同一个池。`models[].id` 就是客户端请求中的 `model` 值。

保护本地配置文件：

```bash
chmod 600 configs/config.yaml
```

配置文件已由项目 `.gitignore` 排除。仓库中的 `configs/config.example.yaml` 保留可公开的占位值。

## Docker Compose 部署

### 启动

在仓库根目录执行：

```bash
docker compose up -d --build --wait
```

Compose 会构建 SotAPI 镜像、以只读文件系统启动容器、挂载 `configs/config.yaml`，并等待 `/healthz` 通过。

### 查看状态与日志

```bash
docker compose ps
docker compose logs --tail=100 sotapi
docker compose logs -f sotapi
```

### 端口与绑定地址

默认将容器的 `8080` 发布到宿主机 `0.0.0.0:8080`。可以通过 Compose 环境变量调整：

```bash
SOTAPI_BIND_ADDRESS=127.0.0.1 \
SOTAPI_PORT=8080 \
docker compose up -d --build --wait
```

反向代理部署使用 `127.0.0.1` 绑定；局域网或 VPN 直连可以选择对应的可信网卡地址。

### 更新

```bash
git pull --ff-only
docker compose up -d --build --wait
```

配置变更后执行第二条命令即可重建容器。优雅停止会输出本次进程生命周期内的用户统计：

```bash
docker compose stop
```

## 直接运行 Go 进程

### 校验配置

```bash
go run ./cmd/sotapi config validate --config configs/config.yaml
```

命令以退出码 `0` 完成时，表示字段、Telegram 模式和 model → pool → user 路由图谱均通过校验。

### 启动服务

```bash
go run ./cmd/sotapi --config configs/config.yaml
```

也可以构建独立二进制：

```bash
mkdir -p dist
go build -trimpath -o dist/sotapi ./cmd/sotapi
./dist/sotapi --config configs/config.yaml
```

`SIGINT` 与 `SIGTERM` 会触发优雅退出。服务会在 `server.shutdown_timeout` 内关闭 HTTP Server，并输出用户统计。

## 验证完整闭环

### 1. 健康检查

```bash
curl --fail --silent --show-error \
  http://localhost:8080/healthz
```

`/healthz` 返回 HTTP `200`，供容器、反向代理和负载均衡器执行存活检查。

### 2. 查询模型

```bash
curl --fail --silent --show-error \
  http://localhost:8080/v1/models \
  -H 'Authorization: Bearer replace-with-a-random-secret' |
  jq .
```

响应中的模型 ID 应与 `models[].id` 一致。

### 3. 发起普通请求

```bash
curl --fail --silent --show-error \
  http://localhost:8080/v1/chat/completions \
  -H 'Authorization: Bearer replace-with-a-random-secret' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "sotapi-human",
    "messages": [
      {"role": "user", "content": "请审阅这次发布决定。"}
    ]
  }' |
  jq .
```

Telegram 会出现一条 SotAPI 任务。真人直接使用“回复”功能回答该任务消息，curl 随后收到 `message.reasoning_content` 与 `message.content`。

### 4. 发起流式请求

```bash
curl --no-buffer \
  http://localhost:8080/v1/chat/completions \
  -H 'Authorization: Bearer replace-with-a-random-secret' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "sotapi-human",
    "stream": true,
    "messages": [
      {"role": "user", "content": "请给出你的最终建议。"}
    ]
  }'
```

任务投递成功后，客户端先收到 `delta.reasoning_content`。等待真人期间连接会收到 SSE keep-alive；真人回复后依次收到 `delta.content`、终止分片与 `[DONE]`。

### Telegram 回复规则

- 使用 Telegram 的“回复”功能提交答案。
- 超长任务的任一分片都可以作为回复目标。
- 回复内容使用纯文本，并作为最终 `content` 返回。
- 每个请求接受一次有效回复；超时、取消或完成后保持其终态。

## 配置参考

### 服务与鉴权

| 配置项 | 默认值 | 作用 |
| --- | --- | --- |
| `server.listen` | `:8080` | HTTP 监听地址 |
| `server.base_url` | `http://localhost:8080` | 公开服务地址，并用于派生 webhook URL |
| `server.read_header_timeout` | `10s` | 读取 HTTP Header 的上限 |
| `server.idle_timeout` | `2m` | HTTP keep-alive 空闲上限 |
| `server.shutdown_timeout` | `10s` | 优雅退出等待时间 |
| `server.stream_keep_alive` | `15s` | SSE 等待期注释间隔 |
| `server.max_body_bytes` | `1048576` | 请求体大小上限 |
| `auth.mode` | `api_key` | `api_key` 或 `none` |
| `auth.api_keys` | 空列表 | 允许访问 API 的 Bearer Key |
| `request_timeout` | `5m` | 单次真人请求生命周期上限 |
| `reasoning_template` | 英文默认模板 | 返回到 `reasoning_content` 的固定文本 |
| `unanswered_threshold` | `3` | 连续超时统计阈值 |

`auth.mode: none` 适合由本机、可信 VPN 或已完成上游鉴权的入口调用。公网服务使用 `api_key` 与 HTTPS。

### Telegram

| 配置项 | 默认值 | 作用 |
| --- | --- | --- |
| `telegram.bot_token` | 必填 | BotFather 提供的 Bot Token |
| `telegram.api_base_url` | `https://api.telegram.org` | Telegram Bot API 地址 |
| `telegram.update_mode` | `polling` | `polling` 或 `webhook` |
| `telegram.drop_pending_updates` | `false` | 切换模式时是否清空 Telegram 待处理更新 |
| `telegram.poll_timeout` | `30s` | `getUpdates` 长轮询时长 |
| `telegram.retry_interval` | `2s` | polling 失败后的重试间隔 |
| `telegram.webhook.url` | 从 `server.base_url` 派生 | Telegram 回调的绝对 HTTPS URL |
| `telegram.webhook.secret_token` | webhook 模式必填 | Telegram 回调校验密钥；`auto` 可稳定派生 |

保持 `drop_pending_updates: false` 可以继续处理 Telegram 已排队的更新。运维窗口需要从新队列开始时，可显式设置为 `true`。

### 环境变量覆盖

Viper 使用 `SOTAPI_` 前缀，并把嵌套键转换为下划线。例如：

```bash
SOTAPI_SERVER_LISTEN=:9090 \
SOTAPI_REQUEST_TIMEOUT=10m \
SOTAPI_AUTH_API_KEYS=key-a,key-b \
go run ./cmd/sotapi --config configs/config.yaml
```

`SOTAPI_CONFIG` 可以指定默认配置路径；命令行 `--config` 可以为单次运行选择文件。

## HTTPS webhook 部署

Webhook 模式要求 Telegram 可以访问公网 HTTPS URL。推荐让 SotAPI 监听宿主机回环地址，再由 Nginx 或 OpenResty 终止 TLS。

### 1. 修改 SotAPI 配置

```yaml
server:
  listen: ":8080"
  base_url: "https://sotapi.example.com"

telegram:
  bot_token: "replace-with-a-telegram-bot-token"
  update_mode: webhook
  drop_pending_updates: false
  webhook:
    secret_token: "auto"
```

省略 `telegram.webhook.url` 时，SotAPI 使用：

```text
https://sotapi.example.com/webhooks/telegram
```

特殊代理路径可以显式配置完整 URL。`secret_token: auto` 会从 Bot Token 稳定派生合法的回调密钥；自定义值可使用 1–256 位字母、数字、下划线或连字符。

### 2. 仅绑定宿主机回环地址

```bash
SOTAPI_BIND_ADDRESS=127.0.0.1 \
docker compose up -d --build --wait
```

### 3. 配置 Nginx

```nginx
server {
    listen 80;
    server_name sotapi.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name sotapi.example.com;

    ssl_certificate /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";

        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 360s;
    }
}
```

替换域名与证书路径后，检查并加载配置：

```bash
sudo nginx -t
sudo systemctl reload nginx
```

OpenResty 与面板托管的 Nginx 使用相同的代理指令，并通过各自的服务管理方式重新加载。

### 4. 对齐长请求超时

真人回复通常比普通 HTTP 请求耗时更长。反向代理的读取超时应大于 SotAPI 的 `request_timeout`：

```text
proxy_read_timeout > request_timeout
```

默认 `request_timeout: 5m` 对应推荐 `proxy_read_timeout 360s`。当请求超时设置为 `10m` 时，可以将代理值设置为 `660s` 或更高。

`proxy_buffering off` 会立即转发 SSE 数据与 keep-alive 注释。域名前还有 CDN 或托管网关时，也应确认其单请求时长与流式响应策略覆盖真人等待时间。

## 运行语义

- 每次 API 请求会把完整文本上下文投递到配置的 Telegram 会话。
- 路由解析完成后启动 `request_timeout`，计时范围覆盖 Channel 投递与真人等待过程。
- 客户端断开会取消对应的等待状态。
- 请求进入终态时会释放 Pending 与 Telegram correlation。
- Telegram 中的任务与回复消息保留在原会话历史中。
- 统计保存在进程内，并在优雅退出时写入日志。
- 当前部署拓扑为单进程单实例；进程重启会结束在途请求并重新开始统计。
- 一个 Bot 交由一个 SotAPI 实例管理，可以保持 webhook 与 polling 状态一致。

## 安全清单

- 为公网入口启用 HTTPS。
- 使用随机、高熵 API Key，并按调用方分别分发。
- 将 `configs/config.yaml` 权限设为 `600`，同时保护其备份。
- 把反向代理后的 SotAPI 端口绑定到 `127.0.0.1`。
- 为 SotAPI 使用独立 Telegram Bot，并限制 Bot Token 的接触范围。
- 选择可信真人参与者，并评估完整请求上下文的数据敏感度。
- 轮换 API Key 或 Bot Token 后重启服务，使新配置立即生效。
- 将客户端、反向代理与 CDN 超时统一设置到真人响应窗口之上。

## 故障定位

| 现象 | 检查项 | 处理方式 |
| --- | --- | --- |
| `401` | Authorization Header 与 `auth.api_keys` | 使用 `Bearer <key>`，并确认运行实例加载了对应配置 |
| `404 model_not_found` | 请求 `model` 与 `models[].id` | 使用 `/v1/models` 返回的模型 ID |
| `400 unsupported_request` | 消息内容、候选数与响应格式 | 使用纯文本消息、`n=1` 和文本响应格式 |
| 请求在配置时限到达后返回 `504` | 真人回复方式、recipient、Bot 会话 | 确认真人回复了对应任务消息，检查 SotAPI 与 Telegram 日志 |
| 约 60 秒后出现代理 `504` | Nginx/OpenResty `proxy_read_timeout` | 将代理读取超时提高到 `request_timeout` 之上并重新加载配置 |
| Telegram 收到任务但回复未关联 | 回复目标与消息类型 | 使用 Telegram 的“回复”功能并提交纯文本 |
| polling 出现更新冲突 | 同一 Bot 的消费者数量 | 让该 Bot 由一个 SotAPI 实例负责 |
| webhook 启动校验失败 | URL、证书、专用路径与 secret token | 使用绝对 HTTPS URL 和合法密钥，再运行配置校验 |
| 配置启动失败 | YAML 字段与路由引用 | 执行 `sotapi config validate --config <path>` 获取具体字段错误 |

完成部署后，可以回到[首页](Home.md)查看使用路径，或阅读[架构设计](Architecture.md)了解请求和状态如何流转。
