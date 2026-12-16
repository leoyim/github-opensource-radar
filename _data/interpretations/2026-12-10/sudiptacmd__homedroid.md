---
date: 2026-12-10
repo: sudiptacmd/homedroid
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: Kotlin
stars: 2256
starGain: 333
url: https://github.com/sudiptacmd/homedroid
tags: [android, android-server, cloudflare-tunnel, home-server, homelab, immich, jellyfin, llama-cpp]
generatedAt: 2026-12-10T03:08:06.612Z
---

# sudiptacmd/homedroid · 项目解读

> **一句话**：抽屉里那台旧手机，其实是一台带电池、带摄像头、待机很省的服务器。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Kotlin |
| 星标 | 2,256 |
| 今日新增 | +333 |
| 仓库 | https://github.com/sudiptacmd/homedroid |

## 1. 它解决什么问题

家用 NAS 与媒体服务器要么买硬件、要么让 PC 全天开机；旧手机性能足够却只能闲置，因为常规方案要求 root 或装 Termux，门槛劝退了大多数人。

## 2. 为什么是现在

Android 前台服务与内建运行时的能力已足够托管常驻进程，ARM 芯片的转码能力也能应付家用媒体。项目 71 天 2,256 星、186 fork，说明「零 root」这一条改变了可行性。

## 3. 关键能力

- Jellyfin 媒体服务，支持硬件转码
- USB 与 microSD 组成 NAS，提供文件共享与照片备份
- Immich、qBittorrent、Home Assistant、n8n、Minecraft（Paper）等模块
- 一个 APK 起服务，网页仪表盘管理，无需 root 与 Termux
- 桌面伴随端提供待机时钟、宏按键与无线摄像头

## 4. 架构与实现

应用本体是一个模块管理器：每个服务以独立模块安装在自己的目录，随应用生命周期起停；对外通过统一的 HTTP 仪表盘与端口映射暴露。Java 运行时由应用内提供，因此 Minecraft 这类依赖 JVM 的模块也能在未 root 的设备上跑。

## 5. 上手路径

1. 找一台 Android 8+ 的旧机，插电并保持充电上限保护开启
2. 装 APK、启动服务，先在局域网内打开仪表盘
3. 只开一个模块（如文件共享）跑一天，观察耗电与温度
4. 再加 Jellyfin，确认硬解是否生效，最后才考虑对外暴露

## 6. 风险与边界

- 手机长期插电运行对电池不友好，需依赖充电上限或智能插座
- ARM 设备的转码能力有限，高码率视频仍会卡顿
- 对外暴露端口涉及家庭网络安全，建议只在内网或走隧道
- 模块之间共享同一套运行时，某个模块崩溃可能影响整体稳定

## 7. 谁该用 / 谁别碰

适合有闲置 Android 手机、想低成本搭家用媒体与文件服务的个人；也适合小团队用一台设备跑内网工具与仪表盘。

## 8. 评分依据

热度增速 **95** · 社区规模 **62** · 更新活跃 **67** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：「不需要 root」是它真正的产品决策：把可行性从折腾者扩展到普通用户。剩下的问题不是能不能跑，而是你愿不愿意让一台手机常年插着电。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-10 · 依据仓库 README 与 GitHub 元数据</sub>
