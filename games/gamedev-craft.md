# gamedev-craft ｜ 来自两款已上线浏览器游戏实战经验的 20 个游戏开发技能

## 仓库 / 官网
- [GitHub: ndragun92/gamedev-craft](https://github.com/ndragun92/gamedev-craft)（MIT，248 Stars）

## 功能描述
gamedev-craft 是给 Codex 与 Claude Code 的 20 个游戏开发 agent skills，外加从开发并上线两款浏览器游戏中总结出的 60 条经验教训。每个技能都是独立的 Markdown 文件，可用来界定第一个可玩 demo、实现某个功能、诊断运行中游戏的问题，或在发布前评审一处改动。

## 核心特性
- 全游戏审计技能按玩家旅程走一遍构建，排出阻塞项与改进项并给出具体下一步
- 专项技能覆盖概念、垂直切片、移动与相机、关卡、遭遇战、掉落、合作、反馈、帧节奏、试玩与发布
- 附导演工作流，用来协调一个可玩里程碑的多 agent 分工
- 60 条评审问题不装 agent 也能直接当清单用，附行为评估与离线测试

## 适合场景
- 用编码 agent 做独立游戏，需要定 demo 范围、查移动抖动等手感问题或做发布前评审时

## 安装/使用
克隆仓库后把需要的技能文件夹从 skills/ 复制到游戏项目的 .agents/skills/（Codex）或 .claude/skills/（Claude Code），也可跑可选的本地安装器 `python tools/install.py --agent codex --project "../my-game" gamedev-craft-audit`，需 Python 3.12 以上。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，248 Stars，skills、docs、tools、tests 目录齐全，README 内容充实，游戏截图另有单独条款。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`游戏开发` `Agent Skills` `独立游戏` `开源`
