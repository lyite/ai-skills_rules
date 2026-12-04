---
name: figma-to-code
description: 根据Figma设计稿生成代码，输出页面层级、组件清单、颜色、字体和间距规则，并提取DesignToken开发公共组件。
---

# Figma to Code Skill

当用户请求读取Figma文件，转换成代码时，按以下规则执行：

## 工作流程

1. 输出页面层级、组件清单、颜色、字体和间距规则。
2. 提取DesignToken，再开发公共组件，避免每个页面都出现一套不同的颜色和尺寸。
3. 禁止把整张设计稿当作背景图。所有文字、按钮、卡片、表单和列表都必须使用真实组件实现。
4. 先完成静态UI，数据使用mock数据，不对接接口。
5. 完成页面后必须截图，与Figma原稿进行叠加对比，整理差异性报告。

## 设计稿还原验证

1. 验证方式: 优先使用`wechatide`，如不支持，则使用`旧版微信开发者工具 CLI auto + miniprogram-automator 0.12.1`
2. 机型使用: `iPhone X（375 x 812 | Dpr:3）`

Closes #28a745