# 2026-12-16 · 逐项解读目录

本期共 22 个项目，独立解读 22 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **同一空缺催生两款「Skydive 替代」**：上线仅 1 天的 freefall（7,503 星）与 opensky（942 星）都把「OpenAI Skydive 的开源替代」写进标题：前者把快决策模型与大模型规划分层，后者主打三平台安装包与 Ollama 离线路径。两款产品同时占据桌面/移动类前排，说明用语音与屏幕直接操作电脑的形态正被快速跟进，竞争点落在延迟、权限安全与模型可替换性。
- **数据库把 Agent 能力收回内核**：wodenbase 在 MySQL 兼容引擎内同时提供 HTAP、向量与属性图存储及 RRF 混合检索，并开放 REST/MCP；kyber 则把任意 SELECT 的实时订阅做进 Postgres 的 WAL 解析层。两者思路一致：减少「业务库 + 向量库 + 同步器」的多组件拼装，让一致性、权限与延迟尽量留在数据库内部解决，代价是扩展安装与数据库负载需要重新规划。
- **Agent 工具链转向工程纪律与垂直能力**：LoopForge 用 LOOP 把人工审批门、检查点与从任意节点重跑固化为交付结构；mattpocock/skills 反向而行，用一组很小、可改、可组合的技能文件约束日常工程习惯；dsh-infinite-gen-5 把 44 个逆向工具与 8 个技能接进统一 MCP 工作台。三者的共同点是围绕流程纪律或垂直场景做深，而不是再造一个通用编排框架。
- **为持续产生的数据算一笔小模型账**：grad 把生产推理轨迹导入后按配方训练 100M–27B 的任务专用模型，并用 --plan 先给出费用估算；ontology-anything 把文档、音视频与代码转成带 provenance 的本体，供知识图谱、Agent 记忆与 RAG 复用。两者都在回答同一个问题：已有数据如何以可核验、可计价的方式反哺推理链路，而非不断堆叠通用模型调用。
- **桌面原生与本地优先重新同台**：VoiceStudio 用 646 种语言的本地语音引擎占据 AI 类前列；rusty-teams 以 Rust 与 GPUI 重写 Teams 客户端并开放本地 MCP；longbridge/gpui-kit 把 GPUI 补齐为带组件、无障碍与无头测试的应用框架；phonebox 则让闲置 Android 手机成为本地面板，监控系统指标与本地 AI 编码会话。算力与数据留在本机、体验向原生桌面靠拢，是本期多条项目线的交集。
- **基础设施常青，同时要正视用途边界**：trivy、gofiber/fiber、apache/shenyu、Motion、Anime.js、iTerm2 等长期维护的项目同日上榜，说明安全、网关、动效与终端的稳定需求；与此同时，订阅额度中转的 sub2api 与网课自动化脚本 ocsjs 虽工程成熟，却分别存在上游条款与学术规范风险。README 中的免责声明不能代替使用者的合规评估，本期解读已对这类项目的边界单独说明。

## AI / 大模型

- **debpalash/VoiceStudio** · 🌟🌟🌟🌟🌗 4.5 — 把整套语音生产线搬回本机：克隆、设计、配音、转写一个界面完成。（[Markdown](debpalash__VoiceStudio.md) / [HTML](debpalash__VoiceStudio.html)）
- **gogoymh/ontology-anything** · 🌟🌟🌟🌟 4.0 — 任意数据进，带出处的本体出：把抽取、校验与溯源合成一条命令。（[Markdown](gogoymh__ontology-anything.md) / [HTML](gogoymh__ontology-anything.html)）
- **Gradiated/grad** · 🌟🌟🌟🌟 4.0 — 用生产数据训一个只做好一件事的小模型，并先把费用算清。（[Markdown](Gradiated__grad.md) / [HTML](Gradiated__grad.html)）
- **Wei-Shaw/sub2api** · 🌟🌟🌟🌟 4.0 — 把多家订阅额度收进一个兼容入口，再按账号池调度。（[Markdown](Wei-Shaw__sub2api.md) / [HTML](Wei-Shaw__sub2api.html)）

## SKILL / MCP / Agent

- **mattpocock/skills** · 🌟🌟🌟🌟🌗 4.5 — 不接管流程的 Agent 技能：小而可改，服务于真实工程习惯。（[Markdown](mattpocock__skills.md) / [HTML](mattpocock__skills.html)）
- **Tencent/LoopForge** · 🌟🌟🌟🌟🌗 4.5 — 把编码 Agent 放进有审批门的交付流水线，跑顺的流程可存成模板重复用。（[Markdown](Tencent__LoopForge.md) / [HTML](Tencent__LoopForge.html)）
- **reacher-z/Awesome-REA** · 🌟🌟🌟🌟🌗 4.5 — 逆向工程的索引与案例库：从网站到固件，按来源核对后归类。（[Markdown](reacher-z__Awesome-REA.md) / [HTML](reacher-z__Awesome-REA.html)）
- **Minglink/dsh-infinite-gen-5** · 🌟🌟🌟🌟 4.0 — 把静态分析、动态调试与仿真脱壳串成全自动逆向工作台，接进多个 Agent 宿主。（[Markdown](Minglink__dsh-infinite-gen-5.md) / [HTML](Minglink__dsh-infinite-gen-5.html)）

