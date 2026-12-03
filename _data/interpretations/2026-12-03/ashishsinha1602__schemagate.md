---
date: 2026-12-03
repo: ashishsinha1602/schemagate
category: data
categoryLabel: 数据 / 数据库
rating: 3
language: Python
stars: 129
starGain: 2
url: https://github.com/ashishsinha1602/schemagate
tags: [access-control, ai-agents, data-engineering, database, gemini-cli-extension, langchain, llm, mcp]
generatedAt: 2026-12-03T01:58:40.836Z
---

# ashishsinha1602/schemagate · 项目解读

> **一句话**：先按权限裁剪表，再谈检索：受限的表根本不该进提示词。

| 指标 | 值 |
| --- | --- |
| 分类 | 数据 / 数据库 |
| 评分 | 🌟🌟🌟 3.0 / 5.0 |
| 语言 | Python |
| 星标 | 129 |
| 今日新增 | +2 |
| 仓库 | https://github.com/ashishsinha1602/schemagate |

## 1. 它解决什么问题

text-to-SQL 的常见做法是把整个 schema 塞进提示词。大库上这既是成本问题，也是安全问题——模型看到了它不该看到的表，就可能在回答里泄露结构。

## 2. 为什么是现在

87 天 129 星，且给出了可复跑的基准：在 50 张表以上的库上，schema token 中位减少 91.1%；在 LiveSQLBench-Large-v1 上取得 40.21%，并有第三方团队的复现记录。这类「结论可核查」的项目在数据方向并不多见。

## 3. 关键能力

- 按调用者的数据库授权先做过滤，受限表不进入候选集
- 在授权范围内用 BM25 与向量相似度做混合检索，倒数排名融合排序
- 支持 Postgres、Oracle、MySQL、SQL Server、SQLite
- 提供 hints（用业务语言描述对象）与 glossary（统一术语）两层人工校正
- 可作为库接入 LangChain、LlamaIndex、MCP 或任意 SQL agent，也带 studio 界面

## 4. 架构与实现

用 SQLAlchemy 反射得到 schema，先套上权限视图，再检索排序，提示词只包含最终选中的对象；索引覆盖表名、列名、注释、hints 与视图定义。基准用固定的 1,201 对象夹具，token 数用 tiktoken 的 cl100k 计数，脚本可重跑。

## 5. 上手路径

1. 安装后填入数据库连接串（支持 postgres/mysql 等 URL 形式）
2. 在设置里选择模型 provider 并填入 key
3. 用自然语言提一个问题，检查返回的对象是否在授权范围内
4. 对常被选错的对象补 hints，对术语歧义补 glossary

## 6. 风险与边界

- 权限模型必须与数据库实际授权一致，配置漂移会导致过滤失效
- 检索选错表时回答会跑偏，README 有专章讨论但无法自动消除
- 不同方言的验证深度不一，Oracle 与 SQL Server 的覆盖需自行复测

## 7. 谁该用 / 谁别碰

适合向业务方开放「自己问数」、同时又必须遵守列级/行级权限的数据团队；也适合把 SQL agent 接入内部系统、需要可审计边界的开发者。

## 8. 评分依据

热度增速 **67** · 社区规模 **35** · 更新活跃 **55** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **3.0 星**）

**结论**：「权限先于检索」这个顺序是它相对同类的主要差异，也是正确做法——把不可见的东西排除在候选之外，比事后过滤回答可靠得多。它的基准与复现记录，让这个结论可以被别人验证。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-03 · 依据仓库 README 与 GitHub 元数据</sub>
