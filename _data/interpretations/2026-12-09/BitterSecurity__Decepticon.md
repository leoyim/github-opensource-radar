---
date: 2026-12-09
repo: BitterSecurity/Decepticon
category: ai
categoryLabel: AI / 大模型
rating: 4.5
language: Python
stars: 9238
starGain: 714
url: https://github.com/BitterSecurity/Decepticon
tags: [agent, ai, ai-penetration-testing, autonomous-exploit-testing, cybersecurity, generative-ai, hacking, langchain]
generatedAt: 2026-12-09T02:05:18.175Z
---

# BitterSecurity/Decepticon · 项目解读

> **一句话**：把红队的一次完整行动，拆成能在浏览器里旁观的流水线。

| 指标 | 值 |
| --- | --- |
| 分类 | AI / 大模型 |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | Python |
| 星标 | 9,238 |
| 今日新增 | +714 |
| 仓库 | https://github.com/BitterSecurity/Decepticon |

## 1. 它解决什么问题

自动渗透工具长期停在「跑完给一份扫描报告」这一层：中间用了什么工具、为什么选这条攻击路径、哪一步失败了，全都不可见。安全团队要复核结论，只能翻日志或重跑一遍。

## 2. 为什么是现在

模型开始能稳定调用外部工具后，红队自动化的瓶颈从「能不能打」转到「能不能看懂、能不能重放」。项目把原本收费的 Web 工作区免费放开，等于把可观测性当成竞争点。551 天 9,238 星、1,830 fork、25 个未结 issue。

## 3. 关键能力

- 终端、浏览器、Ghidra、BloodHound 收进同一工作区，agent 操作实时可见
- 交互式 CLI、pip 库、Claude Code / Codex 三种接入方式
- 每个靶机带独立索引与攻击类别矩阵，可按类别横向比对
- LangSmith 轨迹留存，用于回放单次行动的决策路径
- 官方基准对比 Strix、PentestGPT、MAPTA 与 XBOW 商业版

## 4. 架构与实现

它把自己定位在「执行与观察之间」：下层把工具调用封装成可被 agent 调度的动作，上层用 Docker Compose 起一组服务，把终端、浏览器、反编译与资产图作为共享资源暴露给 agent。模型只负责选路径，工具行为留在容器里，因此轨迹可以脱离模型重放。

## 5. 上手路径

1. 先用 Docker Compose 起单机版，确认终端与浏览器两个工具可用
2. 拿一个公开靶机跑完整流程，重点看轨迹是否可读
3. 接 Claude Code 或 Codex 对比一次人工与自动的路径差异
4. 把类别矩阵对照自己的资产类型，判断覆盖盲区

## 6. 风险与边界

- 自主渗透误伤真实资产的风险高于扫描器，需严格隔离靶场
- Ghidra 与 BloodHound 的内存占用较大，单机跑多任务容易吃满
- 项目自述桌面端仍在开发，当前形态以 Web 工作区为主
- 基准数据由项目自测，横向对比结论需自行复现

## 7. 谁该用 / 谁别碰

适合有授权靶场、想观察 agent 决策过程的红队与安全研究团队；也适合把渗透能力接进自有 agent 流水线、需要可回放证据的工程团队。

## 8. 评分依据

热度增速 **97** · 社区规模 **77** · 更新活跃 **64** · 工程成熟 **90**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：它真正的产品是「过程可审计」，而不是「自动拿 shell」。这个定位让它在同类工具里显得克制：不承诺替代人，只把人的判断点标出来。风险也在这里——可观测的自主攻击一旦被误用，代价比扫描器高一个量级，落地前提是靶场与授权边界先立住。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-09 · 依据仓库 README 与 GitHub 元数据</sub>
