---
date: 2026-12-12
repo: HolyArrs/HolyArrs
category: backend
categoryLabel: 后端 / 云原生
rating: 4
language: Go
stars: 3608
starGain: 24
url: https://github.com/HolyArrs/HolyArrs
tags: [docker, homelab, jellyfin, media-server, plex, self-hosted]
generatedAt: 2026-12-12T03:44:41.472Z
---

# HolyArrs/HolyArrs · 项目解读

> **一句话**：把 *arr 一堆容器收成一个应用。

| 指标 | 值 |
| --- | --- |
| 分类 | 后端 / 云原生 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Go |
| 星标 | 3,608 |
| 今日新增 | +24 |
| 仓库 | https://github.com/HolyArrs/HolyArrs |

## 1. 它解决什么问题

自建媒体库通常要 sonarr、radarr、prowlarr、overseerr 四五个容器互相对接，索引器、下载器、媒体服务器三段各有各的配置坑，出问题时不知道是哪一层。

## 2. 为什么是现在

32 天 3,608 星、240 fork、258 个未结 issue，当日 +24，AGPL-3.0。它选择不重造下载器与媒体服务器，而是对接已有的 qBittorrent/Transmission/Deluge/rTorrent/aria2/SABnzbd/NZBGet 与 Plex/Jellyfin/Emby。

## 3. 关键能力

- 搜片名即入库存，请求到入库一条链路
- 对接现有下载器：qBittorrent、Transmission、Deluge、rTorrent、aria2、SABnzbd、NZBGet
- 对接现有媒体服务器：Plex、Jellyfin、Emby
- 可从旧 *arr 配置迁移
- docker compose 两分钟起，单端口 6262
- PUID/PGID、TZ 与目录映射等参数显式列出

## 4. 架构与实现

单容器承担索引、订阅、抓取编排与库管理，通过各下载器与媒体服务器的 API 做适配；配置与状态集中在 /config，因此备份与迁移只需带一个目录。

## 5. 上手路径

1. 用 compose 起容器，先把 /config 映射到本地磁盘
2. 只接一个下载器与一个媒体服务器，跑通一部片再扩展
3. 从旧 *arr 迁移配置时逐项核对路径映射
4. 确认 TZ 与 PUID/PGID 与宿主一致，避免权限问题

## 6. 风险与边界

- 258 个未结 issue 说明 32 天的项目仍在快速补边界
- 媒体来源的版权责任在部署者，不在工具
- 单容器故障面集中，/config 必须定期备份
- 对接的下载器/媒体服务器版本差异可能导致适配失败

## 7. 谁该用 / 谁别碰

已有下载器与 Plex/Jellyfin、想减少容器数量的自建玩家。

## 8. 评分依据

热度增速 **87** · 社区规模 **66** · 更新活跃 **72** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它没有重写下载器，而是把编排收进一个进程——这比再造一套 *arr 更现实。适合已有积木的人，不适合从零开始的人；258 个未结 issue 也提醒它仍在早期。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-12 · 依据仓库 README 与 GitHub 元数据</sub>
