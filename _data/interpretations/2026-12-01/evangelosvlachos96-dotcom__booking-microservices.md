---
date: 2026-12-01
repo: evangelosvlachos96-dotcom/booking-microservices
category: backend
categoryLabel: 后端 / 云原生
rating: 3
language: C#
stars: 489
starGain: null
url: https://github.com/evangelosvlachos96-dotcom/booking-microservices
tags: [cqrs, docker, domain-driven-design, dotnet, event-driven-architecture, event-sourcing, eventstoredb, grpc]
generatedAt: 2026-12-01T02:05:03.676Z
---

# evangelosvlachos96-dotcom/booking-microservices · 项目解读

> **一句话**：一份把微服务的「难的那几处」都写出来的示例。

| 指标 | 值 |
| --- | --- |
| 分类 | 后端 / 云原生 |
| 评分 | 🌟🌟🌟 3.0 / 5.0 |
| 语言 | C# |
| 星标 | 489 |
| 今日新增 | — |
| 仓库 | https://github.com/evangelosvlachos96-dotcom/booking-microservices |

## 1. 它解决什么问题

微服务教程通常停在「拆成几个服务、互相调 HTTP」。真正让人踩坑的是另一批问题：消息重复投递怎么办、读写模型怎么分、跨服务契约变了怎么发现、分布式调用怎么观测。这些在示例项目里经常被跳过。

## 2. 为什么是现在

.NET 10 与 Aspire 把本地编排、服务发现与可观测性做成默认能力，让「一套可本机跑起来的完整微服务」第一次不用靠一堆脚本维系；Wolverine 之类库也把收件箱/发件箱做成了配置项。

## 3. 关键能力

- 垂直切片架构：一个请求对应一个自包含目录
- CQRS（MediatR）加验证与日志管线行为
- Booking 写侧用 EventStoreDB 做事件溯源
- Wolverine 的幂等收件箱与至少一次投递发件箱
- PostgreSQL 写模型、MongoDB 读模型，gRPC 做内部调用
- 单元、集成、端到端与 PactNet 契约测试
- OpenTelemetry + Jaeger + Prometheus + Grafana 全链路观测
- Aspire、Docker Compose、Kubernetes 三种启动方式

## 4. 架构与实现

按业务边界拆成独立服务，每个服务自带数据库；同步调用走 gRPC，异步走 RabbitMQ，一致性靠收件箱/发件箱保证；网关用 YARP 统一入口，身份由 IdentityServer 集中签发。观测性不是附加项，而是把 trace、metric 与日志在一开始就接进管线。

## 5. 上手路径

1. 先用 Aspire 在本机起全套，确认依赖服务能拉起
2. 从 Booking 服务的写侧读起，理解事件溯源与读模型如何同步
3. 把契约测试跑一遍，看清服务间协议是如何被约束的
4. 部署到 k8s 前先改掉示例里的镜像命名空间

## 6. 风险与边界

- 技术栈覆盖面极广，作为学习材料容易一次吸收过多
- 示例性质明显：fork 仅 2 个，缺少真实业务压力下的验证
- 依赖多个中间件，本地资源占用高
- 仓库自 2026-09 后未再更新，依赖版本会逐渐落后

## 7. 谁该用 / 谁别碰

准备把单体拆成微服务、或需要一份可对照的架构范本的 .NET 团队；以及正在准备架构面试与设计评审的工程师。

## 8. 评分依据

热度增速 **88** · 社区规模 **42** · 更新活跃 **0** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **3.0 星**）

**结论**：它的价值是「把难处都摆出来」：收件箱、发件箱、读写分离、契约测试、可观测性，一个不落。别把它当库用——它是教科书式的示例，读结构比跑起来收益更大。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-01 · 依据仓库 README 与 GitHub 元数据</sub>
