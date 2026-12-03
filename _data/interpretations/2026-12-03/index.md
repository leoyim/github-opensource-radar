# 2026-12-03 · 逐项解读目录

本期共 20 个项目，独立解读 20 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **20 项、7 个方向：一条线自建底层，一条线把过程摊开**：本期 20 项分布在 ai 4 / agent 3 / frontend 2 / backend 1 / data 3 / tools 3 / mobile 4。第一条线是「自己造底下那层」：Winc 自写 UI 工具包换 95 毫秒启动，ferrofin 用 Rust 重写媒体服务器但保持 API 兼容，reylo 借 TypeScript 编译器在类型检查时连库求证，DuckFlight 让 DuckDB 直接变成服务端，BitNet 把 1-bit 量化下沉到嵌入层。第二条线是「把判断过程摊开」：geo-sleuth 每条结论要指名命令与产物、并给误差半径，schemagate 先按权限裁表再检索，dsh-craft-anything 把界面改动的像素采样写进仓库，context-mode 把上下文落盘后按需取回。前者在换更短的实现路径，后者在给结论留可核对的痕迹。
- **「可核对」不再靠自觉，而是靠结构：三条做法值得记下来**：同样是说「我的结论可信」，本期三项给出了不同层次的做法。第一层是给结论配误差：geo-sleuth 输出坐标的同时给半径、朝向与置信度，把不确定性变成字段而不是形容词。第二层是给流程定顺序：schemagate 先套权限视图再检索，受限的表根本不进候选，事后再怎么问也问不出来。第三层是给改动留证据：dsh-craft-anything 把每个界面开关在真实界面里的像素采样与复原记录写进仓库，review 时看的是记录而不是描述。共同点是——把「我怎么知道」写成了流程的一部分，而不是写在文档里的承诺。
- **自建底层的四种代价：编译器、渲染层、服务端、协议层**：reylo 把类型推断交给 beta 版编译器的 content mappers，代价是工具链锁定与编译期必须连库；Winc 自己实现控件树与绘制，代价是所有控件都得重写，29 天里 69 个未结 issue 多是缺失功能；ferrofin 选择保持 API 兼容来换取客户端生态，代价是数据库格式被钉在特定上游版本、功能覆盖只能逐项补齐；DuckFlight 把服务压进数据库进程，代价是服务生命周期等于进程生命周期、暴露端口后的安全要自己兜。四条路都不便宜，但都换到了「延迟、体积或兼容」这类架构级收益，而不是靠调参能拿到的东西。
- **agent 方向的重心，从「加能力」转向「管状态与权限」**：本期 agent 三项没有一个在比拼工具数量。Octopus 把目标、权限、运行、产物从模型循环里搬出来，交给 Rust 内核签发授权并写入只追加账本；geo-sleuth 把二十个脚本放在搜索与打分的位置，模型只负责在少数候选里做判断；收录 9,500 余条插件的目录，把力气花在记录每个插件能读、能写、能执行、能联网的访问面。三者指向同一个问题：当 agent 开始长时间、跨工具地做事，真正稀缺的不是能力，而是「它为什么被允许做这件事」和「它做过什么」的凭证。
- **语言、年龄与许可：Rust 五席，年龄中位 68 天，copyleft 占两成**：语言分布为 JavaScript 6、Rust 5、Python 4、C++ 2，TypeScript、Kotlin、CSS 各 1。年龄跨度从 13 天（Firefox 主题）到 2,950 天（picomatch），中位约 68 天，整体偏向新项目；唯一的老项目恰好是本期最「无聊」也最被依赖的一个。许可方面，MIT 12 项、GPL-3.0 三项、GPL-2.0 一项，强 copyleft 合计 4 项占 20%，且集中在「替代商业软件」的方向上（媒体服务器、编辑器、音乐播放器、主机程序移植）——这通常意味着作者在意衍生版本的回流。另有两项缺少明确许可或标注为 NOASSERTION，复用前需自行确认条款。
- **使用前的三条提醒：合规边界、功能覆盖、许可条款**：第一，AnyPS5 与 Levyra 都涉及他人内容的获取方式，前者是主机程序移植、后者可选流媒体抓取，这类能力在不同地区的合规边界差异很大，本站只描述技术实现，是否使用需自行判断。第二，ferrofin 的功能覆盖以「状态表」为准，AnyPS5 有近两千七百个未结 issue，二者都不宜按「开箱即用」预期；对需要稳定运行的自建服务，先确认你要的功能在表里可用。第三，Firefox 主题未附许可证、NectarLink 标注 NOASSERTION，个人自用无碍，但二次分发或商用前应先取得授权。

## AI / 大模型

- **reylosql/reylo** · 🌟🌟🌟🌟 4.0 — SQL 文件本身就是类型源：不生成代码，让编译器去问数据库。（[Markdown](reylosql__reylo.md) / [HTML](reylosql__reylo.html)）
- **Domush/antigravity-plugin-context-mode** · 🌟🌟🌟 3.0 — 上下文超限要按工程问题处理：先记录、再切块、需要时取回。（[Markdown](Domush__antigravity-plugin-context-mode.md) / [HTML](Domush__antigravity-plugin-context-mode.html)）
- **microsoft/BitNet** · 🌟🌟🌟 3.0 — 1-bit 从对话模型扩到嵌入模型，CPU 上直接跑。（[Markdown](microsoft__BitNet.md) / [HTML](microsoft__BitNet.html)）
- **karanb192/awesome-claude-code-mods** · 🌟🌟🌟 3.0 — 装之前先看清：这个插件能读什么、写什么、能联网到哪。（[Markdown](karanb192__awesome-claude-code-mods.md) / [HTML](karanb192__awesome-claude-code-mods.html)）

