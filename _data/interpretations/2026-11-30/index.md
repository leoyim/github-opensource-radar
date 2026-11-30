# 2026-11-30 · 逐项解读目录

本期共 20 个项目，独立解读 20 篇（未撰写 0 篇为 README 兜底）。

## 本期横向观察

- **20 项、7 个方向：一条线给代理补感官，一条线把服务搬回家**：本期 20 项分布在 ai 3 / agent 4 / frontend 2 / backend 4 / data 1 / tools 2 / mobile 4。第一条主线是给代理补上它缺的那部分：clipy 让它看见屏幕，terminal-phone 让它摸到手机，Captae 让它读懂视频，100x 则给它加一道「先证明再交付」的闸门。第二条主线是把成熟服务搬回自己机器：edgeever 替笔记、tubehaus 替视频站、Keypost 替数字商品交付、orchard 替部署平台、opsdeck 把运维面板收进一个窗口。前者在扩展能力边界，后者在收回控制权，方向相反却指向同一件事——把关键环节握在自己手里。
- **代理的瓶颈从「会不会调工具」变成「看不看得见、验不验得了」**：四个项目从不同角度指向同一处缺口。clipy 把录屏转成代理可读的结构，解决「它没看过这个界面」；terminal-phone 用带版本的元素引用让点击可校验，解决「它照着过期坐标乱点」；Captae 把视频拆成字幕与文字稿，解决「它读不了素材」；100x 则反方向收紧，要求每个小块先回答六个问题、由第二个模型复核，把「看起来能跑」挡在交付之外。前三者在扩输入，后者在卡输出。共同点是：都不再假设模型自己知道「完成了没有」。
- **技能包开始固化「手艺」，而不是「能力」**：papercraft 把纸艺的构件、暗边、阴影、铰链参数写成可执行规范；line-art-animation 把线稿人物拆成部件级关键帧，让风格在扩展后仍一致；gpt-with-taste 则校准语气，把免责尾句与过度解释从输出里拿掉。三者都不提升模型能力，只约束产出形态。这类项目的价值不在「模型更强了」，而在「同一件事每次都能做成同一个样子」——对要交付给客户的设计与内容工作，稳定比惊艳更重要。
- **日增：9 项有可比基线合计约 +897，前两名占 84%**：本期 9 项有可比日增，合计约 +897：100x-engineer-skill +456、papercraft +300，两者合计占 84.3%；其后 edgeever +68、wshobson/agents +49、orchard +10、workbuddy-switch +6、seatunnel +3、deepseek-harness-docker +3、opsdeck +2。另有 11 项无历史快照，只有热度分位、没有可比日增，不能相加。结构上是「双头」而不是往年常见的单项断层：一个在收紧验证，一个在固化风格，恰好对应本期两条主线。
- **自托管替代：五项各自换掉一个商业服务，三项用 AGPL**：edgeever 换 Evernote 与 Obsidian 的订阅、tubehaus 换视频站的账号体系、Keypost 换数字商品交付平台、orchard 换托管 PaaS、opsdeck 换一整排运维客户端。五项里有三项选择 AGPL-3.0（edgeever、tubehaus、orchard），另两项是 MIT。这不是巧合：越是「替掉别人服务」的项目，越倾向用强 copyleft 防止被直接做成闭源托管产品卖给同一批用户。选型时要把这条许可义务算进成本。
- **成熟度与语言：中位 24 天，TypeScript 与 JavaScript 各五席**：年龄从 Captae 的 3 天、clipy 与 100x 的 7 天，到 seatunnel 的 3,404 天（九年四个月）、wshobson/agents 的 493 天，中位数 24 天。语言上 TypeScript 5 项、JavaScript 5 项、Rust 4 项、Python 2 项，Java、Go、Swift、CSS 各 1 项；许可为 MIT 12 项、AGPL-3.0 5 项、Apache-2.0 3 项。Rust 四项全部落在桌面与本地处理场景（录屏、下载、文件管理、账号切换），与「把重活放到本机」这条线一致；两个 Apache 项目都是基础设施，说明基金会项目仍在靠长期适配面而非新鲜度入选。

## AI / 大模型

- **sous-labs/songe** · 🌟🌟🌟🌟 4.0 — 让你自己的对话，训练你自己的模型。（[Markdown](sous-labs__songe.md) / [HTML](sous-labs__songe.html)）
- **NB-Corp/gpt-with-taste** · 🌟🌟🌟🌗 3.5 — 不改模型，只改它说话和做事的分寸。（[Markdown](NB-Corp__gpt-with-taste.md) / [HTML](NB-Corp__gpt-with-taste.html)）
- **apache/seatunnel** · 🌟🌟🌟🌗 3.5 — 把「搬数据」这件事做到批流一体。（[Markdown](apache__seatunnel.md) / [HTML](apache__seatunnel.html)）

