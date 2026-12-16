# 2026-12-10 · 逐项解读目录

本期共 22 个项目，独立解读 22 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **八席老项目上榜，但理由不是「资历」**：22 项里有 8 项超过一千天：flink 4,569 天、rancher 4,415 天、helm 4,083 天、harbor 3,968 天、firebase-ios-sdk 3,519 天、flutterfire 2,674 天、dioxus 2,155 天、plane 1,482 天。它们并非靠名声在榜，而是都刚有新版本或新能力落地：rancher 2.16.0 稳定版、dioxus 0.7 补上原生渲染器、harbor 把 OCI 制品从镜像扩到 Chart。读这类期次，该问的是「它今天变了什么」，而不是「它有多有名」。
- **agent 的入口正在从工具里搬出去**：orca 从 Slack、Linear、GitHub 接单，muse4ai 由 MCP 端点派活，sleepytoken 从笔记与 issue 里选题。三者的共同动作是把「人打开工具」换成「工具在消息流里等人」。这带来一个新的设计问题：一旦入口在聊天工具里，权限边界与审计就不再由 IDE 负责，必须由调度层自己建。
- **不新增硬件，先把已有的榨干**：sleepytoken 用订阅窗口的剩余额度，homedroid 用抽屉里的旧手机，basalt 把 MoE 专家层放进系统内存，locally-uncensored 用本机显卡。四条路线的共同前提是「硬件已经够用，只是没用满」。这类项目通常增长快、天花板也清楚——一旦上游把浪费堵住，产品价值就要重估。
- **本地优先这次落在语音与图像上**：voicebox（62,421 星）与 locally-uncensored 都把模型、录音与生成物留在本机，但都没有放弃兼容性：前者提供 OpenAI 的 /v1/audio/speech，后者保留云端算力作为可选补足。这是本地工具少见的成熟姿态——不要求用户搬家，只要求改一个 base URL。
- **给机器读的产物开始有自己的格式**：rea-video 用分层的 VIDEO.md 让人读报告、agent 读结构；gods-eye-view 把同一张地球通过 MCP 暴露给 agent；awesome-claude-trading 在每一页放一个预填提示的入口。三者都在为 agent 设计「只读所需」的接口，而不是把长文整段塞进上下文。这是省 token，也是让结论可被机器复用。
- **四个客户端一条中继，是同一种压缩**：Luna 用单个 Go 流式中继支撑 Web、iOS、macOS、Android 四个开源客户端，把端侧差异收敛到采集与渲染两处；dioxus 则用一份 Rust 代码编到五个平台。两种做法的思路一致：把平台差异推到协议层或编译层，业务逻辑只写一遍。差别在于 Luna 付出的是运维一条中继，dioxus 付出的是编译时间与生态厚度。

## AI / 大模型

- **RitOnchain/awesome-claude-trading** · 🌟🌟🌟🌟🌗 4.5 — 把「学会一套交易方法」拆成可以逐节打卡、逐段复跑的课程。（[Markdown](RitOnchain__awesome-claude-trading.md) / [HTML](RitOnchain__awesome-claude-trading.html)）
- **jamiepine/voicebox** · 🌟🌟🌟🌟🌗 4.5 — 把录音棚、配音间与听写员塞进一台笔记本，且不联网。（[Markdown](jamiepine__voicebox.md) / [HTML](jamiepine__voicebox.html)）
- **jesdga95/basalt** · 🌟🌟🌟🌟 4.0 — 为新一代显卡现写一套内核，顺手把放不进显存的专家层赶到内存里。（[Markdown](jesdga95__basalt.md) / [HTML](jesdga95__basalt.html)）
- **ethanplusai/sellbird** · 🌟🌟🌟🌟 4.0 — 把「找客户、写第一封信、跟进回信」交给本机上的 agent，账单走订阅而非 API。（[Markdown](ethanplusai__sellbird.md) / [HTML](ethanplusai__sellbird.html)）

## SKILL / MCP / Agent

