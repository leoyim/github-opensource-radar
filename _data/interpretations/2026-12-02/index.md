# 2026-12-02 · 逐项解读目录

本期共 20 个项目，独立解读 20 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **20 项、7 个方向：一条线在给判断留下依据，一条线在把外壳换掉**：本期 20 项分布在 ai 3 / agent 4 / frontend 3 / backend 2 / data 2 / tools 2 / mobile 4。第一条线是「让结论可核对」：floorplan 把代码库画成能点的图，k8s-cpu-limits-analyzed 把最佳实践做成可复跑的实验，Datly 让每个数字都能点回原始表行，GEOInflow 把「谁抓了我的站」变成可观测项，gstack 甚至公开自己的输赢。第二条线是「换掉底下那一层」：tsrs 用 Rust 重写类型检查器，opencode-rune 拆掉 Electron，lobe-mygo 绕开 WebView，foxhound 把主机着色器翻译到 PC，airhand 用 QUIC 重做传输。前者在给判断留证据，后者在给执行换更短的路。
- **「可验证」不再是加分项，而是新的品类入口**：四个项目从不同角度把「你能自己核对」当作产品核心：gstack 用同一模型跑对照组并删掉输掉的技能；k8s-cpu-limits-analyzed 把清单、脚本与原始数据放进同一个仓库；Datly 把生成结果与 ground-truth 表行绑定；GEOInflow 给指标配公开公式与证据链。共同点是——它们都不要求你相信作者的结论，而是提供一条能自己走一遍的路径。这在 AI 产出泛滥的当下，比再多功能描述都更能建立信任。
- **agent 方向的重心从「能做什么」转到「在哪里协作、由谁兜底」**：本期四项 agent 项目没有一个在比模型能力：gstack 做评审与破坏性命令守卫，clara 把任务看板放进仓库让代理领票干活，switch 让代理以「同事」身份进入 Slack/Teams 频道，genoffice 把代理的产出落成真实 .docx/.pptx。它们回答的是同一类问题——当代理参与交付，权限、状态与证据放在哪里。615 个未结 issue（switch）与 146 fork／5 天（clara）分别说明：真实部署量在上升，接入成本也仍然是门槛。
- **移动与桌面端：把「原生」重新定义为「不经过浏览器」**：mobile 四项里三项都在拆 Web 外壳或绕开模拟层：opencode-rune 用 GPU 直接光栅化字形、懒加载 CEF；airhand 用 QUIC + 硬编把远程桌面做到 120fps；foxhound 干脆把主机着色器翻译成 DXIL 而不模拟整机。lobe-mygo 则是同一判断在 Go 生态的投影——组件由 GPU 绘制，不塞 WebView。这一批项目的共同前提是：Web 外壳带来的启动、内存与延迟成本，已经开始超过它带来的开发便利。
- **「一个人 + 一群代理」的交付节奏，开始有配套工具**：gstack 的公开数据给出一个可参照的量级：14 天内一组代理 crew 合并 197 个 PR，问题中位修复时间 2.4 天，同时用 25 万条历史命令验证守卫的拦截率。clara 则把这种节奏所需的状态管理落到仓库里。值得注意的不是数字本身，而是「先建评测、再谈能力」的顺序——这也是本期最值得带走的方法论：当产出速度提高到人的审查速度之上，瓶颈必然转移到「如何确认它对」。
- **本期入选结构：老项目提供基线，新项目提供方向**：年龄跨度从 5 天（foxhound、clara）到 374 天（cc-switch-cli），中位数约 51 天；4 项千星以上（gstack 14.3 万、genoffice 1.3 万、Mika 1.06 万、switch 5,017）。语言分布上 Rust 五席、TypeScript 四席、Python 三席，Rust 的集中出现与「重写底层」这条主线直接相关。强 copyleft 仅 foxhound 一项（GPL-3.0，占 5%），其余以 MIT 为主——与上一期 25% 的 copyleft 比例相比明显回落。

## AI / 大模型

- **haydenschmitty/floorplan** · 🌟🌟🌟🌗 3.5 — 先看见，再改代码：让编码代理把你自己的项目画成一张能点的图。（[Markdown](haydenschmitty__floorplan.md) / [HTML](haydenschmitty__floorplan.html)）
- **Luofeng-Cloud/WeChat-AI-AutoReply** · 🌟🌟🌟 3.0 — 不抢鼠标、不弹窗、不越界的微信自动回复：把「不打扰」当成第一需求做。（[Markdown](Luofeng-Cloud__WeChat-AI-AutoReply.md) / [HTML](Luofeng-Cloud__WeChat-AI-AutoReply.html)）
- **NerverDevs/nervecenter** · 🌟🌟🌟 3.0 — 把散落在各家 CLI 的账号收成一个本地入口，再按需分发给任意客户端。（[Markdown](NerverDevs__nervecenter.md) / [HTML](NerverDevs__nervecenter.html)）

