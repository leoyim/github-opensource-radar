---
date: 2026-12-12
repo: D4Vinci/Scrapling
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4
language: Python
stars: 109084
starGain: 166
url: https://github.com/D4Vinci/Scrapling
tags: [ai, ai-scraping, automation, crawler, crawling, crawling-python, data, data-extraction]
generatedAt: 2026-12-12T03:44:41.472Z
---

# D4Vinci/Scrapling · 项目解读

> **一句话**：一个库覆盖从单次请求到整站爬取。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Python |
| 星标 | 109,084 |
| 今日新增 | +166 |
| 仓库 | https://github.com/D4Vinci/Scrapling |

## 1. 它解决什么问题

抓取的实际工作量不在发请求，而在反爬：Cloudflare 挑战、JS 渲染、会话保持、代理轮换、断点续爬，每一样都要单独拼轮子，拼完还要处理它们之间的配合。

## 2. 为什么是现在

789 天 109,084 星、11,488 fork、仅 20 个未结 issue，当日 +166，BSD-3-Clause。近期把三条 AI 接入路径同时铺开——MCP server、Agent Skill 与 CLI，使抓取能力可以直接被 agent 调用。

## 3. 关键能力

- 快速 HTTP 与隐身浏览器共用一套会话接口，同一 spider 内按需路由
- Cloudflare Turnstile 与 Interstitial 处理
- CSS/XPath/文本/正则搜索，自适应元素追踪与相似元素匹配
- 并发 spider：可配并发、每域限速与 AutoThrottle
- 暂停与恢复：crawldir 保存待处理请求与已见 URL
- 导出 JSON/JSONL/CSV，并输出干净 Markdown

## 4. 架构与实现

抓取层与解析层分离：spider 采用 Scrapy 风格的 start_urls 加异步 parse 回调，请求可路由到 HTTP 抓取器或隐身浏览器会话；自适应元素追踪把「选择器失效」从改版问题降级为可恢复问题。

## 5. 上手路径

1. 先用 Fetcher 抓一个 JS 渲染站点，确认渲染与等待策略
2. 把易改版页面的选择器迁到自适应追踪，减少维护
3. 整站爬取时指定 crawldir，Ctrl+C 后可原地续爬
4. 需要给 agent 用时挂 MCP server，而不是让模型拼 curl

## 6. 风险与边界

- 隐身与挑战处理依赖目标站点的当前策略，会随时间失效
- 10.9 万星标与 20 个未结 issue 的组合说明维护响应快，但新站点仍需自行验证
- 大规模爬取的 robots、频率与合规边界由使用者承担
- 浏览器会话的内存占用远高于纯 HTTP 路径

## 7. 谁该用 / 谁别碰

需要稳定抓取管线的数据工程团队，以及为 AI 准备数据的团队。

## 8. 评分依据

热度增速 **82** · 社区规模 **95** · 更新活跃 **62** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：少见地把反爬、并发、断点续爬与 AI 接入收在同一个 API 里。20 个未结 issue 对应 10.9 万星标，维护强度是它真正的资产——这类库的长期价值，取决于作者还愿不愿意跟进站点侧的变化。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-12 · 依据仓库 README 与 GitHub 元数据</sub>
