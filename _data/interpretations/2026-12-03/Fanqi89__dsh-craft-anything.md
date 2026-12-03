---
date: 2026-12-03
repo: Fanqi89/dsh-craft-anything
category: tools
categoryLabel: 开发工具 / 效率
rating: 2.5
language: JavaScript
stars: 497
starGain: 10
url: https://github.com/Fanqi89/dsh-craft-anything
tags: [ai-tools, automation, cli, cli-runner, craft-anything, deepseek-harness, dsh-plugin, installer]
generatedAt: 2026-12-03T01:58:40.836Z
---

# Fanqi89/dsh-craft-anything · 项目解读

> **一句话**：把「观察软件怎么工作，再让 AI 重做」接进 Harness，并把验收写进仓库。

| 指标 | 值 |
| --- | --- |
| 分类 | 开发工具 / 效率 |
| 评分 | 🌟🌟🌗 2.5 / 5.0 |
| 语言 | JavaScript |
| 星标 | 497 |
| 今日新增 | +10 |
| 仓库 | https://github.com/Fanqi89/dsh-craft-anything |

## 1. 它解决什么问题

Craft Anything 是本地 CLI，要接进桌面端，需要处理 MCP 桥接、工具注册、界面槽位、安装校验与版本兼容——任一环没做好，插件就只能在终端里用。

## 2. 为什么是现在

27 天 497 星、99 fork，v0.7.3 仍在迭代；DSH 生态刚形成，插件规范（稳定 API、槽位注入）刚够支撑这类深度集成。

## 3. 关键能力

- 把本地 craft-anything-cli 的四个能力以 mcp__craft__* 工具暴露给 DSH
- 对话框左下角可切换净室模式与深度模式
- 状态页实时读取本机状态，另有命令运行器
- 安装器按平台下载并发起 SHA256 校验（Windows 便携包、macOS 通用包、Linux tarball）
- 不额外安装 Node：MCP 启动器复用宿主 Electron 的 Node
- 兼容性按版本声明，旧版 Harness 缺少槽位时相关界面自动不出现

## 4. 架构与实现

插件通过 DSH 的稳定接口（ctx.tools.register、ctx.effect、ctx.inject、slots.inject/register）注册工具与界面，把宿主能力与插件逻辑隔开；MCP 启动器以 process.execPath 加 ELECTRON_RUN_AS_NODE 运行，避免用户额外装运行时。仓库里还保存了界面改动的像素采样与复原记录，作为验收证据。

## 5. 上手路径

1. 确认 DSH 桌面版为 0.2.1-rc.2 或更新
2. 按 README 用 dsh plugin 从 GitHub 安装（或 link 本地目录）
3. 运行 craft install 装 CLI，确认 SHA256 校验通过
4. 先用净室模式研究一个目标，理解产物形态再决定是否开启深度模式

## 6. 风险与边界

- 强绑定 DSH 版本与界面槽位，宿主升级可能需要跟随发版
- 「复刻软件」的用途涉及许可与合规，使用者需自行判断边界
- 99 fork 但 0 个未结 issue，反馈渠道有限，遇到问题主要靠自查日志

## 7. 谁该用 / 谁别碰

适合使用 DeepSeek Harness、并希望把逆向分析与复刻工作流接进图形界面的人；也适合作为「插件如何写验收」的参考实现。

## 8. 评分依据

热度增速 **51** · 社区规模 **51** · 更新活跃 **1** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **2.5 星**）

**结论**：工程质量高于多数同类插件——版本约束写得清楚，界面改动附像素级验收记录；真正需要谨慎的是用途本身：工具中立，使用边界由使用者承担。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-03 · 依据仓库 README 与 GitHub 元数据</sub>
