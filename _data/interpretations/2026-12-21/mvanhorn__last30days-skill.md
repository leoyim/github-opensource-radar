---
date: 2026-12-21
repo: mvanhorn/last30days-skill
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4.5
language: Python
stars: 86212
starGain: 820
url: https://github.com/mvanhorn/last30days-skill
tags: [agent-skills, ai-agents, artificial-intelligence, automation, claude-code, claude-code-plugin, claude-code-skills, claude-skills]
generatedAt: 2026-12-21T03:00:19.325Z
---

# mvanhorn/last30days-skill · 项目解读

> **一句话**：把 Reddit、X、YouTube、Polymarket 等平台的近 30 天民意拼成一份可溯源简报的调研技能。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | Python |
| 星标 | 86,212 |
| 今日新增 | +820 |
| 仓库 | https://github.com/mvanhorn/last30days-skill |

## 1. 它解决什么问题

通用搜索偏向编辑与 SEO 内容，模型训练数据又常滞后数月；要在会前快速了解一个人、一家公司或一个话题的真实近况，得在多个需要各自登录与 Key 的平台间来回切换，结论难以横向比较。

## 2. 为什么是现在

项目已迭代到 v5 管线与 v5.1.0，贡献者数十人、提交数千次，README 支持 16 种语言并保持高频更新日志；本周仍在修复 YouTube 路由、MCP 选项与缓存隔离等细节。86,212 星与 7,822 fork 让它成为 agent 技能生态里体量靠前的代表。

## 3. 关键能力

- 并行检索 30 余类来源：Reddit、X、YouTube、TikTok、Instagram、HN、Polymarket、GitHub、Digg、arXiv、Techmeme、Yahoo Finance、LinkedIn、Meta Ads 等同源聚合
- 按真实互动量与资金信号排序（upvotes、likes、播放、预测市场赔率），而非编辑推荐
- 人物、产品、公司、话题四类研究路径，含「最近什么在爆」的发现模式与对比查询
- 公司画像附带招聘页信号与美国专利信号，识别尚未发布的产品动向
- 通过 Claude Code 插件市场或 npx skills 一行安装，兼容 50 余个 Agent Skills 宿主，另有 MCP 与 claude.ai/桌面端接入说明
- 配置向导按需解锁 X、YouTube、TikTok、LinkedIn 等来源，支持排除指定来源与本地语料检索

## 4. 架构与实现

仓库以 skills/last30days/SKILL.md 为运行时规范，Python 脚本在 rust/ 与 scripts/ 中实现各来源的采集适配器，mcp/ 暴露工具接口，.claude-plugin、.codex-plugin、.grok-plugin 等目录只做宿主清单映射。一次查询由 agent 解析意图、并行调度各来源抓取与缓存，再由独立的判断步骤对条目去重与打分，最后生成带来源标注、链接与统计结论的报告，产物可导出到本地库。

## 5. 上手路径

1. 在 Claude Code 中通过插件市场安装，或按 README 使用 npx skills add 安装到其他宿主
2. 先用零配置来源（Reddit、HN、Polymarket、GitHub）跑一次查询，确认输出结构
3. 按向导配置需要的平台凭据，注意不要在不信任的环境里倒入主账号的浏览器会话
4. 对涉及个人的查询（LinkedIn、人物背景）先评估隐私与合规风险，必要时用 EXCLUDE_SOURCES 关闭
5. 把重要结论逐条对照报告中的原始链接核验，再用于对外沟通

## 6. 风险与边界

- 部分来源依赖登录会话、抓取服务或付费 Key（treg、BrightData、ScrapeCreators），成本与稳定性不由项目保证
- 抓取社交平台与个人资料可能触及平台条款与隐私边界，涉及第三人时应谨慎
- 社交互动量不等于事实正确性，模型综合仍有幻觉与选择性偏差风险
- 技能会向宿主模型发送大量检索上下文，注意敏感问题的数据外发
- 仓库体量大、更新频繁，升级插件前建议阅读变更记录

## 7. 谁该用 / 谁别碰

需要在会前背调、做市场或竞品研究、跟踪 AI 话题的从业者与内容创作者，以及已日常使用 Claude Code、Codex 等 agent 宿主的开发者。

## 8. 评分依据

热度增速 **95** · 社区规模 **93** · 更新活跃 **63** · 工程成熟 **80**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：它的核心不是更好的搜索引擎，而是把散落在各平台的真实互动信号桥接给 agent，并按可追溯的方式汇总。作为调研起点很高效，但必须把它当作线索发现工具而非事实来源，隐私与平台条款的边界要在使用前想清楚。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-21 · 依据仓库 README 与 GitHub 元数据</sub>
