---
date: 2026-12-12
repo: KKKKhazix/khazix-skills
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4
language: Python
stars: 23503
starGain: 178
url: https://github.com/KKKKhazix/khazix-skills
tags: [agent-skills, ai-agents, claude, claude-code, codex, developer-tools, llm, skills]
generatedAt: 2026-12-12T03:44:41.472Z
---

# KKKKhazix/khazix-skills · 项目解读

> **一句话**：一份让多个模型各干各的、再由主助手核对的技能集。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Python |
| 星标 | 23,503 |
| 今日新增 | +178 |
| 仓库 | https://github.com/KKKKhazix/khazix-skills |

## 1. 它解决什么问题

单模型自审容易自我确认；想让第二个模型提意见，得手动复制上下文、切窗口、再把结论拼回来，一次两次还行，常态化就没有人愿意做。

## 2. 为什么是现在

250 天 23,503 星、2,481 fork、9 个未结 issue，当日 +178，MIT。作者是中文 AI 博主「数字生命卡兹克」，7 个 skill 覆盖多模型协作、任务拆解、磁盘清理、资讯查询、横纵分析与写作，遵循 Agent Skills 开放标准。

## 3. 关键能力

- agent-cast：让 Gemini、GPT、Codex 各自独立出方案，或审主助手的改动
- leader：拆解任务、分派与验收
- storage-analyzer：定位占空间的大目录
- aihot：查询 AI 资讯
- hv-analysis：横向与纵向对比分析
- khazix-writer：按作者风格写作

## 4. 架构与实现

每个 skill 都是遵循 Agent Skills 开放标准的结构化指令集，Claude Code、Codex、Qoder、Kimi Code、iFlow、CodeBuddy、Cursor 等 40+ 客户端可直接加载；运行只需 Python 3.9+，零外部依赖，首次自动扫描本机已装的命令行工具。

## 5. 上手路径

1. 让 agent 直接读仓库里对应 skill 的路径完成安装，不必手动 clone 到固定目录
2. 先只装 agent-cast，用「让 GPT 审一下刚才的改动」这个句式试一次
3. 把「这块交给 Codex 来做」用于需要干净副本的任务，避免污染当前文件
4. 按需调默认模型、思考深度与优先顺序

## 6. 风险与边界

- 多模型并行会成倍放大 token 成本与等待时间
- 评审质量取决于第二个模型的上下文是否被真正隔离
- 9 个未结 issue 说明维护面窄，遇到问题多半要自己改
- 中文提示词风格偏个人化，团队复用时需要统一约定

## 7. 谁该用 / 谁别碰

已经在用多个编码 agent、想要交叉验证的开发者。

## 8. 评分依据

热度增速 **84** · 社区规模 **83** · 更新活跃 **48** · 工程成熟 **80**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它把「换个人看看」变成一条可复用的指令，关键设计是上下文隔离——不给第二个模型看主助手的结论，才不会退化成互相附和。对单人开发者，这是低成本引入第二意见的办法。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-12 · 依据仓库 README 与 GitHub 元数据</sub>
