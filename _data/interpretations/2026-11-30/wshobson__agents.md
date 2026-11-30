---
date: 2026-11-30
repo: wshobson/agents
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 3.5
language: Python
stars: 43064
starGain: 49
url: https://github.com/wshobson/agents
tags: [agent-skills, agentic-ai, ai-agents, anthropic, antigravity, claude, claude-code, claude-code-marketplace]
generatedAt: 2026-11-30T02:09:27.920Z
---

# wshobson/agents · 项目解读

> **一句话**：一次编写，七种工具通用。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌗 3.5 / 5.0 |
| 语言 | Python |
| 星标 | 43,064 |
| 今日新增 | +49 |
| 仓库 | https://github.com/wshobson/agents |

## 1. 它解决什么问题

每个编码工具都有自己的插件格式：Claude Code 用插件目录，Cursor 用规则文件，Codex 与 Copilot 各有清单。同一套 agent 能力要在每个工具里维护一份副本，改一处要同步七处，最后谁也不确定哪份是最新的。

## 2. 为什么是现在

多工具并存已成常态，团队里有人用 Cursor、有人用 Claude Code、CI 里跑 Codex。组件库若能一处维护、多处生成，就能把「工具选择」与「能力供给」解耦。4.3 万星、493 天、仅 13 个未结 issue，是长期维护的结果。

## 3. 关键能力

- 插件、agent、技能、命令四类组件，统一用 Markdown 编写
- 适配器生成各工具可读的格式，含模型别名与权限映射
- CI 重新生成产物并逐端校验，部分端直接跑通 CLI
- 能力矩阵说明每个工具支持哪些组件类型
- 评测目录与架构文档
- 覆盖 Claude Code、Codex CLI、Cursor、Copilot、OpenCode、Antigravity、Pi

## 4. 架构与实现

单一事实源加生成链：源文件只有一份，构建期生成七套产物，校验失败即阻断合并。工具升级时只需改适配器，不必回头改每个组件。代价是生成产物进仓库，diff 体积大，评审要看源文件而不是产物。

## 5. 上手路径

1. 先只用自己那一个工具，确认生成的产物符合该工具的目录约定
2. 读能力矩阵，避开当前工具不支持的组件类型
3. 团队内固定提交生成产物，避免各自本地重新生成
4. 把评测用例接进 CI，防止组件改动悄悄改变行为

## 6. 风险与边界

- 维护者同时经营付费产品，免费部分的优先级需要自行判断
- 生成产物与源文件双份存在，容易出现「改了产物没改源」
- 组件质量参差，技能数量多不等于每个都能用
- 工具格式变动频繁，适配器滞后会造成静默失效

## 7. 谁该用 / 谁别碰

团队内工具不统一、需要共享同一套 agent 能力的工程组织；把 agent 组件当作代码资产管理的人。

## 8. 评分依据

热度增速 **65** · 社区规模 **88** · 更新活跃 **64** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **3.5 星**）

**结论**：它解决的是分发问题，不是能力问题——组件写得好不好，仍取决于每个技能背后的方法与评测。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-11-30 · 依据仓库 README 与 GitHub 元数据</sub>
