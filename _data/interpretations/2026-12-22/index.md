# 2026-12-22 · 逐项解读目录

本期共 22 个项目，独立解读 22 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **订阅与配额被打包成一层可编程的本地网关**：yetone/magpie 把多家模型订阅与编码套餐收进一个本地网关并按代理切换模型与配额兜底，CodebuffAI/freebuff 用广告把编码代理的使用成本压到零，simplexai-labs/linger 与 incoai/splash 则把模型拉回本机推理。它们的共同点是把「模型从哪来、走哪条线路、花谁的钱」从各个代理里抽出来单独设计，开发者面对的不再是单一供应商，而是一套需要自己调度的供给网络。
- **代理技能从提示词合集走向可度量、可门禁的工程约束**：pbakaus/impeccable 用 63 条不依赖模型的确定性规则检查界面「模板感」，并输出 SARIF 接入 CI；DietrichGebert/ponytail 用 39 个任务、各 5 次的基准约束代理少写代码的同时必须保留测试；ag-ui-protocol/ag-ui 把代理事件流冻结成 1.0 规范。三者分别在视觉质量、代码质量与交互协议上把模糊要求变成可验证的契约。
- **「给代理用的工具」正在重写自身接口**：Bndrwe/bob 把 3D 引擎压缩成 1.1 MB 二进制与约一千 token 的脚本语言，每一步都回传闭合性、孔洞与部件接触检查让代理自我修正；1jehuang/jcode 允许代理改写并热重载自身源码，还用共享守护进程协调同一仓库里的多个代理；alibaba/open-code-review 把大厂自用的评审助手拆成确定管线加受约束的工具调用循环。它们不再要求人类在界面里点选，而是围绕代理的读写与自检能力重新组织交互。
- **本地优先的会议与桌面助手补齐数据流向说明**：fastrepl/anarlog 不派机器人入会，转写与笔记保存在本地 SQLite，并允许把摘要指向本地模型；crabrowser/cra 在 Arc 停服当天以原生 Swift 壳加 Chromium 内核提供迁移路径；juansebsol/re-pixel 把图像放大与修复完全放在本机完成。值得注意的是它们都明确划出了边界：联网搜索会把检索词发出、DRM 播放要回退系统框架、生成式放大可能补出原图没有的细节。
- **基础设施老将发布新版本，仍是当期最稳的参照系**：tokio-rs/tokio 准备 1.55.0、etcd-io/etcd 维护 3.5/3.6/3.7 多线补丁、getarcaneapp/arcane 进入 v3.4.2、benbjohnson/litestream 发布 v0.5.21、raysan5/raylib 更新到 6.2、alibaba/open-code-review 半年度迭代到 v1.14.17。这些项目的星标增速远不及热点新仓，但其提交密度、发布资产与问题处理流程构成了评估新项目时可靠的对标基准。
- **免费数据与商业服务之间的入口需要看清授权边界**：movekit-dev/exercise-database 以 CC BY 4.0 开放 708 个动作的元数据，同时把无水印 3D 动画留给商业包；yuliskov/SmartTube 的功能再完整，也受平台条款与近期安全事件约束；simplexai-labs/linger 的自定义许可证亦非标准开源许可。免费可用不等于可以无条件商用，采用前应把数据许可、商业引导与安全公告放在与技术能力同等的位置审视。

## AI / 大模型

- **1jehuang/jcode** · 🌟🌟🌟🌟🌗 4.5 — 让多个编码代理共享一个常驻后台进程，在同一仓库里并行且互不踩脚。（[Markdown](1jehuang__jcode.md) / [HTML](1jehuang__jcode.html)）
- **pbakaus/impeccable** · 🌟🌟🌟🌟🌗 4.5 — 把「什么是好设计」拆成 24 条可调用命令和 63 条确定性规则，装进你的编码代理。（[Markdown](pbakaus__impeccable.md) / [HTML](pbakaus__impeccable.html)）
- **yetone/magpie** · 🌟🌟🌟🌟🌗 4.5 — 把你付费的每一份模型订阅合成一个本地池，让任何代理都能挑任意模型。（[Markdown](yetone__magpie.md) / [HTML](yetone__magpie.html)）
- **DietrichGebert/ponytail** · 🌟🌟🌟🌟 4.0 — 给代理一个「懒得写多余代码」的资深同事人设，并要求用测试证明没省掉该省的部分。（[Markdown](DietrichGebert__ponytail.md) / [HTML](DietrichGebert__ponytail.html)）

## SKILL / MCP / Agent

