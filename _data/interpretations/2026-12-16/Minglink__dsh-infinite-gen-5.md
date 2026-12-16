---
date: 2026-12-16
repo: Minglink/dsh-infinite-gen-5
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4
language: JavaScript
stars: 5004
starGain: null
url: https://github.com/Minglink/dsh-infinite-gen-5
tags: [ai-agent, antigravity, binary-analysis, claude-code, codex, decompiler, deepseek, deepseek-harness]
generatedAt: 2026-12-16T02:25:29.748Z
---

# Minglink/dsh-infinite-gen-5 · 项目解读

> **一句话**：把静态分析、动态调试与仿真脱壳串成全自动逆向工作台，接进多个 Agent 宿主。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | JavaScript |
| 星标 | 5,004 |
| 今日新增 | — |
| 仓库 | https://github.com/Minglink/dsh-infinite-gen-5 |

## 1. 它解决什么问题

逆向分析通常要在多款工具之间来回切换，并手动整理产物；把分析流程交给 Agent 时，工具能力又分散在不同协议与接口中，难以复用与自动化。

## 2. 为什么是现在

122 天 5,004 星、746 fork，CC BY-NC-SA 4.0。项目持续发布至 v1.6.1，整合 44 个工具与 8 个工作流技能，支持 DeepSeek Harness、Claude Code、Antigravity、Codex 与通用 MCP 客户端，并提供统一 Windows 运行时。

## 3. 关键能力

- Ghidra 静态分析、内置 xdec（AArch64/Mach-O）与无头 x64dbg 动态调试
- Unicorn 仿真与 W→X 自动脱壳
- PyInstaller/ASAR 容器解包与 .NET BSJB 元数据反汇编
- HTTP/HTTPS 流量采集、解密恢复与协议还原
- 44 个分析工具、8+ 工作流技能与 10 标签 Pro RE IDE 界面
- 面向多 Agent 宿主的 MCP 接入与统一运行时安装脚本

## 4. 架构与实现

项目采用「一核四端」结构：核心是一套工具与技能调度层，对外以 MCP 与插件形式接入不同 Agent 宿主；底层把 Ghidra、xdec、x64dbg、Unicorn 等引擎封装为可调用工具；界面层提供多标签工作台展示分析结果。多宿主共享同一份运行时以控制体积，官方称约 413 MB。

## 5. 上手路径

1. 按官方说明运行安装脚本部署共享运行时，先确认系统与目标样本架构受支持
2. 从 Core 8 工具模式开始，熟悉单个工具的输入输出
3. 在界面的工作台中查看分析产物与调用记录，再切换到 Full 44 自动流程
4. 接入所用量 Agent 宿主前，先在隔离样本上测试权限与文件访问
5. 涉及商业软件或第三方程序时先确认授权范围

## 6. 风险与边界

- 采用 CC BY-NC-SA 4.0 非商业许可，商用受限
- 逆向与调试工具可能触发安全软件告警，需在隔离环境运行
- README 限定仅可用于自有或合法授权目标，使用者需自行承担合规责任
- Windows 之外平台的工具链支持有限，跨平台体验不一致

## 7. 谁该用 / 谁别碰

需要自动化逆向分析的安全研究员、恶意代码分析人员与进行兼容性研究的开发者。普通开发者日常无需此类工具链。

## 8. 评分依据

热度增速 **91** · 社区规模 **71** · 更新活跃 **65** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它把分散的逆向引擎与 Agent 协议统一到同一工作台，适合授权范围内的安全研究；非商业许可与平台限制需在采用前明确。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-16 · 依据仓库 README 与 GitHub 元数据</sub>
