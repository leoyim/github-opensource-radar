---
date: 2026-12-03
repo: miuuyy/Octopus-SI-OS
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 3.5
language: Rust
stars: 958
starGain: null
url: https://github.com/miuuyy/Octopus-SI-OS
tags: [agent-framework, agentic-os, ai-agents, chatgpt, codex, computer-use, llm, macos]
generatedAt: 2026-12-03T01:58:40.836Z
---

# miuuyy/Octopus-SI-OS · 项目解读

> **一句话**：把 agent 的状态从模型循环里拿出来，变成操作系统记录。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌗 3.5 / 5.0 |
| 语言 | Rust |
| 星标 | 958 |
| 今日新增 | — |
| 仓库 | https://github.com/miuuyy/Octopus-SI-OS |

## 1. 它解决什么问题

长任务里，目标、权限、进度全都活在一次对话的上下文里。中断就丢，换工具就断，产物在工具之间怎么流动也没有记录，出了问题无法回溯。

## 2. 为什么是现在

agent 开始承担跨小时的任务后，「状态存在哪」成了硬问题。该项目 55 天 958 星、809 次提交，已给出可运行的 macOS 客户端，属于把 OS 原语搬进 agent 运行时的一次完整尝试。

## 3. 关键能力

- Rust 内核负责签发授权、准入产物移动，并写入只追加账本
- 三个原语：Interface（注册表标识的类型化端口）、Artifact（唯一跨边界之物）、Run（可停可醒的执行记录）
- Provider、Channel、Sensor、ToolRoom 均以注册表接口挂载，模型与工具都不持有运行时权限
- macOS 客户端分 Home、Projects、Agents、Tasks 四个面，支持文本与语音
- 多模型接入：默认 Gemini 路径，Codex 负责登录与语音，也可接 Claude、Vertex 与 API Key

## 4. 架构与实现

内核只管两件事——授权与记录。工具与模型通过声明式契约接入，运行被建模为数据而非进程，因此可持久化、可恢复；产物是唯一能跨越边界的对象，每次移动都进账本。这种分层让「谁允许了什么」成为可查询的事实，而不是散落在提示词里的约定。

## 5. 上手路径

1. 安装 macOS 客户端，用 ChatGPT 账号在浏览器完成登录（无终端登录）
2. 设置本机密码，保护客户端
3. 启动内嵌终端，执行以 octopus up 结尾的命令，等待就绪状态
4. 选一个初始结构（项目、名称、默认 provider 与模型、能力），先在 Home 里对话验证连通
5. 再跑一个真正调用工具的任务，确认该任务的授权与账本记录

## 6. 风险与边界

- README 自述为实验性、研究预览，不适合直接承载生产任务
- 客户端目前只有 macOS，其他平台需自行评估
- 概念密度高（Interface/Artifact/Run），理解成本明显高于普通 agent 工具

## 7. 谁该用 / 谁别碰

适合研究 agent 运行时、长任务编排与权限模型的开发者；也适合需要向团队解释「agent 为什么能做这件事」的架构角色。

## 8. 评分依据

热度增速 **74** · 社区规模 **56** · 更新活跃 **59** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **3.5 星**）

**结论**：它提出的问题比给出的答案更重要：agent 的状态与权限应该有独立于模型的载体。抽象方向站得住，但作为研究项目，建议先读架构文档再动手。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-03 · 依据仓库 README 与 GitHub 元数据</sub>
