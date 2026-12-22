---
date: 2026-12-22
repo: crabrowser/cra
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: Swift
stars: 1488
starGain: null
url: https://github.com/crabrowser/cra
tags: [appkit, arc, arc-alternative, arc-browser, arc-search, browser, cef, chromium]
generatedAt: 2026-12-22T02:05:41.737Z
---

# crabrowser/cra · 项目解读

> **一句话**：Arc 停服当天接棒的原生 macOS 浏览器：保留侧边栏范式，换掉底层实现。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Swift |
| 星标 | 1,488 |
| 今日新增 | — |
| 仓库 | https://github.com/crabrowser/cra |

## 1. 它解决什么问题

Arc 将于 2026 年 12 月 22 日停止服务，习惯了侧边栏、Spaces 与自动归档标签的用户面临迁移；其他 Chromium 分支要么缺少这些交互，要么不是原生应用，而 Safari 又无法兼容 Chrome 扩展。

## 2. 为什么是现在

Arc 今日正式关停，Cra 在 12 月 22 日凌晨仍在合并分屏卡片、Boost 预览与本地化绘制相关修复，README 直接以「Arc ends on 22 December 2026」开篇；时间点与需求高度重合，让它 58 天内增长到 1,488★ 并获得 96 条 issue 的真实讨论。

## 3. 关键能力

- Arc 式交互：Spaces、钉住标签记忆起点、Today 标签自动归档、收藏夹、命令栏、分屏、Little Windows 与 Arc 快捷键
- 一键迁移：导入 Arc 的 Spaces、标签、收藏与归档，以及密码和登录态；支持从 Yab、Ardia 等处导入
- 兼容 Chrome：以 Chromium 为内核并内建 Cra 层，Chrome 扩展可用
- 保护媒体播放：DRM 流媒体自动转入 Safari 引擎使用 Apple FairPlay，支持 iCloud 密码与通行密钥
- 原生与自动更新：Swift AppKit/SwiftUI 界面、Apple 官方签名公证、Sparkle 自动更新与 Homebrew Cask

## 4. 架构与实现

应用分为 Swift 编写的浏览器壳与内嵌的 Chromium 引擎：壳层实现侧边栏、Spaces、命令栏与人机交互，通过自研桥接层让 Chromium 扩展与 Cra 的 Boosts（注入样式）协同；播放受保护媒体时按站点规则回退到 WebKit 实例。仓库以 Sources、Packages、engine、iOS、boosts、Tests 与打包脚本组织，引擎按 Chromium 版本号单独打 tag 并发布校验资产。

## 5. 上手路径

1. 从 GitHub Releases 下载 DMG 或 brew install --cask cra，确认系统签名公证后安装
2. 首次启动按提示从 Arc 导入侧边栏、收藏与密码，核对关键工作区是否完整
3. 测试视频流媒体与支付等 DRM 站点能否自动切换引擎播放
4. 检查常用 Chrome 扩展与快捷键是否按预期工作，再决定是否设为默认浏览器
5. 关注发布说明中的 Chromium 安全更新节奏，及时升级

## 6. 风险与边界

- 项目仅 58 天，尚处 v1.0.x 早期，分屏与 Boost 等复杂功能仍在密集修复
- 目前仅支持 macOS 与 iPhone，无 Windows、Linux 或 Android 版本
- Web 内核必须持续跟进 Chromium 安全补丁，更新滞后会带来浏览安全风险
- 产品形态与 Arc 高度相似，名称与设计的商标关系需长期观察
- DRM 播放依赖苹果官方框架，仅限苹果生态设备使用

## 7. 谁该用 / 谁别碰

Arc 关停后希望在 Mac 上延续侧边栏工作流的用户、偏好原生 Swift 应用且看重 Chrome 扩展兼容的开发者；跨平台多设备同步为主或不想使用 Chromium 的用户应继续使用 Safari、Firefox 等。

## 8. 评分依据

热度增速 **91** · 社区规模 **60** · 更新活跃 **70** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它把 Arc 最有辨识度的交互与 Chromium 的能力做了一个务实的组合，并诚实地面对迁移需求。早期版本存在打磨空间、平台也局限在苹果生态，但对目标用户来说，这是目前完成度最高的平替之一。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-22 · 依据仓库 README 与 GitHub 元数据</sub>
