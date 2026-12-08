# 2026-12-08 · 逐项解读目录

本期共 22 个项目，独立解读 22 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **体积成了本期最硬的一项指标**：sculta 用 1.2 MB 二进制替掉 953 MB 的 Blender，photocraft 用 24 个 crate 重写 Photoshop，flectar 把空载内存压到 20 MB，vorssaint 用一个菜单栏图标替掉十几个订阅。四项方向不同，取舍却一致：把依赖栈当成成本项来砍，而不是把功能当成卖点来堆。
- **本地推理分成两条路，都还没赢**：magnitude 赌单机上限——把权重摊到显存、内存与 SSD，按芯片编译内核；ollama 赌生态接口——做模型分发与统一端点，推理内核交给 llama.cpp。同一天上榜说明两件事：容量问题与接入问题同样紧迫，而目前没有方案同时解决两者。
- **信任正在从「能力」转向「可核对」**：rea 要求 agent 先给代码位置再解释，photocraft 公开 307/309 的往返一致率，flectar 写明内存测量口径，XSEmu 用 SHA-256 钉住每个 runner。四个方向毫不相干的项目，收敛到同一条工程原则：结论可以被复核，比结论更有力更重要。
- **权限阶梯成了 agent 基建的默认设计**：ruflo 把默认值定在只读，写操作要显式授权，手机端只能看不能改，配对码按密码对待并可单设备吊销。这套设计不是功能列表里的一行，而是准入条件——多 agent 系统的事故几乎都出在权限边界模糊，而不是模型能力不足。
- **老项目不是新闻，是对照组**：本期 22 项里 6 项年龄 ≤15 天（最短 2 天），5 项超过 2,000 天（最长 4,945 天），中位约 223 天。react、simdjson、MariaDB、yt-dlp、awesome-go 提供的是基线：liquid-glass 与 TanStack Router 都长在 React 上，没有这条基线，看不出前端这一轮在推 WebGL 控件与编译期类型两条支线。
- **内容边界开始被写进文件**：huashu-art-motion 把「只留测量参数、不留他人素材」写进 README：原片画面与配乐转录一律不入库，字体统一到 SIL OFL 1.1，参考资料只给链接。生成式内容项目迟早要面对版权与素材来源问题，先把它落到文件里的项目，长期更耐看。

## AI / 大模型

- **magnitudedev/magnitude** · 🌟🌟🌟🌟🌗 4.5 — 把一台机器的显存、内存、SSD 连成一条推理通道，让「跑不动」变成「慢一点但能跑」。（[Markdown](magnitudedev__magnitude.md) / [HTML](magnitudedev__magnitude.html)）
- **HKUDS/Game-Anything** · 🌟🌟🌟🌟🌗 4.5 — 把知识点写进游戏规则，让你在做决定的时候学会它。（[Markdown](HKUDS__Game-Anything.md) / [HTML](HKUDS__Game-Anything.html)）
- **datawhalechina/hello-agents** · 🌟🌟🌟🌟🌗 4.5 — 不教你调框架，教你从零把框架写出来一遍。（[Markdown](datawhalechina__hello-agents.md) / [HTML](datawhalechina__hello-agents.html)）
- **ollama/ollama** · 🌟🌟🌟🌟🌗 4.5 — 本地权重的统一入口：模型、接口、客户端生态三件事一起给。（[Markdown](ollama__ollama.md) / [HTML](ollama__ollama.html)）

## SKILL / MCP / Agent

- **morluto/rea** · 🌟🌟🌟🌟🌟 5.0 — 让 agent 把「这个功能怎么实现的」查到底层，并留下可回查的证据。（[Markdown](morluto__rea.md) / [HTML](morluto__rea.html)）
- **wrong-nebula/sculta** · 🌟🌟🌟🌟🌗 4.5 — 953 MB 的 Blender 换成一个 1.2 MB 的二进制，只留下 agent 需要的那部分。（[Markdown](wrong-nebula__sculta.md) / [HTML](wrong-nebula__sculta.html)）
- **alchaincyf/huashu-art-motion** · 🌟🌟🌟🌟 4.0 — 画面用代码画，配乐用脚本合成，一整套解说短片的做法被打包成 skill。（[Markdown](alchaincyf__huashu-art-motion.md) / [HTML](alchaincyf__huashu-art-motion.html)）
- **ruvnet/ruflo** · 🌟🌟🌟🌟 4.0 — 多 agent 协作的调度层，重点不在能开多少 agent，而在权限能收回来。（[Markdown](ruvnet__ruflo.md) / [HTML](ruvnet__ruflo.html)）

