---
date: 2026-12-17
repo: zheznanohana/nekodrop
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: Rust
stars: 4129
starGain: null
url: https://github.com/zheznanohana/nekodrop
tags: [airdrop, awdl, cpp20, csharp, iwlwifi, wifi, windows]
generatedAt: 2026-12-17T01:52:11.088Z
---

# zheznanohana/nekodrop · 项目解读

> **一句话**：不用 Mac、不用 USB 网卡：Windows 笔记本自带无线网卡原生收发 AirDrop。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Rust |
| 星标 | 4,129 |
| 今日新增 | — |
| 仓库 | https://github.com/zheznanohana/nekodrop |

## 1. 它解决什么问题

Windows 与 iPhone 之间传文件通常要装第三方 App 或依赖局域网工具；想原生支持 AirDrop 以往需要外接 USB 网卡、关闭安全启动、开 Linux 虚拟机或另备一台 Mac。

## 2. 为什么是现在

上线 30 天获 4,129 星、283 fork、31 个未结 issue，今日热度持平，GPL-2.0，版本已到 v3.3.3。项目适配 Intel、Realtek RTL8852CE、MediaTek MT7902 等常见网卡，并同时打通 OPPO、小米、Quick Share、华为分享与 LocalSend，近期提交集中在发现协议与多网卡兼容。

## 3. 关键能力

- Windows 笔记本自带无线网卡原生收发 AirDrop
- Wi-Fi 照常上网，无需外接网卡或关闭安全启动
- 适配 Intel、Realtek RTL8852CE、MediaTek MT7902 等网卡
- 打通 OPPO 互传、小米互传、Quick Share、华为分享与 LocalSend
- 跨生态规则中继
- 多语言 README 与活跃的 issue 反馈

## 4. 架构与实现

项目由用户态界面、网络发现与协议栈以及内核驱动/无线网卡适配层组成：驱动层让网卡在维持正常 Wi-Fi 连接的同时支持 AirDrop 所依赖的底层帧收发，发现与传输层实现 AirDrop 及国产互传协议的握手与数据通道；仓库按 app、driver、rust、ui、各网卡驱动目录分层。

## 5. 上手路径

1. 先核对机型无线网卡是否在支持列表内，并备份系统还原点
2. 从官方发布页下载安装包，按其说明完成驱动与权限配置
3. 先用一台 iPhone 在关闭移动数据的环境下测试发现与传输
4. 遇问题先查看已知 issue 与 CHANGELOG，注意系统更新后的兼容变化
5. 仅从官方渠道下载，谨慎对待第三方改包

## 6. 风险与边界

- 驱动级实现高度依赖网卡型号与 Windows 版本，系统更新可能失效
- 非官方协议实现，与 Apple 或各厂商后续变更存在不兼容风险
- 需要安装内核驱动，安全启动与系统稳定性需评估
- GPL-2.0 许可对二次分发有源码开放义务

## 7. 谁该用 / 谁别碰

没有 Mac、但经常需要在 Windows 与 iPhone 或安卓设备间互传文件的个人用户与小型团队。

## 8. 评分依据

热度增速 **95** · 社区规模 **67** · 更新活跃 **66** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它解决了长期存在的跨生态互传痛点，且不牺牲正常上网；但驱动级方案天然伴随兼容与安全评估成本，建议在非关键设备上先试用。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-17 · 依据仓库 README 与 GitHub 元数据</sub>
