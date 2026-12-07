---
date: 2026-12-07
repo: qybaihe/bla
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4
language: TypeScript
stars: 8393
starGain: 787
url: https://github.com/qybaihe/bla
tags: [adversarial-ai, ai-security, android-security, binary-protection, claude-code, codex, cursor, electron-security]
generatedAt: 2026-12-07T01:51:53.285Z
---

# qybaihe/bla · 项目解读

> **一句话**：把逆向 agent 的预算当攻击面：让它算得起，但算不完。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | TypeScript |
| 星标 | 8,393 |
| 今日新增 | +787 |
| 仓库 | https://github.com/qybaihe/bla |

## 1. 它解决什么问题

AI 逆向 agent 已能自动拆 ASAR、还原 SourceMap、读 WASM 与 SQLite。传统混淆只增加人的阅读成本，对机器几乎免费。

## 2. 为什么是现在

逆向侧开始用 agent 做自动化侦察，防守方需要一个针对「模型上下文与工具预算」而非「人类耐心」的对策。43 天 8,393 星说明这个角度被认可。

## 3. 关键能力

- bla harden . 一条命令完成审计、加固、校验，支持 dry-run 与回滚
- 覆盖 JS/TS、Electron ASAR、WASM、Python、原生二进制、SQLite、GGUF/Safetensors、Android DEX
- 以诱饵段与穷举图消耗逆向 agent 的候选与上下文预算
- 16 个基准目标随仓库分发，bla verify 做格式结构校验
- 可作为 MCP 服务与技能接入编码 agent，形成闭环

## 4. 架构与实现

针对每种格式布置「合法但昂贵」的结构：在 ASAR/WASM/SQLite 里插入不改变运行语义的诱饵段，用数论不透明谓词把真假分支的判定成本抬高，同时保证自带基准能通过格式校验。工具只改构建产物、不动源码，原文件留在项目外以便回滚。

## 5. 上手路径

1. 先跑 --dry-run 看会处理哪些文件，确认范围
2. 对一份构建产物跑 harden .，检查产物大小与 overallSuccess
3. --apply 后用项目自己的测试套件验证行为未变
4. 接入 agent 时先 doctor --verify-handshake 确认 MCP 通道

## 6. 风险与边界

- 官方效果数据来自内部成本模型，不是真实攻击会话记录
- 调用方可以调高预算，一次重试可能就绕过
- 不提供密码学意义上的保密，只能抬高成本
- 只应用于自己拥有或获授权修改的软件

## 7. 谁该用 / 谁别碰

适合要发布 Electron 或桌面应用、且担心被自动化逆向的团队。把它当 DRM 或防破解方案会失望。

## 8. 评分依据

热度增速 **93** · 社区规模 **75** · 更新活跃 **56** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它把防守目标从「让人看不懂」改成「让机器不划算」，这个转向是对的；但成本可以被付费绕过，所以它只能争取时间，不能提供保证。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-07 · 依据仓库 README 与 GitHub 元数据</sub>
