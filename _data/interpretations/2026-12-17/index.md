# 2026-12-17 · 逐项解读目录

本期共 22 个项目，独立解读 22 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **Claude 生态从提示技巧升级为「岗位插件 + 工程规范」**：Anthropic 官方 knowledge-work-plugins 一次性给出十余个职能目录，把技能、连接器、命令与子代理打包成可分发的插件；社区侧 claude-code-best-practice 则把工作流收敛为 Research → Plan → Execute → Review → Ship。两者同日上榜，说明围绕 AI 编码的经验正在被固化为可安装的分发包与团队流程文档，个人技巧的边际价值在下降。
- **Agent 主线转向长时运行与垂直交付**：上线 7 天的 Omega 强调跨崩溃持久与会自我改进的 agent 团队；career-ops 把求职做成职位地图、简历评分与材料定制的本地流水线；open-design 把设计协作放进同一个 agent 工作区；img2threejs 产出可编辑的 Three.js 代码。通用编排框架的热度让位于能持续运行、能交付具体产物的垂直 agent。
- **评估与红队成为上线前置**：在清一色新框架中，promptfoo 以声明式评测、多模型对比与红队扫描上榜。它把「提示词改动是否退步、上线前是否存在注入风险」变成可接入 CI 的重复执行步骤，反映大模型应用进入工程化阶段后的稳定需求。
- **基础设施老将同日登场，稳定需求仍在**：Docker Compose（v5.8.1）、Envoy（v1.40.2）、Argo Rollouts（v1.11.0）、Zed（v1.33.0）、Ant Design（6.7.4）与 two.js 同日出现，它们的今日涨星并不高，但都保持细致的版本迭代。日常工具箱的可靠性与长期维护，依然是开发者的刚性需求。
- **Mac 容器与跨生态互操作是新平台战场**：Apple 官方 container 1.8.0 用 Swift 与轻量虚拟机推进原生 OCI 容器；simbox 试图把 iOS/macOS 的模拟执行从 Mac 硬件上解耦；nekodrop 让 Windows 自带无线网卡原生收发 AirDrop。三者都在回答同一件事：如何打破平台与硬件边界，用更原生、更可控的方式完成开发与设备协作。
- **浏览器与终端界面重做体验层**：ardia 以 Chromium 复刻 Arc 侧边栏并坚持不内置 AI、通过 CLI 接入自有 agent；dsh-TUI 用 Ink/React 为 DeepSeek DSH 补上高性能终端界面。在底层模型与内核趋同之后，交互层的体验差异与开放接入方式成了新项目的辨识度来源。

## AI / 大模型

- **anthropics/knowledge-work-plugins** · 🌟🌟🌟🌟 4.0 — 把 Claude 变成岗位专家：官方把技能、连接器与命令打包成职能插件。（[Markdown](anthropics__knowledge-work-plugins.md) / [HTML](anthropics__knowledge-work-plugins.html)）
- **promptfoo/promptfoo** · 🌟🌟🌟🌟 4.0 — 把提示词、Agent 与 RAG 的质量变成可回归的测试与红队扫描。（[Markdown](promptfoo__promptfoo.md) / [HTML](promptfoo__promptfoo.html)）

## SKILL / MCP / Agent

- **shanraisshan/claude-code-best-practice** · 🌟🌟🌟🌟🌗 4.5 — 从 vibe coding 到 agentic engineering：一份持续追踪版本的 Claude Code 实践手册。（[Markdown](shanraisshan__claude-code-best-practice.md) / [HTML](shanraisshan__claude-code-best-practice.html)）
- **career-ops-hq/career-ops** · 🌟🌟🌟🌟🌗 4.5 — 本地运行的 AI 求职流水线：职位地图、简历评分、材料定制与投递跟踪一条龙。（[Markdown](career-ops-hq__career-ops.md) / [HTML](career-ops-hq__career-ops.html)）
- **nexu-io/open-design** · 🌟🌟🌟🌟🌗 4.5 — 本地优先的协作式 AI 设计工作区：从 brief 到可交付原型，团队与 agent 同处一个项目。（[Markdown](nexu-io__open-design.md) / [HTML](nexu-io__open-design.html)）
- **future-agi/omega** · 🌟🌟🌟🌟 4.0 — 为跨天运行、可自我改进的 agent 团队准备的 TypeScript 框架。（[Markdown](future-agi__omega.md) / [HTML](future-agi__omega.html)）

## 前端 / Web

