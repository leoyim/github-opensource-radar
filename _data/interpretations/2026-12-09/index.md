# 2026-12-09 · 逐项解读目录

本期共 22 个项目，独立解读 22 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **今天是一次基础设施的集中回流**：22 项里 13 项超过一千天，年龄中位数约 8.6 年，最老的 redis 已 6,471 天。这不等于新项目变少，而是「长期活跃」本身构成了热度来源。读这类期次，该问的是它们今天变了什么，而不是它们多有名。
- **取数层正在从 agent 里分出来**：Agent-Reach、OpenCLI 与 worldmonitor 三项同日上榜，都不生产模型，都解决「agent 看不到的东西」：登录墙后的页面、视频里的字幕、散在新闻流里的事实。共同设计是把多条取数路径排成有序列表，一条失效就降级。
- **赞助位前移，成了高增项目的默认排版**：两个涨星最多的项目都把赞助商放在 README 第一屏：一个是三家数据采集与代理服务，一个是代理供应商。这不影响项目可用，但读 README 时要先跳过广告段，尤其当赞助商业务与项目功能高度重合时。
- **数据方向的换代周期，明显长于其他方向**：data 四席分别始于 2009、2013、2015、2016 年，今日零新面孔；同一天 ai 与 agent 两个方向的七个项目全部是 2025–2026 年的仓库。数据基础设施的门槛在「经得起跑」，这决定了它的榜单节奏天然更慢。
- **新项目的自证方式，变成了公开可编译的源码包**：vphone-windows 三天 1,297 星，同时把三个 fork 的完整源码（合计约 340 MB）与安装包一起发布，并明确不预置任何 Apple 镜像。判断一个新仓库是不是真工程，看发布页比看目录结构更快。
- **绕开应用沙箱的两条相反路径**：Shizuku-Next 在真机上借 ADB 与 root 向上要权限，vphone-windows 把整台设备搬进虚拟机向下造环境。两者都在回应「应用沙箱太窄」，方向却相反——一个改权限边界，一个改运行边界。

## AI / 大模型

- **BitterSecurity/Decepticon** · 🌟🌟🌟🌟🌗 4.5 — 把红队的一次完整行动，拆成能在浏览器里旁观的流水线。（[Markdown](BitterSecurity__Decepticon.md) / [HTML](BitterSecurity__Decepticon.html)）
- **rohitg00/ai-engineering-from-scratch** · 🌟🌟🌟🌟🌗 4.5 — 把「我懂了」改成「我写出来了，而且跑通了」。（[Markdown](rohitg00__ai-engineering-from-scratch.md) / [HTML](rohitg00__ai-engineering-from-scratch.html)）
- **vllm-project/vllm** · 🌟🌟🌟🌟🌗 4.5 — 推理引擎的竞争点，已经从「快」挪到「能把新硬件接进来」。（[Markdown](vllm-project__vllm.md) / [HTML](vllm-project__vllm.html)）
- **langbot-app/LangBot** · 🌟🌟🌟🌟 4.0 — 九个 IM 平台的差异，收敛成一套消息模型与一个可视化控制台。（[Markdown](langbot-app__LangBot.md) / [HTML](langbot-app__LangBot.html)）

## SKILL / MCP / Agent

- **jackwener/OpenCLI** · 🌟🌟🌟🌟🌗 4.5 — 不导出 Cookie，直接借你已经登录的那个浏览器。（[Markdown](jackwener__OpenCLI.md) / [HTML](jackwener__OpenCLI.html)）
- **Panniantong/Agent-Reach** · 🌟🌟🌟🌟 4.0 — 给 agent 装上「能看见登录墙后面」的眼睛。（[Markdown](Panniantong__Agent-Reach.md) / [HTML](Panniantong__Agent-Reach.html)）
- **koala73/worldmonitor** · 🌟🌟🌟🌟 4.0 — 把散落在新闻流里的事实，压成一张可查询的态势面板。（[Markdown](koala73__worldmonitor.md) / [HTML](koala73__worldmonitor.html)）

