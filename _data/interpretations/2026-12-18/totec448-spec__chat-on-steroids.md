---
date: 2026-12-18
repo: totec448-spec/chat-on-steroids
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: TypeScript
stars: 5967
starGain: null
url: https://github.com/totec448-spec/chat-on-steroids
tags: [automation, chatgpt, chrome-extension, electron, linux, local-first, macos, mcp]
generatedAt: 2026-12-18T02:27:12.222Z
---

# totec448-spec/chat-on-steroids · 项目解读

> **一句话**：用本地 MCP、浏览器扩展与并发控制，把 ChatGPT 变成本地项目里的编码 agent。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | TypeScript |
| 星标 | 5,967 |
| 今日新增 | — |
| 仓库 | https://github.com/totec448-spec/chat-on-steroids |

## 1. 它解决什么问题

ChatGPT 的能力受限于对话与上传文件，无法直接读写本地项目、跑测试、保持终端；让它在真实工程里持续工作，还缺队列、并发与长任务续接这些工程件。

## 2. 为什么是现在

117 天 5,967★、774 fork、84 未结 issue，MIT。已发布 v2.1.x 系列安装包与 CHANGELOG，贡献者数量较多，迭代节奏稳定。

## 3. 关键能力

- 本地 MCP 与 Chrome 扩展，把工作目录、终端与桌面能力接入 ChatGPT
- 多 worker 拆分独立任务，保留上下文并回传结果
- Goal / Loop / Compact & Resume 等长任务组织与进度续接
- 每会话模型与推理强度选择，文件夹访问范围与并发上限控制
- ntfy 或自建 Telegram 机器人通知，支持查询状态与远程暂停
- 「需要人做的步骤」交给用户执行，记录 stuck 原因与恢复步骤

## 4. 架构与实现

应用以桌面/本地服务形态运行：一侧用本地 MCP 服务器暴露文件、进程与浏览器工具，另一侧通过 Chrome 扩展读取与操作 ChatGPT 页面，把对话与工具结果双向同步；任务编排层把工作分派给多个 worker，持久化会话与检查点，压缩时把摘要带入新会话；通知通道经 ntfy 或 Telegram 发送状态，审批类动作仍由用户在界面上完成。

## 5. 上手路径

1. 从官方 Releases 下载对应平台安装包，核对发布说明
2. 先只授权一个测试项目目录，确认文件读写与终端工具工作正常
3. 从单个 worker 与关闭自动循环开始，观察工具结果与上下文增长
4. 给耗时任务配置文件夹范围与并发上限，避免一次性耗尽额度
5. 需要离开工位时再接 ntfy 或自建 Telegram 机器人，先验证权限边界
6. 使用前阅读仓库的 Responsible use 与提供方规则说明，评估账号风险

## 6. 风险与边界

- 通过浏览器 UI 驱动 ChatGPT 可能违反服务商条款，存在账号风险
- 本地工具具备文件与终端权限，插件与浏览器扩展的组合需审查权限范围
- 多 worker 与长循环可能快速消耗订阅额度或触发限流
- Telegram 机器人若配置不当会扩大通知通道的访问面
- 84 个未结 issue，安装包与桌面适配需按平台核对

## 7. 谁该用 / 谁别碰

已订阅 ChatGPT、想在不换工具的前提下把模型接到本地项目的开发者，以及评估「浏览器侧自动化 + 本地工具」桥接方案的工程团队。

## 8. 评分依据

热度增速 **95** · 社区规模 **72** · 更新活跃 **70** · 工程成熟 **80**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它把浏览器对话、本地工具与任务编排拼成了一套可用的工程形态，权力边界也做了部分约束。最大的不确定性来自依赖的服务条款与自身权限面，适合作为探索方案并用官方渠道承接正式研发。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-18 · 依据仓库 README 与 GitHub 元数据</sub>
