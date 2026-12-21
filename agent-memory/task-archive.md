# task-archive ｜ task-archive：给智能体的持久任务记忆，里程碑自动存档

## 仓库 / 官网
- [GitHub: ichenpipi/task-archive](https://github.com/ichenpipi/task-archive)（MIT，13 Stars）

## 功能描述
task-archive 给 AI 智能体一份持久的任务记忆，在每个自然里程碑把计划、决策和验证证据存进本地的 .agent-archive 文件夹。这样新会话甚至换一个客户端打开同一工作区，也能从上次停下的地方接着干，不用你重新交代背景。

## 核心特性
- 像游戏自动存档：计划定稿、评审意见处理完、检查通过或死路被排除时就落盘
- 插件版在会话启动时自动注入未完成任务的简短摘要，没有存档时静默退出、零 token 开销
- 全部是本地 Markdown 与 JSON，跨 Antigravity、Claude Code、Codex、Cursor 通用，模板支持 10 种语言
- 内置 doctor 健康检查，查失效链接、临时路径、过期任务并可安全修复

## 适合场景
- 多阶段长任务经常被打断、换会话或换工具继续时
- 不想靠上下文压缩和全局记忆硬撑任务细节时

## 安装/使用
需 Python 3.8+，零第三方依赖。推荐装完整插件版以获得启动自动召回，Claude Code 可把本仓库加为插件市场后安装；轻量版运行 `npx skills add https://github.com/ichenpipi/task-archive --skill task-archive`，或把 skills/task-archive 复制进客户端技能目录。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，13 Stars，含 skills/task-archive 与多客户端插件配置，README 内容充实。来源为 2026-12-20 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`任务记忆` `跨会话交接` `Agent Skill` `Claude Code` `开源`