## SKILL / MCP / Agent

- **patch-gg/pixelfx** · 🌟🌟🌟🌗 3.5 — 244 个特效，每个都是一段可重算的代码，而不是一张图。（[Markdown](patch-gg__pixelfx.md) / [HTML](patch-gg__pixelfx.html)）
- **miuuyy/Octopus-SI-OS** · 🌟🌟🌟🌗 3.5 — 把 agent 的状态从模型循环里拿出来，变成操作系统记录。（[Markdown](miuuyy__Octopus-SI-OS.md) / [HTML](miuuyy__Octopus-SI-OS.html)）
- **Oldcircle/geo-sleuth** · 🌟🌟🌟🌗 3.5 — 给一张照片，说出拍摄点，并附上误差半径与证据。（[Markdown](Oldcircle__geo-sleuth.md) / [HTML](Oldcircle__geo-sleuth.html)）

## 前端 / Web

- **micromatch/picomatch** · 🌟🌟🌟 3.0 — 八年只做一件事：把 glob 匹配做准、做快。（[Markdown](micromatch__picomatch.md) / [HTML](micromatch__picomatch.html)）
- **JibsouX/firefox-proton-anti-nova-theme** · 🌟🌟🌗 2.5 — 官方把旧界面的开关拿掉之后，用户样式表成了最后的入口。（[Markdown](JibsouX__firefox-proton-anti-nova-theme.md) / [HTML](JibsouX__firefox-proton-anti-nova-theme.html)）

## 后端 / 云原生

- **mangoleaf/ferrofin** · 🌟🌟🌗 2.5 — 不改客户端，改服务端：用同一套 API 重写媒体服务器。（[Markdown](mangoleaf__ferrofin.md) / [HTML](mangoleaf__ferrofin.html)）

## 数据 / 数据库

- **sidequery/duckflight-extension** · 🌟🌟🌟 3.0 — 加载一个扩展，DuckDB 就变成了服务器。（[Markdown](sidequery__duckflight-extension.md) / [HTML](sidequery__duckflight-extension.html)）
- **ashishsinha1602/schemagate** · 🌟🌟🌟 3.0 — 先按权限裁剪表，再谈检索：受限的表根本不该进提示词。（[Markdown](ashishsinha1602__schemagate.md) / [HTML](ashishsinha1602__schemagate.html)）
- **Aashritha-2005/DeliveryPulse-Last-Mile-Logistics-Data-Platform** · 🌟🌟🌗 2.5 — 把「可复跑」写进管道，而不是写在文档里。（[Markdown](Aashritha-2005__DeliveryPulse-Last-Mile-Logistics-Data-Platform.md) / [HTML](Aashritha-2005__DeliveryPulse-Last-Mile-Logistics-Data-Platform.html)）

## 开发工具 / 效率

- **DEEIX-AI/Winc** · 🌟🌟🌟🌟 4.0 — 自己写渲染层，换来 95 毫秒的冷启动。（[Markdown](DEEIX-AI__Winc.md) / [HTML](DEEIX-AI__Winc.html)）
- **kailashsr38/ascii-magic-art** · 🌟🌟🌗 2.5 — 素材库不只给人看，还给 agent 一份可以直接用的配方。（[Markdown](kailashsr38__ascii-magic-art.md) / [HTML](kailashsr38__ascii-magic-art.html)）
- **Fanqi89/dsh-craft-anything** · 🌟🌟🌗 2.5 — 把「观察软件怎么工作，再让 AI 重做」接进 Harness，并把验收写进仓库。（[Markdown](Fanqi89__dsh-craft-anything.md) / [HTML](Fanqi89__dsh-craft-anything.html)）

## 移动 / 桌面 / 跨端

- **boykopovar/AnyPS5** · 🌟🌟🌟🌟🌗 4.5 — 把主机程序重链接到 PC，而不是模拟整台主机。（[Markdown](boykopovar__AnyPS5.md) / [HTML](boykopovar__AnyPS5.html)）
- **dsh-tauri/deepseek-harness-desktop** · 🌟🌟🌟🌟 4.0 — 把「配环境」这件事本身做成产品，让不碰终端的人也能跑起来。（[Markdown](dsh-tauri__deepseek-harness-desktop.md) / [HTML](dsh-tauri__deepseek-harness-desktop.html)）
- **thtbee/nectarlink** · 🌟🌟🌟🌟 4.0 — 一个应用，替掉 Phone Link、KDE Connect 和 LocalSend。（[Markdown](thtbee__nectarlink.md) / [HTML](thtbee__nectarlink.html)）
- **LUC4N3X/Levyra-deepsound** · 🌟🌟🌟🌟 4.0 — 本地曲库与流媒体放进同一个库，不用登录也能听。（[Markdown](LUC4N3X__Levyra-deepsound.md) / [HTML](LUC4N3X__Levyra-deepsound.html)）
