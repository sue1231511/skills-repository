# Claude Code 瘦身省 token 清单 ｜ 全局 CLAUDE.md 一行 + 十步省 token

## 来源
- [X: @EXM7777](https://x.com/EXM7777/status/2127764737677205845)

## 功能描述
Claude Code 默认很烧 token：花很多 token、话很多、速度慢。这份清单从全局 CLAUDE.md 出发，十步把 token 省下来（原文要点整理如下）：

先往全局 CLAUDE.md 里加这一行（原帖照抄）：

> always talk in ASD-STE100 simplified technical english and say only what needs to be said. report only the elements needed for me to make the right decisions, explained clearly

其余步骤：

- CLAUDE.md 控制在 200 行内，只留刚好的上下文；文件越长越容易被忽略，每 2–3 个月删掉重建一次。
- 在新会话里跑 /context，看是什么在占窗口：系统提示词、工具、记忆文件、Skill……把最大的那项去掉，重启再检查。
- 再跑 /usage，看哪个 MCP 服务器、Skill、Agent 或插件在烧 token。
- 优先用 CLI 而不是 MCP：命令行只返回你要的那几行，MCP 每次都把整个结果倒进窗口。
- 不用的 MCP 服务器关掉：输入 /mcp 关掉即可，配置里还留着，以后能再开。
- 很少用的 Skill 设为手动调用（disable-model-invocation: true），不调用就不花 token。
- "禁止事项"写进权限设置，别写在 CLAUDE.md 的句子里，长会话里会被忽略。
- 高 effort 只给规划用，其他的一律 medium 或 low。
- 到达一个检查点或上下文超过 400k 就 /clear 或 /compact。
- 把 context meter 放进状态栏（/statusline），窗口快满时能提前看到。

## 适合场景
- Claude Code 烧 token 太快、会话越跑越慢时对照瘦身
- 全局 CLAUDE.md 精简、MCP 与 Skill 的 token 排查

## 收录笔记
X 原帖已于 2026-12-02 直接打开核验，清单位与 2026-12-02 Grok 日报引文一致。来源为 2026-12-02 Grok 日报。（收录于 2026-12-02）

## 分类标签
`Token 优化` `Claude Code` `CLAUDE.md` `省 token`