## SKILL / MCP / Agent

- **garrytan/gstack** · 🌟🌟🌟🌟🌗 4.5 — 给编码代理配一个会顶回来的小型工程团队，并且公开自己的输赢。（[Markdown](garrytan__gstack.md) / [HTML](garrytan__gstack.html)）
- **sherwinvishesh/clara** · 🌟🌟🌟🌗 3.5 — 看板放进仓库，人和代理看同一块板。（[Markdown](sherwinvishesh__clara.md) / [HTML](sherwinvishesh__clara.html)）
- **sandbox-quantum/switch** · 🌟🌟🌟🌗 3.5 — 让代理直接进你的 Slack 频道上班，而不是再开一个工具。（[Markdown](sandbox-quantum__switch.md) / [HTML](sandbox-quantum__switch.html)）
- **genspark-ai/genoffice** · 🌟🌟🌟🌗 3.5 — AI 编辑 Office 文件，但只重写你改过的那几段字节。（[Markdown](genspark-ai__genoffice.md) / [HTML](genspark-ai__genoffice.html)）

## 前端 / Web

- **thesysdev/open-intelligent-ui** · 🌟🌟🌟🌗 3.5 — 让模型的回答变成一屏能点的界面，而不是一段文字。（[Markdown](thesysdev__open-intelligent-ui.md) / [HTML](thesysdev__open-intelligent-ui.html)）
- **oxc-project/tsrs** · 🌟🌟🌟🌗 3.5 — 用 Rust 重写 TypeScript 7 的类型检查器，目标是无感替换。（[Markdown](oxc-project__tsrs.md) / [HTML](oxc-project__tsrs.html)）
- **lobehub/lobe-mygo** · 🌟🌟🌟 3.0 — 把 Lobe 的设计语言画进纯 Go 的原生窗口里，不走 WebView。（[Markdown](lobehub__lobe-mygo.md) / [HTML](lobehub__lobe-mygo.html)）

## 后端 / 云原生

- **inevolin/k8s-cpu-limits-analyzed** · 🌟🌟🌟 3.0 — 把「别设 CPU limit」这条老建议，做成可复现的实验。（[Markdown](inevolin__k8s-cpu-limits-analyzed.md) / [HTML](inevolin__k8s-cpu-limits-analyzed.html)）
- **prateekjaindev/homelab** · 🌟🌟🌟 3.0 — 一个专门用来弄坏的三节点集群：所有控制面同时跑负载。（[Markdown](prateekjaindev__homelab.md) / [HTML](prateekjaindev__homelab.html)）

## 数据 / 数据库

- **arpanjot-coding/Datly** · 🌟🌟🌟🌗 3.5 — AI 生成的每个数字，都要能点回原始表的那一行。（[Markdown](arpanjot-coding__Datly.md) / [HTML](arpanjot-coding__Datly.html)）
- **yaojingang/GEOInflow** · 🌟🌟🌟🌗 3.5 — 在 AI 搜索时代，先弄清谁在抓你的站、哪些页面从没被看过。（[Markdown](yaojingang__GEOInflow.md) / [HTML](yaojingang__GEOInflow.html)）

## 开发工具 / 效率

- **cristipufu/strata-files** · 🌟🌟🌟 3.0 — Finder 的三个老毛病——找不到、看不清、搬不动——一次解决。（[Markdown](cristipufu__strata-files.md) / [HTML](cristipufu__strata-files.html)）
- **SaladDay/cc-switch-cli** · 🌟🌟🌟 3.0 — 同时用五个 CLI 的人，需要的不是更多配置，而是一个开关。（[Markdown](SaladDay__cc-switch-cli.md) / [HTML](SaladDay__cc-switch-cli.html)）

## 移动 / 桌面 / 跨端

- **readmet3xt-lab/foxhound** · 🌟🌟🌟🌟🌗 4.5 — 把主机的着色器翻译到 PC 上跑：一层兼容层，不做整机模拟。（[Markdown](readmet3xt-lab__foxhound.md) / [HTML](readmet3xt-lab__foxhound.html)）
- **anomalyco/opencode-rune** · 🌟🌟🌟🌟 4.0 — 把 Electron 那一层整个拆掉，用 GPU 直接画一个编码客户端。（[Markdown](anomalyco__opencode-rune.md) / [HTML](anomalyco__opencode-rune.html)）
- **wangzan101/Mika** · 🌟🌟🌟🌟 4.0 — 一句话交代，它在后台的另一块屏上替你把事办完。（[Markdown](wangzan101__Mika.md) / [HTML](wangzan101__Mika.html)）
- **sqlpxc/airhand** · 🌟🌟🌟🌗 3.5 — 延迟不打结的远程桌面：宁可丢帧，也不让卡顿累积。（[Markdown](sqlpxc__airhand.md) / [HTML](sqlpxc__airhand.html)）
