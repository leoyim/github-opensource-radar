---
date: 2026-12-21
repo: stencil-hq/tern
category: tools
categoryLabel: 开发工具 / 效率
rating: 4
language: Rust
stars: 1738
starGain: null
url: https://github.com/stencil-hq/tern
tags: [ai-agents, cross-platform, developer-tools, gpu-rendering, remote-terminal, rust, terminal, terminal-emulator]
generatedAt: 2026-12-21T03:00:19.325Z
---

# stencil-hq/tern · 项目解读

> **一句话**：为「厌倦 Electron」的人打造的原生终端：会话不丢、块可交互、跨设备接续。

| 指标 | 值 |
| --- | --- |
| 分类 | 开发工具 / 效率 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Rust |
| 星标 | 1,738 |
| 今日新增 | — |
| 仓库 | https://github.com/stencil-hq/tern |

## 1. 它解决什么问题

传统终端只能输出字符，展示图表、Markdown、diff 与网页时要切到浏览器或其他应用；Electron 终端虽然能渲染富内容，却带来体积、内存与启动开销，窗口关闭还会中断长时间运行的会话。

## 2. 为什么是现在

Tern 于 2026-12-08 开源，12 天内完成 7 平台构建、四套 SDK 与 1.0.1 版本说明，核心开发者累计提交四千余次；近期提交集中在输入法控制键回放、插件拖拽、Web 客户端构建与图形崩溃修复，开发强度极高，属于原生终端赛道最新且完整的尝试之一。

## 3. 关键能力

- 原生终端核心：PTY、VT 解析与 kitty 兼容屏幕模型，支持 kitty 键盘与图形协议、tmux 控制模式
- 会话守护进程：关闭窗口或重启后窗格恢复目录、屏幕与回滚缓冲，macOS/Linux 支持不中断 shell 的热升级
- 跨端接续：macOS/Windows/Linux、iPhone/iPad/Android 与浏览器标签附着同一会话，远程经 QUIC
- 原生块系统：Mermaid、TeX、diff、Markdown、代码编辑器（LSP、Vim 模式）、文件、Git、浏览器、Jupyter、SQLite、看板、画布、截屏共享与 agent 聊天
- 73 个命令透镜把 git、cargo、docker、kubectl、terraform 等输出渲染为表格、树与徽章
- 插件体系：Luau 沙箱插件与 Rust/Python/Go/TypeScript SDK，可接入 ACP 代理与自定义 UI
- 7 平台支持、5 种 GPU 后端、43 种界面语言、5 种布局与主题导入

## 4. 架构与实现

代码库按 lib/（可复用的原生栈）、app/（应用、CLI、Web 与托盘客户端、插件、agents）、sdk/（Surface Protocol 库）、docs/、bench/ 与 tools/ 组织；核心 crate 包含 tern（窗口、守护进程、块与设置）、stencil-term（终端核心）与 StencilKit 渲染栈。程序通过 Tern Surface Protocol 描述界面，由 Tern 本地或经 ssh 呈现，脱离 Tern 时同一程序退化为纯文本输出；守护进程负责会话持久化与多端同步，安装器校验发布签名清单。

## 5. 上手路径

1. 先在 macOS/Linux/Windows 的测试环境中用官方安装脚本安装，确认签名清单校验通过
2. 打开 `tern` 熟悉窗格与内置块，尝试把 git、docker 等命令透镜接入日常流程
3. 了解会话守护进程行为，验证关闭窗口或重启后的恢复效果
4. 阅读 SDK 文档，按示例安装一个官方 Luau 示例插件，观察沙箱权限
5. 关注 76 条未结 issue 与更新日志，再决定是否替换主力终端

## 6. 风险与边界

- 项目开源仅 12 天、版本处于 1.0.x 初期，未结 issue 76 条，稳定性仍需时间验证
- 安装通过远程脚本（curl/irm）完成，需确认签名清单校验机制并注意供应链风险
- 终端引擎与 UI 基准由项目自测，吞吐与 CPU 互有胜负，实际体验应以本机为准
- 远程会话经中继与后量子密钥设计，企业网络策略与安全评审需确认放行
- 扩展依赖 Luau 插件与 SDK，第三方插件仍有权限与兼容性风险

## 7. 谁该用 / 谁别碰

重度终端用户、需要跨设备接续会话的开发者，以及探索原生 UI 栈与终端工程实现的团队。

## 8. 评分依据

热度增速 **93** · 社区规模 **60** · 更新活跃 **80** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：Tern 把终端做成带会话持久化与富交互块的原生工作区，工程投入大、发布节奏快，是 2026 年末最受关注的新终端之一。它仍处在非常早期，适合被好奇心驱动的用户先行验证；要成为团队标准工具，还需要在稳定性、平台细节与基准独立性上持续积累证据。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-21 · 依据仓库 README 与 GitHub 元数据</sub>
