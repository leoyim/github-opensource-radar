# 2026-12-21 · 逐项解读目录

本期共 20 个项目，独立解读 20 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **许可证与协作治理开始被当作产品来做**：the-shop/mitnc 用一份许可证草案表达「除特定主体外皆可授权」的立场，并附上包元数据迁移步骤；SoduWork 把验收标准、独立审查与人工签收写进默认流程，还配套插件审核、用量与审计日志；agentic-awesome-skills 则把技能目录做成带评审记录与版本化安装的运行时。三者切入点不同，指向却一致：当 AI 与代码的协作规模扩大，规则、授权与验证机制本身成了需要工程化交付的东西。
- **「原生重写」同时出现在终端、桌面外壳与移动包管理**：Tern 用自研 Rust 原生 UI 栈替代 WebView 做终端与工作区，WinRust 用 Rust 重写任务栏、文件管理器与 NTFS 搜索，ApkStart 用手写解析器加 QEMU 把安卓应用嵌进独立窗口，iPadn 以原生 Swift 管理应用包与多区账号。与它们同台的仍有 Electron 与 Bun 这类成熟基础设施，说明「减壳」并非全面替代，而是在资源敏感、交互密集的场景里成为更积极的选择。
- **Agent 的竞争点从「会回答」转向「可验收、可复用」**：SoduWork 强调请求必须由提出者签收，执行与审查分属不同 harness 和模型；last30days-skill 把跨平台检索的结论逐条挂回原始链接；Vibe-Trading 要求回测与纸面交易可复盘；Query 把每条答案背后的只读 SQL 展示出来。共同取向是让 agent 的产出可被核对、可被复用，而不是停留在一次性的对话结果。
- **安全与基础设施工具偏爱确定性与可解释**：AdvisoryGuard 完全离线、按固定 OSV Schema 对比公告差异；OpenHack 要求每条漏洞发现由独立 agent 复现并留下 PoC；gemini-api-cli 用自描述 schema 与 dry-run 让 agent 少猜参数；sing-box 在路由与嗅探上继续细化连接轮换与协议兼容；Meshery 则把配置校验与变更预览做成可视化流程。在引入概率性模型的背景下，这些项目反而更强调可重复、可审计的工程约束。
- **新仓与老牌基建同台，热度数据需要分开解读**：本期既有成立 2 天即获上万星标的许可证文本仓库、12 天的终端、20 至 53 天的桌面与移动工具，也有 Electron、Bun、sing-box、Meshery、PhysicsNeMo 与 OpenHaystack 这些维护数年甚至十余年的项目。短期爆发能够说明议题热度，但工程成熟度、许可合规与维护持续性只能由提交历史、发布物与社区互动来支撑，评估新项目时应把这几类证据放在一起看。
- **专业领域的 Agent 落地开始强调边界与验证**：PhysicsNeMo 把物理约束、网格算子与领域配方沉淀为框架，附迁移指南与版本说明；Vibe-Trading 在研究与回测之外，把券商权限、纸面交易与可中止的实盘授权分开设计；OpenHack 与 AdvisoryGuard 分别从攻击面与公告数据的角度要求可验证证据。它们的共同点是承认模型能力有限，用流程、权限与验证环节为专业场景划定边界。

## AI / 大模型

- **the-shop/mitnc** · 🌟🌟🌟🌟🌗 4.5 — 把「谁可以使用」写进条款：对 Anthropic 之外的所有人沿用 MIT 式授权的许可证草案。（[Markdown](the-shop__mitnc.md) / [HTML](the-shop__mitnc.html)）
- **codeWithNitish01/OpenUltron** · 🌟🌟🌟🌟 4.0 — 一个由声纹认出「你」的桌面语音助手：能答话，也能替你点屏幕上的按钮。（[Markdown](codeWithNitish01__OpenUltron.md) / [HTML](codeWithNitish01__OpenUltron.html)）
- **openhackai/OpenHack** · 🌟🌟🌟🌟 4.0 — 让每个安全结论都带证据的本地 AI 扫描器：源码审查与沙箱渗透，各自独立复现。（[Markdown](openhackai__OpenHack.md) / [HTML](openhackai__OpenHack.html)）
- **NVIDIA/physicsnemo** · 🌟🌟🌟🌟 4.0 — 把物理规律与神经网络拼在一起的 PyTorch 工具箱，从 CFD 到气象都有现成配方。（[Markdown](NVIDIA__physicsnemo.md) / [HTML](NVIDIA__physicsnemo.html)）

## SKILL / MCP / Agent

