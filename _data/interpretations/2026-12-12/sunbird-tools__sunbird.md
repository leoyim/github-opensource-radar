---
date: 2026-12-12
repo: sunbird-tools/sunbird
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: Rust
stars: 1326
starGain: null
url: https://github.com/sunbird-tools/sunbird
tags: [android, client-mod, discord, discord-client-mod, discord-mod, discord-plugins, ios, linux]
generatedAt: 2026-12-12T03:44:41.472Z
---

# sunbird-tools/sunbird · 项目解读

> **一句话**：给 Discord 原生客户端装一层插件系统。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Rust |
| 星标 | 1,326 |
| 今日新增 | — |
| 仓库 | https://github.com/sunbird-tools/sunbird |

## 1. 它解决什么问题

官方客户端不开放插件，想加体验改进功能只能改包体，一更新就失效；移动端还要 root 或 Xposed，门槛更高。

## 2. 为什么是现在

20 天 1,326 星、213 fork、125 个未结 issue，EUPL-1.2。Discord 新的 Rust 原生客户端 Phoenix 处于早期访问阶段，它把 Vencord/BetterDiscord 那套插件模式搬了过来，并声称桌面端不改动 Discord 文件。

## 3. 关键能力

- 内置插件以 Rust 编译为 WebAssembly，性能与隔离兼得
- 支持安装 JavaScript 插件，两种形态共用同一套 API
- 覆盖 Android、iOS、Windows、Linux、macOS
- 桌面端不改动 Discord 文件，官方更新不会覆盖 mod
- 插件在客户端设置内管理，无需外部工具
- 提供仅访问门快捷方式，便于排查基础客户端问题

## 4. 架构与实现

启动器注入并按需加载插件运行时；插件 API 以 .d.ts 声明类型，WASM 与 JS 两条路径共用同一沙箱边界，因此能力与限制一致。

## 5. 上手路径

1. 从站点按平台选安装方式，Android 可直接在浏览器内构建并签名 APK
2. iOS 需对 IPA 打补丁后侧载，注意保留原包备份
3. 桌面端只跑一次启动器，之后随客户端启动
4. 先用「仅访问门」快捷方式确认基础客户端可用，再装插件

## 6. 风险与边界

- 客户端 mod 不受官方支持，账号风险自担
- Phoenix 仍在早期访问，接口会变，插件可能集体失效
- 125 个未结 issue 说明兼容性问题密集
- 安装器需处理访问门这类前置条件，路径会随官方调整

## 7. 谁该用 / 谁别碰

需要插件化体验改进的 Discord 重度用户与插件作者。

## 8. 评分依据

热度增速 **94** · 社区规模 **59** · 更新活跃 **76** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：用「不改文件」的方式绕开了 mod 与官方更新互相打架的老问题，技术路线干净。但处在早期访问阶段，稳定性要打折——适合愿意跟着修的玩家，不适合当生产依赖。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-12 · 依据仓库 README 与 GitHub 元数据</sub>
