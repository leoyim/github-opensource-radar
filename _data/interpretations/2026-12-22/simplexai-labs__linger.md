---
date: 2026-12-22
repo: simplexai-labs/linger
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4.5
language: TypeScript
stars: 6943
starGain: null
url: https://github.com/simplexai-labs/linger
tags: [agent-teams, ai-agent, desktop-app, local-ai, local-llm, mcp, memory, open-source]
generatedAt: 2026-12-22T02:05:41.737Z
---

# simplexai-labs/linger · 项目解读

> **一句话**：把「Claude 级」本地模型与个人代理装进消费级电脑，显存不够就让内存和 SSD 顶上。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | TypeScript |
| 星标 | 6,943 |
| 今日新增 | — |
| 仓库 | https://github.com/simplexai-labs/linger |

## 1. 它解决什么问题

想要本地、无 token 费用的个人代理，却受限于消费级显卡显存：大模型放不下，长上下文更会直接爆显存；同时云端方案带来订阅费用与数据外流顾虑。

## 2. 为什么是现在

PolyStrata v0.2.20-poly.10 刚加入 Qwen4-35B-A3B 的原生视觉、MTP 投机解码与 BasinKV 稀疏 KV 卸载，宣称在 8 GB 显存上限与 RTX 4090 D 上分别达到 82–94 与 131–191 tok/s 的长上下文速度；桌面版 0.2.1 已可在设置中直接安装模型，项目 42 天内获得 6,943★。

## 3. 关键能力

- PolyStrata 推理引擎：MoE 专家分层（显存/内存/SSD），让 125B 模型在 12 GB 显存 + 64 GB 内存上运行
- BasinKV 稀疏 KV 卸载：128K–256K 上下文在消费级显卡上保持稳定显存占用
- 多硬件后端：Windows/Linux CUDA 与 Apple Silicon Metal，支持 Qwen4-35B-A3B、Qwen3.8 等多个模型
- 代理能力：长期记忆、主动执行任务、本地知识库与 MCP 工具接入
- 多端桌面应用：Windows/macOS 安装包与 0.2.x 系列更新，模型可在应用内下载安装

## 4. 架构与实现

桌面应用为 Electron 风格的多包 TypeScript 单仓（apps/、packages/、contracts/、patches/），以 pnpm workspace 管理并配有 Docker Compose、Supabase 与 Rust/Go 辅助组件；推理部分外置为独立项目 PolyStrata 的发布物，应用在设置中拉取对应量化与硬件层级的模型包；仓库规模较大（pnpm-lock 约 546 KB），提交活跃且有多位核心贡献者并行维护不同模块。

## 5. 上手路径

1. 从官网下载与系统匹配的桌面版，先在设置中选择较小参数量的模型验证硬件兼容
2. 确认显存、系统内存与磁盘余量满足目标模型要求，尤其是「125B 上 12 GB 卡」需要 64 GB 内存
3. 开启本地知识库与记忆后，用非敏感文档测试检索与回答质量
4. 若需二次分发或商用，先完整阅读 LICENSE/NOTICE 确认自定义条款允许的范围
5. 关注 369 条未结 issue 中与显存溢出、模型下载相关的反馈

## 6. 风险与边界

- 许可证为自定义条款，OSI 与 SPDX 均未识别，二次分发与商用边界需法务确认
- 「125B 模型跑在 12 GB 显卡」依赖 64 GB 内存与量化权重，端到端速度仍受内存带宽限制
- 所有吞吐数据由项目团队自测，模型与驱动组合变化时表现可能不同
- 项目仅 42 天、架构较复杂且更新频繁，稳定性与长期维护存在不确定性
- 本地代理具备执行任务与访问本地文件的能力，需限制其权限与可触达范围

## 7. 谁该用 / 谁别碰

希望在个人电脑上运行长上下文本地代理、且硬件达到要求的开发者与隐私敏感用户；显存与内存有限、只想体验小模型的用户可先从云端方案起步。

## 8. 评分依据

热度增速 **98** · 社区规模 **73** · 更新活跃 **74** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：显存分层加 KV 卸载的组合针对的是本地大模型的真实瓶颈，工程实现也有清晰的分工。但它是年轻项目、许可证自定、指标全为自报，建议先在非关键场景验证，再考虑作为日常工作流。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-22 · 依据仓库 README 与 GitHub 元数据</sub>
