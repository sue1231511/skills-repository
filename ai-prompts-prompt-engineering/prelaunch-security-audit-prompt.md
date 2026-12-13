# prelaunch-security-audit-prompt ｜ 上线前安全自查提示词：让 AI 扮高级安全工程师按 OWASP 逐项审代码

## 来源
- [X: @paarangatrai](https://x.com/paarangatrai/status/2128828112477815225)

## 功能描述
让 AI 扮演高级安全工程师，按 OWASP Top 10 加密钥泄露、越权、限流、支付回调、提示词注入等逐项审代码，每个问题给文件行号、严重度和修法，而且没你同意不许动代码。完整提示词如下：

> act as a senior security engineer doing a full pre-launch audit of my app. first map the whole system: every page, api route, database table, third-party service, env variable and user role. then attack it like a hacker would. check every category in the owasp top 10, plus:
>
> - secrets and api keys exposed in frontend code, logs or git history
> - auth, sessions, cookies and password reset flows
> - users accessing other users' data by changing an id
> - database rules and row level security on every table
> - input validation, file uploads and injection of any kind
> - rate limiting and abuse on sign-up, sign-in, payments and ai endpoints
> - payment and webhook verification
> - cors, security headers and https
> - ai features that can be tricked with prompt injection
> - outdated packages with known vulnerabilities
> - error messages that leak internal details
>
> for each issue: file and line, severity (critical, high, medium, low), how someone would exploit it in one sentence, and the exact fix. then list anything you couldn't check from the code alone. don't change anything until i approve.

上线前跑一遍，适合 vibe coding 出来的应用。

## 适合场景
- 应用上线前的安全自查：密钥、鉴权、越权、支付回调、提示词注入
- vibe coding 项目的代码审计，先出清单再动手修

## 收录笔记
X 原帖已于 2026-12-05 直接打开核验，提示词全文与 2026-12-05 Grok 日报引文一致。库内已有的 vibe-coding-security-audit-skill 是 umar418 的 Skill 仓库，与本条的即贴即用提示词不是同一东西。来源为 2026-12-05 Grok 日报。（收录于 2026-12-05）

## 分类标签
`提示词` `编程` `安全` `OWASP` `审计` `上线检查` `英文提示词`
