---
date: 2026-12-10
repo: VUILabsAI/Luna-Translator
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: TypeScript
stars: 6539
starGain: 478
url: https://github.com/VUILabsAI/Luna-Translator
tags: [ai-translator, audio-translation, bilingual-subtitles, live-captions, live-translate, live-translation, meeting-translator, openai-realtime]
generatedAt: 2026-12-10T03:08:06.612Z
---

# VUILabsAI/Luna-Translator · 项目解读

> **一句话**：四个客户端，一条中继，把同传从买服务变成接一个 key。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | TypeScript |
| 星标 | 6,539 |
| 今日新增 | +478 |
| 仓库 | https://github.com/VUILabsAI/Luna-Translator |

## 1. 它解决什么问题

实时同传长期是封闭服务：按分钟计费、只给一个平台、会议音频还要靠虚拟声卡绕进去。想自建的人得同时解决音频采集、流式协议与多端一致性问题。

## 2. 为什么是现在

实时语音 API 已可按 BYOK 方式调用，WebSocket 流式传输也足够稳定。项目 43 天 6,539 星、66 fork，说明「自托管同传」这个空位一直存在。

## 3. 关键能力

- 源语言字幕、译文与译音播报同步输出
- Web、iOS、macOS、Android 四个开源客户端共用一套协议
- Go 流式中继 /ws/translate，可接 OpenAI Realtime、Luna API 或阿里 Model Studio
- macOS 用 ScreenCaptureKit 抓系统音频，无需虚拟声卡
- 会话可保存、回放与分享，支持键盘快捷键与历史排序

## 4. 架构与实现

客户端只负责采集与渲染，音频流统一送到 Go 中继；中继按提供方适配协议，把 ASR、翻译与 TTS 串成一条流水线并回推增量结果。端侧差异被收敛到「采集方式」与「字幕渲染」两处，因此四个客户端能共享同一后端。

## 5. 上手路径

1. cp .env.example .env，设 DEMO_MODE=false 并填入一个提供方 key
2. ./start.sh 起服务，先用浏览器跑一次中英互译
3. 装 macOS 客户端，用系统音频抓一次会议或视频
4. 对比不同提供方的延迟与断句质量，再决定生产用哪家

## 6. 风险与边界

- 实时链路对网络抖动敏感，跨境调用会明显增加延迟
- 识别与翻译质量取决于所接提供方，自托管不等于自研模型
- 会议场景涉及录音合规，参会者知情与授权需自行处理
- 社区版与企业版功能有边界，商用前需核对许可范围

## 7. 谁该用 / 谁别碰

适合需要内部会议同传、又不愿把音频交给第三方 SaaS 的企业；也适合想研究流式语音管线的前端与后端工程师。

## 8. 评分依据

热度增速 **97** · 社区规模 **67** · 更新活跃 **63** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它的工程判断很干脆：把多端差异压到协议层，用一条 Go 中继支撑四个客户端。BYOK 则把模型成本与选择权一起交还给使用者。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-10 · 依据仓库 README 与 GitHub 元数据</sub>
