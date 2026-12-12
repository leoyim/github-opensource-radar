---
date: 2026-12-12
repo: SeleniumHQ/selenium
category: frontend
categoryLabel: 前端 / Web
rating: 4
language: Java
stars: 34656
starGain: 9
url: https://github.com/SeleniumHQ/selenium
tags: [dotnet, java, javascript, python, ruby, rust, selenium, webdriver]
generatedAt: 2026-12-12T03:44:41.472Z
---

# SeleniumHQ/selenium · 项目解读

> **一句话**：浏览器自动化的规范层，二十年后仍在维护。

| 指标 | 值 |
| --- | --- |
| 分类 | 前端 / Web |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Java |
| 星标 | 34,656 |
| 今日新增 | +9 |
| 仓库 | https://github.com/SeleniumHQ/selenium |

## 1. 它解决什么问题

跨浏览器自动化若没有统一契约，每种浏览器一套私有协议，测试代码与爬取脚本无法复用，换浏览器等于重写一遍。

## 2. 为什么是现在

5,079 天 34,656 星、8,748 fork、215 个未结 issue，当日 +9，Apache-2.0。作为 W3C WebDriver 规范的事实参考实现，多语言绑定同步发版，仍是浏览器回归测试的默认基线。

## 3. 关键能力

- W3C WebDriver 协议实现，屏蔽浏览器差异
- Java、Python、Ruby、Rust、JavaScript、.NET 多语言绑定
- Grid：分布式执行与会话调度
- Bazel 构建与自带测试套件，可复现的开发环境
- 配套文档覆盖贡献、构建、测试与发版流程

## 4. 架构与实现

语言绑定 → WebDriver 协议 → 浏览器驱动 → 浏览器；Grid 在中间承担会话调度与节点管理，因此同一份测试可在不同浏览器与平台上跑。

## 5. 上手路径

1. 按平台装好 JDK 17+ 与 Bazelisk，再跑通一个最小用例
2. Java 与 Python 绑定各写一个用例，确认团队选型
3. CI 里用 Grid 而不是本地起浏览器，避免版本漂移
4. 严格对齐驱动版本与浏览器版本

## 6. 风险与边界

- 与现代工具相比样板代码多，开发体验不是它的强项
- 215 个未结 issue 反映跨浏览器差异的长期维护成本
- 反爬场景下指纹特征明显，不适合高风险抓取
- Grid 的运维复杂度在小团队里可能超过收益

## 7. 谁该用 / 谁别碰

需要长期稳定的跨浏览器回归测试的团队。

## 8. 评分依据

热度增速 **68** · 社区规模 **88** · 更新活跃 **72** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它的价值是「规范」而不是「好用」：当你要的不是更快，而是两年后换浏览器版本还能跑，选它是理性选择。反过来，若只是抓几个页面，它太重了。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-12 · 依据仓库 README 与 GitHub 元数据</sub>
