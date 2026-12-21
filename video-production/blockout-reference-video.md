# blockout-reference-video ｜ Blockout：聊天搭分镜参考视频，导出 MP4 给视频模型做参考

## 仓库 / 官网
- [GitHub: shrimbly/blockout](https://github.com/shrimbly/blockout)（MIT，187 Stars，创建于 2026-11-11）
- [X: @dextune](https://x.com/dextune/status/2131939664713961682)

## 功能描述
在聊天里描述镜头，Claude Code 或 Codex 用简单几何体在 Three.js 画布上搭 3D 场景、放人物、打机位、切镜头，导出一条 MP4 给 Seedance、Veo、Kling 等 reference-to-video 模型做参考视频。画布可手动调整：定景别、选预设运镜、画缓动曲线、切镜头、铺音乐。

## 核心特性
- 对话驱动搭场景与运镜，边聊边看画布成型
- 多机位分镜时间线，一键导出整条 MP4
- 可选让 agent 经 ComfyUI 渲染（用自己的工作流，运行前先看提示词与费用）
- 自带 blockout skill 与 Claude Code 插件，Codex 走 AGENTS.md / .agents/skills

## 适合场景
- 给 AI 视频生成准备分镜参考视频、精确控制机位与切镜节奏时

## 安装/使用
需 Node 20+ 与 Chrome/Edge/Safari 17+。Claude Code 里先装插件：/plugin marketplace add shrimbly/blockout，再 /plugin install blockout@blockout，之后 /blockout:start 描述场景即可。Codex 或不用插件时 clone 仓库后 npm install，运行 node bin/canvas.mjs up。

## 收录笔记
GitHub 页已于 2026-12-14 直接打开核验：公开仓库，MIT，187 Stars，299 commits，含 skills、app、core、server 等目录，README 与日报描述对得上。与库内 creative-visual/blockout-to-real（gokayfem/blockout-to-real）是不同项目。来源为 2026-12-14 Grok 日报。（收录于 2026-12-14）

## 分类标签
`视频` `分镜` `参考视频` `Claude Code` `Codex` `开源` `Three.js`
