---
date: 2026-12-11
repo: NousResearch/hermes-agent
category: ai
categoryLabel: AI / 大模型
rating: 4.5
language: Python
stars: 270250
starGain: 384
url: https://github.com/NousResearch/hermes-agent
tags: [ai, ai-agent, ai-agents, anthropic, chatgpt, claude, claude-code, codex]
generatedAt: 2026-12-11T01:43:42.350Z
---

# NousResearch/hermes-agent · 项目解读

> **一句话**：把「越用越懂你」做成机制：agent 从经验里长出新技能，再在使用中改进它们。

| 指标 | 值 |
| --- | --- |
| 分类 | AI / 大模型 |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | Python |
| 星标 | 270,250 |
| 今日新增 | +384 |
| 仓库 | https://github.com/NousResearch/hermes-agent |

## 1. 它解决什么问题

主流 agent 每次会话都从零开始，用户反复纠正同类问题，经验留不下来；技能靠人工编写，跟不上个人工作流的变化。

## 2. 为什么是现在

agent 从「能对话」走向「能长期共事」，学习循环成为差异化点。506 天积累 270,250 星、61,731 fork，是当前体量最大的自改进 agent 之一，Apache 之外的许可标注为 NOASSERTION，需自行核对。

## 3. 关键能力

- 内置学习循环：从交互经验中自动生成 skill
- skill 在使用中被持续迭代改进，而非一次性写入
- 支持迁移：从 OpenClaw 或其他 agent 切换过来
- 覆盖 Linux、macOS、WSL2 与原生 Windows 安装
- 提供 CLI 与消息平台两种交互形态
- 可跳过 API-key 收集，走 Nous Portal 接入

## 4. 架构与实现

它在常规 agent 的「工具调用+上下文」之上加了一层技能生成与维护：把重复出现的任务模式抽取为 skill，后续会话按需加载并依据反馈修正。模型层沿用主流兼容接口，差异化在记忆与技能的生命周期管理。

## 5. 上手路径

1. 按平台选安装方式（Linux/macOS/WSL2 或 Windows 原生），先跑通 verification
2. 跳过手动收集 API-key，先用 Nous Portal 或既有 CLI 认证降低接入成本
3. 从 OpenClaw 迁移的用户先读迁移章节，确认配置与技能如何过渡
4. 观察几轮交互后再判断它生成的 skill 是否符合你的工作流，必要时手动修正

## 6. 风险与边界

- 自动生成的 skill 可能固化错误习惯，需要定期人工审阅
- 许可标注 NOASSERTION，商用或二次分发前必须核对条款
- 270k 星级别的项目，社区规模大意味着文档与版本迭代快，注意锁定版本
- 学习循环依赖足够的交互样本，短期试用难以体现优势

## 7. 谁该用 / 谁别碰

适合把 agent 当长期协作工具、愿意投入时间训练其习惯的开发者；不适合只用几次、追求开箱即答的轻度用户。

## 8. 评分依据

热度增速 **91** · 社区规模 **100** · 更新活跃 **80** · 工程成熟 **90**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：真正的卖点是「技能会生长」——它把用户纠正从一次性成本变成可复用资产。但学习循环是双刃剑：喂进去什么就长成什么，前期不审阅、后期返工成本更高。NOASSERTION 许可也需要先厘清再用。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-11 · 依据仓库 README 与 GitHub 元数据</sub>
