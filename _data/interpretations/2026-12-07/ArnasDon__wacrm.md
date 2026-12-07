---
date: 2026-12-07
repo: ArnasDon/wacrm
category: frontend
categoryLabel: 前端 / Web
rating: 4
language: TypeScript
stars: 3597
starGain: 357
url: https://github.com/ArnasDon/wacrm
tags: [crm, crm-template, mcp-server, nextjs, no-code, open-source-crm, sales-pipeline, self-hosted]
generatedAt: 2026-12-07T01:51:53.285Z
---

# ArnasDon/wacrm · 项目解读

> **一句话**：一个可以 fork 走、改成自己品牌的 WhatsApp CRM。

| 指标 | 值 |
| --- | --- |
| 分类 | 前端 / Web |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | TypeScript |
| 星标 | 3,597 |
| 今日新增 | +357 |
| 仓库 | https://github.com/ArnasDon/wacrm |

## 1. 它解决什么问题

中小企业用 WhatsApp 做销售，官方 Business API 只给通道，收件箱、联系人、管道与群发都要自己拼；商业 SaaS 按坐席收费且数据不在自己手上。

## 2. 为什么是现在

官方 API 的模板与合规流程已经稳定，自托管模板才有落地空间。234 天 3,597 星、7,465 fork，fork 数超过星标，正说明「拿走自用」是主要用法。

## 3. 关键能力

- 共享收件箱：多人协作处理同一号码的会话
- 联系人与自定义字段、CSV 导入、去重
- 销售管道看板，会话与商机双向关联
- 群发基于 Meta 已审模板，带送达与已读统计
- 无代码自动化：以入站消息、新联系人等事件触发

## 4. 架构与实现

前端是 Next.js 应用，后端接官方 WhatsApp Business API，会话与联系人存在自己的数据库；自动化用触发器加动作的规则表实现，AI 回复走用户自带的 OpenAI 或 Anthropic 密钥。部署即复制仓库，升级要靠自己合并上游。

## 5. 上手路径

1. 先在 Meta 侧准备好 Business 账号与应用，拿到 API 凭证
2. fork 后填环境变量，本地起一次确认能收发消息
3. 接一个测试号码跑通模板审批与群发
4. 上线前确认数据备份与升级策略

## 6. 风险与边界

- 群发受 Meta 模板审批与频控约束，不是发得越多越好
- fork 后上游更新需手动合并，长期维护成本在己方
- 部署推荐位带推广链接，属作者变现
- 自托管意味着消息数据与合规责任都在自己身上

## 7. 谁该用 / 谁别碰

适合有技术能力、想把客户数据留在自己服务器上的中小团队。没有运维能力的话，用成熟 SaaS 更省心。

## 8. 评分依据

热度增速 **93** · 社区规模 **74** · 更新活跃 **51** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它的产品形态（模板 + fork 部署）比功能更值得注意：把自托管做成默认路径，代价是把升级责任也交给了使用者。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-07 · 依据仓库 README 与 GitHub 元数据</sub>