- **mdiri-ai/SoduWork** · 🌟🌟🌟🌟🌗 4.5 — 聊天以回答结束，SoduWork 的请求以提出者签收结束：把 AI 工作纳入可验收的团队流程。（[Markdown](mdiri-ai__SoduWork.md) / [HTML](mdiri-ai__SoduWork.html)）
- **mvanhorn/last30days-skill** · 🌟🌟🌟🌟🌗 4.5 — 把 Reddit、X、YouTube、Polymarket 等平台的近 30 天民意拼成一份可溯源简报的调研技能。（[Markdown](mvanhorn__last30days-skill.md) / [HTML](mvanhorn__last30days-skill.html)）
- **HKUDS/Vibe-Trading** · 🌟🌟🌟🌟🌗 4.5 — 把自然语言问题变成研究、回测与纸面组合的个人交易 agent，接上券商后可受控执行。（[Markdown](HKUDS__Vibe-Trading.md) / [HTML](HKUDS__Vibe-Trading.html)）
- **sickn33/agentic-awesome-skills** · 🌟🌟🌟🌟🌗 4.5 — 把近四千个 agent 技能整理成可检索、可安装、可预览计划的本地目录与运行时。（[Markdown](sickn33__agentic-awesome-skills.md) / [HTML](sickn33__agentic-awesome-skills.html)）

## 前端 / Web

- **oven-sh/bun** · 🌟🌟🌟🌟🌗 4.5 — 把运行时、打包、测试与包管理收进一个单文件可执行程序的 JavaScript 工具链。（[Markdown](oven-sh__bun.md) / [HTML](oven-sh__bun.html)）
- **zuhairhalawa/AdvisoryGuard** · 🌟🌟🌟🌟 4.0 — 在安全公告发布前，确定性地告诉你改坏了什么。（[Markdown](zuhairhalawa__AdvisoryGuard.md) / [HTML](zuhairhalawa__AdvisoryGuard.html)）
- **electron/electron** · 🌟🌟🌟🌟 4.0 — 用网页技术写跨平台桌面应用的老牌框架，十余年持续跟进 Chromium 与 Node 新版本。（[Markdown](electron__electron.md) / [HTML](electron__electron.html)）

## 后端 / 云原生

- **google-gemini/gemini-api-cli** · 🌟🌟🌟🌟 4.0 — 让任何有 shell 权限的 agent 都能调用 Gemini 模型与托管 agent 的无状态 CLI。（[Markdown](google-gemini__gemini-api-cli.md) / [HTML](google-gemini__gemini-api-cli.html)）
- **SagerNet/sing-box** · 🌟🌟🌟🌟 4.0 — 把多种代理协议、路由与 DNS 收在一个 Go 内核里的通用网络转发平台。（[Markdown](SagerNet__sing-box.md) / [HTML](SagerNet__sing-box.html)）
- **meshery/meshery** · 🌟🌟🌟🌟 4.0 — 把 Kubernetes 多集群的配置、校验与协同管理搬进可视化 GitOps 工作台的 CNCF 项目。（[Markdown](meshery__meshery.md) / [HTML](meshery__meshery.html)）

## 数据 / 数据库

- **stackblitz/query-new** · 🌟🌟🌟🌗 3.5 — 会写只读 SQL、会画图、还会把分析过程写成协作文档的自托管分析 agent。（[Markdown](stackblitz__query-new.md) / [HTML](stackblitz__query-new.html)）

## 开发工具 / 效率

- **The-Rustceeans/WinRust** · 🌟🌟🌟🌟 4.0 — 把任务栏、资源管理器、NTFS 搜索与任务管理器用 Rust 重写成一个轻量 Windows 外壳。（[Markdown](The-Rustceeans__WinRust.md) / [HTML](The-Rustceeans__WinRust.html)）
- **stencil-hq/tern** · 🌟🌟🌟🌟 4.0 — 为「厌倦 Electron」的人打造的原生终端：会话不丢、块可交互、跨设备接续。（[Markdown](stencil-hq__tern.md) / [HTML](stencil-hq__tern.html)）

## 移动 / 桌面 / 跨端

- **seemoo-lab/openhaystack** · 🌟🌟🌟🌟 4.0 — 用开源密钥与蓝牙小设备自制「AirTag」，借 Apple 查找网络定位自己的物品。（[Markdown](seemoo-lab__openhaystack.md) / [HTML](seemoo-lab__openhaystack.html)）
- **mengangs/ipadn** · 🌟🌟🌟🌟 4.0 — 在 iPhone 与 iPad 上管理、下载并安装你拥有的应用的端上工具。（[Markdown](mengangs__ipadn.md) / [HTML](mengangs__ipadn.html)）
- **RoutineMiku/apkstart** · 🌟🌟🌟🌟 4.0 — 让 Windows 双击 APK 就能装出一个独立窗口的安卓应用运行器。（[Markdown](RoutineMiku__apkstart.md) / [HTML](RoutineMiku__apkstart.html)）
