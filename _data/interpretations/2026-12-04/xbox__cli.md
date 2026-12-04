---
date: 2026-12-04
repo: xbox/cli
category: tools
categoryLabel: 开发工具 / 效率
rating: 3
language: C#
stars: 472
starGain: null
url: https://github.com/xbox/cli
tags: [cli, game-development, gamedev, partner-center, playfab, winget, xbox]
generatedAt: 2026-12-04T02:05:16.127Z
---

# xbox/cli · 项目解读

> **一句话**：把只在开发者门户里点得出来的操作，搬进终端。

| 指标 | 值 |
| --- | --- |
| 分类 | 开发工具 / 效率 |
| 评分 | 🌟🌟🌟 3.0 / 5.0 |
| 语言 | C# |
| 星标 | 472 |
| 今日新增 | — |
| 仓库 | https://github.com/xbox/cli |

## 1. 它解决什么问题

主机游戏的发布流程长期绑在网页门户上：建沙盒、配测试账号、提交 playtest、查商品 ID，每一步都要点界面。要把这些接进 CI 或交给 agent，缺少一条命令行通路。

## 2. 为什么是现在

游戏发布的门户能力已经 API 化（Partner Center 与 PlayFab），把它包成 CLI 才可能被脚本与 agent 调用。这个工具 43 天 472 星，属于平台方自己补上的基础设施，而非社区倒逼。

## 3. 关键能力

- 认证走浏览器登录，之后可列 seller、设上下文、列游戏与沙盒
- 批量管理测试账号，创建与审阅 playtest
- 查询商品的 Store ID 与 title ID，便于流水线引用
- 支持 PlayFab 标题，需该标题的 Admin 权限
- 单文件发布，四平台压缩包，另提供 homebrew tap 与 winget 包
- 可在终端、脚本或 agent 中调用，附 llms.txt 供模型读取

## 4. 架构与实现

一个 .NET 编译出的单文件可执行程序，按子命令组织：认证模块负责浏览器授权与凭据缓存，资源模块封装 Partner Center 与 PlayFab 的 REST 调用，配置模块保存当前 seller 与 sandbox 上下文供后续命令复用。因为不需要目标机安装 .NET 运行时，它可以直接丢进 CI 容器或 agent 沙箱。

## 5. 上手路径

1. 先 xbox auth login 完成浏览器授权，确认凭据落到本地何处
2. 用 seller list 与 context set 固定工作上下文
3. 列一次游戏与沙盒，核对 ID 与门户里显示的是否一致
4. 在 CI 里用只读命令验证凭据注入方式，再开放写操作

## 6. 风险与边界

- 仍标注为技术预览，只支持最新版本，接口可能变动
- 凭据缓存在本地，CI 与共享机器上需额外隔离
- 写操作（发布、审阅）影响真实商店状态，务必先在沙盒演练
- 官方支持仅走 GitHub Issues，无企业级 SLA

## 7. 谁该用 / 谁别碰

适合已上架或准备上架 Xbox 的独立团队与发行商，尤其是想把发布流程接进 CI 的工程团队；也适合让 agent 参与构建与提审的实验。

## 8. 评分依据

热度增速 **68** · 社区规模 **48** · 更新活跃 **45** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **3.0 星**）

**结论**：这类工具的价值不在功能多少，而在「把门户操作变成可编程接口」这一步：一旦能脚本化，发布流程才可能被版本化、被审计、被自动化。技术预览阶段，建议只把只读能力接进流水线。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-04 · 依据仓库 README 与 GitHub 元数据</sub>
