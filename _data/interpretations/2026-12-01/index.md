# 2026-12-01 · 逐项解读目录

本期共 21 个项目，独立解读 21 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **21 项、7 个方向：一条线把「好」写下来，一条线把底下那层换掉**：本期 21 项分布在 ai 4 / agent 4 / frontend 3 / backend 3 / data 3 / tools 1 / mobile 3。第一条线是「把标准写下来」：anti-slop 与 unslop、unslop-anything 三份技能把「AI 味」拆成可判定的条目，patchscope 把 diff 里该细看的地方列成清单，duckpad 把每个数字反查回原始行，ebti 给每条记录附一段可重算的证明。第二条线是「换掉底下那一层」：krishiv 把 JVM 从 Spark 底下抽走，ScarlettPort 只翻译真正不兼容的图形层而不模拟整机，torchtitan 把并行策略从代码里挪进配置，Reims-Go 把 QEMU 的一长串参数收进窗口。前者在给判断留下依据，后者在给执行换更短的路径。
- **「去 AI 味」从一句抱怨变成三份可执行的判据**：三个项目同台，切法各不相同。anti-slop 给了 40 条分档规则与强制的 PASS/FAIL 报告，明确只做减法、方向要另写 DESIGN.md；unslop 先诊断再按批注逐屏改，声称不绑定框架、连线上页面都能动；unslop-anything 则按平台切换判据——手机上先查「是不是把网页塞进 App」，网页上先查「是不是把移动端拉宽了」。三者共同的转变是：不再要求模型「做得专业」，而是要求它逐条回答「这一条有没有犯」。这也是本期最可复用的一条经验——审美的可执行化，关键在判据粒度。
- **「可验证」开始取代「可运行」，成为数据与金融工具的新卖点**：ebti 给每条市场事件附一段证明，改一个字段证明就对不上；duckpad 让任意结果单元格反查回底层行；SAG-Wiki 要求答案指回原文段落；patchscope 把评审提示输出成 SARIF 而不是一段总结。四者形态不同，指向一致：结论必须带着可以被第三方复算的依据。这个转向有其现实原因——当生成成本降到接近零，稀缺的就不再是产出，而是判断产出是否可信的成本。
- **日增：16 项有可比基线合计 +3,577，前两名占 40.9%**：本期 16 项有可比日增，合计约 +3,577：unslop-anything +745、dsh-Go +719，两者合计占 40.9%；其后 unslop +706、janestreet/agent_skills +458、blender-skills +310、paperclip +278、ai-pose-gallery +122、anti-slop +103、doory +57、WorkDaddy +33、SAG-Wiki +17、torchtitan +11、krishiv +6、zeabur +4、duckpad +4、DuckLocal +4。另有 5 项无历史快照，只有热度分位、没有可比日增，不能相加。结构上没有单项断层，是「四头并进」：两个去 AI 味、一个手机端 agent 宿主、一家交易公司的技能集。
- **换掉底下那一层：四个项目在做同一件事的不同切面**：krishiv 认为多数「大数据」装得进一台机器，于是把 JVM 拿掉，用 Arrow 重写执行层；ScarlettPort 认为整机模拟代价太高，只翻译主机与 PC 不兼容的图形层，其余直接跑原代码；torchtitan 认为并行组合不该写在模型定义里，于是把它变成配置；Reims-Go 认为 QEMU 的门槛在参数与手工步骤，于是把它们收进一个窗口，并顺手把图形加速接上。四者的共同判断是：现有方案的成本主要来自一层本不必要的抽象，而不是能力不足。
- **成熟度与语言：中位 39 天，Rust 五席，强 copyleft 两项**：年龄从 ebti 的 1 天、Reims-Go 的 3 天，到 torchtitan 的 1,084 天（近三年），中位数 39 天。语言上 Rust 5 项、TypeScript 4 项、JavaScript 4 项、Python 4 项，C#、Dart、Go 各 1 项，另 1 项未标注。许可为 MIT 10 项、Apache-2.0 4 项、GPL 与 AGPL 各 1 项（ScarlettPort 与 dsh-Go）、BSD-3-Clause 1 项、CC-BY-4.0 1 项、未声明标准许可 3 项。两项强 copyleft 都出现在「替代商业或平台服务」的位置上，与前几期的规律一致。

## AI / 大模型

- **anhao/ai-pose-gallery-zh** · 🌟🌟🌟🌗 3.5 — 把三个日文图库并成一个能直接出图的中文参考台。（[Markdown](anhao__ai-pose-gallery-zh.md) / [HTML](anhao__ai-pose-gallery-zh.html)）
- **babygoton/WorkDaddy** · 🌟🌟🌟🌗 3.5 — 不改安装包，只从调试端口给桌面 agent 加一层外壳。（[Markdown](babygoton__WorkDaddy.md) / [HTML](babygoton__WorkDaddy.html)）
- **pytorch/torchtitan** · 🌟🌟🌟🌗 3.5 — 一份代码走完预训练到强化学习，换并行策略不用改模型。（[Markdown](pytorch__torchtitan.md) / [HTML](pytorch__torchtitan.html)）
- **Zleap-AI/SAG-Wiki** · 🌟🌟🌟 3.0 — 先索引再作答，每个答案都能翻回原文那一行。（[Markdown](Zleap-AI__SAG-Wiki.md) / [HTML](Zleap-AI__SAG-Wiki.html)）

