---
date: 2026-12-11
repo: Graphify-Labs/graphify
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4.5
language: Python
stars: 159548
starGain: 453
url: https://github.com/Graphify-Labs/graphify
tags: [ai-agents, antigravity, ast, claude-code, code-analysis, code-search, codex, cursor]
generatedAt: 2026-12-11T01:43:42.350Z
---

# Graphify-Labs/graphify · 项目解读

> **一句话**：把代码库连同文档、SQL schema 和配置做成一张可查询的知识图谱，让 agent 少靠猜。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | Python |
| 星标 | 159,548 |
| 今日新增 | +453 |
| 仓库 | https://github.com/Graphify-Labs/graphify |

## 1. 它解决什么问题

agent 读代码库常靠关键词搜索与整目录塞上下文，跨文件调用关系、schema 引用、配置影响面都容易漏，检索召回低又烧 token。

## 2. 为什么是现在

agent 编码进入深水区，「给模型看什么」比「给模型多少」更关键。Graphify 251 天积累 159,548 星、15,376 fork，官方给出 0.497 recall@10、0 LLM credits 的可核对基线。

## 3. 关键能力

- 把代码、文档、SQL schema、配置与 PDF 统一建成知识图谱
- 本地解析 AST，检索过程不消耗 LLM 额度
- 以 skill 形态接入 Claude Code、Cursor、Codex、Gemini CLI
- 可经 MCP 连接 agent，兼容 CLI skill 与 MCP 两种用法
- 提供多语言文档，覆盖主要开发语言社区
- 公开 recall@10 基线，避免只给宣传语

## 4. 架构与实现

它在代码库之上构建索引层：AST 解析代码结构，连同文档与 schema 一起入图，agent 通过查询获得结构化上下文而非原文堆砌。本地建图意味着可离线、可复现，也不把源码送出去。

## 5. 上手路径

1. 在一个中等规模仓库上跑建图，先看索引耗时与磁盘占用
2. 对比「用图谱检索」与「直接全文搜索」在同一问题上的召回差异
3. 按你主力 agent 选 skill 或 MCP 接入方式，确认加载指令正确
4. 把 0.497 recall@10 当基线，实测你的仓库再决定是否依赖它

## 6. 风险与边界

- recall@10 约 0.497 意味着约一半相关项检索不到，仍需兜底手段
- 图谱构建对语言与构建配置有依赖，非常规项目可能解析不全
- 索引随代码变化需要持续更新，否则答案会过期
- Apache-2.0 许可清晰，但 PDF/配置解析的边界要看实测

## 7. 谁该用 / 谁别碰

适合维护大型代码库、经常让 agent 做跨文件改动的工程团队；不适合小项目或纯文档检索场景。

## 8. 评分依据

热度增速 **97** · 社区规模 **97** · 更新活跃 **67** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：它把「上下文工程」做成可本地运行的基础设施，并且难得地给出了召回数字而不是口号。0.497 的基线说明这是辅助而非万能——图谱能缩小范围，最后仍需 agent 读代码确认。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-11 · 依据仓库 README 与 GitHub 元数据</sub>
