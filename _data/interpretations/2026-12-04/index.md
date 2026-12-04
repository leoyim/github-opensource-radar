# 2026-12-04 · 逐项解读目录

本期共 22 个项目，独立解读 22 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **22 项、7 个方向：一条线拆中间层，一条线把判断变成数字**：本期 22 项分布在 ai 4 / agent 4 / frontend 1 / backend 1 / data 4 / tools 4 / mobile 4。第一条线是「拆中间层」：forma 用 1.7 MB 替掉 953 MB 的 Blender 桌面栈，wprs 把 PHP-FPM 换成单二进制，nitro-ui 去掉了 JS 与原生之间的异步桥，MyDouyin 彻底不要 Electron 与安卓模拟器，lakeserve 不自造方言而是直接实现 Spark Connect。第二条线是「把判断变成数字」：WebsiteBench 用隐藏用例给「像不像」打分，FreeHand 把上下文、成本、时间做成计量，mnemiq 让每一段都可调可测，codex-on-crack 把模型交接录成可回放的事件流。前者在减少必须存在的部件，后者在减少「我说行就行」的空间。
- **拆中间层的六种拆法，代价各不相同**：同样是「去掉一层」，本期六项的代价很不一样。forma 拆的是桌面栈，代价是范围收窄到多边形建模；wprs 拆的是运行时，代价是插件生态要从头重写；nitro-ui 拆的是桥接，代价是 RN 生态不可直接用；MyDouyin 拆的是 WebView，代价是依赖平台接口的稳定性；lakeserve 拆的是自有方言，代价是能力上限被上游协议约束；Evihcra 拆的是压缩效率本身，代价是它只能当实验工具。共同规律是：拆得越靠近用户，收益越直接，需要重建的生态也越大。
- **「可核对」的三个层次：给误差、给顺序、给回放**：本期几项都在回答「凭什么信你」，但手法分层。第一层给不确定度：WebsiteBench 把「看起来像」拆成隐藏用例，让分数有明确边界而不是印象分。第二层给顺序：api-anything 先学、再调、对不上才修，mnemiq 把检索、增强、验证、权限排成一条可逐段检查的链。第三层给回放：codex-on-crack 记录阶段、模型交接与工具活动并支持离线导出，FreeHand 直接计量上下文与成本。越往后越贵，但也越难被糊弄——回放之所以可信，是因为它记录的是过程而不是结论。
- **agent 的产物继续下沉：从代码片段到能直接发布的东西**：去年 agent 交付的是代码，今年交付的是「已经在线的东西」。brag 直接出 20 秒发布片，dsh-game-studio 把游戏发到 Pages、Cloudflare 或微信小游戏，opendashboards 生成的是仍连着数据库的仪表盘，api-anything 产出可被调用的接口。它们的共同点是把「最后一公里」做进流程：体积上限、沙箱、免密钥发布、只读分享链接。这也解释了为什么它们的工程细节更多花在边界上——产物一旦对外，错误就不再是屏幕上的错误。
- **一天 5,264 星说明什么：agent 需要的不是更强的工具，是不会崩的工具**：forma 上线一天拿到 5,264 星、423 个 fork、67 个 issue，增速在本期断层领先。它的卖点不是「功能比 Blender 多」，而是「调用不会因为顶点索引变化而全盘失效」：语义选择器取代整数下标，布尔默认严格水密，二进制小到能塞进 WASM 与无网沙箱。这与 FreeHand 的判断互为印证——当模型能力足够时，限制它的往往是工具的脆弱性而非功能缺失。给 agent 造工具，稳定与可预测比强大更值钱。
- **重写底层的账要提前算：兼容性、插件与许可证**：本期有三项选择了重写，风险画在同一张表上。wprs 保留 257 条 REST 路由与后台界面，但 PHP 插件无法运行，生态成为硬约束；lakeserve 用 Spark Connect 换生态兼容，代价是能力受协议约束；Evihcra 反其道行之，把「低效」做成合法输出，因此不必担心兼容，只需保证解压软件能读。许可证同样是成本：forma 与 piko 分别是 GPL-3.0 与 AGPL-3.0，闭源集成前必须算清传染范围。重写从来不是技术问题，而是「愿意为哪一部分不可替代性付出多少」。

## AI / 大模型

- **TIGER-AI-Lab/WebsiteBench** · 🌟🌟🌟🌗 3.5 — 给 agent 一个真网站，看它能不能把整站重新造出来。（[Markdown](TIGER-AI-Lab__WebsiteBench.md) / [HTML](TIGER-AI-Lab__WebsiteBench.html)）
- **divagr18/qwenputer** · 🌟🌟🌟🌗 3.5 — 不是让模型调用 CPU，而是把 CPU 编译进权重里。（[Markdown](divagr18__qwenputer.md) / [HTML](divagr18__qwenputer.html)）
- **thesysdev/opendashboards** · 🌟🌟🌟🌗 3.5 — 一句话生成的不是图表，是一直连着数据的仪表盘。（[Markdown](thesysdev__opendashboards.md) / [HTML](thesysdev__opendashboards.html)）
- **VanGong1999/FDE** · 🌟🌟🌟🌗 3.5 — 把「AI 项目怎么落地」写成了可以照着做的交付手册。（[Markdown](VanGong1999__FDE.md) / [HTML](VanGong1999__FDE.html)）

