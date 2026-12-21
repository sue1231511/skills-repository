# frontend-skill ｜ Frontend skill：用你自己过去的设计反馈来做 UI

## 仓库 / 官网
- [GitHub: adamholter/frontend-skill](https://github.com/adamholter/frontend-skill)（MIT，42 Stars）

## 功能描述
这是一个做 UI 的智能体技能，动手前先读你自己过去的设计反馈，这样同一条意见不用再说第二遍。设置时它从你本机的 Claude Code 和 Codex 历史里挖出设计相关的原话，攒成你的反馈库，攒够 30 条后生成一份代表你品味的 TASTE.md，之后以你的品味为准。

## 核心特性
- 入库的每条反馈都要求原话能在你的消息里逐字找到，避免智能体自己编
- 做设计前按界面、主题和评价检索你的笔记，你讨厌或要求删掉的东西直接变成硬要求
- 自带设计日志，记住最近几次的开局方式，避免每个新项目长一个样
- 完工标准是 1440、1024、768、390 四种宽度截图都过，专查文字截断、横向滚动、按钮重叠等常见毛病

## 适合场景
- 经常让智能体做页面、又总在重复纠正同样审美问题时
- 想把散落在聊天记录里的设计偏好沉淀成可复用规则时

## 安装/使用
把仓库克隆为技能目录里的 frontend，例如 `git clone https://github.com/adamholter/frontend-skill.git ~/.claude/skills/frontend`，再让智能体按 SETUP.md 建反馈库；需 Python 3.9+。收集在本机完成，抽取走你自己的 Claude Code 或 Codex 登录额度。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，42 Stars，根目录有 SKILL.md 与 SETUP.md，README 内容充实。注意它与库内已有的 frontend-design/ai-frontend-skill-packs、frontend-design/rcs-frontend-skill 是不同仓库：本条是 adamholter 的单技能，卖点是从用户自己的历史反馈里学品味。来源为 2026-12-20 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`前端设计` `UI` `设计反馈` `Agent Skill` `开源`