## 前端 / Web

- **motiondivision/motion** · 🌟🌟🌟🌟🌗 4.5 — 跨 React、JavaScript 与 Vue 的动画层，现成 API 之外还附带给 Agent 的文档入口。（[Markdown](motiondivision__motion.md) / [HTML](motiondivision__motion.html)）
- **ocsjs/ocsjs** · 🌟🌟🌟🌟 4.0 — 长周期维护的网课自动化脚本与客户端，技术成熟但用途处于合规灰区。（[Markdown](ocsjs__ocsjs.md) / [HTML](ocsjs__ocsjs.html)）
- **juliangarnier/anime** · 🌟🌟🌟🌟 4.0 — 用一套 API 编排 CSS、SVG、Canvas 与 WebGPU 动画的轻量引擎。（[Markdown](juliangarnier__anime.md) / [HTML](juliangarnier__anime.html)）

## 后端 / 云原生

- **apache/shenyu** · 🌟🌟🌟🌟🌗 4.5 — 插件链驱动的 Java API 网关，把代理、治理与 AI 流量接入同一层。（[Markdown](apache__shenyu.md) / [HTML](apache__shenyu.html)）
- **danieldaeschle/rusty-teams** · 🌟🌟🌟🌟 4.0 — 用 Rust 重写的原生 Teams 客户端，还把会话上下文接给了本地 Agent。（[Markdown](danieldaeschle__rusty-teams.md) / [HTML](danieldaeschle__rusty-teams.html)）
- **aquasecurity/trivy** · 🌟🌟🌟🌟 4.0 — 一个命令扫镜像、文件系统、仓库与集群：漏洞、配置、密钥与许可证一并列出。（[Markdown](aquasecurity__trivy.md) / [HTML](aquasecurity__trivy.html)）
- **gofiber/fiber** · 🌟🌟🌟🌟 4.0 — Express 风格的 Go Web 框架，基于 Fasthttp 追求低分配与高吞吐。（[Markdown](gofiber__fiber.md) / [HTML](gofiber__fiber.html)）

## 数据 / 数据库

- **yzsind/wodenbase** · 🌟🌟🌟🌟 4.0 — 一个 MySQL 兼容引擎里同时装下 HTAP 与向量/图检索，直接给 Agent 当数据底座。（[Markdown](yzsind__wodenbase.md) / [HTML](yzsind__wodenbase.html)）
- **reylosql/kyber** · 🌟🌟🌟🌟 4.0 — 把任意 SELECT 变成实时订阅的 Postgres 扩展，不用轮询也不加外部同步引擎。（[Markdown](reylosql__kyber.md) / [HTML](reylosql__kyber.html)）

## 开发工具 / 效率

- **gnachman/iTerm2** · 🌟🌟🌟🌟 4.0 — macOS 终端的功能标杆，把 tmux、Shell 集成与 LLM 聊天放进同一窗口。（[Markdown](gnachman__iTerm2.md) / [HTML](gnachman__iTerm2.html)）

## 移动 / 桌面 / 跨端

- **walidboulanouar/freefall** · 🌟🌟🌟🌟🌗 4.5 — 边听边动手的桌面语音 Agent：快模型判断，大模型规划。（[Markdown](walidboulanouar__freefall.md) / [HTML](walidboulanouar__freefall.html)）
- **longbridge/gpui-kit** · 🌟🌟🌟🌟🌗 4.5 — 把 GPUI 补齐成可交付的 Rust 桌面应用框架，组件、无障碍与测试一应俱全。（[Markdown](longbridge__gpui-kit.md) / [HTML](longbridge__gpui-kit.html)）
- **ersinkoc/phonebox** · 🌟🌟🌟🌟🌗 4.5 — 旧手机别吃灰：变成电脑的系统监控与 AI 编码额度副屏。（[Markdown](ersinkoc__phonebox.md) / [HTML](ersinkoc__phonebox.html)）
- **saadkamal/opensky** · 🌟🌟🌟🌟 4.0 — 跨平台开源桌面 Agent：语音或文字指挥电脑，可全程离线。（[Markdown](saadkamal__opensky.md) / [HTML](saadkamal__opensky.html)）
