---
date: 2026-12-24
repo: XinaTian/MROffice
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4
language: TypeScript
stars: 4535
starGain: null
url: https://github.com/XinaTian/MROffice
tags: [ai, ai-agent, claude-code, codex, copilot, cursor, document-editor, docx]
generatedAt: 2026-12-24T01:53:34.843Z
---

# XinaTian/MROffice · 项目解读

> **一句话**：带 AI 与 MCP 的可自托管办公编辑器

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | TypeScript |
| 星标 | 4,535 |
| 今日新增 | — |
| 仓库 | https://github.com/XinaTian/MROffice |

## 1. 它解决什么问题

在线办公套件要么闭源、要么对 AI 与嵌入集成支持有限；团队希望用真实 Office 文件协作，并让代理直接读取和修改表格与文档。

## 2. 为什么是现在

文档与表格正在成为代理的操作对象，MCP 等标准让外部工具可以按结构读写文件，办公编辑器因此需要同时提供协作体验与代理接口。

## 3. 关键能力

- 在线编辑 Word、Excel、PowerPoint 与 PDF，支持实时协作与分享
- 公式引擎与多种导出格式，覆盖常见办公文档需求
- 文档内 AI 助手，支持选中内容后提出修改，改动需确认后生效
- 提供 MCP 服务，让 Claude、Codex 等代理读写 Office 文件
- 编辑器可嵌入自有应用，并提供自托管运行方式

## 4. 架构与实现

TypeScript 单仓多包结构，apps 目录放置编辑器与应用，packages 提供共享模块；文档模型与公式引擎独立，AI 能力以侧栏与 MCP 服务两种形态接入，桌面壳与 Web 端复用同一套编辑器内核。

## 5. 上手路径

1. 阅读 README 与 CONTRIBUTING，确认主仓库位置与许可条款
2. 按文档安装依赖，本地启动编辑器并打开示例文档
3. 在受控工作区内试用 AI 修改流程，确认审阅与回滚行为
4. 需要代理接入时，按说明配置 MCP 并限制可访问的工作区

## 6. 风险与边界

- 项目处于早期，README 提示仓库已迁移，长期维护位置需核实
- AGPL-3.0 对网络服务分发有开源义务，商用前应做法务评估
- AI 修改涉及真实文档与表格，需先备份并启用人工确认
- 官方部署依赖较多云服务与账号体系，自托管并非一键完成

## 7. 谁该用 / 谁别碰

评估自托管办公套件的企业 IT 团队，以及希望让代理直接操作文档与表格的开发者。

## 8. 评分依据

热度增速 **96** · 社区规模 **66** · 更新活跃 **54** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：把办公编辑器与代理接口放在同一个产品里，思路贴合当下；但早期项目的迁移说明与授权条款是选型时绕不开的前提，建议先做小范围试用。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-24 · 依据仓库 README 与 GitHub 元数据</sub>
