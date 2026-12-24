# 2026-12-24 · 逐项解读目录

本期共 22 个项目，独立解读 22 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **基础设施开始直接服务「代理」，而不是只服务人**：sai2fast/zword 把二进制反编译做成代理可调一次的工具，citrolabs/ego-lite 给代理一块不与用户争抢的浏览器空间，google/skills 把云产品操作流程打包成技能，XinaTian/MROffice 用 MCP 让代理读写真实 Office 文件。它们的共同点是重写交互契约：输出要可被程序消费，并附带可核对的证据或权限边界，而非仅提供一张给人看的界面。
- **编码代理的「审批与提醒」成为独立产品层**：Louis-CFM/coucou 把代理权限确认搬到 Mac 刘海、锁屏与手机；nrwl/nx 强调命令行输出面向代理优化，并用 MCP 让本地代理读取 CI 失败信息；onlook-dev/onlook 不绑定自家模型，而是接入用户已有的编码代理。代理数量增多后，谁负责把状态、审批与上下文送到人眼前，正在变成新的工具位置。
- **原生重写的老议题，落到具体基础件上**：gelenmedya/rustyfiles 用 Rust 重做文件管理器，astral-sh/ruff 用 Rust 加速 Python 检查与格式化，caddyserver/caddy 用 Go 单二进制承接证书与协议演进，jetbrains/kotlin 的编译器仍是多平台语言的基座。它们并不追逐新概念，而是把长期存在的卡顿、部署繁琐与工具割裂问题逐一削掉。
- **数据与自动化平台把 AI 入口内置为标准能力**：directus/directus 同时提供 REST/GraphQL、字段级权限与原生 MCP 服务，n8n-io/n8n 把可视化画布、代码节点与多模型代理编排放进同一运行环境，supabase/supabase 以 Postgres 为核心扩展认证、存储与向量检索，apache/airflow 继续承担工作流调度的基座。平台竞争的重点，从「能不能接模型」转向「权限、审计与可运维性是否够用」。
- **远程控制与自托管回到视野，但安全仍是门槛**：pepedd864/open-remote 以局域网免账号配对和自托管服务端为卖点，今日新增近八百星；这类工具权限极高、直接接触屏幕与输入，而项目仅三周、代码与协议尚未经长期审视。同样，coucou 需要麦克风与录屏权限，ego-lite 要共享已登录状态：能力越贴近系统底层，边界设计越该先于功能列表被讨论。
- **成熟项目仍是可靠性的锚点**：huggingface/transformers、louislam/uptime-kuma、microsoft/PowerToys、solidjs/solid、nautechsystems/nautilus_trader 等长期项目今日仍在榜。它们的新增星标不算突出，但版本节奏、文档与迁移指南完整，适合作为团队选型时的基线：新项目证明「能做什么」，老项目回答「出问题时怎么办」。

## AI / 大模型

- **sai2fast/zword** · 🌟🌟🌟🌟 4.0 — 给 AI 代理用的二进制反编译引擎（[Markdown](sai2fast__zword.md) / [HTML](sai2fast__zword.html)）
- **deepseek-ai/3FS** · 🌟🌟🌟🌟 4.0 — 为 AI 训练与推理打造的分布式文件系统（[Markdown](deepseek-ai__3FS.md) / [HTML](deepseek-ai__3FS.html)）
- **nautechsystems/nautilus_trader** · 🌟🌟🌟🌟 4.0 — Rust 内核 + Python 控制面的交易引擎（[Markdown](nautechsystems__nautilus_trader.md) / [HTML](nautechsystems__nautilus_trader.html)）
- **huggingface/transformers** · 🌟🌟🌟🌟 4.0 — 模型定义与推理的事实标准库（[Markdown](huggingface__transformers.md) / [HTML](huggingface__transformers.html)）

## SKILL / MCP / Agent

