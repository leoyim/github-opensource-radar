---
date: 2026-12-08
repo: hiddify/hiddify-app
category: backend
categoryLabel: 后端 / 云原生
rating: 4.5
language: Dart
stars: 34872
starGain: 38
url: https://github.com/hiddify/hiddify-app
tags: [clash, clashmeta, ech, hysteria, hysteria2, proxy, reality, shadowsocks]
generatedAt: 2026-12-08T02:24:16.920Z
---

# hiddify/hiddify-app · 项目解读

> **一句话**：把 sing-box 的协议矩阵收进一套跨端界面，重点是订阅格式的归一化。

| 指标 | 值 |
| --- | --- |
| 分类 | 后端 / 云原生 |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | Dart |
| 星标 | 34,872 |
| 今日新增 | +38 |
| 仓库 | https://github.com/hiddify/hiddify-app |

## 1. 它解决什么问题

代理客户端的碎片化在协议与订阅两端：服务端各用各的协议，客户端各认各的订阅格式，换一个机场就要换一个 App，配置迁移全靠手工。多端之间更是各写一套。

## 2. 为什么是现在

sing-box 与 Xray 把主流协议收敛到少数内核，客户端因此第一次可以只做「解析 + 调度 + 界面」，把协议实现交给内核。多端一致体验从理想变成工程量问题。1,297 天 34,872 星、3,321 fork、92 个未结 issue。

## 3. 关键能力

- 一套界面覆盖 Android（含 TV）、iOS、Windows、macOS、Linux
- 协议覆盖 VLESS、VMess、Trojan、Reality、Shadowsocks、Hysteria2、TUIC、WireGuard、SSH、AnyTLS
- 订阅格式兼容 sing-box、V2Ray、Clash 与 Clash Meta，可自动更新
- 内置免费 WARP 与 Psiphon 配置，无需自建服务端即可连
- 自动测速选点，也可手动指定
- Android 侧按应用分流，支持连接共享
- 服务端场景提供 HiddifyCli

## 4. 架构与实现

客户端是壳与调度层：解析订阅、生成内核配置、拉起 sing-box 或 Xray 进程、再把状态回显到界面。跨端一致性来自于「同一份配置生成逻辑」被复用，而不是各端分别实现。

## 5. 上手路径

1. 先用一份已有订阅导入，确认能正确解析并生成节点
2. 自动选点之后手动复测一次，延迟排序不一定等于实际体验
3. 多端部署时统一订阅地址，避免各端配置漂移
4. 无桌面环境用 HiddifyCli，不要试图在服务器上跑 GUI

## 6. 风险与边界

- 许可标注为 NOASSERTION，二次分发与商用需核对条款
- 网络类工具的可用性受本地法规与网络环境影响，需自行判断合规边界
- 内置免费节点质量不稳定，重要用途应自建服务端
- 内核升级会带来配置格式变化，跨版本迁移需留回退路径

## 7. 谁该用 / 谁别碰

适合需要在多个系统上维持同一套代理配置的用户；也适合把 sing-box 当内核、只想补一层可用界面的开发者。要做协议层研究，应直接读内核仓库。

## 8. 评分依据

热度增速 **89** · 社区规模 **86** · 更新活跃 **67** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：它的工程价值在「配置归一化」这一层：五个系统的同一份配置走同一条生成逻辑，避免了各端行为漂移。内核不是自研，所以别指望它在协议上有突破——它的强项是运维一致性。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-08 · 依据仓库 README 与 GitHub 元数据</sub>
