# 2026-12-23 · 逐项解读目录

本期共 21 个项目，独立解读 21 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **安全工具从「给出报告」转向「给出可验证证据」**：NVIDIA/garak 用 190+ 探针与检测器把模型风险扫描标准化，usestrix/strix 强调以可运行 PoC 过滤静态扫描的误报，crowdsecurity/crowdsec 把检测、社区情报与可回滚的阻断拆成可组合组件。三者分别面向模型、应用与主机网络，共同点是把结论建立在可复现的探测或执行链上，而不是只输出一份评分。
- **Agent 技能开始按垂直生产环节打包**：Leonxlnx/cinetic 把脚本、画面、配乐与导出校验做成短片生产技能，scenario-labs/skills 把模型选择、成本预估、一致性控制与 Blender、Unreal 等本地软件操作整理成技能库，Jakubantalik/transitions.dev 则把界面过渡做成可复制片段与代理技能。技能不再只是提示词合集，而是带着工具约定、输入输出和验收方式的轻量产品。
- **桌面端继续用原生界面替换重运行时**：Ray-lea/Argus 以 Rust 直调 Windows 接口重写任务管理器，grapedjuice/ytm-rs 用 egui 与 rodio 替代内嵌浏览器，ShayanAbbas1/dbdelve 借 GPUI 避开 Electron 与 JVM。它们共同押注更薄的运行时、更快的启动与更低的常驻内存，同时用原生语言实现跨平台界面和硬件访问。
- **老牌基础设施与新工具同台，成熟度仍是硬通货**：three.js、svelte、vite、apache/kafka、vaultwarden、crowdsec 与 awesome-mac 均已维护六到十六年，本期与刚发布数月的新项目并列入选；它们的单日增量不高，却在三维、前端构建、事件流、密码托管、协同防御与软件索引等位置提供稳定预期。新项目证明方向，老项目承接的是团队不敢冒险的部分。
- **产出物正在变得可读、可改、可脚本化**：storytold/effectcraft 用版本化 JSON 作为合成工程文件并支持 Lottie 与脚本化，cinetic 在成片之外保留可改的动画代码，transitions.dev 输出的 CSS 片段自带命名空间与减少动态效果保护；NVIDIA/NOCA、Argus 与 trycua/cua 也把能力封装成 CLI 或 MCP 接口供外部调用。交付的不再只是最终文件，还包括能继续加工的中间形态。
- **许可证与运行边界成为选型中的显性成本**：本期 vaultwarden、Argus、Deep-Live-Cam 采用 AGPL-3.0，ytm-rs 与 dbdelve 采用 GPL-3.0，cleanyourtv 与 transitions.dev 的许可文本未被平台识别为标准协议；同时 Deep-Live-Cam 涉及深度伪造，ytm-rs 依赖非官方接口，strix 与 NOCA 拥有高权限自动执行能力。采用前需要同时评估法律义务、可接受使用边界与隔离手段。

## AI / 大模型

- **NVIDIA/garak** · 🌟🌟🌟🌟🌗 4.5 — 给大模型应用做「nmap 式」漏洞扫描（[Markdown](NVIDIA__garak.md) / [HTML](NVIDIA__garak.html)）
- **usestrix/strix** · 🌟🌟🌟🌟🌗 4.5 — 能跑 PoC 的多智能体渗透测试工具（[Markdown](usestrix__strix.md) / [HTML](usestrix__strix.html)）
- **hacksider/Deep-Live-Cam** · 🌟🌟🌟🌟 4.0 — 一张照片驱动的实时换脸与视频合成（[Markdown](hacksider__Deep-Live-Cam.md) / [HTML](hacksider__Deep-Live-Cam.html)）
- **earendil-works/pi** · 🌟🌟🌟🌟 4.0 — 可拆装、可自托管的编码代理宿主（[Markdown](earendil-works__pi.md) / [HTML](earendil-works__pi.html)）

## SKILL / MCP / Agent

