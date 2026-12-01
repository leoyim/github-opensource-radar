---
date: 2026-12-01
repo: EL4CTEO/blender-skills
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 3.5
language: Python
stars: 3602
starGain: 310
url: https://github.com/EL4CTEO/blender-skills
tags: [3d, agent-skills, ai-agents, blender, blender-python, bpy, claude-code, claude-skills]
generatedAt: 2026-12-01T02:05:03.676Z
---

# EL4CTEO/blender-skills · 项目解读

> **一句话**：把 Blender 的整条 3D 流程切成 agent 能执行的段落。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌗 3.5 / 5.0 |
| 语言 | Python |
| 星标 | 3,602 |
| 今日新增 | +310 |
| 仓库 | https://github.com/EL4CTEO/blender-skills |

## 1. 它解决什么问题

让 agent 做 3D 的难点不在写 bpy 脚本，而在流程编排：建模、UV、烘焙、绑定、动画、导出各自有成套约束，少一步就出错，而模型往往只记住最显眼的那几步。

## 2. 为什么是现在

Blender 5.x 的 Python API 与后台模式足够稳定，让脚本可以在无界面环境批量执行；同时 agent 技能格式统一，把「一套经过验证的流程」写成技能比写成插件更轻。47 天 3,602 星。

## 3. 关键能力

- 覆盖建模、UV、PBR 贴图、烘焙、绑定、动画、布料毛发、环境与卡通的完整分段
- 含渲染、视频与质检环节，产出可交付资产
- 可选接 MCP：在已打开的 Blender 内操作，或后台起进程跑批
- 以插件市场方式安装，适配 Claude Code、Codex、Gemini CLI 等

## 4. 架构与实现

每个技能目录对应流程的一段，内含操作约束与 bpy 脚本片段；执行层只依赖 Blender 自身的 Python 环境，是否经 MCP 只是连接方式的差别。校验点在「脚本在真实 Blender 上跑过」，而不是文本看起来合理。

## 5. 上手路径

1. 先确认 Blender 版本不低于 5.2 LTS
2. 挑一个只做建模到导出的小任务，验证链路是否通
3. 需要交互调整时再接 MCP，否则用后台模式更快
4. 复杂资产分段执行，便于定位是哪一步出了问题

## 6. 风险与边界

- 对 Blender 版本敏感，旧工程需先升级
- 3D 结果高度依赖参数与资产，脚本跑通不等于成品可用
- 后台模式缺少人工干预，错误会一路传导到导出
- 长流程耗时明显，需评估本机算力

## 7. 谁该用 / 谁别碰

用 Blender 做批量资产、想把重复流程交给 agent 的 3D 美术与技术美术；以及需要程序化生成模型的团队。

## 8. 评分依据

热度增速 **89** · 社区规模 **67** · 更新活跃 **35** · 工程成熟 **80**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **3.5 星**）

**结论**：它的价值在「分段」：把一条长流程拆成可验证的短段，出错时知道停在哪。真正的风险不是脚本写错，而是参数错得刚好能跑完——质检那一段决定它能不能用于交付。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-01 · 依据仓库 README 与 GitHub 元数据</sub>
