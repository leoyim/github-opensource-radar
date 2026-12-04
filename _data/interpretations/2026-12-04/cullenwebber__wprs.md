---
date: 2026-12-04
repo: cullenwebber/wprs
category: data
categoryLabel: 数据 / 数据库
rating: 4
language: Rust
stars: 234
starGain: null
url: https://github.com/cullenwebber/wprs
tags: [cloudflare, cms, gutenberg, mysql, performance, postgresql, rust, sqlite]
generatedAt: 2026-12-04T02:05:16.127Z
---

# cullenwebber/wprs · 项目解读

> **一句话**：用 Rust 重写 WordPress，赌的是「运行时可以换，后台不能变」。

| 指标 | 值 |
| --- | --- |
| 分类 | 数据 / 数据库 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Rust |
| 星标 | 234 |
| 今日新增 | — |
| 仓库 | https://github.com/cullenwebber/wprs |

## 1. 它解决什么问题

WordPress 撑起大量站点，但 PHP-FPM 的运行成本一直高：内存占用大、冷启动慢、并发上来就要堆 worker。想换运行时，又舍不得 wp-admin、块编辑器与主题生态。

## 2. 为什么是现在

WordPress 的 REST API 与区块协议已经足够稳定，使「保持对外契约、重写内部实现」第一次具备可行性。19 天 234 星说明这个想法有人认，但 0 个未结 issue 也说明真实使用量还很小。

## 3. 关键能力

- 保留 wp-admin、块编辑器、站点编辑器、媒体库、多站点、cron、feed、sitemap 与自带主题
- 实现全部 257 条 REST 路由、77 个 XML-RPC 方法与内置 WP-CLI
- 存储可选 MySQL、MariaDB、PostgreSQL/Neon 或嵌入式 SQLite
- 媒体可落本地磁盘、S3/R2 或 Vercel Blob
- 内置内存级 DB 与 HTTP 缓存，写入时自动失效
- 附带 SDK 与兼容 ACF 的自定义字段插件、安全插件

## 4. 架构与实现

单二进制内实现 WordPress 的核心语义：请求路由、模板渲染、区块解析、REST 与 XML-RPC 协议层，再通过抽象存储层对接多种数据库。缓存分两级——查询结果缓存与预渲染响应缓存，均在写操作时失效。这样既保留了插件与主题所依赖的对外契约，又把运行时从 PHP 解释执行换成了编译后的服务。

## 5. 上手路径

1. 先用 SQLite 模式起一个空站，确认后台能登录、能发文
2. 导入一份真实的 WXR 数据，检查媒体与固定链接是否完好
3. 装一个自带主题，逐页比对与 PHP 版的渲染差异
4. 再切到 MySQL，用同一份数据跑并发压测复现 README 的数字

## 6. 风险与边界

- PHP 插件无法直接运行，只能用作者重写的那批，生态是最大短板
- 0 个未结 issue 更像「还没人深度使用」，而非「没有问题」
- 257 条 REST 路由的实现与官方行为可能有细微偏差，第三方客户端易踩
- 许可证为自定义条款（NOASSERTION），商用前必须逐条确认

## 7. 谁该用 / 谁别碰

适合对性能敏感、站点以内容为主且插件依赖少的团队；也适合想把 WordPress 数据迁移到现代运行时的研究者。不适合插件重度依赖的电商或会员站。

## 8. 评分依据

热度增速 **98** · 社区规模 **42** · 更新活跃 **62** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：这是本期最「重」的一次重写：不是为了炫技，而是瞄准 PHP-FPM 这个具体成本。能否成立不取决于性能数字，而取决于插件生态的迁移成本——这一项目前几乎无解。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-04 · 依据仓库 README 与 GitHub 元数据</sub>
