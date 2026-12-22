---
date: 2026-12-22
repo: yuliskov/SmartTube
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: Java
stars: 37437
starGain: 37
url: https://github.com/yuliskov/SmartTube
tags: [android, android-tv, android-tv-box, java, kotlin, retrofit2, rxjava-android]
generatedAt: 2026-12-22T02:05:41.737Z
---

# yuliskov/SmartTube · 项目解读

> **一句话**：为 Android TV 定制的第三方视频客户端，功能强大，但刚经历一次需要立即处置的安全事件。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Java |
| 星标 | 37,437 |
| 今日新增 | +37 |
| 仓库 | https://github.com/yuliskov/SmartTube |

## 1. 它解决什么问题

官方电视端应用功能受限、广告无法跳过，老旧 Android TV 设备又容易被新版应用抛弃；用户需要可自定义、支持高分辨率与无 Google 服务环境的替代客户端。

## 2. 为什么是现在

项目在 12 月 20 日至 21 日发布 32.99 与 32.99s 两个版本并引入 SABR 流式协议修复；同时 README 顶部安全公告说明开发环境曾被恶意软件感染、公钥可能泄露，使这次版本更新对现有用户具有紧迫的处置意义。

## 3. 关键能力

- 电视端优化界面：遥控器友好、无 Google 服务依赖，支持 Android 4.3 以上的老设备
- 播放增强：最高 8K、60fps、HDR 自适应，可调播放速度与自定义按钮
- SponsorBlock 集成与直播聊天，内置编解码与格式选择
- 多语言与活跃社区，支持通过 Downloader 输入短链安装 beta 或稳定版
- 开源可审计：Java/Kotlin 工程，完整构建脚本与发布校验资产

## 4. 架构与实现

应用为原生 Android 工程，按 smarttubetv、common、chatkit、exoplayer 系列与 MediaServiceCore 等模块拆分；播放层封装 ExoPlayer 与自研媒体服务核，界面基于 Leanback 与自定义视图，构建通过 Gradle 并发布 APK 资产。项目同时维护 F-Droid 渠道，更新密钥与安装流程在 README 中明确说明。

## 5. 上手路径

1. 只从项目官方 GitHub Releases 或官方短链获取新版，不要安装应用商店或第三方站点的 APK
2. 按安全公告更换为新版与新公钥，卸载旧版本后重新配对
3. 在 Google 账号安全页撤销旧的 YouTube TV 或 Google Drive 连接授权，再用一次性连接码重新登录
4. 保持设备内置安全功能开启，并关注 F-Droid 版本的校验状态
5. 确认电视或盒子为 Android 系统；2025 年 10 月后的 Fire TV VegaOS 设备不兼容

## 6. 风险与边界

- 近期发生开发环境被入侵与公钥可能泄露的安全事件，虽已重装并扫描，仍应按公告完成凭据轮换
- 作为第三方视频客户端，可能违反平台服务条款并随上游接口变化而失效
- 非官方渠道传播的同名 APK 存在被植入恶意代码的高风险
- 不支持手机平板与非 Android 电视平台，新式 VegaOS 设备完全不可用
- 评论、语音搜索与投屏等功能稳定性弱于官方应用

## 7. 谁该用 / 谁别碰

拥有 Android TV 或电视盒子、希望去广告并增强播放控制的用户；使用新款 Fire TV、手机平板或无法接受第三方客户端条款风险的用户不建议安装。

## 8. 评分依据

热度增速 **74** · 社区规模 **86** · 更新活跃 **75** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：功能与社区积累让它在 Android TV 生态中难以替代，但当前最重要的不是新特性而是安全处置。已安装用户应立刻按公告升级、换钥并撤销旧授权，新用户则应确认来源可信后再使用。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-22 · 依据仓库 README 与 GitHub 元数据</sub>