- **stablyai/orca** · 🌟🌟🌟🌟🌟 5.0 — IDE 退成复核台，接单的入口搬进了 Slack 和手机。（[Markdown](stablyai__orca.md) / [HTML](stablyai__orca.html)）
- **andrew-babo/muse4ai** · 🌟🌟🌟🌟 4.0 — 把账号变成有名字的同事，任务带编号，产物落在自己硬盘上。（[Markdown](andrew-babo__muse4ai.md) / [HTML](andrew-babo__muse4ai.html)）
- **THU-MAIC/OpenMAIC** · 🌟🌟🌟🌟 4.0 — 一间可以回退进度、可以被 agent 代跑的教室。（[Markdown](THU-MAIC__OpenMAIC.md) / [HTML](THU-MAIC__OpenMAIC.html)）
- **JuneYaooo/rea-video** · 🌟🌟🌟🌟 4.0 — 把一条视频拆成镜头清单，再告诉你每个镜头该怎么重做。（[Markdown](JuneYaooo__rea-video.md) / [HTML](JuneYaooo__rea-video.html)）

## 前端 / Web

- **bilawalsidhu/gods-eye-view** · 🌟🌟🌟🌟🌗 4.5 — 把地球上正在广播的公开信号，铺在同一张可以飞进去的地球上。（[Markdown](bilawalsidhu__gods-eye-view.md) / [HTML](bilawalsidhu__gods-eye-view.html)）
- **makeplane/plane** · 🌟🌟🌟🌟🌗 4.5 — 把 Jira 的那套流程搬到可以自己部署的地方。（[Markdown](makeplane__plane.md) / [HTML](makeplane__plane.html)）
- **DioxusLabs/dioxus** · 🌟🌟🌟🌟 4.0 — 一份 Rust 代码，编到浏览器、桌面和手机，改一行不必重编整包。（[Markdown](DioxusLabs__dioxus.md) / [HTML](DioxusLabs__dioxus.html)）

## 后端 / 云原生

- **anefzaoui/misterdownloadmanager** · 🌟🌟🌟🌟🌗 4.5 — 用一门内存安全的语言，重写那个装了二十年没人换的下载器。（[Markdown](anefzaoui__misterdownloadmanager.md) / [HTML](anefzaoui__misterdownloadmanager.html)）
- **goharbor/harbor** · 🌟🌟🌟🌟🌗 4.5 — 镜像仓库从存储升级成一道闸门：扫描不过，就不许拉。（[Markdown](goharbor__harbor.md) / [HTML](goharbor__harbor.html)）
- **rancher/rancher** · 🌟🌟🌟🌟🌗 4.5 — 当集群多到记不住名字，才需要一层专门管集群的东西。（[Markdown](rancher__rancher.md) / [HTML](rancher__rancher.html)）
- **helm/helm** · 🌟🌟🌟🌟🌗 4.5 — 把一堆 YAML 收成一个有版本号、能回滚的包。（[Markdown](helm__helm.md) / [HTML](helm__helm.html)）

## 数据 / 数据库

- **firebase/firebase-ios-sdk** · 🌟🌟🌟🌟🌗 4.5 — 把一整套后端能力，编译进你的 iOS 应用里。（[Markdown](firebase__firebase-ios-sdk.md) / [HTML](firebase__firebase-ios-sdk.html)）
- **apache/flink** · 🌟🌟🌟🌟 4.0 — 把「流」当成一等公民，批处理只是它的一种特例。（[Markdown](apache__flink.md) / [HTML](apache__flink.html)）

## 开发工具 / 效率

- **erkamyaman/sleepytoken** · 🌟🌟🌟🌟 4.0 — 订阅额度凌晨三点清零，那就让 agent 在清零前把它花在有意义的地方。（[Markdown](erkamyaman__sleepytoken.md) / [HTML](erkamyaman__sleepytoken.html)）

## 移动 / 桌面 / 跨端

- **PurpleDoubleD/locally-uncensored** · 🌟🌟🌟🌟 4.0 — 把本地模型的安装流程，压缩成一个双击。（[Markdown](PurpleDoubleD__locally-uncensored.md) / [HTML](PurpleDoubleD__locally-uncensored.html)）
- **VUILabsAI/Luna-Translator** · 🌟🌟🌟🌟 4.0 — 四个客户端，一条中继，把同传从买服务变成接一个 key。（[Markdown](VUILabsAI__Luna-Translator.md) / [HTML](VUILabsAI__Luna-Translator.html)）
- **sudiptacmd/homedroid** · 🌟🌟🌟🌟 4.0 — 抽屉里那台旧手机，其实是一台带电池、带摄像头、待机很省的服务器。（[Markdown](sudiptacmd__homedroid.md) / [HTML](sudiptacmd__homedroid.html)）
- **firebase/flutterfire** · 🌟🌟🌟🌟 4.0 — Firebase 与 Flutter 之间的那层胶水，版本对不齐时最先崩。（[Markdown](firebase__flutterfire.md) / [HTML](firebase__flutterfire.html)）