## SKILL / MCP / Agent

- **paperclipai/paperclip** · 🌟🌟🌟🌟🌗 4.5 — 不画流程图，改给每个 agent 立岗、定目标、记成本。（[Markdown](paperclipai__paperclip.md) / [HTML](paperclipai__paperclip.html)）
- **janestreet/agent_skills** · 🌟🌟🌟🌟 4.0 — 一家交易公司公开的「怎么教」技能，只有五 KB。（[Markdown](janestreet__agent_skills.md) / [HTML](janestreet__agent_skills.html)）
- **EL4CTEO/blender-skills** · 🌟🌟🌟🌗 3.5 — 把 Blender 的整条 3D 流程切成 agent 能执行的段落。（[Markdown](EL4CTEO__blender-skills.md) / [HTML](EL4CTEO__blender-skills.html)）
- **miqdadbadjuber/anti-slop** · 🌟🌟🌟🌗 3.5 — 去 AI 味不是换配色，是给 agent 一份可判定的清单。（[Markdown](miqdadbadjuber__anti-slop.md) / [HTML](miqdadbadjuber__anti-slop.html)）

## 前端 / Web

- **Wangdev0/ebti** · 🌟🌟🌟🌟 4.0 — 三种市场事件，写成同一句话，而且能被复算。（[Markdown](Wangdev0__ebti.md) / [HTML](Wangdev0__ebti.html)）
- **heydamir/unslop** · 🌟🌟🌟🌗 3.5 — 先把「一眼 AI」的病征列出来，再逐屏改。（[Markdown](heydamir__unslop.md) / [HTML](heydamir__unslop.html)）
- **shaongitbd/doory** · 🌟🌟🌟🌗 3.5 — 免费的浏览器版 Canva，还能被 AI 助手直接调用。（[Markdown](shaongitbd__doory.md) / [HTML](shaongitbd__doory.html)）

## 后端 / 云原生

- **ZigZagBoi1/ScarlettPort** · 🌟🌟🌟🌟 4.0 — 不是模拟器：让主机游戏的着色器在你的显卡上重新编译。（[Markdown](ZigZagBoi1__ScarlettPort.md) / [HTML](ZigZagBoi1__ScarlettPort.html)）
- **evangelosvlachos96-dotcom/booking-microservices** · 🌟🌟🌟 3.0 — 一份把微服务的「难的那几处」都写出来的示例。（[Markdown](evangelosvlachos96-dotcom__booking-microservices.md) / [HTML](evangelosvlachos96-dotcom__booking-microservices.html)）
- **zeabur-oss/zeabur** · 🌟🌟🌟 3.0 — 把托管平台的体验搬回自己的服务器，代价是服务器归你管。（[Markdown](zeabur-oss__zeabur.md) / [HTML](zeabur-oss__zeabur.html)）

## 数据 / 数据库

- **KrishivAI/krishiv-engine** · 🌟🌟🌟🌗 3.5 — 不换脚本，只把 Spark 底下的 JVM 换成 Rust。（[Markdown](KrishivAI__krishiv-engine.md) / [HTML](KrishivAI__krishiv-engine.html)）
- **hugues31/duckpad** · 🌟🌟🌟🌗 3.5 — 每一步都留着结果，任意一个数字都能查回它的来历。（[Markdown](hugues31__duckpad.md) / [HTML](hugues31__duckpad.html)）
- **JetSquirrel/DuckLocal** · 🌟🌟🌟 3.0 — 打开一个文件夹就能查，仪表盘就是数据旁边的一个文本文件。（[Markdown](JetSquirrel__DuckLocal.md) / [HTML](JetSquirrel__DuckLocal.html)）

## 开发工具 / 效率

- **brunnojob/patchscope** · 🌟🌟🌗 2.5 — 大 diff 不必从头读，先让它告诉你哪里该细看。（[Markdown](brunnojob__patchscope.md) / [HTML](brunnojob__patchscope.html)）

## 移动 / 桌面 / 跨端

- **ccch1mneyyy/dsh-Go** · 🌟🌟🌟🌟🌗 4.5 — agent 不只装在电脑里，也可以装进口袋。（[Markdown](ccch1mneyyy__dsh-Go.md) / [HTML](ccch1mneyyy__dsh-Go.html)）
- **erkamyaman/unslop-anything** · 🌟🌟🌟🌟 4.0 — 同一套去 AI 味的方法，手机上先查「这是不是网页」。（[Markdown](erkamyaman__unslop-anything.md) / [HTML](erkamyaman__unslop-anything.html)）
- **Nwflower/Reims-Go** · 🌟🌟🌟🌟 4.0 — 把 QEMU 的繁琐收进一个窗口，图形还交给独显。（[Markdown](Nwflower__Reims-Go.md) / [HTML](Nwflower__Reims-Go.html)）
