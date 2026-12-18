---
date: 2026-12-18
repo: cathrynlavery/diagram-design
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4
language: HTML
stars: 82709
starGain: 177
url: https://github.com/cathrynlavery/diagram-design
tags: [agent-skills, claude-code, codex, data-visualization, diagrams, drawio, mermaid, svg]
generatedAt: 2026-12-18T02:27:12.222Z
---

# cathrynlavery/diagram-design · 项目解读

> **一句话**：把架构图、路线图与时序图做成可交付的单文件矢量图，且贴合品牌风格。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | HTML |
| 星标 | 82,709 |
| 今日新增 | +177 |
| 仓库 | https://github.com/cathrynlavery/diagram-design |

## 1. 它解决什么问题

技术文档里的图表往往来自图表库默认主题：样式简陋、阴影堆叠、导出散落，放在方案书或官网里显得突兀，版本一多更难统一。

## 2. 为什么是现在

245 天 82,709★、5,687 fork、34 未结 issue，今日 +177，MIT。仓库包含维护策略文件、GitHub Action 与多宿主安装说明，贡献者持续提交模板与可访问性改进。

## 3. 关键能力

- 54 类图表：架构图、象限图、时序图、流程图、框架图等
- 单文件 HTML + SVG 输出，内联字体与样式，浏览器可直开
- 从指定站点抓取配色与字体，生成符合品牌规范的图表
- 自动对比度检查、无障碍默认设置与离线字体回退
- GitHub Action 批量生成，并可按 2 倍分辨率栅格化为 PNG
- 适配 Claude Code、Codex、Copilot、Cursor、Factory Droid 等宿主

## 4. 架构与实现

技能以一组版式与工具脚本组成：agent 先解析用户的描述或数据，选定图表类型与布局骨架，再调用仓库里的 SVG 生成脚本输出内联样式的 HTML；品牌提取步骤抓取目标页面的色板与字体并写入主题变量；可访问性检查在生成后校验对比度与字号，最后输出独立文件或经 Playwright 栅格化。

## 5. 上手路径

1. 先给一张手头最常用的架构图，跑一次完整流程对比版式质量
2. 用「onboard diagram-design 到你的站点」让其提取品牌色与字体
3. 在仓库或 CI 里固定主题配置，团队内复用同一套生成参数
4. 复杂图先手工拆成 2–3 张子图，避免单张信息过载
5. 需要 PNG 时预先安装 Playwright 与 Chromium，避免临时缺失

## 6. 风险与边界

- 生成质量取决于描述清晰度与模板匹配度，复杂拓扑可能需人工调整
- PNG 导出依赖 Playwright 浏览器安装，体积与网络成本较高
- 品牌提取会访问目标站点，注意内网地址与隐私边界
- 上游更新版式后，已生成图的风格一致性需重新核对

## 7. 谁该用 / 谁别碰

需要交付架构图、方案书插图、演示文稿图页的架构师、技术写作者和解决方案团队。

## 8. 评分依据

热度增速 **87** · 社区规模 **92** · 更新活跃 **53** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：它补上了「图表库到设计交付」之间的一层：既保留代码生成的可靠，又解决了视觉与品牌一致性。适合把配图作为文档交付物的一部分来经营的团队。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-18 · 依据仓库 README 与 GitHub 元数据</sub>
