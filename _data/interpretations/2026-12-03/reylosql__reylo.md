---
date: 2026-12-03
repo: reylosql/reylo
category: ai
categoryLabel: AI / 大模型
rating: 4
language: Rust
stars: 1835
starGain: null
url: https://github.com/reylosql/reylo
tags: []
generatedAt: 2026-12-03T01:58:40.836Z
---

# reylosql/reylo · 项目解读

> **一句话**：SQL 文件本身就是类型源：不生成代码，让编译器去问数据库。

| 指标 | 值 |
| --- | --- |
| 分类 | AI / 大模型 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Rust |
| 星标 | 1,835 |
| 今日新增 | — |
| 仓库 | https://github.com/reylosql/reylo |

## 1. 它解决什么问题

在 TypeScript 里访问数据库，通常要把类型写两遍——手写一遍，或用 codegen 生成一遍。SQL 与类型分处两地维护，列改名后类型不会报错，错误被推到运行时。

## 2. 为什么是现在

TypeScript 7.1 引入的 content mappers 允许编译器在类型检查阶段读取非 TS 内容，reylo 正是踩在这个能力上：43 天积累 1,835 星，说明「编译期连库求证」已可用；同时 26 个未结 issue 也说明复杂查询的推断边界仍在收敛。

## 3. 关键能力

- 把 .sql 文件当模块 import，得到一个带参数、带返回类型的函数
- 类型来自数据库实际 schema，列名拼错在编译期即为类型错误
- 覆盖 Postgres、MySQL、SQLite、ClickHouse，可接 Neon、PlanetScale、D1、Turso 等托管形态
- 自选驱动（pg、postgres.js、mysql2、better-sqlite3），不绑定运行时
- 无 codegen、无生成文件、无 watcher，SQL 改动即时反映到类型

## 4. 架构与实现

编译期由 TypeScript 的 content mapper 解析 SQL，连库取表与列元数据，据此推断参数与结果类型；运行时只是普通驱动调用，不引入额外依赖。也就是说，类型正确性由「数据库当时的真实结构」担保，而不是由一份可能过期的生成文件担保。

## 5. 上手路径

1. 安装 typescript@next（当前 7.1 beta），确认项目编译器支持 content mappers
2. 安装 reylo 与所用数据库驱动，在 .env 里配连接串
3. 从一条简单查询开始，故意写错列名，确认编译期报错
4. 再迁移复杂查询（join、聚合、CTE），逐个确认推断结果

## 6. 风险与边界

- 依赖 beta 版编译器，正式版特性若有调整，工具链需跟随
- 类型检查需要数据库可达，CI 中要准备可连库或结构快照
- CTE、窗口函数等复杂语法的推断可能不完整，26 个未结 issue 多集中于此

## 7. 谁该用 / 谁别碰

适合能同时掌控 TypeScript 工具链与数据库连接的团队，尤其是已有大量存量 SQL、希望消除类型与 SQL 两处维护的人；不适合数据库不可达、或必须锁定稳定编译器的环境。

## 8. 评分依据

热度增速 **93** · 社区规模 **56** · 更新活跃 **65** · 工程成熟 **85**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：方向是消除 codegen 这层中间产物，让「SQL 即契约」成立，思路上比再写一个生成器更彻底；但它踩在 beta 特性上，建议先在小项目验证复杂查询的推断覆盖率，再考虑迁移核心链路。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-03 · 依据仓库 README 与 GitHub 元数据</sub>
