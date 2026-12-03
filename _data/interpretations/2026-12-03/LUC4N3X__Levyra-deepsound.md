---
date: 2026-12-03
repo: LUC4N3X/Levyra-deepsound
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: Kotlin
stars: 2637
starGain: 190
url: https://github.com/LUC4N3X/Levyra-deepsound
tags: [ad-free-music, android, android-music-player, apple-music, audio-player, foss, jetpack-compose, jiosaavn]
generatedAt: 2026-12-03T01:58:40.836Z
---

# LUC4N3X/Levyra-deepsound · 项目解读

> **一句话**：本地曲库与流媒体放进同一个库，不用登录也能听。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Kotlin |
| 星标 | 2,637 |
| 今日新增 | +190 |
| 仓库 | https://github.com/LUC4N3X/Levyra-deepsound |

## 1. 它解决什么问题

本地播放器与流媒体客户端长期割裂：歌单、历史、歌词、音效设置各在一处，想在两者之间切换要换应用、换账号、重新找歌。

## 2. 为什么是现在

157 天 2,637 星、87 fork，Android 与 Windows/Linux 双端；更新频率高，功能已覆盖均衡器、无缝播放与投屏，属于完成度较高的个人项目。

## 3. 关键能力

- 本地文件与流媒体曲目共存于同一库、同一歌单与队列
- 离线下载与同步歌词
- 十段图示均衡器与参数均衡，支持 AutoEQ 耳机配置导入导出
- 无缝播放、交叉淡入、AutoMix 过渡、音高与速度调节、A-B 段循环
- ReplayGain、按输出设备校准延迟、节拍同步可视化
- Google Cast 与部分手机投送协议，睡眠定时与渐醒闹钟

## 4. 架构与实现

Android 侧用 Media3/ExoPlayer，桌面侧用 libVLC，统一媒体库层把本地索引与远端元数据合并成一份视图；音频处理链在播放器之上单独实现，因此均衡器与增益策略在两端行为一致。

## 5. 上手路径

1. 安装 APK 或桌面安装包
2. 授予媒体读取权限，先导入本地目录
3. 在设置里选择输出设备并校准延迟
4. 需要流媒体时再单独登录，注意所在地区的合规边界

## 6. 风险与边界

- 可选的流媒体抓取与码率匹配能力，在不同地区的合规边界不同，使用前应自行确认
- GPL-3.0，二次分发需遵守 copyleft 条款
- 双后端（ExoPlayer / libVLC）意味着部分解码问题只在单端出现

## 7. 谁该用 / 谁别碰

适合既有本地曲库、又习惯流媒体发现的人；也适合对音效与播放无缝性有要求、愿意折腾均衡器的用户。

## 8. 评分依据

热度增速 **93** · 社区规模 **62** · 更新活跃 **61** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：音频工程做得扎实——双后端、ReplayGain、延迟校准都不是「顺手加的」功能；需要提醒的是流媒体相关能力的合规边界，这属于使用者自行判断的部分。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-03 · 依据仓库 README 与 GitHub 元数据</sub>
