---
date: 2026-12-08
repo: wrong-nebula/sculta
category: agent
categoryLabel: SKILL / MCP / Agent
rating: 4.5
language: Rust
stars: 12829
starGain: null
url: https://github.com/wrong-nebula/sculta
tags: [3d, 3mf, ai-agents, cad, gltf, mcp, rust, step]
generatedAt: 2026-12-08T02:24:16.920Z
---

# wrong-nebula/sculta · 项目解读

> **一句话**：953 MB 的 Blender 换成一个 1.2 MB 的二进制，只留下 agent 需要的那部分。

| 指标 | 值 |
| --- | --- |
| 分类 | SKILL / MCP / Agent |
| 评分 | 🌟🌟🌟🌟🌗 4.5 / 5.0 |
| 语言 | Rust |
| 星标 | 12,829 |
| 今日新增 | — |
| 仓库 | https://github.com/wrong-nebula/sculta |

## 1. 它解决什么问题

让 agent 做 3D 建模，常规做法是驱动 headless Blender：装一整套桌面栈、写 bpy 脚本、用整数顶点索引定位边和面。索引一改就断，脚本脆得像纸，而 agent 恰恰最不擅长维护这种隐式约定。

## 2. 为什么是现在

agent 开始承担几何生成任务，但工具链还停留在给人用的形态。把一个完整 DCC 塞进 agent 的沙箱既不经济也不可控，中间缺一层「只做建模、可被程序精确驱动」的引擎。5 天 12,829 星、1,030 fork、168 个未结 issue。

## 3. 关键能力

- 约 1.7 MB 原生 / 0.8 MB WASM 的纯 Rust 几何内核
- 声明式管道语言 Sculta-Pipe，原语与操作可链式组合
- 语义选择器替代整数索引：vertical、top rim、outer rim 等
- 布尔默认强制流形，BVH 局部化并自动分批
- 倒角、抽壳、细分、放样、螺旋螺纹、扫掠、3D 文字与阵列
- 零 GPU 的四视图 studio 渲染，可导出 glb / obj / stl
- MCP server 与 npm 包，无网络沙箱也能跑

## 4. 架构与实现

它把建模拆成「几何内核 + 命令语言 + 渲染输出」三层，UI 层直接省掉：agent 写管道脚本，内核算出流形网格，渲染器出图。因为没有桌面栈，单文件可丢进任何沙箱——这是它体积小之外更实质的优势。

## 5. 上手路径

1. 先用 npm 包（WASM）试一条管道，确认语义选择器符合直觉
2. 把同一个零件用 native 二进制再跑一遍，比较精度与耗时
3. 接 MCP 前先读 docs/agent-setup.md，按 runbook 配置
4. 做量产件前，对每条布尔链做流形校验，别只看渲染图

## 6. 风险与边界

- 5 天 168 个未结 issue，几何边界情形正在密集踩坑
- GPL-3.0，闭源产品内嵌需评估许可影响
- 生态刚起步，导入格式与 DCC 互操作仍有限
- 自研内核与 Blender 的建模能力不重合，复杂曲面仍需回退

## 7. 谁该用 / 谁别碰

适合让 agent 批量生成参数化零件、夹具、简单机械件的工程与制造场景；也适合要把 3D 建模塞进边缘函数或无网络沙箱的开发者。做角色、雕刻与影视级资产，仍应留在 Blender。

## 8. 评分依据

热度增速 **100** · 社区规模 **78** · 更新活跃 **85** · 工程成熟 **80**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.5 星**）

**结论**：真正被换掉的不是 Blender 的功能，而是它的形态：从「人操作的桌面软件」变成「程序可精确驱动的库」。语义选择器这一步走对了——它把 agent 最容易出错的地方（索引漂移）从接口里删掉了。剩下的问题都是几何内核的成熟度，靠 issue 数量能看出来还需要时间。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-08 · 依据仓库 README 与 GitHub 元数据</sub>
