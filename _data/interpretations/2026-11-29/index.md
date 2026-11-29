# 2026-11-29 · 逐项解读目录

本期共 16 个项目，独立解读 16 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **16 项、7 个方向：两条主线，一条在收约束，一条在拆外壳**：本期 16 项分布在 ai 3 / agent 4 / frontend 1 / backend 1 / data 3 / tools 2 / mobile 2。第一条主线是把「怎么做事」写成代理能执行的东西：spec-kit 把规格流程做成工具包，superpowers 把开发方法论做成技能集，taste-skill 把设计取舍做成检查项——三者都不提供新能力，只提供约束。第二条主线是拆掉既有外壳、换成原生实现：Concat 替掉商业剪辑软件的云端订阅，Stream-Tube 替掉浏览器标签页，WinRust 替掉系统外壳，TwinDesk 替掉商业多设备协同。剩下的五项基础设施各守一层：推理硬件插件、支付编排、分析引擎、库内观测、SQL 客户端。
- **约束正在从「写在文档里」变成「跑在检查器里」**：三项与流程相关的项目，收口方式出奇一致。spec-kit 用预设与扩展承接过程差异，但产物是可评审的文档；superpowers 用启动时的确认动作拦住「先写再说」，把返工成本前移；taste-skill 更彻底，用一致性、性能与截图三个脚本在真实浏览器里量边距、量加载、比截图，不合规就不算完成。前两者靠人的判断，后者靠机器的判据。这个差别很关键：能被机器检查的约束，代理才会稳定遵守；只能口头传达的约束，最终取决于它这一次是否听话。
- **原生重写的共同点：把平台适配的成本揽回自己身上**：Concat、Stream-Tube、WinRust、TwinDesk 四项看着不相关，做的其实是同一件事——不再站在别人的运行时上。Concat 用本地模型替掉云端字幕与分离，Stream-Tube 用本地播放库替掉浏览器与拦截规则，WinRust 用原生程序替掉资源管理器与系统搜索，TwinDesk 用点对点直连替掉云中继。收益很实在：延迟低、素材不出机器、规则失效不影响功能。代价也统一：平台一变就得跟，输入法、高 DPI、解码、穿透这些底层细节全部自己扛。四者里 WinRust 最激进，直接动系统外壳，因此它把「可撤销」做成了第一功能。
- **日增：11 项有可比基线合计约 +2,906，前三占 63.1%**：本期 11 项有可比日增，合计约 +2,906：superpowers +819、spec-kit +516、Concat +498，三者合计占 63.1%；其后 taste-skill +352、OpenMausBot +297、open-yoki +211、TwinDesk +180，再往下是 hyperswitch +18、vllm-ascend +7、BarSQL +6、StarRocks +2。前三名分别对应「方法论」「流程」「剪辑替代」，热度集中但没有单一话题通吃——与前期动辄单项 +700 的断层结构不同，本期是三足鼎立。
- **成熟度跨度：3 天到 5 年 3 个月，中位 102 天**：年龄从 tdl-next 的 3 天、Stream-Tube 的 6 天、WinRust 的 12 天，到 StarRocks 的 1,912 天、hyperswitch 的 1,504 天、vllm-ascend 的 669 天，中位数 102 天。两端各有各的成立方式：老项目靠不可替代的位置（Linux 基金会旗下的查询引擎、四年积累的支付编排、跟着上游走的硬件插件），新项目靠把一件具体的事做到底（三天就实现块级断点续传、六天做出原生客户端、十二天敢换系统外壳）。本期没有「又新又全」的项目，这是个好信号。
- **语言与许可：Rust 五席，copyleft 四项占四分之一**：16 项里 Rust 六项（Concat、hyperswitch、BarSQL、WinRust、tdl-next、Stream-Tube），JavaScript 三项、Python 三项，Shell、TypeScript、Go、Java 各一项——Rust 已连续多期占据首位，且多数落在桌面或终端这类原生交付的场景里。许可上 MIT 六项、Apache-2.0 五项、AGPL-3.0 两项（Concat、tdl-next）、GPL-3.0 两项（BarSQL、TwinDesk），另有 pgbot 未按标准协议标注。copyleft 合计四项、占四分之一，且集中在「替代商业软件」的方向上——这类项目选择强 copyleft，通常是为了防止被直接包装成闭源产品再卖回去。商用集成前，这四项都要单独核对义务。