## SKILL / MCP / Agent

- **DeadInternetStudios/100x-engineer-skill** · 🌟🌟🌟🌟 4.0 — 让代理先证明它对，再让它说完成了。（[Markdown](DeadInternetStudios__100x-engineer-skill.md) / [HTML](DeadInternetStudios__100x-engineer-skill.html)）
- **xikhar/papercraft** · 🌟🌟🌟🌗 3.5 — 把一种视觉风格，做成可以重复执行的手艺。（[Markdown](xikhar__papercraft.md) / [HTML](xikhar__papercraft.html)）
- **tianma-if/edgeever** · 🌟🌟🌟🌗 3.5 — 三栏式笔记的开放实现。（[Markdown](tianma-if__edgeever.md) / [HTML](tianma-if__edgeever.html)）
- **wshobson/agents** · 🌟🌟🌟🌗 3.5 — 一次编写，七种工具通用。（[Markdown](wshobson__agents.md) / [HTML](wshobson__agents.html)）

## 前端 / Web

- **JDhruv14/line-art-animation** · 🌟🌟🌟🌟 4.0 — 用 SVG 画会走路的线稿。（[Markdown](JDhruv14__line-art-animation.md) / [HTML](JDhruv14__line-art-animation.html)）
- **aidenleads/css-animation-snippets** · 🌟🌟🌟 3.0 — 一份 CSS，替掉一堆动画库。（[Markdown](aidenleads__css-animation-snippets.md) / [HTML](aidenleads__css-animation-snippets.html)）

## 后端 / 云原生

- **hackclub/orchard** · 🌟🌟🌟🌗 3.5 — 一台服务器，变成你自己的部署平台。（[Markdown](hackclub__orchard.md) / [HTML](hackclub__orchard.html)）
- **changexbc/workbuddy-switch** · 🌟🌟🌟 3.0 — 多账号，一个窗口管完。（[Markdown](changexbc__workbuddy-switch.md) / [HTML](changexbc__workbuddy-switch.html)）
- **runzhliu/deepseek-harness-docker** · 🌟🌟🌟 3.0 — 把本地优先的 agent 运行时搬进容器。（[Markdown](runzhliu__deepseek-harness-docker.md) / [HTML](runzhliu__deepseek-harness-docker.html)）
- **LeoAlecksey/opsdeck** · 🌟🌟🌟 3.0 — 运维的十块面板，收进一个窗口。（[Markdown](LeoAlecksey__opsdeck.md) / [HTML](LeoAlecksey__opsdeck.html)）

## 数据 / 数据库

- **GanymedeNil/Keypost** · 🌟🌟🌟 3.0 — 数字商品交付层，从 SaaS 搬回自己机器。（[Markdown](GanymedeNil__Keypost.md) / [HTML](GanymedeNil__Keypost.html)）

## 开发工具 / 效率

- **govijr/fix-storage** · 🌟🌟🌟🌗 3.5 — 告诉你磁盘被什么吃掉，以及哪些可以删。（[Markdown](govijr__fix-storage.md) / [HTML](govijr__fix-storage.html)）
- **govijr/terminal-phone** · 🌟🌟🌟 3.0 — 把 iPhone 放进终端，也让 agent 摸得到。（[Markdown](govijr__terminal-phone.md) / [HTML](govijr__terminal-phone.html)）

## 移动 / 桌面 / 跨端

- **clipy-recorder/clipy** · 🌟🌟🌟🌟🌗 4.5 — 录屏给两个人看：同事和 agent。（[Markdown](clipy-recorder__clipy.md) / [HTML](clipy-recorder__clipy.html)）
- **sol1560/Captae** · 🌟🌟🌟🌟 4.0 — 把网上的视频，变成自己能搜的素材库。（[Markdown](sol1560__Captae.md) / [HTML](sol1560__Captae.html)）
- **Koimsurai/Arke** · 🌟🌟🌟🌟 4.0 — 用 Rust 重写资源管理器，先解决卡。（[Markdown](Koimsurai__Arke.md) / [HTML](Koimsurai__Arke.html)）
- **biolend83/tubehaus** · 🌟🌟🌟🌟 4.0 — 把 YouTube 搬回自己家。（[Markdown](biolend83__tubehaus.md) / [HTML](biolend83__tubehaus.html)）
