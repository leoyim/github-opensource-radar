---
date: 2026-12-16
repo: apache/shenyu
category: backend
categoryLabel: 后端 / 云原生
rating: 4.5
language: Java
stars: 8964
starGain: null
url: https://github.com/apache/shenyu
tags: [api-gateway, dubbo-proxy, grpc-proxy, http-proxy, reactor-java, sofa-proxy, spring-cloud-proxy]
generatedAt: 2026-12-16T02:25:29.748Z
---

# apache/shenyu · 项目解读

> **一句话**：插件链驱动的 Java API 网关，把代理、治理与 AI 流量接入同一层。

| 指标 | 值 |
| --- | --- |
| 分类 | 后端 / 云原生 |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | Java |
| 星标 | 8,964 |
| 今日新增 | — |
| 仓库 | https://github.com/apache/shenyu |

## 1. 它解决什么问题

微服务环境中 API 入口需要同时处理协议转换、鉴权、限流与流量治理；不同框架与协议各自为政，统一治理成本高。

## 2. 为什么是现在

3,080 天 8,964 星、3,137 fork，Apache-2.0。作为 Apache 顶级项目持续迭代，插件体系已扩展到 AI 代理与 MCP Server，可覆盖大模型调用治理场景。

## 3. 关键能力

- 有序插件链与选择器/规则匹配，支持自定义 Java、SPI 与 WASM 插件
- 支持 HTTP、Spring Cloud、WebSocket、Dubbo、gRPC 与 MQTT 等协议
- 多注册中心与配置同步：Nacos、ZooKeeper、etcd、HTTP 长轮询等
- WAF、签名、鉴权、负载均衡、限流与熔断（Resilience4j、Sentinel）
- 缓存、重定向与请求/响应改写
- AI 代理、提示词处理、令牌限制、敏感词过滤与 MCP Server 插件

## 4. 架构与实现

流量进入网关后按选择器与规则匹配进入插件链，各插件按序处理请求与响应。配置由 ShenYu Admin 统一存储并分发到网关副本，副本从本地缓存读取规则。平台支持集群部署与多种注册发现方式，协议转换与后端代理由对应插件完成。

## 5. 上手路径

1. 用官方 Docker 示例启动 Admin、网关与示例服务，验证一次请求
2. 按文档接入注册中心，观察服务与规则下发
3. 从鉴权与限流插件开始逐步启用，每加一层都压测一次
4. 启用 AI 代理或 MCP 插件前单独评估提示词与日志脱敏
5. 生产环境为 Admin 与网关配置高可用与配置备份

## 6. 风险与边界

- 组件较多，Admin、注册中心与同步方式需要成套维护与监控
- 插件顺序会影响行为与性能，调整后必须回归测试
- 历史文档与版本混合，需以当前版本的官方文档为准
- 开启 AI 代理会接触提示词与模型流量，需做好数据合规

## 7. 谁该用 / 谁别碰

需要统一 API 治理与多协议网关的 Java 后端与平台团队，以及希望治理大模型调用的架构师。

## 8. 评分依据

热度增速 **94** · 社区规模 **78** · 更新活跃 **76** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：插件化网关的典型代表，AI 与 MCP 插件扩展了适用面；引入成本主要在配套运维，建议从最小链路逐步启用。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-16 · 依据仓库 README 与 GitHub 元数据</sub>
