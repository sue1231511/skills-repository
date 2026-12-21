# claymation ｜ 用 three.js 代码捏定格黏土场景、循环、网页与小游戏的技能

## 仓库 / 官网
- [GitHub: fournarin/claymation](https://github.com/fournarin/claymation)（MIT，44 Stars）

## 功能描述
claymation 是一个 agent skill，输入一句话就能让编码 agent 用纯 three.js 代码做出定格黏土风格的场景、循环动画、网页或小游戏，全程不用 3D 模型，也不用图像或视频生成模型。agent 从柔软的几何形体出发捏出带指印和凹痕的黏土件，打上桌面布景式的灯光，按每秒 12 个姿势的定格节奏动画，再自己渲染检查并修正后才交付。

## 核心特性
- 同一场景文件可导出 4K 静帧、MP4、WebP 或 GIF 循环，也能带动作导出 GLB 或 OBJ
- 换一个词就能重新打光，16:9、方形、9:16 等画幅从同一文件渲染
- 附 claykit 等代码库、四个完整示例场景、一个可玩的青蛙小游戏和落地页示例
- 也是 npm 包，不用 agent 也能手写场景并用命令行渲染

## 适合场景
- 给落地页做黏土风主视觉、给社交帖做无缝循环，或做手工感浏览器小游戏时

## 安装/使用
`npx skills add fournarin/claymation`；Claude Code 也可先 `/plugin marketplace add fournarin/claymation` 再 `/plugin install claymation@claymation`。无头渲染需 Node 22 以上，导出视频另需 ffmpeg。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，44 Stars，skills/claymation 下含 SKILL.md、references、assets 代码库与示例，另有 evals 与 tests，README 内容充实。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`黏土定格` `three.js` `创意视觉` `开源`
