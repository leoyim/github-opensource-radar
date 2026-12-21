---
date: 2026-12-21
repo: mdiri-ai/SoduWork
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4.5
language: JavaScript
stars: 10436
starGain: null
url: https://github.com/mdiri-ai/SoduWork
tags: [agent-harness, agent-orchestration, agent-workflows, ai-agents, ai-workflows, anti-slop, claude-code, codex]
generatedAt: 2026-12-21T03:00:19.325Z
---

# mdiri-ai/SoduWork · 项目解读

> **一句话**：聊天以回答结束，SoduWork 的请求以提出者签收结束：把 AI 工作纳入可验收的团队流程。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | JavaScript |
| 星标 | 10,436 |
| 今日新增 | — |
| 仓库 | https://github.com/mdiri-ai/SoduWork |

## 1. 它解决什么问题

agent 让产出变快，但团队对结果的信任并没有同步建立：验收标准常常事后才补，检查产出又耗掉省下的时间；一个人的成功做法留在聊天记录里无法复用，多个 AI 订阅之间也没有统一的工作规范与审计记录。

## 2. 为什么是现在

项目成立 53 天已获 10,436 星、1,053 fork，迭代到 v1.14.2 并持续发布 18 个资产的桌面安装包；贡献者十余人，近期提交密集覆盖桌面端预热、历史恢复与烟雾测试，PR 与 issue 互动频繁，已从概念验证进入高频迭代阶段。

## 3. 关键能力

- 一个 harness 执行、另一个 harness 在不同模型上按验收标准审查，不通过则带原因退回
- 多 harness 统一适配：Pi、OpenCode、DeepSeek Harness、Qwen Code、Kimi Code、Codex 等可在对话中途切换并保留历史与工作目录
- 事务池协作：AI 补全验收标准，可指派给自己、同事或 agent，最终由提出者人工签收
- 把跑通的对话保存为团队插件，经审核后按团队或个人授权，可随时收回并持续改进
- 模型目录按步骤选模型：常规步骤用便宜或本地模型，关键步骤用强模型，长任务可交给自建云 runner
- 治理与可观测：角色、用量、成本与操作审计日志，以及插件审核记录
- 桌面客户端覆盖 Windows、macOS、Linux，另有浏览器管理台与 Docker Compose 自托管方案

## 4. 架构与实现

系统由 Hub 服务、管理台与桌面客户端三部分组成：Hub 统一管理事务池、模型目录、agent 适配层、插件仓库与审计数据；桌面客户端通过 ACP 或自定义适配器连接各 harness，会话历史、工作目录与插件跟随请求流转；自托管部署以 Docker 启动 Hub、管理台与 PostgreSQL，首次运行脚本完成依赖安装与初始管理员口令设置。插件由对话导出并经审核入库，权限按团队与个人粒度授予。

## 5. 上手路径

1. 先阅读 README 与 docs/getting-started，确认本机已安装 Python 3.12 与 Node.js 22
2. 从源码启动 `start.sh --desktop` 或下载对应平台安装包，连接同一个 Hub 并设置管理员密码
3. 在管理台的模型目录中添加一个 OpenAI 兼容对话模型，用一个小任务验证推理链路
4. 把常用流程跑通后保存为插件，试用审核与授权功能，观察审计日志是否完整
5. 团队部署时用 Docker 自托管并置于 HTTPS 反向代理之后，先以公测心态在小范围使用

## 6. 风险与边界

- 项目仍标注 public beta，接口与插件格式可能随版本变化，不建议直接承载核心生产流程
- 自托管需要维护 Hub、管理台与 PostgreSQL，权限与密钥管理责任在部署方
- Codex 等 harness 使用各自账号与登录体系，不会自动复用 Hub 里的 API Key，配置成本需提前评估
- 插件由对话生成并共享，若审核不严可能夹带提示词注入或敏感信息
- 多模型与多 harness 并发调用会产生用量与费用，需依赖成本面板与配额控制

## 7. 谁该用 / 谁别碰

需要多人协作使用 AI 完成交付、又要求验收与审计记录的工程团队，以及希望把个人工作方法沉淀为团队资产的开发者。

## 8. 评分依据

热度增速 **97** · 社区规模 **76** · 更新活跃 **66** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：SoduWork 的差异化不在模型或 harness 本身，而在把「验收标准—独立审查—人工签收—插件复用」做成默认流程，正面回应了团队对 AI 产出的信任问题。公测期与多组件部署意味着运维成本不低，适合愿意先在小团队试点的组织。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-21 · 依据仓库 README 与 GitHub 元数据</sub>
