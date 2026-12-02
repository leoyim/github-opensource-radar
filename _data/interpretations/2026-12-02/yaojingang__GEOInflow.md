---
date: 2026-12-02
repo: yaojingang/GEOInflow
category: data
categoryLabel: 数据 / 数据库
rating: 3.5
language: TypeScript
stars: 889
starGain: 4
url: https://github.com/yaojingang/GEOInflow
tags: [ai-analytics, geo, mit, postgresql, self-hosted, web-analytics]
generatedAt: 2026-12-02T02:10:39.822Z
---

# yaojingang/GEOInflow · 项目解读

> **一句话**：在 AI 搜索时代，先弄清谁在抓你的站、哪些页面从没被看过。

| 指标 | 值 |
| --- | --- |
| 分类 | 数据 / 数据库 |
| 评分 | 🌟🌟🌟🌗 3.5 / 5.0 |
| 语言 | TypeScript |
| 星标 | 889 |
| 今日新增 | +4 |
| 仓库 | https://github.com/yaojingang/GEOInflow |

## 1. 它解决什么问题

传统网站分析回答「人来没来」，但生成式引擎的流量来自爬虫与引用。GEOInflow 把访客、AI 搜索引荐、服务器抓取日志与内容清单放进同一个上下文，用来回答：哪些 AI 爬虫来过、抓了哪些页、哪些重要页面从未被抓、哪些请求失败、AI 渠道带来多少转化。

## 2. 为什么是现在

37 天 889 星、267 fork（30% 的 fork 率），说明「GEO」已经从概念进入实操阶段。自托管 + cookieless 默认，也符合国内团队对数据落地的现实要求。

## 3. 关键能力

- AI 爬虫识别与用途分类，抓取活跃度与内容覆盖对照
- 以证据方式排查访问问题（哪个 UA、哪个路径、什么状态码）
- AI 引荐来源与转化归因，接业务结果而非只看 PV
- 默认 cookieless，AI 分析默认关闭，可自选模型连接
- GEO Weight（Beta）：基于最近 30 个完整自然日的合格 AI 内容访问，公式公开
- 可选 ClickHouse 卸载历史日志，PostgreSQL 保留源数据

## 4. 架构与实现

自托管服务：PostgreSQL 存源数据与事务，ClickHouse 可选承载历史聚合；采集侧同时支持浏览器埋点与服务器日志导入，分析层把「抓取」与「访问」两条链路对齐到同一站点上下文。

## 5. 上手路径

1. 用 Docker 或手动方式部署 PostgreSQL 与主服务
2. 先接服务器访问日志，确认 AI 爬虫识别是否准确
3. 再接前端埋点，观察引荐与转化链路
4. 需要历史回溯时再启用 ClickHouse，避免过早增加运维面

## 6. 风险与边界

- GEO Weight 仍为 Beta，指标口径可能调整，不宜作为唯一考核依据
- 爬虫识别依赖 UA 与 IP 库，伪装爬虫与 CDN 代理会造成误判
- 自托管意味着日志留存与合规责任自负，需先明确数据保留周期

## 7. 谁该用 / 谁别碰

适合内容站、工具站与 B2B 官网的运营与增长团队，尤其是已经开始收到 AI 引荐流量的站点；不适合没有服务端日志权限的纯第三方托管站点。

## 8. 评分依据

热度增速 **72** · 社区规模 **57** · 更新活跃 **58** · 工程成熟 **80**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **3.5 星**）

**结论**：把「AI 时代的流量」拆成可观测的四件事：谁抓、抓了哪、哪里失败、带来什么结果。指标仍早期，但观测口径已经可用了。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-02 · 依据仓库 README 与 GitHub 元数据</sub>