- **CapSoftware/Cap** · 🌟🌟🌟🌟🌗 4.5 — 开源版 Loom：本地录制与剪辑，分享链接和存储都能握在自己手里。（[Markdown](CapSoftware__Cap.md) / [HTML](CapSoftware__Cap.html)）
- **img2threejs/img2threejs** · 🌟🌟🌟🌟🌗 4.5 — 从一张图生成可编辑的 Three.js 代码模型，而不是封闭的三维网格。（[Markdown](img2threejs__img2threejs.md) / [HTML](img2threejs__img2threejs.html)）
- **ant-design/ant-design** · 🌟🌟🌟🌟🌗 4.5 — 经营多年的企业级 React 组件库，6.x 继续补性能与主题能力。（[Markdown](ant-design__ant-design.md) / [HTML](ant-design__ant-design.html)）
- **jonobr1/two.js** · 🌟🌟🌟🌟 4.0 — 一次编写、三端渲染的 2D 绘图 API：WebGL、Canvas 2D 与 SVG。（[Markdown](jonobr1__two.js.md) / [HTML](jonobr1__two.js.html)）

## 后端 / 云原生

- **argoproj/argo-rollouts** · 🌟🌟🌟🌟 4.0 — Kubernetes 渐进式交付控制器：蓝绿、金丝雀、分析与自动回滚。（[Markdown](argoproj__argo-rollouts.md) / [HTML](argoproj__argo-rollouts.html)）
- **apple/container** · 🌟🌟🌟🌟 4.0 — Apple 官方 Mac 容器工具：Swift 编写、Apple 芯片优化、OCI 兼容。（[Markdown](apple__container.md) / [HTML](apple__container.html)）
- **docker/compose** · 🌟🌟🌟🌟 4.0 — 多容器本地编排的事实标准：一份 YAML，一条 up 命令。（[Markdown](docker__compose.md) / [HTML](docker__compose.html)）
- **envoyproxy/envoy** · 🌟🌟🌟🌟 4.0 — CNCF 旗舰级数据面代理：高性能、可热重启、xDS 动态配置。（[Markdown](envoyproxy__envoy.md) / [HTML](envoyproxy__envoy.html)）

## 数据 / 数据库

- **kestra-io/kestra** · 🌟🌟🌟🌟 4.0 — 声明式 YAML 编排一切工作流：数据、基础设施与 AI agent 同一个控制面。（[Markdown](kestra-io__kestra.md) / [HTML](kestra-io__kestra.html)）
- **cockroachdb/cockroach** · 🌟🌟🌟🌟 4.0 — 强一致、可水平扩展的云原生分布式 SQL 数据库。（[Markdown](cockroachdb__cockroach.md) / [HTML](cockroachdb__cockroach.html)）

## 开发工具 / 效率

- **zed-industries/zed** · 🌟🌟🌟🌟🌗 4.5 — Rust 与 GPUI 打造的高性能多人协作编辑器，正在补齐 AI agent 接入。（[Markdown](zed-industries__zed.md) / [HTML](zed-industries__zed.html)）
- **ccch1mneyyy/dsh-TUI** · 🌟🌟🌟🌟 4.0 — 给 DeepSeek DSH 加一个高性能终端界面：像素鲸鱼与鼠标交互。（[Markdown](ccch1mneyyy__dsh-TUI.md) / [HTML](ccch1mneyyy__dsh-TUI.html)）

## 移动 / 桌面 / 跨端

- **pointfreeco/swift-composable-architecture** · 🌟🌟🌟🌟🌗 4.5 — Swift 界的组合式应用架构：状态、测试与可理解性一起设计。（[Markdown](pointfreeco__swift-composable-architecture.md) / [HTML](pointfreeco__swift-composable-architecture.html)）
- **anshpay/simbox** · 🌟🌟🌟🌟 4.0 — 把 Linux 模拟器、macOS 虚拟机与团队 Mac 统一成一份 simbox.toml。（[Markdown](anshpay__simbox.md) / [HTML](anshpay__simbox.html)）
- **zheznanohana/nekodrop** · 🌟🌟🌟🌟 4.0 — 不用 Mac、不用 USB 网卡：Windows 笔记本自带无线网卡原生收发 AirDrop。（[Markdown](zheznanohana__nekodrop.md) / [HTML](zheznanohana__nekodrop.html)）
- **ardia-browser/ardia** · 🌟🌟🌟🌟 4.0 — Arc 的侧边栏加 Dia 的质感：开源 Chromium 浏览器，不内置 AI 但可接自有 agent。（[Markdown](ardia-browser__ardia.md) / [HTML](ardia-browser__ardia.html)）