## SKILL / MCP / Agent

- **wrong-nebula/forma** · 🌟🌟🌟🌟🌗 4.5 — 给 agent 一把不会崩的建模刀：1.7 MB 替掉 953 MB。（[Markdown](wrong-nebula__forma.md) / [HTML](wrong-nebula__forma.html)）
- **goodnight000/api-anything** · 🌟🌟🌟🌟 4.0 — 没有 API 的网站，现场学一个出来。（[Markdown](goodnight000__api-anything.md) / [HTML](goodnight000__api-anything.html)）
- **Jakeschincariol/replica-skill** · 🌟🌟🌟🌗 3.5 — 把「复刻一个应用」拆成十一步可分别调用的工序。（[Markdown](Jakeschincariol__replica-skill.md) / [HTML](Jakeschincariol__replica-skill.html)）
- **latent-spaces/brag** · 🌟🌟🌟🌗 3.5 — 做完东西，最后一公里是「怎么讲出去」。（[Markdown](latent-spaces__brag.md) / [HTML](latent-spaces__brag.html)）

## 前端 / Web

- **ZSeven-W/dsh-game-studio** · 🌟🌟🌟🌗 3.5 — 一句话生成游戏，重点在「能发布」而不只是「能玩」。（[Markdown](ZSeven-W__dsh-game-studio.md) / [HTML](ZSeven-W__dsh-game-studio.html)）

## 后端 / 云原生

- **peleda-app/favicons** · 🌟🌟🌟🌗 3.5 — 把 favicon 这件小事做成一个不需要 key 的接口。（[Markdown](peleda-app__favicons.md) / [HTML](peleda-app__favicons.html)）

## 数据 / 数据库

- **shy3130/tick-stock-panel** · 🌟🌟🌟🌟🌗 4.5 — 把「策略能复跑」当成量化工作台的第一需求。（[Markdown](shy3130__tick-stock-panel.md) / [HTML](shy3130__tick-stock-panel.html)）
- **cullenwebber/wprs** · 🌟🌟🌟🌟 4.0 — 用 Rust 重写 WordPress，赌的是「运行时可以换，后台不能变」。（[Markdown](cullenwebber__wprs.md) / [HTML](cullenwebber__wprs.html)）
- **contrastdata/lakeserve** · 🌟🌟🌟🌗 3.5 — 不自造 SQL 方言，直接实现 Spark Connect。（[Markdown](contrastdata__lakeserve.md) / [HTML](contrastdata__lakeserve.html)）
- **agenticfabriq/mnemiq** · 🌟🌟🌟 3.0 — text-to-SQL 的每一段都摊开，让你在自己的库上量。（[Markdown](agenticfabriq__mnemiq.md) / [HTML](agenticfabriq__mnemiq.html)）

## 开发工具 / 效率

- **microsoft/FreeHand** · 🌟🌟🌟🌟 4.0 — harness 越小，模型越要自己拿主意。（[Markdown](microsoft__FreeHand.md) / [HTML](microsoft__FreeHand.html)）
- **Henglie/Evihcra** · 🌟🌟🌟🌗 3.5 — 把「压缩」反着做：按比例把包撑大，还能原样解开。（[Markdown](Henglie__Evihcra.md) / [HTML](Henglie__Evihcra.html)）
- **ethanplusai/codex-on-crack** · 🌟🌟🌟 3.0 — 让多个模型按工序接力，并把过程录下来。（[Markdown](ethanplusai__codex-on-crack.md) / [HTML](ethanplusai__codex-on-crack.html)）
- **xbox/cli** · 🌟🌟🌟 3.0 — 把只在开发者门户里点得出来的操作，搬进终端。（[Markdown](xbox__cli.md) / [HTML](xbox__cli.html)）

## 移动 / 桌面 / 跨端

- **margbug01/MyDouyin** · 🌟🌟🌟🌟 4.0 — 不用 WebView 做桌面播放器，账算在内存和磁盘上。（[Markdown](margbug01__MyDouyin.md) / [HTML](margbug01__MyDouyin.html)）
- **NihilDigit/piko** · 🌟🌟🌟🌟 4.0 — 云盘客户端真正的难题是「文件太多」，不是「能不能播」。（[Markdown](NihilDigit__piko.md) / [HTML](NihilDigit__piko.html)）
- **margelo/nitro-ui** · 🌟🌟🌟🌟 4.0 — React 写界面，但渲染的是真的 UIKit。（[Markdown](margelo__nitro-ui.md) / [HTML](margelo__nitro-ui.html)）
- **vulnix0x4/a-better-antivirus** · 🌟🌟🌟🌟 4.0 — 不拦执行，只在有人翻你抽屉时抓住那只手。（[Markdown](vulnix0x4__a-better-antivirus.md) / [HTML](vulnix0x4__a-better-antivirus.html)）
