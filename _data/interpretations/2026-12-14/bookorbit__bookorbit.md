---
date: 2026-12-14
repo: bookorbit/bookorbit
category: frontend
categoryLabel: 前端 / Web
rating: 4.5
language: TypeScript
stars: 7891
starGain: 256
url: https://github.com/bookorbit/bookorbit
tags: [audiobook-player, digital-library, docker, ebook-reader, library-management, metadata-management, nestjs, oidc-single-sign-on]
generatedAt: 2026-12-14T01:51:26.650Z
---

# bookorbit/bookorbit · 项目解读

> **一句话**：自托管书库的难点不在存书，在于让四个阅读端读到同一页。

| 指标 | 值 |
| --- | --- |
| 分类 | 前端 / Web |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | TypeScript |
| 星标 | 7,891 |
| 今日新增 | +256 |
| 仓库 | https://github.com/bookorbit/bookorbit |

## 1. 它解决什么问题

同时用 Kobo、KOReader、手机与网页看书的人，最痛的从来不是没地方存书，而是进度、标注、书签各存一份：在通勤时手机读到第 12 章，回家打开 Kobo 还停在第 9 章；换设备就得手动找位置。

## 2. 为什么是现在

219 天 7,891 星、592 fork、741 个未结 issue，当日 +256，AGPL-3.0。它把同步做成了四向：Kobo、KOReader、Web 与原生移动端之间双向流动，并进一步做了「读听同步」（EPUB 与有声书合成一本，走路听、坐下读接着来）与剧透过滤的剧情回顾。

## 3. 关键能力

- 统一入库：EPUB/KEPUB/MOBI/AZW3/FB2、PDF/DjVu、漫画 CBZ/CBR/CB7、有声书 M4B/MP3
- 四向同步：Kobo、KOReader、Web 与原生 App 之间的进度与标注双向流动
- 读听同步：把一本 EPUB 与其有声书合成同一本书，位置互通
- 无剧透回顾：回到长篇小说时提示「之前发生了什么、这个角色是谁」
- KOReader 插件：在设备上直接浏览目录、搜索、下载并管理状态与评分
- Docker 部署与 OIDC 单点登录，适合家庭或小团队自建

## 4. 架构与实现

中心化书库服务（NestJS）持有书档、元数据与阅读状态，各端通过 API 同步；Kobo 与 KOReader 走各自的设备协议与插件，原生 App 与 Web 直接对接服务端。同步的关键设计是把「位置」抽象成跨格式、跨设备的统一锚点，而不是各端各存页码。

## 5. 上手路径

1. Docker 起一份，先只导一本 EPUB 验证 Web 阅读与标注是否正常
2. 接一个设备（Kobo 或 KOReader）做双向同步测试，确认进度能回来
3. 注意存储规划：漫画与有声书体积大，README 单列了存储需求
4. 多人使用前配好 OIDC，避免共享账号导致进度互相覆盖

## 6. 风险与边界

- AGPL-3.0：对外提供服务时的源码义务需提前确认
- 四端同步即四个失败点，任一端版本落后都可能产生进度冲突
- 741 个未结 issue 反映集成面广，冷门设备与格式组合建议先小范围试
- 有声书与漫画占空间大，家庭 NAS 需预留容量与备份策略

## 7. 谁该用 / 谁别碰

用 Kobo 或 KOReader 的重度读者、家里已有 NAS、希望把书与进度都留在自己机器上的人。

## 8. 评分依据

热度增速 **94** · 社区规模 **73** · 更新活跃 **76** · 工程成熟 **90**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：它解决的是一个被普遍容忍的痛点：多端阅读的进度割裂。功能面已经超出「书库」，接近个人阅读中枢；代价是组件多、集成面广，适合愿意维护的人。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-14 · 依据仓库 README 与 GitHub 元数据</sub>