## AI / 大模型

- **github/spec-kit** · 🌟🌟🌟🌟🌗 4.5 — 把「先想清楚再写」变成代理必须走的一段路。（[Markdown](github__spec-kit.md) / [HTML](github__spec-kit.html)）
- **vllm-project/vllm-ascend** · 🌟🌟🌟🌗 3.5 — 把昇腾卡接进 vLLM，且不改上游一行代码。（[Markdown](vllm-project__vllm-ascend.md) / [HTML](vllm-project__vllm-ascend.html)）
- **jacke-pp/open-yoki** · 🌟🌟🌟 3.0 — 一场直播被拆成五层，作者只留下了空壳。（[Markdown](jacke-pp__open-yoki.md) / [HTML](jacke-pp__open-yoki.html)）

## SKILL / MCP / Agent

- **obra/superpowers** · 🌟🌟🌟🌟🌗 4.5 — 先问你要做什么，再决定写不写代码。（[Markdown](obra__superpowers.md) / [HTML](obra__superpowers.html)）
- **jub0t/Concat** · 🌟🌟🌟🌟🌗 4.5 — 把剪辑软件的三项云服务，搬回自己的机器。（[Markdown](jub0t__Concat.md) / [HTML](jub0t__Concat.html)）
- **Leonxlnx/taste-skill** · 🌟🌟🌟🌟🌗 4.5 — 把「有没有品味」拆成一组可执行的检查项。（[Markdown](Leonxlnx__taste-skill.md) / [HTML](Leonxlnx__taste-skill.html)）
- **milind-soni/OpenMausBot** · 🌟🌟🌟🌟🌗 4.5 — 每个机器人分一台电脑，动手之前先问一句。（[Markdown](milind-soni__OpenMausBot.md) / [HTML](milind-soni__OpenMausBot.html)）

## 前端 / Web

- **brunnojob/source-coppy** · 🌟🌟🌟🌗 3.5 — 没有后端的建站器，导出的就是最终产物。（[Markdown](brunnojob__source-coppy.md) / [HTML](brunnojob__source-coppy.html)）

## 后端 / 云原生

- **juspay/hyperswitch** · 🌟🌟🌟🌟 4.0 — 不替换支付网关，而是做网关之上的那层编排。（[Markdown](juspay__hyperswitch.md) / [HTML](juspay__hyperswitch.html)）

## 数据 / 数据库

- **pgrundev/pgbot** · 🌟🌟🌟🌟 4.0 — 先给结论，再给指标：数据库健康报告应该这样读。（[Markdown](pgrundev__pgbot.md) / [HTML](pgrundev__pgbot.html)）
- **StarRocks/starrocks** · 🌟🌟🌟🌟 4.0 — 不搬数据，也要做到亚秒级查询。（[Markdown](StarRocks__starrocks.md) / [HTML](StarRocks__starrocks.html)）
- **Bare7a/BarSQL** · 🌟🌟🌟 3.0 — 六种数据库、一个窗口，不套网页外壳。（[Markdown](Bare7a__BarSQL.md) / [HTML](Bare7a__BarSQL.html)）

## 开发工具 / 效率

- **Lemxy/WinRust** · 🌟🌟🌟🌟 4.0 — 换掉系统外壳，前提是能一键换回来。（[Markdown](Lemxy__WinRust.md) / [HTML](Lemxy__WinRust.html)）
- **beautifulrem/tdl-next** · 🌟🌟🌟🌟 4.0 — 大文件传输的真问题，是断在第 87% 之后怎么办。（[Markdown](beautifulrem__tdl-next.md) / [HTML](beautifulrem__tdl-next.html)）

## 移动 / 桌面 / 跨端

- **Avaneesh-Inamdar/Stream-Tube-Desktop** · 🌟🌟🌟🌟 4.0 — 不拦广告，而是根本不请求广告。（[Markdown](Avaneesh-Inamdar__Stream-Tube-Desktop.md) / [HTML](Avaneesh-Inamdar__Stream-Tube-Desktop.html)）
- **InukaAsith/TwinDesk** · 🌟🌟🌟🌟 4.0 — 六种设备当一张桌子用，且不经过任何服务器。（[Markdown](InukaAsith__TwinDesk.md) / [HTML](InukaAsith__TwinDesk.html)）
