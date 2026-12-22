---
date: 2026-12-22
repo: movekit-dev/exercise-database
category: mobile
categoryLabel: 移动 / 桌面 / 跨端
rating: 4
language: HTML
stars: 367
starGain: 245
url: https://github.com/movekit-dev/exercise-database
tags: [3d-animation, exercise-animations, exercise-api, exercise-database, exercise-dataset, exercise-library, exercise-videos, exercisedb-alternative]
generatedAt: 2026-12-22T02:05:41.737Z
---

# movekit-dev/exercise-database · 项目解读

> **一句话**：一份 708 个动作、13 种语言的开放训练元数据，外加一个通向商业 3D 动画库的入口。

| 指标 | 值 |
| --- | --- |
| 分类 | 移动 / 桌面 / 跨端 |
| 评分 | 🌟🌟🌟🌟 4.0 / 5.0 |
| 语言 | HTML |
| 星标 | 367 |
| 今日新增 | +245 |
| 仓库 | https://github.com/movekit-dev/exercise-database |

## 1. 它解决什么问题

开发健身、康复或训练记录应用时，动作名称、肌群、器械与动作模式等基础数据往往要手工整理；旧的动作库存在授权不清或需要 API Key 的问题，多语言训练内容也缺乏统一命名。

## 2. 为什么是现在

项目 12 月 2 日创建，19 天内发布三个版本，12 月 21 日同步到 708 个动作并更新 6 个发布资产；在 ExerciseDB 等旧数据源授权争议未平息、AI 健身代理开始需要结构化动作上下文的阶段，它以 CC BY 4.0 元数据加商业预览的组合切入，今日新增 245★。

## 3. 关键能力

- 基础动作库：708 个动作 JSON 与 CSV，含主要肌群、器械、动作模式、MET 估算与力学标签
- 多语言：13 种语言的动作名称与说明，附 i18n 索引文件
- 迁移友好：提供与 ExerciseDB、free-exercise-db 的 ID 对照表，降低已有应用迁移成本
- 开箱体验：静态 3D 动作浏览器、SQL 导出与面向编码代理的设置页与提示词
- 版本化发布：按日期打 tag 的发布包（如 v1.0.20261221）便于固定数据版本

## 4. 架构与实现

仓库主体是数据与静态站点而非后端服务：data/ 下按 exercises.json、exercises.csv、taxonomies.json、muscles/、equipment/、i18n/ 与两份 crosswalk 组织，scripts/ 负责校验与多语言计数，schema/ 定义字段约束；index.html 与 setup.html 是预渲染的静态页面。3D 动画与视频托管在 MoveKit 域名下，由商业团队维护，仓库只提供带水印的评估预览链接。

## 5. 上手路径

1. 从 data/exercises.json 或 CSV 导入数据库，先用 schema/ 校验字段并与自家分类做映射
2. 若从 ExerciseDB 或 free-exercise-db 迁移，用两份 crosswalk 对照缺失项
3. 按 ATTRIBUTION.md 在应用中标注 CC BY 4.0 署名，并保留数据版本号
4. 预览视频仅用于开发评估，正式产品需向 MoveKit 获取无水印授权或自备动作素材
5. 面向康复、医疗或特殊人群使用前，请专业教练或医师复核动作描述与 MET 数值

## 6. 风险与边界

- 免费元数据是商业产品 MoveKit 的引流入口，预览视频带水印且仅限评估与开发用途
- 动作说明与 MET 估算未经医学或运动科学同行评审，不宜直接作为医疗或康复建议
- CC BY 4.0 要求署名并标明修改，商业使用时需在应用内提供合规的归属声明
- 项目由商业团队单一维护者运营，数据更新与接口存续依赖其商业策略
- 3D 浏览器与预览依赖外部域名资源，离线环境无法完整展示

## 7. 谁该用 / 谁别碰

独立健身应用开发者、做 AI 训练助手的工程师，以及需要多语言动作词表的产品团队；需要权威医学级运动处方或完整无水印教学视频的机构应采购专业内容或与专业机构合作。

## 8. 评分依据

热度增速 **95** · 社区规模 **47** · 更新活跃 **65** · 工程成熟 **100**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **4.0 星**）

**结论**：用它省掉动作词表构建与 ID 映射的重复劳动是划算的，但把它当作免费开源项目之前，要看清「元数据免费、视频商业化」的边界。只要在授权署名、预览用途与医学审定三件事上守住底线，它是有实用价值的基础数据。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-22 · 依据仓库 README 与 GitHub 元数据</sub>
