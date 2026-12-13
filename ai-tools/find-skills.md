# find-skills ｜ Find Skills：Vercel 开源的“找技能的技能”，让 AI 按任务自己搜合适的 Skill

## 仓库 / 官网
- [GitHub: vercel-labs/skills](https://github.com/vercel-labs/skills)（MIT，find-skills 为其中一个 Skill）

## 功能描述
Vercel 开源的“找技能的技能”，让 AI 按任务自己去搜合适的 Skill。装上后，遇到缺少专业能力的任务时，AI 会优先搜索合适的 Skills，检查其来源和安全性，再安装使用。作者给的安装提示词：

> 帮我安装 Find Skills：`npx skills add vercel-labs/skills --skill find-skills`。以后遇到缺少专业能力的任务时，优先搜索合适的 Skills，检查其来源和安全性，再安装使用

## 核心特性
- 按任务自动搜索开放生态里的 Skill，不用人工一个个找
- 内置来源与安全性检查流程，装前先验来源
- 属于 Vercel Skills CLI（`npx skills`）生态，支持 Claude Code、Cursor、Codex 等

## 适合场景
- 想让 AI 自己找技能补能力：装一个 find-skills 当入口
- 用 Claude Code / Cursor / Codex 等编程助手时扩展专业能力

## 安装/使用
`npx skills add vercel-labs/skills --skill find-skills`（需 Node.js 22.20+）。

## 收录笔记
GitHub 仓库页与多家第三方资料站外核验：vercel-labs/skills 为 Vercel 开源的 Skills CLI 仓库，MIT，find-skills 为其中 Skill，安装命令与日报描述对得上。来源为 2026-12-08 Grok 日报（X: @goan999999）。（收录于 2026-12-08）

## 分类标签
`AI工具` `Skill` `Claude Code` `Vercel` `开源`
