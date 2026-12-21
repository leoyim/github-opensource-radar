---
date: 2026-12-21
repo: zuhairhalawa/AdvisoryGuard
category: frontend
categoryLabel: 前端 / Web
rating: 4
language: TypeScript
stars: 1218
starGain: null
url: https://github.com/zuhairhalawa/AdvisoryGuard
tags: [cli, cvss, osv, security, security-advisories, supply-chain-security, typescript]
generatedAt: 2026-12-21T03:00:19.325Z
---

# zuhairhalawa/AdvisoryGuard · 项目解读

> **一句话**：在安全公告发布前，确定性地告诉你改坏了什么。

| 指标 | 值 |
| --- | --- |
| 分类 | 前端 / Web |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | TypeScript |
| 星标 | 1,218 |
| 今日新增 | — |
| 仓库 | https://github.com/zuhairhalawa/AdvisoryGuard |

## 1. 它解决什么问题

安全公告通常在网页表单或 PR 中人工编辑，一次看似普通的修订（比如更正包名）可能悄悄抹掉 CVSS 向量或其他元数据；自动化评审时而能发现、时而不置可否，缺少可重复、可审计的前置检查手段。

## 2. 为什么是现在

项目 55 天获 1,218 星、224 fork，已发布到 v0.5.0 并配套 npm 包与 GitHub Action；近期提交集中在 YAML 标签规则、Git 分块读取大文件、首个提交前与空树比较等边界修复，说明在真实维护者反馈中快速打磨。

## 3. 关键能力

- Git 模式：对比暂存区或指定两个版本的安全公告 JSON，列出消失、变化与值得复核的字段
- 支持 JSON 与 YAML 输入、批量目录模式与确定性输出，便于接入 CI
- 按随仓固定并做哈希校验的 OpenSSF OSV Schema 校验，另补充 CVSS 必填基指标与真实日期等强化规则
- 完全离线：CLI 不含网络代码、无遥测、无 API Key，打包产物在断网环境测试
- 不修改任何文件，也不执行公告内容中的任何代码
- 提供 GitHub Action、pre-commit 钩子与清晰退出码

## 4. 架构与实现

项目是单包 TypeScript CLI：src/ 包含参数解析、Git 差异读取、YAML/JSON 解析适配、OSV 规则引擎与输出格式化，vendor/ 存放固定的 OSV Schema 与哈希，schemas/ 与 docs/ 提供规则说明，test/ 与 GitHub Action 的 action/ 目录覆盖行为测试与集成。运行时不依赖原生模块，构建产物为可直接 npx 执行的 JS 包，差异分析按前后两份公告的结构化字段逐项比对。

## 5. 上手路径

1. 先用 `npx advisoryguard diff before.json after.json` 在本地对比一份已修订的公告，阅读输出格式
2. 阅读 README 的 Rules 章节，确认默认规则与允许的参数（如 --allow package-renamed）
3. 在公告仓库的 CI 中加入 GitHub Action 或将提交固定到完整 SHA
4. 为编辑流程增加 pre-commit 钩子，让丢失字段在提交前就被发现
5. 把退出码接入流水线门禁，并按团队规范决定哪些差异阻断、哪些仅提示

## 6. 风险与边界

- 项目年轻、目前主要以单一维护者提交为主，长期维护与规则扩展存在不确定性
- 只覆盖公告 JSON 的结构与元数据校验，无法判断漏洞描述本身是否准确
- YAML 与自定义扩展字段的规则仍在迭代，升级版本可能改变告警行为
- GitHub Action 引用建议固定 SHA，避免标签被移动带来的供应链风险
- 规则可能产生误报，需要团队按实际编辑流程调整放行项

## 7. 谁该用 / 谁别碰

维护开源项目安全公告、OSV 数据或参与 CNA 流程的安全响应人员与依赖治理团队。

## 8. 评分依据

热度增速 **87** · 社区规模 **59** · 更新活跃 **61** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：AdvisoryGuard 把一类真实存在、后果隐蔽的编辑事故转化为确定性的差异检查，设计克制且离线可审计。它不替代漏洞分析，但很适合作为安全公告仓库的低成本门禁；随着规则继续扩展，值得纳入依赖安全工具链的常备项。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-21 · 依据仓库 README 与 GitHub 元数据</sub>
