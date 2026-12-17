---
date: 2026-12-17
repo: ardia-browser/ardia
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: Rust
stars: 4469
starGain: 166
url: https://github.com/ardia-browser/ardia
tags: [arc-alternative, browser, browser-automation, chromium, claude-code, codex, linux, macos]
generatedAt: 2026-12-17T01:52:11.088Z
---

# ardia-browser/ardia · 项目解读

> **一句话**：Arc 的侧边栏加 Dia 的质感：开源 Chromium 浏览器，不内置 AI 但可接自有 agent。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Rust |
| 星标 | 4,469 |
| 今日新增 | +166 |
| 仓库 | https://github.com/ardia-browser/ardia |

## 1. 它解决什么问题

喜欢 Arc 的侧边栏交互的用户，要么受限于平台与停更风险，要么面对内置 AI 与商业化闭源；想要开源可控又能接入自己 agent 的浏览器选择不多。

## 2. 为什么是现在

180 天 4,469 星、587 fork、2,337 个未结 issue，今日 +166，GPL-3.0。项目基于真实 Chromium 实现 Arc 风格侧边栏与 Dia 质感视觉，内置完整 uBlock Origin，通过 ardia CLI 让 Claude Code、Codex 等 agent 接入；覆盖 macOS、Windows、Linux、iPhone、Android 与 nightly 通道。

## 3. 关键能力

- 基于 Chromium 的 Arc 风格侧边栏与界面
- 内置完整 uBlock Origin 广告拦截
- 不内置 AI，通过 ardia CLI 接入自有 agent
- 支持 macOS、Windows、Linux、iOS、Android
- 提供稳定版与 nightly 通道
- Rust 开发，仓库含 CLA 与安全政策

## 4. 架构与实现

Ardia 以 Chromium 为内核，在其上重建 Arc 风格的侧边栏、标签组织与窗口管理；广告拦截直接集成 uBlock Origin 扩展。AI 能力被有意剥离出内核，由独立的 ardia CLI 作为桥接层，让外部编码 agent 通过命令行操作浏览器；仓库按 apps、Cargo 工作区与平台构建脚本组织。

## 5. 上手路径

1. 从官网或 Homebrew 安装稳定版，先用日常网站做一轮兼容性测试
2. 把现有 Arc 或 Chrome 的书签、密码与扩展迁移过来并核对完整性
3. 有 agent 需求时再安装 ardia CLI，限制其操作的站点与数据范围
4. 移动端目前可先以 TestFlight / APK 体验，不建议作为主力
5. 关注 issue 区的高频问题，必要时切回原浏览器

## 6. 风险与边界

- 2,337 个未结 issue 与 nightly 节奏说明成熟度仍在爬坡
- 浏览器承载账号密码与支付等敏感数据，需评估项目安全响应能力
- 移动端与跨平台同步功能可能尚未完善
- GPL-3.0 许可，二次分发需遵守开源义务

## 7. 谁该用 / 谁别碰

喜欢 Arc 交互、重视开源与去厂商 AI 绑定的桌面用户与开发者，也适合需要 agent 操作浏览器的自动化场景做试验。

## 8. 评分依据

热度增速 **90** · 社区规模 **70** · 更新活跃 **80** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：产品定位鲜明：保留 Arc 的交互优点、把 AI 选择权交还给用户。但作为浏览器，安全与稳定性是长期功课，建议先并行使用再逐步迁移。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-17 · 依据仓库 README 与 GitHub 元数据</sub>
