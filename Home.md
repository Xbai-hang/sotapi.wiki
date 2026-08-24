## Sotapi

The State-of-the-Art (SOTA) API — powered by humans. SotAPI 是一个真人驱动的 LLM Gateway，将调用方发起的 LLM 调用请求转接给 IM 软件，然后由真人扮演 LLM 的角色来回复调用方。

这是一个趣味 >> 实际用途的项目，当前功能 TOOD 清单：

- [x] 支持工具调用（由 agent 设计方决定协议，是否遵守看真人 LLM）
- [ ] 支持自部署
- [ ] 支持多种 LLM Endpoint 协议
- [ ] 支持多 IM
- [ ] 支持多模态
- [ ] ....

> An LLM API, powered by actual humans.


```
简单说明一下，sotapi 本质上是一个 funny 项目。

源自 douyin 看到一个博主把自己变成了 LLM 被调用者

然后就分析了一下，user -> api gateway -> im -> 博主 这个链路，觉得很有趣，并且把这个项目打磨下去应该能做出来不少东西

于是有了 sota api => sotapi

人类就是最好的 sota 模型不是吗？
```

## Wiki 目录

- [项目介绍](Project-Introduction.md)
- [开发路线](Development-Roadmap.md)
- [架构设计](Architecture.md)
- [部署指南](Deployment.md)
