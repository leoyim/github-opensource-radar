---
date: 2026-11-30
repo: biolend83/tubehaus
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: JavaScript
stars: 1020
starGain: null
url: https://github.com/biolend83/tubehaus
tags: [alternative-frontend, android, android-tv, compose-multiplatform, degoogle, docker, innertube, invidious]
generatedAt: 2026-11-30T02:09:27.920Z
---

# biolend83/tubehaus · 项目解读

> **一句话**：把 YouTube 搬回自己家。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | JavaScript |
| 星标 | 1,020 |
| 今日新增 | — |
| 仓库 | https://github.com/biolend83/tubehaus |

## 1. 它解决什么问题

想在不登录 Google 账号的前提下看 YouTube，选项不多：第三方前端时常被限速或封禁，官方客户端则要求登录并带着推荐算法。想在电视、手机、电脑、平板上共用一个库，更难。

## 2. 为什么是现在

自托管与去谷歌化已形成稳定的小众需求；跨平台 UI 方案让一套代码覆盖移动、桌面与电视端成为可能。43 天 1,020 星、28 个未结 issue。

## 3. 关键能力

- 自托管网页版：一条 docker compose 起服务
- 原生端：Android、Android TV、Windows、macOS、Linux、iPad 与 iPhone
- 保留原站布局：首页、搜索、频道、播放列表、订阅、历史、热门
- 基于 Shaka 的播放器：章节、故事板预览、重播热度、倍速、定时关闭
- 订阅、历史、续播、稍后再看、点赞、播放列表全设备同步
- 支持从 Google Takeout 导入
- 评论、字幕、精确上传时间

## 4. 架构与实现

一套共享服务层对接上游数据接口，客户端只做呈现；库落在自己的服务端，因此换设备不丢记录。播放器把 DASH 与 HLS 交给 Shaka，绕开官方播放器的账号绑定；上游改接口时只需改服务层。

## 5. 上手路径

1. 先用 Compose 起服务，确认播放与订阅正常
2. 从 Takeout 导入一份订阅，核对是否完整
3. 电视端单独试，遥控器交互与网页差别很大
4. 关注上游接口变动，必要时锁定版本再升级

## 6. 风险与边界

- 依赖非官方接口，上游一改就可能整体失效
- 内容仍来自 YouTube，条款与版权边界不在项目控制内
- AGPL-3.0，二次分发有许可义务
- 自托管实例对外暴露时，需要自己做鉴权

## 7. 谁该用 / 谁别碰

想保留观看体验、但不愿登录 Google 账号的用户；希望全家设备共用一个库、并能自己托管的技术型家庭。

## 8. 评分依据

热度增速 **92** · 社区规模 **55** · 更新活跃 **63** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它把客户端做成了服务：设备只是壳，库在自己机器上。风险也在这里——壳可以换，接口不由你控。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-11-30 · 依据仓库 README 与 GitHub 元数据</sub>
