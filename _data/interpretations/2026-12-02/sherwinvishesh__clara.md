---
date: 2026-12-02
repo: sherwinvishesh/clara
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 3.5
language: TypeScript
stars: 565
starGain: null
url: https://github.com/sherwinvishesh/clara
tags: [agile, ai-agents, claude-code, cli, codex, coding-agents, developer-tools, git-worktree]
generatedAt: 2026-12-02T02:10:39.822Z
---

# sherwinvishesh/clara · 项目解读

> **一句话**：看板放进仓库，人和代理看同一块板。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌗 3.5 / 5.0 |
| 语言 | TypeScript |
| 星标 | 565 |
| 今日新增 | — |
| 仓库 | https://github.com/sherwinvishesh/clara |

## 1. 它解决什么问题

人与编码代理混编后，任务状态往往散在聊天记录、issue 和代理的上下文里，交接靠人复述。clara 把项目管理做成仓库里的一叠 Markdown：人用 CLI 或网页看板，代理通过 MCP 领票、在各自 git worktree 里实现、再交回评审，任务、文档与代码引用互相链接。

## 2. 为什么是现在

五天 565 星、146 fork，fork 比例 25.8%——对一个刚出现的工具来说异常高，通常意味着使用者打算自己改造它。方向也对得上当下的痛点：代理不缺生成能力，缺的是「谁在做什么、做到哪」的共享状态。

## 3. 关键能力

- 看板即仓库内的 Markdown 文件夹，无服务器、无数据库、无账号
- 人与代理共用同一份状态：CLI / 网页看板 / MCP 三种入口
- 代理按票在独立 git worktree 作业，产出以评审形式交回
- 代理维护项目 wiki（第二大脑），与票、文档、代码文件互链
- 可作为库嵌入自有工具

## 4. 架构与实现

状态层完全落在文件系统与 git，读写通过 CLI 与 MCP 暴露；并发靠 worktree 隔离而非数据库锁，冲突由 git 语义处理，这也决定了它天然适合「少量代理、明确分工」而不是大规模并发。

## 5. 上手路径

1. 在仓库内初始化 clara 看板，确认 Markdown 目录结构
2. 给代理配置 MCP 入口，先跑一张票走完「领取—实现—交回」
3. 把评审规则写进看板模板，避免代理自审自过
4. 团队多人使用时约定 worktree 命名与合并顺序

## 6. 风险与边界

- 5 天的项目，接口与文件格式都可能变，长期兼容性未知
- 以 git 为并发原语，代理数量多时冲突处理会成为瓶颈
- 「代理自维护 wiki」容易积累过时描述，需要定期人工校准

## 7. 谁该用 / 谁别碰

适合小团队或独立开发者，已经让代理承担实际任务、又苦于状态不同步；不适合需要审计留痕、权限分级的企业流程。

## 8. 评分依据

热度增速 **81** · 社区规模 **53** · 更新活跃 **69** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **3.5 星**）

**结论**：方向比功能更重要：把协作状态放回版本库，是一个低复杂度、高可解释性的选择。当前适合试用与借鉴设计，不宜作为唯一项目管理来源。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-02 · 依据仓库 README 与 GitHub 元数据</sub>