- **XinaTian/MROffice** · 🌟🌟🌟🌟 4.0 — 带 AI 与 MCP 的可自托管办公编辑器（[Markdown](XinaTian__MROffice.md) / [HTML](XinaTian__MROffice.html)）
- **google/skills** · 🌟🌟🌟🌟 4.0 — Google 官方发布的代理技能包（[Markdown](google__skills.md) / [HTML](google__skills.html)）
- **citrolabs/ego-lite** · 🌟🌟🌟🌟 4.0 — 代理专用浏览器，和你的浏览互不打扰（[Markdown](citrolabs__ego-lite.md) / [HTML](citrolabs__ego-lite.html)）

## 前端 / Web

- **JetBrains/kotlin** · 🌟🌟🌟🌟🌗 4.5 — Kotlin 语言的官方源码仓库（[Markdown](JetBrains__kotlin.md) / [HTML](JetBrains__kotlin.html)）
- **solidjs/solid** · 🌟🌟🌟🌟🌗 4.5 — 无虚拟 DOM 的细粒度响应式 UI 库（[Markdown](solidjs__solid.md) / [HTML](solidjs__solid.html)）
- **nrwl/nx** · 🌟🌟🌟🌟🌗 4.5 — 缓存与增量优先的 Monorepo 工程平台（[Markdown](nrwl__nx.md) / [HTML](nrwl__nx.html)）
- **onlook-dev/onlook** · 🌟🌟🌟🌟🌗 4.5 — 在真实代码库上做可视化编辑的桌面工具（[Markdown](onlook-dev__onlook.md) / [HTML](onlook-dev__onlook.html)）

## 后端 / 云原生

- **louislam/uptime-kuma** · 🌟🌟🌟🌟 4.0 — 开箱即用的自托管监控面板（[Markdown](louislam__uptime-kuma.md) / [HTML](louislam__uptime-kuma.html)）
- **caddyserver/caddy** · 🌟🌟🌟🌟 4.0 — 默认自动 HTTPS 的现代 Web 服务器（[Markdown](caddyserver__caddy.md) / [HTML](caddyserver__caddy.html)）
- **astral-sh/ruff** · 🌟🌟🌟🌟 4.0 — 用 Rust 重写的极速 Python 检查器（[Markdown](astral-sh__ruff.md) / [HTML](astral-sh__ruff.html)）

## 数据 / 数据库

- **directus/directus** · 🌟🌟🌟🌟🌗 4.5 — 把任意 SQL 库变成 API 与管理面板（[Markdown](directus__directus.md) / [HTML](directus__directus.html)）
- **supabase/supabase** · 🌟🌟🌟🌟🌗 4.5 — 以 Postgres 为核心的应用开发平台（[Markdown](supabase__supabase.md) / [HTML](supabase__supabase.html)）
- **apache/airflow** · 🌟🌟🌟🌟 4.0 — 用 Python 定义调度的数据编排平台（[Markdown](apache__airflow.md) / [HTML](apache__airflow.html)）

## 开发工具 / 效率

- **n8n-io/n8n** · 🌟🌟🌟🌟🌗 4.5 — 可视化画布 + 代码的自动化与代理编排平台（[Markdown](n8n-io__n8n.md) / [HTML](n8n-io__n8n.html)）

## 移动 / 桌面 / 跨端

- **gelenmedya/rustyfiles** · 🌟🌟🌟🌟🌗 4.5 — 不会卡顿的 Rust 文件管理器（[Markdown](gelenmedya__rustyfiles.md) / [HTML](gelenmedya__rustyfiles.html)）
- **Louis-CFM/coucou** · 🌟🌟🌟🌟🌗 4.5 — 在刘海和锁屏上看着你的编码代理（[Markdown](Louis-CFM__coucou.md) / [HTML](Louis-CFM__coucou.html)）
- **microsoft/PowerToys** · 🌟🌟🌟🌟🌗 4.5 — 微软官方的 Windows 效率工具箱（[Markdown](microsoft__PowerToys.md) / [HTML](microsoft__PowerToys.html)）
- **pepedd864/open-remote** · 🌟🌟🌟🌟 4.0 — 可自托管的跨平台远程桌面（[Markdown](pepedd864__open-remote.md) / [HTML](pepedd864__open-remote.html)）
