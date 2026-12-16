---
date: 2026-12-16
repo: saadkamal/opensky
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: JavaScript
stars: 942
starGain: null
url: https://github.com/saadkamal/opensky
tags: [ai-agent, chatgpt, codex, computer-use, desktop-agent, desktop-automation, electron, gemini-live]
generatedAt: 2026-12-16T02:25:29.748Z
---

# saadkamal/opensky · 项目解读

> **一句话**：跨平台开源桌面 Agent：语音或文字指挥电脑，可全程离线。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | JavaScript |
| 星标 | 942 |
| 今日新增 | — |
| 仓库 | https://github.com/saadkamal/opensky |

## 1. 它解决什么问题

桌面自动化与屏幕操作工具多绑定单一平台或在线模型，安装门槛高；用户希望用自然语言完成跨应用操作，又担心数据必须上云。

## 2. 为什么是现在

上线 1 天 942 星、170 fork，MIT。项目与 freefall 同日以「OpenAI Skydive 开源替代」为定位出现，但主打三平台安装包与 Ollama 离线组合，已发布签名公证的 macOS 安装包。

## 3. 关键能力

- macOS、Windows、Linux 三平台客户端
- 语音或文本下达指令，完成打开应用、指按钮、点击、滚动与输入
- 通过 Codex 使用 ChatGPT，或以 Gemini Live 共享屏幕
- Ollama + Whisper 离线运行路径
- 签名公证的 macOS 安装包、Windows 安装程序与 AppImage
- 74 种语言文档与 33 秒演示

## 4. 架构与实现

客户端捕获屏幕与语音输入，按配置的模型连接方式路由到在线服务或本地 Ollama/Whisper；模型输出被解析为桌面操作指令，由平台辅助功能或输入模拟接口执行。各平台安装方式与权限引导独立文档化，在线与离线模式在选择连接时切换。

## 5. 上手路径

1. 选择对应平台安装包，首次启动按引导授予辅助功能与录音权限
2. 先用免账号演示（如输入 label 或打开下载目录）验证基本操控
3. 选择连接方式：在线模型或本地 Ollama/Whisper
4. 在无敏感信息的环境中试用多步任务，核对操作范围
5. 需要共享屏幕或持续录音时确认模型服务的数据政策

## 6. 风险与边界

- 刚发布 1 天，跨平台操控稳定性与权限兼容性尚未经过长期验证
- 在线模式会把屏幕与语音发送到模型服务，敏感内容需避免
- 桌面控制能力误触发可能执行非预期操作，应限制可访问应用
- 同一细分定位短期内出现多个新项目，需自行评估维护持续性

## 7. 谁该用 / 谁别碰

希望在多平台体验语音桌面自动化、或重视本地离线路径的用户与开发者。

## 8. 评分依据

热度增速 **94** · 社区规模 **57** · 更新活跃 **85** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：开箱即用的多平台安装与离线选项是其主要优势；作为首日项目，建议先验证权限兼容与数据流向，再决定是否用于日常工作。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-16 · 依据仓库 README 与 GitHub 元数据</sub>
