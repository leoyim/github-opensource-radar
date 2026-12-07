# 2026-12-07 · 逐项解读目录

本期共 22 个项目，独立解读 22 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **22 项、7 个方向：一条线把运行时搬近宿主，一条线把请求交给路由器**：本期 22 项分布在 ai 4 / agent 4 / frontend 4 / backend 4 / data 1 / tools 1 / mobile 4，18 项有可比日增、合计 +8,805（lemo-opuscar +1,392、Strata +1,170、openui +1,056 合计占 41%）。第一条线是「搬近宿主」：WSM 用 WHPX 起 macOS 运行时、Droidspaces 用命名空间代替 chroot、larp 把 D3D12 调用转译到宿主驱动、navop 用 GPUI 直绘、omlx 拿 SSD 当 KV 二级缓存。第二条线是「交给路由器」：OmniRoute 在 412 家供应商间按配额调度，free-claude-code 在 12 种 harness 与 61 家供应商之间做协议转换，bla 反过来给逆向 agent 的预算做放大。
- **不做模拟层，是本期最一致的技术选择**：WSM 明说 x64 走 WHPX 硬件虚拟化、只有 ARM64 才退到 QEMU TCG；Droidspaces 反复强调「不是 chroot、不是 PRoot、不是虚拟机」，容器共享宿主内核；larp 不模拟主机，而是把图形调用翻译成宿主的 D3D12；navop 干脆不要 WebView 与 Electron。四者路径不同，取舍一致：宁可把适配做在边界上，也不引入一层持续付费的翻译开销。代价也都写在明面上——WSM 的 ARM64 慢、Droidspaces 要 root、larp 依赖驱动版本。
- **路由正在变成一种独立的基础设施**：OmniRoute 把 412 家供应商、278 个免费模型收进一个兼容端点，按配额与到期时间选路；free-claude-code 把 12 种编码 harness 接到 61 家供应商，还做多密钥回退；bla 则把路由用在攻击面上，用诱饵让逆向 agent 的候选穷举与上下文预算成倍消耗。三者服务对象不同，本质是同一件事：在资源有限且随时变化的前提下，决定下一次请求该花在哪里。
- **分发的单位，从「库」变成了「判断」**：lemo-opuscar 的 99 条风格、ui-ux-pro-max 的 194 条行业规则、bla 的技能入口、dim 让 agent 给自己写插件——本期多项交付的不是可调用的 API，而是一段可被 agent 读取并执行的判断。安装一个能力比引入一个依赖更轻：不用编译、不用适配版本，改一条提示或规则就能重出结果。代价是可验证性下降，规则对不对只能靠产出反推。
- **凭证与完整性，成了 agent 时代的新边界**：Infisical 把 PAM 与动态凭证扩到非人类身份，Agent Vault 让 agent 拿短期租约而不是长期密钥；dim 默认只读、项目自带插件默认关闭；WSM、Strata、larp 在发二进制的同时都给源码包或 SHA256SUMS。几件事指向同一个转变：当 agent 能代你执行动作，安全边界就从「代码有没有漏洞」前移到「它拿的是什么权限、装的是什么包」。
- **2 天到 4,102 天同台，评分不只看增量**：本期年龄中位 297 天，两项在 30 天内（larp 2 天、WSM 5 天），五项超过 1,000 天（traefik 4,102、gopeed 2,787、otel collector 2,768、Infisical 1,584、llama.cpp 1,367）。traefik 今日仅 +33 星仍入选，是因为「动态发现、改配置不重启」这个前提十年未过时；larp 两天八百多个 issue 也不是热度，而是失败面。新仓看方向是否成立，老项目看前提是否还成立，两把尺子不能混用。

## AI / 大模型

- **Niko1221/Strata** · 🌟🌟🌟🌟🌗 4.5 — 把「本地跑大模型」收敛成装完即用的桌面应用，模型包按你的显存来切。（[Markdown](Niko1221__Strata.md) / [HTML](Niko1221__Strata.html)）
- **ggml-org/llama.cpp** · 🌟🌟🌟🌟🌗 4.5 — 本地推理的公共底座，1.0.0 之后更像一份长期契约而不是折腾目标。（[Markdown](ggml-org__llama.cpp.md) / [HTML](ggml-org__llama.cpp.html)）
- **jundot/omlx** · 🌟🌟🌟🌟🌗 4.5 — 把 Apple Silicon 的本地推理做成常驻服务，用 SSD 给显存扩容。（[Markdown](jundot__omlx.md) / [HTML](jundot__omlx.html)）
- **openclaw/openclaw** · 🌟🌟🌟🌟🌗 4.5 — 一个本地网关把你的聊天软件全接上，agent 住在你自己的机器里。（[Markdown](openclaw__openclaw.md) / [HTML](openclaw__openclaw.html)）

## SKILL / MCP / Agent

