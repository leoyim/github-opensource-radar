---
date: 2026-12-07
repo: Alishahryar1/free-claude-code
category: tools
categoryLabel: 开发工具 / 效率
rating: 4.5
language: Python
stars: 77805
starGain: 736
url: https://github.com/Alishahryar1/free-claude-code
tags: []
generatedAt: 2026-12-07T01:51:53.285Z
---

# Alishahryar1/free-claude-code · 项目解读

> **一句话**：客户端与模型解耦：12 种 harness 接 61 家供应商，换谁都不用重配。

| 指标 | 值 |
| --- | --- |
| 分类 | 开发工具 / 效率 |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | Python |
| 星标 | 77,805 |
| 今日新增 | +736 |
| 仓库 | https://github.com/Alishahryar1/free-claude-code |

## 1. 它解决什么问题

编码工具与模型供应商被绑死：换模型要换客户端，换客户端要重配密钥与工作流，免费额度还散落在各家。

## 2. 为什么是现在

各家都提供 OpenAI 或 Anthropic 兼容端点，协议层已足够统一，缺的是把它们收进一个本地网关。312 天 77,805 星、12,148 fork、464 个未结 issue。

## 3. 关键能力

- 12 种 harness：Claude Code、Codex、OpenCode、Cline、Aider、Antigravity CLI、VS Code Chat 等
- 61 家供应商，含免费、付费、订阅与本地模型
- 四种 API 方言：Anthropic Messages、OpenAI Chat、OpenAI Responses、Gemini
- 保留原生流式、工具调用与交错思考
- 可靠性：重试、限流、并发控制、模型与多密钥回退

## 4. 架构与实现

本地进程同时扮演服务端与翻译层：对客户端暴露它期望的协议，对上游按供应商适配；请求在两者之间做格式转换与能力裁剪，流式响应按原格式回灌。token 压缩（RTK、Headroom）在转发前生效，因此能同时降低多家供应商的消耗。

## 5. 上手路径

1. 先装 FCC，选一个供应商跑通 Claude Code 的最小会话
2. 再配第二个供应商，验证失败回退是否按预期切换
3. 需要移动端时接 Discord 或 Telegram，注意密钥权限
4. 对关键任务固定供应商，避免自动回退降级

## 6. 风险与边界

- 免费额度由各家控制，可能随时收紧或取消
- 各家条款不同，路由合规性需逐家确认
- 464 个未结 issue，供应商适配存在长尾问题
- 网关持有全部密钥，主机被攻破即全部泄露

## 7. 谁该用 / 谁别碰

适合在多个供应商之间调度、且愿意自己维护本地网关的开发者。只想稳定写代码的人用官方客户端更省心。

## 8. 评分依据

热度增速 **96** · 社区规模 **93** · 更新活跃 **75** · 工程成熟 **65**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：它把「工具自由」做成了工程：协议转换、回退与压缩都落在本地。价值真实，但依赖他人免费额度这件事本身不稳定，别把工作流建在会变的条款上。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-07 · 依据仓库 README 与 GitHub 元数据</sub>
