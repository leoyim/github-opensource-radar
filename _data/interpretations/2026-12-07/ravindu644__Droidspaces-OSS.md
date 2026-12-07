---
date: 2026-12-07
repo: ravindu644/Droidspaces-OSS
category: backend
categoryLabel: 后端 / 云原生
rating: 4
language: Kotlin
stars: 3480
starGain: 108
url: https://github.com/ravindu644/Droidspaces-OSS
tags: [android, containerization, docker, droidspaces, kernelsu, lxc, namespaces, rooting]
generatedAt: 2026-12-07T01:51:53.285Z
---

# ravindu644/Droidspaces-OSS · 项目解读

> **一句话**：在手机上跑真 Linux，不翻译指令，直接借宿主内核。

| 指标 | 值 |
| --- | --- |
| 分类 | 后端 / 云原生 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | Kotlin |
| 星标 | 3,480 |
| 今日新增 | +108 |
| 仓库 | https://github.com/ravindu644/Droidspaces-OSS |

## 1. 它解决什么问题

在 Android 上用 Linux，常见方案各有妥协：chroot 缺隔离，PRoot 靠系统调用拦截拖慢性能，虚拟机又要额外内核。

## 2. 为什么是现在

内核命名空间与 cgroup 在移动端已足够可用，root 方案也趋于稳定。291 天 3,480 星、仅 9 个未结 issue，说明「要一个真系统」的需求一直在。

## 3. 关键能力

- 每个容器跑自己的 init（systemd、OpenRC 等）作为 PID 1
- 网络三模式：NAT、网关容器、macvlan 直连局域网
- 容器内可再跑 Docker 与 Podman，支持 rootless 沙箱
- 一个开关把真实 /dev 交给容器：GPU、USB、块设备
- 约 450 KB 静态二进制，覆盖 x86_64 / aarch64 / armhf / x86 / riscv64

## 4. 架构与实现

用命名空间与 cgroup 做隔离，容器共享宿主内核，因此没有指令翻译开销；挂载与设备访问通过显式开关控制，Android 侧由一个应用驱动这个二进制，省去命令行门槛。代价是必须 root，且内核需支持相应特性。

## 5. 上手路径

1. 确认设备已 root、内核支持所需命名空间
2. 先用 NAT 模式起一个 Alpine，验证 init 与网络
3. 再试挂载真实 /dev，逐个设备确认可用
4. 需要图形时接 X11 或 VirGL、Turnip

## 6. 风险与边界

- 需要 root，且不同厂商内核差异大
- 与宿主共享内核，容器内的内核态操作会影响整机
- 仅 9 个未结 issue，样本仍少，边缘机型风险自担
- 设备直通会显著扩大容器的权限面

## 7. 谁该用 / 谁别碰

适合想在手机上跑完整 Linux 服务、又能承担 root 风险的人。追求稳定日常使用的人不适合。

## 8. 评分依据

热度增速 **95** · 社区规模 **67** · 更新活跃 **59** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它选对了抽象：容器而不是模拟器。省下的性能是真实的，代价是安全边界变薄——root 之后，隔离强度取决于你的配置而不是工具。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-07 · 依据仓库 README 与 GitHub 元数据</sub>