- **Infisical/infisical** · 🌟🌟🌟🌟🌗 4.5 — 把 agent 的凭证从「一把长期钥匙」换成「一段限时授权」。（[Markdown](Infisical__infisical.md) / [HTML](Infisical__infisical.html)）
- **lemomo-ai/lemo-opuscar** · 🌟🌟🌟🌟 4.0 — 把片头审美拆成 99 条可调用的风格，让 agent 用代码直接渲染成片。（[Markdown](lemomo-ai__lemo-opuscar.md) / [HTML](lemomo-ai__lemo-opuscar.html)）
- **qybaihe/bla** · 🌟🌟🌟🌟 4.0 — 把逆向 agent 的预算当攻击面：让它算得起，但算不完。（[Markdown](qybaihe__bla.md) / [HTML](qybaihe__bla.html)）
- **cheaper-inference/OmniRoute** · 🌟🌟🌟🌟 4.0 — 把几十家免费额度拼成一个端点，按配额决定这一枪打哪儿。（[Markdown](cheaper-inference__OmniRoute.md) / [HTML](cheaper-inference__OmniRoute.html)）

## 前端 / Web

- **thesysdev/openui** · 🌟🌟🌟🌟🌗 4.5 — 与其让模型直接吐 JSON，不如给它一门为流式而生的界面语言。（[Markdown](thesysdev__openui.md) / [HTML](thesysdev__openui.html)）
- **nextlevelbuilder/ui-ux-pro-max-skill** · 🌟🌟🌟🌟🌗 4.5 — 把「设计好不好」拆成风格、配色、字体与反模式四张可查的表。（[Markdown](nextlevelbuilder__ui-ux-pro-max-skill.md) / [HTML](nextlevelbuilder__ui-ux-pro-max-skill.html)）
- **ArnasDon/wacrm** · 🌟🌟🌟🌟 4.0 — 一个可以 fork 走、改成自己品牌的 WhatsApp CRM。（[Markdown](ArnasDon__wacrm.md) / [HTML](ArnasDon__wacrm.html)）
- **LadybirdBrowser/ladybird** · 🌟🌟🌟🌟 4.0 — 不借 Chromium 也不借 Gecko，从零把现代 Web 跑起来。（[Markdown](LadybirdBrowser__ladybird.md) / [HTML](LadybirdBrowser__ladybird.html)）

## 后端 / 云原生

- **ravindu644/Droidspaces-OSS** · 🌟🌟🌟🌟 4.0 — 在手机上跑真 Linux，不翻译指令，直接借宿主内核。（[Markdown](ravindu644__Droidspaces-OSS.md) / [HTML](ravindu644__Droidspaces-OSS.html)）
- **open-telemetry/opentelemetry-collector** · 🌟🌟🌟🌟 4.0 — 换后端不换埋点，靠的是这一层管道。（[Markdown](open-telemetry__opentelemetry-collector.md) / [HTML](open-telemetry__opentelemetry-collector.html)）
- **arcships/dim** · 🌟🌟🌟🌟 4.0 — 把 agent 的一次调查拆成可分支、可回放的时间线。（[Markdown](arcships__dim.md) / [HTML](arcships__dim.html)）
- **traefik/traefik** · 🌟🌟🌟🌟 4.0 — 十年不变的卖点：改配置不用重启。（[Markdown](traefik__traefik.md) / [HTML](traefik__traefik.html)）

## 数据 / 数据库

- **feigeCode/navop** · 🌟🌟🌟🌟 4.0 — 把数据库、终端、远程桌面与 AI 塞进一个原生窗口，不要 WebView。（[Markdown](feigeCode__navop.md) / [HTML](feigeCode__navop.html)）

## 开发工具 / 效率

- **Alishahryar1/free-claude-code** · 🌟🌟🌟🌟🌗 4.5 — 客户端与模型解耦：12 种 harness 接 61 家供应商，换谁都不用重配。（[Markdown](Alishahryar1__free-claude-code.md) / [HTML](Alishahryar1__free-claude-code.html)）

## 移动 / 桌面 / 跨端

- **larpcity/larp** · 🌟🌟🌟🌟🌗 4.5 — 让 Xbox 游戏在 Windows 上按 D3D12 跑起来，靠的是转译而不是模拟。（[Markdown](larpcity__larp.md) / [HTML](larpcity__larp.html)）
- **Minireel/HGhub** · 🌟🌟🌟🌟🌗 4.5 — 播放器只做播放器，内容源交给插件。（[Markdown](Minireel__HGhub.md) / [HTML](Minireel__HGhub.html)）
- **mxhm11cr/WSM** · 🌟🌟🌟🌟 4.0 — 给 Windows 装一个 macOS 子系统，每个 Mac 应用一个原生窗口。（[Markdown](mxhm11cr__WSM.md) / [HTML](mxhm11cr__WSM.html)）
- **GopeedLab/gopeed** · 🌟🌟🌟🌟 4.0 — 一个下载器把 HTTP、BT、磁力、HLS、FTP 与 ed2k 全收了。（[Markdown](GopeedLab__gopeed.md) / [HTML](GopeedLab__gopeed.html)）
