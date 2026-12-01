---
date: 2026-12-01
repo: miqdadbadjuber/anti-slop
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 3.5
language: Python
stars: 10521
starGain: 103
url: https://github.com/miqdadbadjuber/anti-slop
tags: [accessibility, agent-skills, ai-agents, ai-coding-agent, ai-slop, anti-slop, claude-code, copywriting]
generatedAt: 2026-12-01T02:05:03.676Z
---

# miqdadbadjuber/anti-slop · 项目解读

> **一句话**：去 AI 味不是换配色，是给 agent 一份可判定的清单。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌗 3.5 / 5.0 |
| 语言 | Python |
| 星标 | 10,521 |
| 今日新增 | +103 |
| 仓库 | https://github.com/miqdadbadjuber/anti-slop |

## 1. 它解决什么问题

AI 生成的界面有一种稳定的「味道」：紫色渐变、发光边、emoji 当图标、夸张的营销句式、间距忽宽忽窄。它们单看都不算错，凑在一起就让人一眼认出「这是生成的」。让模型「做得好看点」没用，因为它不知道你指什么。

## 2. 为什么是现在

技能格式让「规则」可以随会话加载，而这类味道已经形成共识清单；同时模型能力的提升让「按规则自查」变得可行。116 天 10,521 星，说明痛点普遍。

## 3. 关键能力

- 40 条规则分三档：UI、文案、可访问性、移动布局与代码
- Liveliness Toolkit：给页面补真实感的可选手法
- 强制输出 PASS/FAIL 报告，逐条说明改了什么
- 七个子技能按任务需要加载，不常驻上下文
- 明确拒绝替他决定设计方向，需另配 DESIGN.md

## 4. 架构与实现

一套分层规则加一个判定流程：agent 先扫描问题、列出命中项，再按方向修；每条规则都有可观察的判据（如「emoji 是否用作图标」「按钮间距是否一致」），因此能产出 PASS/FAIL 而不是形容词。方向由外部文档提供，规则只做减法。

## 5. 上手路径

1. 先在一个小页面跑一遍，读它的 PASS/FAIL 报告
2. 准备一份 DESIGN.md，写清产品性格与视觉方向
3. 把规则按项目裁剪，避免与实际品牌规范冲突
4. UI 改动后人工复核一遍，规则无法判断「是否合适」

## 6. 风险与边界

- 规则化去味可能把个性一起去掉，产出趋于保守
- 没有 DESIGN.md 时结果会被标为草稿，容易误用
- 规则与既有设计系统冲突时需人工裁决
- PASS/FAIL 只证明符合清单，不证明设计成立

## 7. 谁该用 / 谁别碰

用 agent 做产品界面、又不希望成品看起来是模板的开发者与设计工程师；以及要给团队定一套可执行检查项的负责人。

## 8. 评分依据

热度增速 **75** · 社区规模 **75** · 更新活跃 **49** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **3.5 星**）

**结论**：它把「审美」翻译成了「判据」，这是能被 agent 执行的前提。要留意的是它的自我定位：过滤器只负责变干净，方向和品味仍然得你自己给。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-01 · 依据仓库 README 与 GitHub 元数据</sub>