## 前端 / Web

- **react/react** · 🌟🌟🌟🌟🌗 4.5 — 前端这层抽象的地基，本期两个支线都长在它上面。（[Markdown](react__react.md) / [HTML](react__react.html)）
- **bilalgursen/liquid-glass** · 🌟🌟🌟🌟 4.0 — 玻璃不是叠一层模糊，而是让光真的在控件边缘弯折。（[Markdown](bilalgursen__liquid-glass.md) / [HTML](bilalgursen__liquid-glass.html)）
- **TanStack/router** · 🌟🌟🌟🌟 4.0 — 把路由的错误从运行时白屏，提前到编辑器里的红线。（[Markdown](TanStack__router.md) / [HTML](TanStack__router.html)）

## 后端 / 云原生

- **storytold/photocraft** · 🌟🌟🌟🌟🌗 4.5 — 用 24 个 crate 重写 Photoshop，并用 307/309 的往返一致率证明它没走样。（[Markdown](storytold__photocraft.md) / [HTML](storytold__photocraft.html)）
- **avelino/awesome-go** · 🌟🌟🌟🌟🌗 4.5 — 一份被维护了十二年的清单，价值在筛选纪律而不是条目数量。（[Markdown](avelino__awesome-go.md) / [HTML](avelino__awesome-go.html)）
- **hiddify/hiddify-app** · 🌟🌟🌟🌟🌗 4.5 — 把 sing-box 的协议矩阵收进一套跨端界面，重点是订阅格式的归一化。（[Markdown](hiddify__hiddify-app.md) / [HTML](hiddify__hiddify-app.html)）

## 数据 / 数据库

- **simdjson/simdjson** · 🌟🌟🌟🌟🌗 4.5 — 把 JSON 解析从「按字符走」改成「按 64 字节并行判定」。（[Markdown](simdjson__simdjson.md) / [HTML](simdjson__simdjson.html)）
- **MariaDB/server** · 🌟🌟🌟🌟🌗 4.5 — 把向量检索做进关系库本体，让老 MySQL 部署多一条升级路径。（[Markdown](MariaDB__server.md) / [HTML](MariaDB__server.html)）

## 开发工具 / 效率

- **ayghri/i-have-adhd** · 🌟🌟🌟🌟🌗 4.5 — 不要求模型更聪明，只要求它把答案放在第一行。（[Markdown](ayghri__i-have-adhd.md) / [HTML](ayghri__i-have-adhd.html)）
- **yt-dlp/yt-dlp** · 🌟🌟🌟🌟🌗 4.5 — 几千个站点的提取器，靠高频发布追平每一次改版。（[Markdown](yt-dlp__yt-dlp.md) / [HTML](yt-dlp__yt-dlp.html)）

## 移动 / 桌面 / 跨端

- **vorssaint/vorssaint-utils** · 🌟🌟🌟🌟🌗 4.5 — 一个菜单栏图标，替掉十几个按年订阅的 Mac 小工具。（[Markdown](vorssaint__vorssaint-utils.md) / [HTML](vorssaint__vorssaint-utils.html)）
- **zortos293/XSEmu** · 🌟🌟🌟🌟 4.0 — 把「兼容层」和「内容分发」在文件层面切开，再用 SHA-256 把信任钉死。（[Markdown](zortos293__XSEmu.md) / [HTML](zortos293__XSEmu.html)）
- **dazacode/vilauncher** · 🌟🌟🌟🌟 4.0 — 把「下载、构建、修复、回滚」四件事做进一个启动器。（[Markdown](dazacode__vilauncher.md) / [HTML](dazacode__vilauncher.html)）
- **flectar/mail** · 🌟🌟🌟🌟 4.0 — 把「快」拆成可复跑的内存数字，而不是一句形容词。（[Markdown](flectar__mail.md) / [HTML](flectar__mail.html)）