- **Bndrwe/bob** · 🌟🌟🌟🌟🌗 4.5 — 一个约 1.1 MB、零依赖的 3D 引擎，用「给代理看的检查清单」替代手工建模界面。（[Markdown](Bndrwe__bob.md) / [HTML](Bndrwe__bob.html)）
- **simplexai-labs/linger** · 🌟🌟🌟🌟🌗 4.5 — 把「Claude 级」本地模型与个人代理装进消费级电脑，显存不够就让内存和 SSD 顶上。（[Markdown](simplexai-labs__linger.md) / [HTML](simplexai-labs__linger.html)）
- **fastrepl/anarlog** · 🌟🌟🌟🌟🌗 4.5 — 不开机器人、不上传录音的会议笔记：转写与笔记都留在本机 SQLite 里。（[Markdown](fastrepl__anarlog.md) / [HTML](fastrepl__anarlog.html)）
- **ag-ui-protocol/ag-ui** · 🌟🌟🌟🌟🌗 4.5 — 让任何代理框架用同一套事件语言，驱动任意前端界面。（[Markdown](ag-ui-protocol__ag-ui.md) / [HTML](ag-ui-protocol__ag-ui.html)）

## 前端 / Web

- **Bennettxai/FounderOS** · 🌟🌟🌟🌟 4.0 — 把一人公司的各个「部门」交给代理，在一个本地桌面面板里同时运转。（[Markdown](Bennettxai__FounderOS.md) / [HTML](Bennettxai__FounderOS.html)）
- **raysan5/raylib** · 🌟🌟🌟🌟 4.0 — 没有编辑器、没有可视化工具，只有一套让 C 语言写游戏重新变简单的库。（[Markdown](raysan5__raylib.md) / [HTML](raysan5__raylib.html)）

## 后端 / 云原生

- **juansebsol/re-pixel** · 🌟🌟🌟🌟 4.0 — Rust 写的本机图像放大与修复台：六类模型、分块处理、原图永不覆盖。（[Markdown](juansebsol__re-pixel.md) / [HTML](juansebsol__re-pixel.html)）
- **getarcaneapp/arcane** · 🌟🌟🌟🌟 4.0 — 面向所有人的现代 Docker 管理面板：v3 单二进制后端加固后的多环境控制台。（[Markdown](getarcaneapp__arcane.md) / [HTML](getarcaneapp__arcane.html)）
- **tokio-rs/tokio** · 🌟🌟🌟🌟 4.0 — Rust 异步的地基：调度、I/O 与取消语义都在这里，其它框架在其上生长。（[Markdown](tokio-rs__tokio.md) / [HTML](tokio-rs__tokio.html)）
- **etcd-io/etcd** · 🌟🌟🌟🌟 4.0 — 用 Raft 守住分布式系统最关键的那几 KB：强一致、可审计的键值存储。（[Markdown](etcd-io__etcd.md) / [HTML](etcd-io__etcd.html)）

## 数据 / 数据库

- **kividbio/kividb** · 🌟🌟🌟🌟 4.0 — 说同一种 Redis 协议，却用 Rust 重做了内存与线程模型的内存数据库。（[Markdown](kividbio__kividb.md) / [HTML](kividbio__kividb.html)）
- **benbjohnson/litestream** · 🌟🌟🌟🌟 4.0 — 给 SQLite 装上持续复制的安全网：追着 WAL 增量备份到远端。（[Markdown](benbjohnson__litestream.md) / [HTML](benbjohnson__litestream.html)）

## 开发工具 / 效率

- **CodebuffAI/freebuff** · 🌟🌟🌟🌟 4.0 — 靠广告养活的免费编码代理：不填 API Key，也能在桌面、终端和浏览器里写代码。（[Markdown](CodebuffAI__freebuff.md) / [HTML](CodebuffAI__freebuff.html)）
- **alibaba/open-code-review** · 🌟🌟🌟🌟 4.0 — 大厂自用多年后再开源：带工具调用与整文件审计的 AI 评审 CLI。（[Markdown](alibaba__open-code-review.md) / [HTML](alibaba__open-code-review.html)）

## 移动 / 桌面 / 跨端

- **movekit-dev/exercise-database** · 🌟🌟🌟🌟 4.0 — 一份 708 个动作、13 种语言的开放训练元数据，外加一个通向商业 3D 动画库的入口。（[Markdown](movekit-dev__exercise-database.md) / [HTML](movekit-dev__exercise-database.html)）
- **crabrowser/cra** · 🌟🌟🌟🌟 4.0 — Arc 停服当天接棒的原生 macOS 浏览器：保留侧边栏范式，换掉底层实现。（[Markdown](crabrowser__cra.md) / [HTML](crabrowser__cra.html)）
- **incoai/splash** · 🌟🌟🌟🌟 4.0 — 为 Apple 芯片重新组织的本地推理引擎：让编码代理在一台 Mac 上跑得更快、更省显存。（[Markdown](incoai__splash.md) / [HTML](incoai__splash.html)）
- **yuliskov/SmartTube** · 🌟🌟🌟🌟 4.0 — 为 Android TV 定制的第三方视频客户端，功能强大，但刚经历一次需要立即处置的安全事件。（[Markdown](yuliskov__SmartTube.md) / [HTML](yuliskov__SmartTube.html)）
