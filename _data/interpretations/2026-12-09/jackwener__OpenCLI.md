---
date: 2026-12-09
repo: jackwener/OpenCLI
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4.5
language: JavaScript
stars: 32794
starGain: 575
url: https://github.com/jackwener/OpenCLI
tags: [agent-browser, ai-agent, ai-agents, ai-tools, automation, browser-automation, browser-use, chrome-extension]
generatedAt: 2026-12-09T02:05:18.175Z
---

# jackwener/OpenCLI · 项目解读

> **一句话**：不导出 Cookie，直接借你已经登录的那个浏览器。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | JavaScript |
| 星标 | 32,794 |
| 今日新增 | +575 |
| 仓库 | https://github.com/jackwener/OpenCLI |

## 1. 它解决什么问题

agent 要操作网页，常见做法是复刻登录态：导出 Cookie、存 token、用无头浏览器重放。这条路既脆又敏感——凭据落地即风险，站点改一次风控就全线失效。

## 2. 为什么是现在

浏览器扩展的调试协议成熟后，「桥接现有会话」变得可行：扩展只转发指令，页面上下文不动。这让「不碰凭据」从理想变成工程选项。269 天 32,794 星、3,296 fork、370 个未结 issue。

## 3. 关键能力

- 170+ 内置站点适配器：B 站、知乎、小红书、Reddit、HackerNews、X 等
- 通用浏览器原语：导航、检查元素、点击、填表、抽取、截图
- Chrome 扩展做桥接，复用已登录会话，无需导出 Cookie
- 可作为 skill 装进 Claude Code、Cursor 等 agent 直接调用
- 适配器可自写：内置起草流程，从侦察到字段解码到命令生成

## 4. 架构与实现

三层结构：CLI 负责命令解析与参数校验；适配器把站点操作翻译成一组浏览器动作；扩展在页面上下文执行并回传结构化结果。会话留在浏览器进程里，CLI 只持有临时连接，因此凭据不经过工具本身。

## 5. 上手路径

1. 先装 CLI 与扩展，用 opencli list 确认命令注册正常
2. 从一个只读站点跑一次抽取，确认返回结构可解析
3. 写一个最小适配器，把常用查询固化成命令
4. 接进 agent 时限制可用命令集，避免误操作写接口

## 6. 风险与边界

- 页面结构变动会让适配器失效，370 个未结 issue 多属此类
- 依赖本机 Chrome 常驻，无人值守场景需要额外保活
- 在真实账号上下文中操作，误点击可能产生真实副作用
- README 首屏为赞助位，选型时需先跳过广告段落

## 7. 谁该用 / 谁别碰

适合要让 agent 读登录后页面、又不想把凭据交给第三方服务的开发者；也适合把重复的站点操作固化成命令行的运营与分析人员。

## 8. 评分依据

热度增速 **96** · 社区规模 **86** · 更新活跃 **69** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：它用「借会话」换掉了「存凭据」，这是安全模型上的实质改进，而不是包装。代价是把稳定性押在页面结构上——适配器越多，维护面越大。选它之前先问一句：这个站点的页面一年会改几次。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-09 · 依据仓库 README 与 GitHub 元数据</sub>