- **Gathin23/cleanyourtv** · 🌟🌟🌟🌟🌗 4.5 — 不 root 给电视去广告、换桌面（[Markdown](Gathin23__cleanyourtv.md) / [HTML](Gathin23__cleanyourtv.html)）
- **Leonxlnx/cinetic** · 🌟🌟🌟🌟 4.0 — 让编码代理拍出可改代码的产品短片（[Markdown](Leonxlnx__cinetic.md) / [HTML](Leonxlnx__cinetic.html)）
- **scenario-labs/skills** · 🌟🌟🌟🌟 4.0 — 让编码代理接管图像、视频与 3D 资产生产（[Markdown](scenario-labs__skills.md) / [HTML](scenario-labs__skills.html)）

## 前端 / Web

- **mrdoob/three.js** · 🌟🌟🌟🌟🌗 4.5 — 浏览器 3D 渲染的通用基础设施（[Markdown](mrdoob__three.js.md) / [HTML](mrdoob__three.js.html)）
- **sveltejs/svelte** · 🌟🌟🌟🌟🌗 4.5 — 把组件编译成直接更新 DOM 的框架（[Markdown](sveltejs__svelte.md) / [HTML](sveltejs__svelte.html)）
- **vitejs/vite** · 🌟🌟🌟🌟🌗 4.5 — 快启快更，再打包出优化产物（[Markdown](vitejs__vite.md) / [HTML](vitejs__vite.html)）
- **Jakubantalik/transitions.dev** · 🌟🌟🌟🌟 4.0 — 复制即用的界面过渡片段库（[Markdown](Jakubantalik__transitions.dev.md) / [HTML](Jakubantalik__transitions.dev.html)）

## 后端 / 云原生

- **dani-garcia/vaultwarden** · 🌟🌟🌟🌟 4.0 — 轻量自托管的 Bitwarden 兼容服务端（[Markdown](dani-garcia__vaultwarden.md) / [HTML](dani-garcia__vaultwarden.html)）
- **storytold/effectcraft** · 🌟🌟🌟🌟 4.0 — 用纯 Rust 重写的开源合成与动效工具（[Markdown](storytold__effectcraft.md) / [HTML](storytold__effectcraft.html)）
- **crowdsecurity/crowdsec** · 🌟🌟🌟🌟 4.0 — 把社区情报接进本机防护的 IDS/IPS（[Markdown](crowdsecurity__crowdsec.md) / [HTML](crowdsecurity__crowdsec.html)）

## 数据 / 数据库

- **apache/kafka** · 🌟🌟🌟🌟🌗 4.5 — 分布式事件流与日志基础设施（[Markdown](apache__kafka.md) / [HTML](apache__kafka.html)）
- **ShayanAbbas1/dbdelve** · 🌟🌟🌟🌟 4.0 — 不靠 Electron 的原生数据库客户端（[Markdown](ShayanAbbas1__dbdelve.md) / [HTML](ShayanAbbas1__dbdelve.html)）

## 开发工具 / 效率

- **NVIDIA/NOCA** · 🌟🌟🌟🌟🌗 4.5 — 在隔离虚拟机里研究计算机使用代理（[Markdown](NVIDIA__NOCA.md) / [HTML](NVIDIA__NOCA.html)）

## 移动 / 桌面 / 跨端

- **Ray-lea/Argus** · 🌟🌟🌟🌟🌗 4.5 — 原生重写的 Windows 任务管理器（[Markdown](Ray-lea__Argus.md) / [HTML](Ray-lea__Argus.html)）
- **grapedjuice/ytm-rs** · 🌟🌟🌟🌟🌗 4.5 — 非 Electron 的原生 YouTube Music 客户端（[Markdown](grapedjuice__ytm-rs.md) / [HTML](grapedjuice__ytm-rs.html)）
- **trycua/cua** · 🌟🌟🌟🌟🌗 4.5 — 为计算机使用代理提供驱动、沙箱与基准（[Markdown](trycua__cua.md) / [HTML](trycua__cua.html)）
- **jaywcjlove/awesome-mac** · 🌟🌟🌟🌟🌗 4.5 — macOS 软件的分类索引清单（[Markdown](jaywcjlove__awesome-mac.md) / [HTML](jaywcjlove__awesome-mac.html)）
