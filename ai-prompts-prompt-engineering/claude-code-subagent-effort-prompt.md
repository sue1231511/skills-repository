# Claude Code 子 Agent 按活分配 effort 的配置提示词 ｜ 规划 high、干活 medium、检查 low

## 来源
- [X: @shirahareads](https://x.com/shirahareads/status/2127796912518582396)

## 功能描述
Claude Code 的 effort 现在可以按子 Agent 单独设置，别再让每个 Agent 都跑满格：主会话保持 high，规划用 high、干活用 medium、检查用 low。

分工树（原帖照抄）：

> Opus 5.5 on high runs the main session
> planner (Opus 5.5, effort: high) writes the plan and the done list
> builder (Sonnet 5.5, effort: medium) ships one task per worktree
> checker (Haiku 5.5, effort: low, read-only tools) runs the tests and reports
> nothing runs on max unless you ask for it in the call

坑点：如果 shell 里设了 CLAUDE_CODE_EFFORT_LEVEL，它会覆盖所有 agent 文件里的 effort 设置，先取消这个变量，否则配置不生效。

把上面这棵树和下面这段提示词一起粘贴进 Claude Code，让它自己重配：

> Rebuild my Claude Code setup around this tree:
> 1. Read the official subagents docs first. Check .claude/agents and ~/.claude/agents, draft only the roles that are missing
> 2. Set model and effort in each agent's frontmatter as in the tree. Give the checker read-only tools and the builder isolation: worktree
> 3. Find anything that overrides model or effort (settings, CLAUDE_CODE_EFFORT_LEVEL, CLAUDE.md) and report it. Change nothing there
> 4. Add one rule to CLAUDE.md: planning goes to planner, building to builder, checks to checker
> Show me every change as a diff first. No edits until I say go.

## 适合场景
- 给 Claude Code 的子 Agent 分工：规划、干活、检查各用不同 effort
- Opus 规划、Sonnet 干活、Haiku 检查的搭配

## 收录笔记
X 原帖已于 2026-12-02 直接打开核验，分工树与重配提示词全文与 2026-12-02 Grok 日报引文一致。来源为 2026-12-02 Grok 日报。（收录于 2026-12-02）

## 分类标签
`提示词` `Claude Code` `Subagent` `effort` `提示词工程`
