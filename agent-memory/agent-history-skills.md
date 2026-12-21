# agent-history-skills ｜ agent-history：跨 AI 编程工具检索本地历史会话并交接上下文

## 仓库 / 官网
- [GitHub: luo0629/agent-history-skills](https://github.com/luo0629/agent-history-skills)（MIT，8 Stars）

## 功能描述
这是一个零常驻开销、零外部依赖的技能，让你在多个 AI 编程工具之间检索本地历史会话并无缝交接上下文。换工具后只要说一句接手刚才在另一个工具里的工作，它就能定位会话、现场直读最新对话并接着开发。

## 核心特性
- 17 个以上适配器覆盖 Codex CLI、Claude Code、Cursor、Antigravity、Gemini CLI、Qoder、DeepSeek Harness 等
- 全部打包成单文件零依赖脚本，内置 SQLite FTS5 中英文与代码混合检索，不用常驻 MCP 工具占用上下文
- 交接流程自动排除当前工具、按需补读省略轮次，改代码前先核对 git 状态与磁盘现状
- 原始会话文件只读，返回前自动遮蔽常见密钥，并跳过凭据文件，历史正文做注入隔离

## 适合场景
- 在同一个项目上交替使用多个 AI 编程工具，频繁需要接力时
- 想全文搜自己以前在各个工具里讨论过的方案时

## 安装/使用
需 Node.js 22.5+。运行 `npx skills add luo0629/agent-history-skills` 一键安装，或在 Claude Code 里按插件市场方式安装，也可把 skills/agent-history 手动复制到对应工具的技能目录。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，8 Stars，含 skills/agent-history、源码与测试，中文 README 内容充实。来源为 2026-12-20 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`历史会话` `上下文交接` `Agent Skill` `Claude Code` `开源`
