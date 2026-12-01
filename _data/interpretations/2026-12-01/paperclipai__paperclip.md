---
date: 2026-12-01
repo: paperclipai/paperclip
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4.5
language: TypeScript
stars: 118495
starGain: 278
url: https://github.com/paperclipai/paperclip
tags: [acpx, agent-orchestration, agent-skills, agentic-ai, ai-agents, ai-engineering, ai-governance, ai-tools]
generatedAt: 2026-12-01T02:05:03.676Z
---

# paperclipai/paperclip · 项目解读

> **一句话**：不画流程图，改给每个 agent 立岗、定目标、记成本。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | TypeScript |
| 星标 | 118,495 |
| 今日新增 | +278 |
| 仓库 | https://github.com/paperclipai/paperclip |

## 1. 它解决什么问题

同时跑几个 agent 之后，混乱不是来自模型，而是来自管理：谁在做什么、用了哪个模型、花了多少、权限到哪、上次的产出在哪。这些信息散落在各自的会话里，人只能靠记忆拼。

## 2. 为什么是现在

agent 从「问答」转向「持续执行任务」后，人对它的关注点从提示词转移到组织与账本；同时多家 harness 并存，需要一层与模型无关的调度面。273 天 11.8 万星、1.97 万 fork，说明这层需求已成共识。

## 3. 关键能力

- 以项目与角色组织 agent，给每个 agent 指定目标与执行壳
- 按 agent 选模型与 harness，任务、技能、权限与历史集中管理
- 看板式跟踪任务进度与成本，按项目汇总
- 自带 Node 服务与 React 界面，可自托管
- 提供文档、Discord 与示例，便于团队接入

## 4. 架构与实现

Node 服务端持有 agent 配置、任务队列与成本账本，React 前端只做视图；执行壳（harness）作为可替换后端接入，模型选择下沉到单个 agent 配置。换句话说，它是调度与记录层，不自己实现推理。

## 5. 上手路径

1. 先用两三个 agent 跑一个小项目，确认成本口径
2. 把权限范围收窄到一个工作区，再逐步放开
3. 自托管时注意服务端凭据与数据目录的备份
4. issue 量大，遇到问题先搜既有讨论再提新单

## 6. 风险与边界

- 配置面宽，团队规模小时容易变成负担
- 成本统计依赖各 harness 上报，口径可能不一致
- 集中持有多个 agent 的凭据，是单点失陷目标
- 项目迭代快、issue 积压多，问题未必能及时得到回应

## 7. 谁该用 / 谁别碰

已经同时运行多个 agent、开始关心成本与权限边界的团队；以及想把 agent 工作流纳入既有项目管理的组织。

## 8. 评分依据

热度增速 **86** · 社区规模 **96** · 更新活跃 **80** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：它把 agent 当员工而不是工具来管，这个视角解决了真实痛点，也带来了组织成本。五个 agent 以下，收益大概率抵不过配置开销；再多，缺这层会很快失控。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-01 · 依据仓库 README 与 GitHub 元数据</sub>
