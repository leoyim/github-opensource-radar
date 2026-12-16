---
date: 2026-12-14
repo: igor-alexandrov/tabletist
category: data
categoryLabel: 数据 / 数据库
rating: 3.5
language: Rust
stars: 303
starGain: 8
url: https://github.com/igor-alexandrov/tabletist
tags: [cross-platform, database, database-client, database-gui, desktop-app, egui, gui, hyprland]
generatedAt: 2026-12-14T01:51:26.650Z
---

# igor-alexandrov/tabletist · 项目解读

> **一句话**：一个几十 MB 的数据库客户端，用一条 SQL 把 CSV 文件和线上库连起来查。

| 指标 | 值 |
| --- | --- |
| 分类 | 数据 / 数据库 |
| 评分 | 🌟🌟🌟🌗 3.5 / 5.0 |
| 语言 | Rust |
| 星标 | 303 |
| 今日新增 | +8 |
| 仓库 | https://github.com/igor-alexandrov/tabletist |

## 1. 它解决什么问题

查一次数据常要在两类工具间跳：GUI 客户端连库，电子表格开 CSV，想 join 就得先把文件导进临时表。重型客户端启动慢、吃内存，轻量工具又不支持多数据源与只读保护。

## 2. 为什么是现在

75 天 303 星、23 fork、16 个未结 issue，当日 +8，MIT。它把「文件即表」做成核心能力：CSV/TSV/Parquet/JSON/Excel 文件夹通过内置 DuckDB 直接当表打开，能和 PostgreSQL/MySQL/SQLite 的线上表在一条 SQL 里 join；README 还把启动时间、首屏内存、同量数据内存与安装包体积列成对比表。

## 3. 关键能力

- 多数据源：PostgreSQL、MySQL/MariaDB、SQLite、BigQuery、Redis
- 文件即表：CSV/TSV/Parquet/JSON/NDJSON/Excel 文件夹经 DuckDB 打开为表，可与线上库 join
- 只读保护：连接可按开关以只读方式打开，避免误改生产数据
- 凭据管理：密码存系统钥匙串，或每次询问
- 网格内直接编辑可写连接的表值，服务端排序与分页、带原始 WHERE 的过滤条
- 启动时间、内存占用与包体积的量化对比，可自行复核

## 4. 架构与实现

Rust + egui 的原生 GUI，单进程内直接嵌入各数据库驱动与 DuckDB：文件类数据源由 DuckDB 承担解析与查询，远端库走各自协议并把排序、分页、过滤下推；界面层只持有当前结果集，因此内存占用与结果规模相关而与库大小无关。

## 5. 上手路径

1. 先连一个只读副本，把「打开只读」打开，确认写操作被拦
2. 用文件夹连接打开一批 CSV，验证类型推断与异常值的定位提示
3. 试一次跨源 join（文件 + 线上表），确认下推的过滤条件符合预期
4. 大数据量场景观察首屏与滚动时的内存曲线，据此决定分页粒度

## 6. 风险与边界

- 303 星意味着采用面小，边缘 SQL 语法与少见类型组合需自测
- 文件即表依赖 DuckDB 的类型推断，脏数据可能被静默转换
- 可写连接的网格编辑没有事务预览，生产库建议一律只读打开
- BigQuery 与 Redis 为只读连接，功能边界与关系型库不一致

## 7. 谁该用 / 谁别碰

经常在文件与数据库之间搬数据、又不想装重型 IDE 的工程师与分析师；小内存机器上尤其合适。

## 8. 评分依据

热度增速 **87** · 社区规模 **44** · 更新活跃 **64** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **3.5 星**）

**结论**：它把「轻」当成了功能而不是妥协：用嵌入式 DuckDB 换掉导入导出这一步，是同类客户端里少见的正确抽象。项目还小，适合当日常副手，暂不宜作为团队唯一工具。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-14 · 依据仓库 README 与 GitHub 元数据</sub>
