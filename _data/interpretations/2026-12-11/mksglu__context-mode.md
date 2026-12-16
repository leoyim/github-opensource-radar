---
date: 2026-12-11
repo: mksglu/context-mode
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4.5
language: JavaScript
stars: 35871
starGain: 438
url: https://github.com/mksglu/context-mode
tags: [antigravity, claude, claude-code, claude-code-hooks, claude-code-plugins, claude-code-skill, codex, codex-cli]
generatedAt: 2026-12-11T01:43:42.350Z
---

# mksglu/context-mode · 项目解读

> **一句话**：让工具输出不进 agent 的上下文窗口：存到本地 SQLite，要时再搜，上下文体积砍掉约 99%。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | JavaScript |
| 星标 | 35,871 |
| 今日新增 | +438 |
| 仓库 | https://github.com/mksglu/context-mode |

## 1. 它解决什么问题

agent 长时间运行时，工具输出（日志、搜索结果、文件内容）把上下文窗口撑满，模型开始丢早期信息，费用和延迟一起上涨。

## 2. 为什么是现在

上下文管理成为 agent 长任务的瓶颈，压缩与外置方案大量出现。Context-mode 291 天积累 35,871 星、2,452 fork，主打免费、本地、兼容 11 种编码 agent。

## 3. 关键能力

- 把工具输出从上下文窗口中移出，保留在本地沙箱
- 用 SQLite FTS5 对缓存输出做全文检索，按需取回
- 官方口径上下文字节减少约 99%
- 覆盖 11 种编码 agent，含 Claude Code、Codex 等
- 使用数据全部留在本地机器，插件永久免费
- 提供 install/update/check/remove 一套生命周期命令

## 4. 架构与实现

它在 agent 与工具之间插了一层拦截：输出先写入本地 SQLite 并建全文索引，上下文里只留可检索的指针或摘要；agent 需要细节时用 FTS5 查询取回。信任插件 hooks 是一次性前置步骤。

## 5. 上手路径

1. 安装后先完成一次性 hook 信任步骤，否则拦截不生效
2. 在一个长任务上对比上下文字节占用，验证 99% 口径是否适用于你的负载
3. 试一次按关键词取回历史输出，确认检索命中符合预期
4. 确认本地缓存的存放路径与清理策略，避免长期堆积

## 6. 风险与边界

- 摘要式访问可能丢失工具输出的关键细节，取回策略要调
- 本地缓存积累需要管理，否则磁盘占用会增长
- 依赖 agent 的 hooks 机制，不同 agent 的兼容深度不一
- 许可标注 NOASSERTION，商用前需核对条款

## 7. 谁该用 / 谁别碰

适合让 agent 跑长任务、频繁被工具输出撑爆上下文的开发者；不适合交互短、输出量小的轻量使用。

## 8. 评分依据

热度增速 **96** · 社区规模 **85** · 更新活跃 **60** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：它把「上下文窗口不够」从提示词压缩问题转成存储检索问题，思路正确且本地优先。真正的门槛在取回精度——砍掉 99% 字节不难，难的是需要时能准确捞回那 1%。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-11 · 依据仓库 README 与 GitHub 元数据</sub>
