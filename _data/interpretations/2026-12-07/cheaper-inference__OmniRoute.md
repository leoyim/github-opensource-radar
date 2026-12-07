---
date: 2026-12-07
repo: cheaper-inference/OmniRoute
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4
language: TypeScript
stars: 92639
starGain: 221
url: https://github.com/cheaper-inference/OmniRoute
tags: [a2a, ai-agents, ai-gateway, anthropic, claude, claude-code, cline, codex]
generatedAt: 2026-12-07T01:51:53.285Z
---

# cheaper-inference/OmniRoute · 项目解读

> **一句话**：把几十家免费额度拼成一个端点，按配额决定这一枪打哪儿。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | TypeScript |
| 星标 | 92,639 |
| 今日新增 | +221 |
| 仓库 | https://github.com/cheaper-inference/OmniRoute |

## 1. 它解决什么问题

免费模型额度分散在几十家供应商，各有速率与到期时间；手工切换既费神，又容易在关键时刻撞上限。

## 2. 为什么是现在

供应商数量与免费档位都在快速增加，路由本身成了可以独立存在的产品。297 天 92,639 星、1,147 个未结 issue。

## 3. 关键能力

- 412 家供应商、59 家有免费额度、278 个免费模型，统一 OpenAI 兼容入口
- 组合策略：auto 自动拼链，expiry-first 优先消耗快过期的配额
- 账号分级 Preferred / Normal / Reserve / Excluded，失败自动落兄弟账号
- 配额追踪、响应缓存、提示词压缩，密钥在本地加密
- 可接 Claude Code、Codex、Cursor、Cline、Copilot 等客户端

## 4. 架构与实现

请求进入后先规范化成 OpenAI 格式，再按组合策略选出候选链，逐跳尝试并记录每家的配额消耗与延迟；命中缓存直接返回，未命中才走上游。密钥只在本地解密，路由决策在进程内完成，因此它更像本地调度器而不是中转服务。

## 5. 上手路径

1. 先用 auto 组合跑通一次请求，确认密钥与配额读取正常
2. 再建一条显式组合，把主力与备用账号分开
3. 打开配额面板观察一周，按实际消耗调整策略
4. 对关键任务固定模型，不要完全依赖自动路由

## 6. 风险与边界

- 免费额度由各家控制，随时可能收紧或取消
- 各供应商条款不同，路由合规性需逐家确认
- 1,147 个未结 issue，供应商适配的长尾问题较多
- 自动回退可能让同一请求落到能力差异很大的模型上

## 7. 谁该用 / 谁别碰

适合在多个免费或低价额度之间调度、且能接受质量波动的个人开发者。对输出稳定性有硬要求的团队应固定供应商。

## 8. 评分依据

热度增速 **74** · 社区规模 **94** · 更新活跃 **78** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它把额度管理做成了调度问题，工程上很实在；但它优化的是成本而不是质量，用之前先想清楚哪些请求不能降级。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-07 · 依据仓库 README 与 GitHub 元数据</sub>
