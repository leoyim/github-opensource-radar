---
date: 2026-12-07
repo: GopeedLab/gopeed
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: Go
stars: 29032
starGain: 128
url: https://github.com/GopeedLab/gopeed
tags: [android, bittorrent, cross-platform, download-manger, downloader, downloadmanager, ed2k, flutter]
generatedAt: 2026-12-07T01:51:53.285Z
---

# GopeedLab/gopeed · 项目解读

> **一句话**：一个下载器把 HTTP、BT、磁力、HLS、FTP 与 ed2k 全收了。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Go |
| 星标 | 29,032 |
| 今日新增 | +128 |
| 仓库 | https://github.com/GopeedLab/gopeed |

## 1. 它解决什么问题

下载协议太多：浏览器只管 HTTP，BT 客户端不管 HLS，抓流又要另一套工具。

## 2. 为什么是现在

2,787 天仍在维护，说明长尾协议的整合是持久需求，而不是一时热点。29,032 星、1,902 fork、381 个未结 issue。

## 3. 关键能力

- HTTP/HTTPS、FTP/FTPS/FTPES、HLS、BitTorrent、磁力、ed2k
- 完整 BT 能力：DHT、uTP、Web Seeds、选择性下载、tracker 管理
- 多连接与并发任务，HLS 分片按需合并
- 任务管理：暂停、续传、重试、分类、重启后恢复
- 全平台：Windows、macOS、Linux、Android、iOS、Web，另有 Docker 与 QNAP

## 4. 架构与实现

核心是 Go 写的下载引擎，按协议注册处理器，任务状态持久化以便恢复；界面用 Flutter 原生渲染，与引擎通过本地接口通信，因此同一套引擎能同时服务桌面、移动与 Web。命令行与浏览器扩展是这套接口的另两个前端。

## 5. 上手路径

1. 先用 HLS 链接验证分片合并是否正常
2. 再加一个磁力任务，观察 DHT 与做种设置
3. 需要远程下载时开接口，注意鉴权
4. 按带宽设定做种上限，避免影响日常网络

## 6. 风险与边界

- 下载内容的合法性由使用者负责
- BT 做种涉及带宽与合规，需自行设定上限
- 1,902 fork 与 381 个未结 issue，长尾协议问题较多
- GPL-3.0，二次分发需遵守传染条款

## 7. 谁该用 / 谁别碰

适合需要一个统一入口处理多种协议下载的人。只下 HTTP 文件的话浏览器自带功能就够。

## 8. 评分依据

热度增速 **80** · 社区规模 **84** · 更新活跃 **74** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它的价值在协议的广度与七年的维护：把冷门协议持续修好，比加一个新功能难得多。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-07 · 依据仓库 README 与 GitHub 元数据</sub>
