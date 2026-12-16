---
date: 2026-12-10
repo: stablyai/orca
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 5
language: TypeScript
stars: 169819
starGain: 3020
url: https://github.com/stablyai/orca
tags: [agent-ide, ai-agents, automation, bot, claude-code, codex, ghostty, grok-bot]
generatedAt: 2026-12-10T03:08:06.612Z
---

# stablyai/orca · 项目解读

> **一句话**：IDE 退成复核台，接单的入口搬进了 Slack 和手机。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟🌟 5.0 / 5.0 |
| 语言 | TypeScript |
| 星标 | 169,819 |
| 今日新增 | +3,020 |
| 仓库 | https://github.com/stablyai/orca |

## 1. 它解决什么问题

agent 编程工具的瓶颈已经从「会不会写」转到「什么时候被触发、结果谁来复核」。人坐在 IDE 前等 agent 跑完，等于把人的时间绑在机器节奏上；而任务真正的起点往往是一条 Slack 消息或一个 GitHub issue。

## 2. 为什么是现在

自带订阅的 CLI agent 已经稳定到可以无人值守跑完一个 PR，于是「把触发点前移」成为可能。项目 268 天做到 169,819 星、10,907 fork，发布页每版 27 个资产，说明它已经从实验品变成有桌面端、移动端与远程运行时的完整产品。

## 3. 关键能力

- 从 Slack、Linear、GitHub 或手机下指令，回来拿到跑过测试的 PR
- 按时间或事件触发 bot：每个工作日 9 点、PR 打开、检查失败、webhook
- bot 的记忆是纯 Markdown（SOUL.md、MEMORY.md），可直接读写
- 并行 worktree 隔离任务，可跑在远程服务器、SSH 主机或云 VM
- Design Mode 点选页面元素取 HTML/样式/选择器，直接贴进对话

## 4. 架构与实现

Orca 自身不做模型，只做调度与工作区：每个 bot 绑定一个执行器（Claude Code 或 Codex），任务被拆到独立 worktree，产物以分支与 PR 形式回流。桌面、移动、远程三端共享同一套工作区状态，因此换设备只是换视图。

## 5. 上手路径

1. 先在本机装桌面版，用一个仓库跑通「下指令 → 出 PR」的闭环
2. 给 bot 写 SOUL.md 与 MEMORY.md，观察它是否按预期收敛
3. 接一个 Slack 频道做入口，限定只读频道与白名单仓库
4. 再开并行 worktree，确认多个 agent 不会改到同一批文件

## 6. 风险与边界

- 12,530 个未结 issue 说明使用面广但维护压力大，遇阻塞问题周期可能较长
- bot 从聊天工具接单意味着权限边界必须自己收紧，否则等于开放仓库写权限
- 依赖用户自带的订阅额度，额度耗尽时任务会排队而非降级
- 远程运行时把代码放到第三方机器上，需自行评估数据合规

## 7. 谁该用 / 谁别碰

适合已经在用 Claude Code/Codex、且团队协作发生在 Slack 或 Linear 的工程团队；也适合需要「离开工位仍让 agent 继续跑」的个人开发者。

## 8. 评分依据

热度增速 **100** · 社区规模 **97** · 更新活跃 **80** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **5.0 星**）

**结论**：它赌的是「agent 的入口会离开 IDE」。这个判断如果成立，价值在调度与权限模型，而不在编辑器体验；如果不成，它就只是一个功能更全的 IDE。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-10 · 依据仓库 README 与 GitHub 元数据</sub>