## 前端 / Web

- **rushiranpise/Shizuku-Next** · 🌟🌟🌟🌟 4.0 — 提权服务的难点不是权限，而是「一直在线」。（[Markdown](rushiranpise__Shizuku-Next.md) / [HTML](rushiranpise__Shizuku-Next.html)）
- **TanStack/query** · 🌟🌟🌟🌟 4.0 — 服务端状态不是客户端状态，所以它不该住进全局 store。（[Markdown](TanStack__query.md) / [HTML](TanStack__query.html)）
- **prettier/prettier** · 🌟🌟🌟🌟 4.0 — 把「格式」从代码评审里删掉，是它唯一的功能。（[Markdown](prettier__prettier.md) / [HTML](prettier__prettier.html)）

## 后端 / 云原生

- **rust-lang/rust** · 🌟🌟🌟🌟🌗 4.5 — 把内存与并发的错误，从运行时挪到编译期。（[Markdown](rust-lang__rust.md) / [HTML](rust-lang__rust.html)）
- **prometheus/prometheus** · 🌟🌟🌟🌟🌗 4.5 — 拉模型、单机自治，这两个选择十年没被推翻。（[Markdown](prometheus__prometheus.md) / [HTML](prometheus__prometheus.html)）
- **golang/go** · 🌟🌟🌟🌟🌗 4.5 — 语言的设计选择，最终会体现在「谁能读懂别人的代码」上。（[Markdown](golang__go.md) / [HTML](golang__go.html)）
- **moby/moby** · 🌟🌟🌟🌟 4.0 — 容器生态的积木盒：不给你成品，给你能拼成成品的那一堆零件。（[Markdown](moby__moby.md) / [HTML](moby__moby.html)）

## 数据 / 数据库

- **ClickHouse/ClickHouse** · 🌟🌟🌟🌟🌗 4.5 — 把「按列读、按块算」推到极致，代价是接受它的边界。（[Markdown](ClickHouse__ClickHouse.md) / [HTML](ClickHouse__ClickHouse.html)）
- **redis/redis** · 🌟🌟🌟🌟🌗 4.5 — 内存数据结构的边界，正在从缓存扩到向量与查询。（[Markdown](redis__redis.md) / [HTML](redis__redis.html)）
- **grafana/grafana** · 🌟🌟🌟🌟🌗 4.5 — 它不存数据，只负责让不同来源的数据能对照着看。（[Markdown](grafana__grafana.md) / [HTML](grafana__grafana.html)）
- **apache/superset** · 🌟🌟🌟🌟🌗 4.5 — 把「指标怎么算」写进平台，而不是写进每个人的 SQL。（[Markdown](apache__superset.md) / [HTML](apache__superset.html)）

## 开发工具 / 效率

- **jqlang/jq** · 🌟🌟🌟🌗 3.5 — 一个二十年前的管道工具，仍然是最短的 JSON 处理路径。（[Markdown](jqlang__jq.md) / [HTML](jqlang__jq.html)）

## 移动 / 桌面 / 跨端

- **onevcat/Kingfisher** · 🌟🌟🌟🌟🌗 4.5 — 图片加载这件小事，做了十一年还在跟着语言演进。（[Markdown](onevcat__Kingfisher.md) / [HTML](onevcat__Kingfisher.html)）
- **DuarteSantos8/openGym** · 🌟🌟🌟🌟🌗 4.5 — 把健身记录从别人的服务器，搬回你自己能打开的那个文件夹。（[Markdown](DuarteSantos8__openGym.md) / [HTML](DuarteSantos8__openGym.html)）
- **atomsprout/vphone-windows** · 🌟🌟🌟🌟 4.0 — 把整台设备搬进虚拟机，再把 GPU 调用翻译回去。（[Markdown](atomsprout__vphone-windows.md) / [HTML](atomsprout__vphone-windows.html)）
