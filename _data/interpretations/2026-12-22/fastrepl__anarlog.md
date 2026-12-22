---
date: 2026-12-22
repo: fastrepl/anarlog
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4.5
language: Rust
stars: 12591
starGain: 793
url: https://github.com/fastrepl/anarlog
tags: [ai-notetaker, byok, gpui, local-first, mcp, meeting-notes, notetaking, open-source]
generatedAt: 2026-12-22T02:05:41.737Z
---

# fastrepl/anarlog · 项目解读

> **一句话**：不开机器人、不上传录音的会议笔记：转写与笔记都留在本机 SQLite 里。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | Rust |
| 星标 | 12,591 |
| 今日新增 | +793 |
| 仓库 | https://github.com/fastrepl/anarlog |

## 1. 它解决什么问题

主流会议 AI 笔记工具通常派一个机器人加入通话，既在参会列表里显眼，也把音频送到云端；企业合规与个人隐私审计往往无法接受，离线或敏感会议更无处可用。

## 2. 为什么是现在

远程协作出差场景对「本地优先」的需求持续上升；项目在 12 月 22 日仍有十次以上提交（聚焦桌面笔记标题草稿、撤销与提示条重构），并已发布 desktop_v2.0.20，说明产品进入密集打磨期，当天新增 793★ 也反映出关注度集中。

## 3. 关键能力

- 不派机器人入会：直接采集本机音频，参会者列表中不会出现额外成员
- 本机转写：受支持的 Apple Silicon 支持实时转写，Apple Silicon、Windows、Linux 可用内置 Whisper 批量转写
- 数据可携带：笔记与转写保存在本地 SQLite，可自行导出与备份
- 可选云端或本地模型：摘要与对话支持 BYOK，也可接入 Ollama、LM Studio 等本地模型服务器
- 完整的分发渠道：macOS 菜单栏应用、签名 APT 仓库、AppImage 与 Arch 包、Windows 安装包与 Microsoft Store

## 4. 架构与实现

桌面端以 Rust + GPUI 编写（crates/、apps/），Rust 所有权模型与原生渲染带来较低内存占用；配套浏览器会议扩展、企业版目录与 Supabase 同步组件，仓库按 pnpm workspace 与 Rust workspace 双轨组织，CI 产出带 SHA-256 校验的发布包；转写引擎在 Apple 平台使用系统语音框架与自研流式模型，其他平台退回 Whisper 批处理。

## 5. 上手路径

1. macOS 15+ 可直接 brew install --cask anarlog，或从官网下载对应安装包
2. 首次会议前在设置里确认麦克风与系统音频权限，并选择是否启用实时转写
3. 若要完全离线，把摘要模型指向本地 Ollama 或 LM Studio，并关闭联网搜索
4. 用一次非敏感会议验证转写准确度与 note 导出格式，再决定是否用于正式会议
5. 企业部署前阅读 LICENSE 与 LICENSE.enterprise，确认组织内部使用与二次分发的边界

## 6. 风险与边界

- 实时转写仅限受支持的 Apple Silicon Mac，Intel Mac 需自备本地转写服务或云端服务
- 启用联网搜索时检索词仍会发送到 Anarlog 托管服务，并非端到端全本地
- 桌面客户端在 Windows/Linux 仍标为 Beta，跨平台稳定性需验证
- 仓库同时含企业版许可文件，商业再分发前需确认适用条款
- 会议录音涉及他人隐私，使用前应取得参会者同意并遵守当地法规

## 7. 谁该用 / 谁别碰

重视隐私与合规的团队、法律与医疗等敏感行业从业者，以及希望笔记长期留在本地的个人用户；需要多人实时协作与复杂 CRM 集成的销售团队可能觉得功能不够。

## 8. 评分依据

热度增速 **97** · 社区规模 **77** · 更新活跃 **65** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：它把「不请机器人、数据在本机」做成了完整产品而不是演示，转写与存储路径清晰，分发渠道完善。值得作为 Granola 类工具的隐私替代来评估，但请按自身平台确认实时转写与本地模型的真实覆盖范围。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-22 · 依据仓库 README 与 GitHub 元数据</sub>
