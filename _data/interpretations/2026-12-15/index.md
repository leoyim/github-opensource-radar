# 2026-12-15 · 逐项解读目录

本期共 22 个项目，独立解读 22 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **把中间层拆薄或换掉**：本期多条路线都在削减运行时与协议层的体积：TailRemote 用纯 C 的 TailRTC 替掉数 MB 的 libwebrtc，宿主压到 0.5 MB；PixelPerch 用 Rust 原生接口替代常见 Electron 外壳，安装包约 2 MB；nvdriver 用无标准库 Rust 重写 NVIDIA 内核驱动并兼容未修改的用户态；Geyser 在协议层翻译两个游戏版本的数据包；Cube、sqlc 则分别把指标语义与 SQL 类型检查下沉为可复用的中间层。共同点是先找出现有链路里最重或最重复的一层，再用更小的实现替换它。
- **Agent 开始接手整条交付链路**：OpenFilm 让编码 agent 直接剪片，并与人在同一份工程上协作；Stickman Video Director 把脚本到成片的流程固化为带审批卡点的技能包；Shannon 把安全测试做成会真实执行利用链的 agent，只报告有 PoC 的结果；PraisonAI 与 Infinitary 都在解决多 agent 的分工、预算与审阅问题，前者把团队放进聊天群，后者用卡片把决策交回给人。方向已从「让模型写出代码」推进到「让 agent 负责流程，并给人设计检查点」。
- **本地优先：数据与算力留在自己手里**：Immich 自托管相册、Gotify 自托管推送、Scrypted 本地 NVR、Infinitary 使用自有模型订阅并让设备经私有网络互联、TailRemote 不依赖云端中继、PixelPerch 无账号无追踪、Folia 与 Kazumi 以本地播放器或用户自配规则为核心。这一批项目的共同卖点不是连接更多云服务，而是把数据、密钥与算力留在用户控制的设备或服务器上；代价则是备份、升级、网络可达性与合规责任回到使用者。
- **先算清楚资源，再决定方案**：llmfit 把硬件检测、模型显存与速度估算做成可执行的选择表，还支持把本机实测结果回传校正；nvdriver 公开了 8 卡 Tesla V100 上与官方驱动的逐项对比；TailRemote、OpenFilm、Stickman 等项目也在 README 给出体积、帧率或耗时数据。面对硬件与运行时选型，本期多个项目都把「可复算的指标」放在宣传语之前，这比单纯的功能罗列更有参考价值，也提醒读者按自己的机器与环境复测。
- **语义、类型与权限成为数据的统一入口**：Cube Core 用代码集中定义指标、维度与访问规则，再以 SQL/REST/GraphQL 服务 BI、应用与 agent；sqlc 把 SQL 编译成类型安全的调用代码，让 schema 变更在编译期暴露；Trino 以连接器层把分散数据源收进同一条 SQL。三者处在上层消费与底层存储之间的不同位置，但都在解决同一类问题：避免每个下游各自实现口径、类型或连接逻辑，减少重复与漂移。
- **新项目与长期维护者同台，成熟度差异明显**：本期 22 个项目的仓库年龄从 8 天到 3,696 天不等，中位约 975 天；其中 4 项创建不足 30 天（PixelPerch 8 天、TailRemote 13 天、nvdriver 17 天、Infinitary 25 天），同时有 Gitea、Trino、Immich、UVR、OpenAI Cookbook 等长期项目。新项目往往在单点体验与体积上更激进，但接口与稳定性仍在快速变化；长期项目的优势是流程与生态完整，需要关注的是版本升级和安全维护。选型时应按风险承受度区分对待。

## AI / 大模型

- **AlexsJones/llmfit** · 🌟🌟🌟🌟🌗 4.5 — 先算清显存与带宽，再决定本机该跑哪个模型。（[Markdown](AlexsJones__llmfit.md) / [HTML](AlexsJones__llmfit.html)）
- **MervinPraison/PraisonAI** · 🌟🌟🌟🌟 4.0 — 把多智能体团队装进聊天群，并给它们预算和刹车。（[Markdown](MervinPraison__PraisonAI.md) / [HTML](MervinPraison__PraisonAI.html)）
- **Anjok07/ultimatevocalremovergui** · 🌟🌟🌟🌟 4.0 — 本机显卡上的人声分离工作站，模型和工具都收进一个界面。（[Markdown](Anjok07__ultimatevocalremovergui.md) / [HTML](Anjok07__ultimatevocalremovergui.html)）
- **openai/openai-cookbook** · 🌟🌟🌟🌟 4.0 — OpenAI API 的官方做法集，从最小示例到完整工作流。（[Markdown](openai__openai-cookbook.md) / [HTML](openai__openai-cookbook.html)）

## SKILL / MCP / Agent

