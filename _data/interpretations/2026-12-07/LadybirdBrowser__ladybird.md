---
date: 2026-12-07
repo: LadybirdBrowser/ladybird
category: frontend
categoryLabel: 前端 / Web
rating: 4
language: Rust
stars: 70784
starGain: 159
url: https://github.com/LadybirdBrowser/ladybird
tags: [browser, browser-engine]
generatedAt: 2026-12-07T01:51:53.285Z
---

# LadybirdBrowser/ladybird · 项目解读

> **一句话**：不借 Chromium 也不借 Gecko，从零把现代 Web 跑起来。

| 指标 | 值 |
| --- | --- |
| 分类 | 前端 / Web |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Rust |
| 星标 | 70,784 |
| 今日新增 | +159 |
| 仓库 | https://github.com/LadybirdBrowser/ladybird |

## 1. 它解决什么问题

浏览器引擎长期由两家实现主导，标准怎么解释、新特性何时支持，实际上由它们决定。

## 2. 为什么是现在

921 天 70,784 星、3,421 fork，说明「独立引擎」不只是理想主义议题，而是有持续投入的工程现实。

## 3. 关键能力

- 自研 LibWeb 渲染引擎与 LibJS JavaScript 引擎
- LibWasm、LibCrypto/LibTLS、LibHTTP 等基础库自成一套
- LibGfx 负责 2D 图形、图像解码与渲染
- LibUnicode 处理 Unicode 与区域设置，LibMedia 负责音视频
- 多进程架构：UI、渲染与网络/解码/合成/媒体辅助进程分离

## 4. 架构与实现

从平台层往上全部自写：图形、网络、脚本、布局、绘制各成库，进程间用 IPC 通信，渲染进程按站点隔离。成本极高，但换来的是每一行行为都可审计、可替换。

## 5. 上手路径

1. 按 README 准备工具链，首次编译耗时较长
2. 先跑内置测试页，确认渲染与脚本正常
3. 关注 issue 里的兼容性标签，挑自己关心的站点验证
4. 想贡献代码时先读提交规范，避免大改被退回

## 6. 风险与边界

- 成熟度与主流浏览器差距明显，日常使用不现实
- 构建与调试门槛高，贡献需要较深系统编程经验
- 809 个未结 issue，兼容性缺口以年计
- 自研引擎意味着安全审计责任全在项目自身

## 7. 谁该用 / 谁别碰

适合浏览器内核、Web 标准与系统编程方向的学习者与研究者。想找一个日常浏览器的人不适合。

## 8. 评分依据

热度增速 **85** · 社区规模 **90** · 更新活跃 **77** · 工程成熟 **83**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它的价值不在能否替代 Chrome，而在证明第三条路仍然可行。多一个独立实现，标准就少一分被单方面解释的空间。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-07 · 依据仓库 README 与 GitHub 元数据</sub>
