---
date: 2026-12-14
repo: spin311/epic-free-games-claim
category: frontend
categoryLabel: 前端 / Web
rating: 4
language: TypeScript
stars: 1546
starGain: 374
url: https://github.com/spin311/epic-free-games-claim
tags: [auto-claim, browser-extension, chrome-extension, epic-games, epic-games-store, firefox-addon, free-games, giveaways]
generatedAt: 2026-12-14T01:51:26.650Z
---

# spin311/epic-free-games-claim · 项目解读

> **一句话**：把「每周记得去领免费游戏」这件事，交给一个按计划执行的扩展。

| 指标 | 值 |
| --- | --- |
| 分类 | 前端 / Web |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | TypeScript |
| 星标 | 1,546 |
| 今日新增 | +374 |
| 仓库 | https://github.com/spin311/epic-free-games-claim |

## 1. 它解决什么问题

各家商店的免费游戏都有领取窗口，错过就没了：Epic 每周一轮，GOG 与 IndieGala 限时放送，Prime Gaming 按月给码。靠人记几乎必然漏，靠脚本又要为每家写一套登录与领取流程。

## 2. 为什么是现在

533 天 1,546 星、79 fork、25 个未结 issue，当日 +374，GPL-3.0。它覆盖了五家商店并处理了各自最麻烦的环节：IndieGala 转盘的中奖 key 自动在 Steam 激活、Prime 的码要分别到 Amazon Games/Epic/GOG/Microsoft Store 核销；同时提供「只列不领」模式，把「看见」与「领取」拆开。

## 3. 关键能力

- 五家商店覆盖：Epic、Steam、GOG、IndieGala、Prime Gaming
- 按计划检查：浏览器启动时、每 1/6/12 小时，或每天固定时刻
- IndieGala 转盘奖项自动在 Steam 激活，Prime 兑换码跨商店核销
- 只列不领模式：只汇总当期免费项目，由用户手动挑选领取
- Chrome 与 Firefox 双端，Android 上通过 Firefox for Android 运行
- 11 种语言界面，未自动核销的码保留在弹窗里可直接复制

## 4. 架构与实现

内容脚本在已登录的商店页面上执行领取动作，后台脚本负责定时调度与状态汇总；登录态复用浏览器自身会话，扩展不保存账号密码。这种结构决定了它的能力边界：只能在已登录、且页面结构未变的商店上工作。

## 5. 上手路径

1. 先开「只列不领」，跑一周看它抓到的清单是否与商店实际一致
2. 确认要自动领取哪些商店，逐个打开对应标签页完成登录
3. 把检查频率设为每天一次即可，过密只会增加被风控的概率
4. 保留「未核销的码」入口，Prime 这类需要人工到别处兑换的不要指望全自动

## 6. 风险与边界

- 自动领取等于把账号会话交给扩展按计划操作，条款风险与误领由用户承担
- 商店页面改版或新增验证会直接导致静默失败，需定期核对结果
- iOS 无版本，Android 仅限 Firefox，移动端覆盖有限
- 频繁轮询与自动化操作可能触发商店风控，建议低频执行

## 7. 谁该用 / 谁别碰

长期在多个商店攒免费游戏、不想每周手动巡检的人，尤其是 PC 与 Android 双端用户。

## 8. 评分依据

热度增速 **97** · 社区规模 **58** · 更新活跃 **64** · 工程成熟 **80**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：功能做得比多数同类脚本完整，真正值得称道的是把「只列不领」做成一等模式——把决定权留给人。自动领取属于便利换风险，账号价值高的不建议全开。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-14 · 依据仓库 README 与 GitHub 元数据</sub>
