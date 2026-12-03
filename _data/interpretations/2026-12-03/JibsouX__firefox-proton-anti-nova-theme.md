---
date: 2026-12-03
repo: JibsouX/firefox-proton-anti-nova-theme
category: frontend
categoryLabel: 前端 / Web
rating: 2.5
language: CSS
stars: 99
starGain: 4
url: https://github.com/JibsouX/firefox-proton-anti-nova-theme
tags: [css, firefox, firefox-css, firefox-customization, nova, proton, userchrome, userchrome-css]
generatedAt: 2026-12-03T01:58:40.836Z
---

# JibsouX/firefox-proton-anti-nova-theme · 项目解读

> **一句话**：官方把旧界面的开关拿掉之后，用户样式表成了最后的入口。

| 指标 | 值 |
| --- | --- |
| 分类 | 前端 / Web |
| 评分 | 🌟🌟🌗 2.5 / 5.0 |
| 语言 | CSS |
| 星标 | 99 |
| 今日新增 | +4 |
| 仓库 | https://github.com/JibsouX/firefox-proton-anti-nova-theme |

## 1. 它解决什么问题

Firefox 的 Nova 改版把界面换成胶囊按钮、更大圆角、紫色调与半透明背景，并逐步移除 browser.nova.enabled 这类回退开关。对习惯 Proton 外观的用户，官方设置里已经没有退路。

## 2. 为什么是现在

13 天 99 星、20 次提交，v0.7.4 刚修完 Shadow DOM 内按钮圆角与垂直标签页；说明 Nova 正在分批推送，主题也必须跟着浏览器版本追。

## 3. 关键能力

- userChrome.css 覆盖浏览器整体外观：按钮形状、圆角、间距、配色
- proton-icons.css 加 icons/ 目录替换 Nova 图标为原版矢量图标
- userContent.css 让内部页面（设置、新标签页等）回到 Proton 风格
- 支持明亮、暗黑、跟随系统与隐私窗口
- 覆盖普通、紧凑、触控三种密度，兼顾 Windows 与 Linux

## 4. 架构与实现

纯 CSS 覆盖浏览器 chrome 的 XUL 结构与部分 Shadow DOM，图标以 SVG 资源替换；不修改浏览器二进制，也不注入脚本，因此随 Firefox 升级失效的风险由选择器承担。发布形态为可直接解压的 chrome.zip。

## 5. 上手路径

1. 在 about:config 打开 toolkit.legacyUserProfileCustomizations.stylesheets
2. 找到当前配置文件目录，把 chrome.zip 解压为 chrome/ 放入其中
3. 完全退出并重启 Firefox，确认外观生效
4. 升级 Firefox 后如出现错位，先看仓库是否已跟进版本

## 6. 风险与边界

- 仓库未附许可证，二次分发、修改再发布都缺少明确授权
- Firefox 每次改版都可能破坏选择器，主题需要持续跟进
- 作者主要在 macOS 上测试，Windows/Linux 的细节可能有偏差

## 7. 谁该用 / 谁别碰

适合坚持 Proton 外观、愿意为界面稳定性承担维护成本的 Firefox 用户；不适合需要合规授权才能引入第三方资源的企业环境。

## 8. 评分依据

热度增速 **50** · 社区规模 **34** · 更新活跃 **66** · 工程成熟 **70**
（权重 45% / 25% / 18% / 12%，合成分映射到 1.0–5.0 星，按 0.5 取整 → **2.5 星**）

**结论**：工程量不小——图标包、内部页面、三种密度都覆盖了，属于完整主题而非零散补丁；但「无许可证」是实质性缺陷，个人自用没问题，分发或商用需先联系作者。

---

<sub>本解读由 OpenSource Radar 每日流水线生成 · 期次 2026-12-03 · 依据仓库 README 与 GitHub 元数据</sub>
