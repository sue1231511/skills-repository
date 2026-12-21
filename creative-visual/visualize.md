# visualize ｜ Visualize：一句话生成可步进的交互式可视化讲解课

## 仓库 / 官网
- [GitHub: Aaryan1524/Visualize](https://github.com/Aaryan1524/Visualize)（MIT，2361 Stars）

## 功能描述
这是一个智能体技能，把一句话请求变成一节可步进的视觉讲解课，图里的模型是真在运行计算的，旁边还有语音讲解和让读者先预测再练习的环节。物理机器走 3D 剖面引擎，算法与系统走图示引擎，最后都打包成一个可离线打开的单独 HTML 文件。

## 核心特性
- 双引擎：空间引擎做 3D CAD 式剖面，图示引擎做算法、协议与系统关系图
- 交互与讲解两种视图可随时切换，滑杆改参数时模型和读数实时跟着变
- 每步带证据抽屉，列出来源、假设和模型边界，校验工具会核对模型行为与浏览器输出
- 自带画廊与示例课，如涡扇发动机、LRU 缓存、火箭发动机等

## 适合场景
- 讲清一个机器、算法或系统的工作原理，想做成能动手玩的讲解页时
- 做教学演示、科普内容或技术分享的可视化材料时

## 安装/使用
需 Node.js 24+。克隆到智能体技能目录后运行 npm install，例如 Claude Code 用 `git clone https://github.com/Aaryan1524/Visualize.git ~/.claude/skills/visualize`，新会话里用 `/visualize` 触发，Codex 用 `$visualize`。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，2361 Stars，根目录有 SKILL.md，README、示例与画廊内容充实。来源为 2026-12-20 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`可视化讲解` `3D` `交互学习` `Agent Skill` `开源`
