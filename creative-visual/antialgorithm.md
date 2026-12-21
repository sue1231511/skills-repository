# antialgorithm ｜ antialgorithm：逼模型避开第一个最平庸的创意选择

## 仓库 / 官网
- [GitHub: mankidev/antialgorithm](https://github.com/mankidev/antialgorithm)（MIT，1946 Stars）

## 功能描述
这是一个面向创意工作的智能体技能，专门对付模型一上来就给的最平均、最安全的那个选择。它先让模型把自己的第一选择说出来，再要求它基于项目本身的理由主动偏离这个选择，适用于起名、故事、游戏点子、海报和 UI。

## 核心特性
- seed.py 随机摇一个出发点：视觉种子给制作方法、配色、版式与尺度，文本种子给声音与语域
- moves.py 记录每次偏离默认的招式，下次先读日志避免重复用同一招
- rough.py 把 SVG 的直线和间距抖出手工感，check.py 渲染后查溢出、低对比和字太小
- 可改成按需触发模式，只在点名时才加载，不影响日常回答

## 适合场景
- 起名、想点子、做海报或定视觉风格时，总觉得 AI 给的方案太套路
- 想要同一提示词每次跑出不一样的出发点时

## 安装/使用
运行 `npx skills add mankidev/antialgorithm`，或克隆进智能体的技能目录；Claude Code 也可按插件安装。脚本需 Python 3，check.py 另需 numpy、Pillow 与 rsvg-convert 或 cairosvg。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，1946 Stars，根目录有 SKILL.md 与 visuals.md，README 和脚本说明充实。来源为 2026-12-20 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`创意` `反套路` `海报` `起名` `Agent Skill` `开源`
