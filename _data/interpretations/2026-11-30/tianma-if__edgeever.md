---
date: 2026-11-30
repo: tianma-if/edgeever
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 3.5
language: TypeScript
stars: 3805
starGain: 68
url: https://github.com/tianma-if/edgeever
tags: [ai-agent, cloudflare, cloudflare-workers, diagrams, docker, evernote, evernote-alternative, knowledge-base]
generatedAt: 2026-11-30T02:09:27.920Z
---

# tianma-if/edgeever · 项目解读

> **一句话**：三栏式笔记的开放实现。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌗 3.5 / 5.0 |
| 语言 | TypeScript |
| 星标 | 3,805 |
| 今日新增 | +68 |
| 仓库 | https://github.com/tianma-if/edgeever |

## 1. 它解决什么问题

笔记工具的选择长期是取舍：Evernote 同步顺但已商业化，Obsidian 数据开放但核心闭源、同步要订阅，Joplin 开源但界面停在十年前。想要「开放数据 + 现代体验 + 自托管」的人一直没有合适选项。

## 2. 为什么是现在

自托管成本已降到一台小机器甚至边缘平台的免费额度；同时 agent 需要可检索的个人知识库，MCP 让笔记库直接成为上下文来源。157 天 3,805 星、1,940 个 fork，说明这条需求线真实存在。

## 3. 关键能力

- 三栏结构：目录树、笔记列表、编辑器
- 全平台客户端与浏览器剪藏扩展
- 富文本：表格、思维导图、图表、海报
- 实时多端同步，可部署在 Cloudflare 或自有 Docker
- 内置 MCP，供 agent 检索与写入
- 从 Evernote 等工具迁移的路径
- 数据以 Markdown 与开放格式落盘

## 4. 架构与实现

各平台客户端共享一套数据模型，服务端可跑在边缘运行时或容器里；同步以变更日志驱动，冲突按条目合并而不是整库覆盖。MCP 作为独立入口挂在外围，agent 的读写走同一套权限检查，避免绕过界面直接改库。

## 5. 上手路径

1. 先用 Docker 单机部署，确认备份与恢复路径
2. 导入一个小笔记本，检查 Markdown 落盘是否可读
3. 接一个 agent 试 MCP，确认它能检索到刚写的笔记
4. 多端登录后故意离线改同一条，观察冲突处理

## 6. 风险与边界

- 自托管意味着备份、升级与证书都由自己负责
- 边缘运行时方案受平台配额限制，大库同步可能触顶
- 富文本与 Markdown 双向转换在复杂排版上仍会丢格式
- 82 个未结 issue 集中在同步与迁移，正是最要紧的两块

## 7. 谁该用 / 谁别碰

想要开放数据又不想放弃现代编辑体验的个人与小队；已经在自建服务、希望把知识库接进 agent 的开发者。

## 8. 评分依据

热度增速 **72** · 社区规模 **71** · 更新活跃 **67** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **3.5 星**）

**结论**：它把三家的长处拼在一起，代价是把三家的运维责任也接了过来。愿意自己管备份的人，会得到一套真正属于自己的知识库。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-11-30 · 依据仓库 README 与 GitHub 元数据</sub>