- **openfilm/openfilm** · 🌟🌟🌟🌟🌗 4.5 — agent 剪片，人也在同一条时间线上改。（[Markdown](openfilm__openfilm.md) / [HTML](openfilm__openfilm.html)）
- **doorlessai/stickman-video-director** · 🌟🌟🌟🌟 4.0 — 给编码 agent 一套火柴人动画的完整生产线。（[Markdown](doorlessai__stickman-video-director.md) / [HTML](doorlessai__stickman-video-director.html)）

## 前端 / Web

- **daijro/camoucat** · 🌟🌟🌟🌟🌗 4.5 — 基于 Firefox 的反检测浏览器，给每次抓取一个独立身份。（[Markdown](daijro__camoucat.md) / [HTML](daijro__camoucat.html)）
- **immich-app/immich** · 🌟🌟🌟🌟🌗 4.5 — 把手机相册搬回自己的服务器，带备份、识别与共享。（[Markdown](immich-app__immich.md) / [HTML](immich-app__immich.html)）
- **chthollyphile/folia-major** · 🌟🌟🌟🌟 4.0 — 把播放界面做成全屏歌词动画舞台的跨平台音乐播放器。（[Markdown](chthollyphile__folia-major.md) / [HTML](chthollyphile__folia-major.html)）
- **go-gitea/gitea** · 🌟🌟🌟🌟 4.0 — 一个二进制搭起代码托管、评审、看板与 CI。（[Markdown](go-gitea__gitea.md) / [HTML](go-gitea__gitea.html)）

## 后端 / 云原生

- **nvdriver/nvdriver** · 🌟🌟🌟🌟🌗 4.5 — 用纯 Rust 重写 NVIDIA Linux 内核驱动，解除软件锁。（[Markdown](nvdriver__nvdriver.md) / [HTML](nvdriver__nvdriver.html)）
- **KeygraphHQ/shannon** · 🌟🌟🌟🌟 4.0 — 能真正打出漏洞的 AI 渗透测试 agent。（[Markdown](KeygraphHQ__shannon.md) / [HTML](KeygraphHQ__shannon.html)）
- **gotify/server** · 🌟🌟🌟🌟 4.0 — 自托管的轻量推送服务，REST 发送、WebSocket 实时接收。（[Markdown](gotify__server.md) / [HTML](gotify__server.html)）
- **GeyserMC/Geyser** · 🌟🌟🌟🌟 4.0 — 让基岩版客户端加入 Java 版服务器的协议翻译代理。（[Markdown](GeyserMC__Geyser.md) / [HTML](GeyserMC__Geyser.html)）

## 数据 / 数据库

- **cube-js/cube** · 🌟🌟🌟🌟🌗 4.5 — 用代码定义一套指标，让 BI、应用与 agent 共用同一口径。（[Markdown](cube-js__cube.md) / [HTML](cube-js__cube.html)）
- **sqlc-dev/sqlc** · 🌟🌟🌟🌟 4.0 — 照常写 SQL，编译期拿到类型安全的调用接口。（[Markdown](sqlc-dev__sqlc.md) / [HTML](sqlc-dev__sqlc.html)）
- **trinodb/trino** · 🌟🌟🌟🌟 4.0 — 一个 SQL 引擎查询所有数据源，从数据湖到关系库。（[Markdown](trinodb__trino.md) / [HTML](trinodb__trino.html)）

## 开发工具 / 效率

- **koush/scrypted** · 🌟🌟🌟🌟 4.0 — 把各品牌摄像头接进多语音平台，并兼作本地 NVR。（[Markdown](koush__scrypted.md) / [HTML](koush__scrypted.html)）

## 移动 / 桌面 / 跨端

- **LewisOrton/tailremote** · 🌟🌟🌟🌟🌗 4.5 — 0.5 MB 的原生宿主，用浏览器就能远控桌面。（[Markdown](LewisOrton__tailremote.md) / [HTML](LewisOrton__tailremote.html)）
- **Rover1218/PixelPerch** · 🌟🌟🌟🌟 4.0 — Windows 11 顶部的灵动岛与玻璃 Dock，小体积、本地存。（[Markdown](Rover1218__PixelPerch.md) / [HTML](Rover1218__PixelPerch.html)）
- **infinitary-labs/infinitary-apps** · 🌟🌟🌟🌟 4.0 — 只对接一个「大副」，剩下的编码任务交给一队 agent。（[Markdown](infinitary-labs__infinitary-apps.md) / [HTML](infinitary-labs__infinitary-apps.html)）
- **Predidit/Kazumi** · 🌟🌟🌟🌟 4.0 — 用五行 XPath 规则搭自己的番剧采集与播放客户端。（[Markdown](Predidit__Kazumi.md) / [HTML](Predidit__Kazumi.html)）
