# muse-xkit ｜ 免登录、免 API Key 的 X 工具包：给 AI Agent 读帖、搜帖、看趋势与中文热榜

## 仓库 / 官网
- [GitHub: Jonnyhlkw/muse-xkit](https://github.com/Jonnyhlkw/muse-xkit)（MIT，569 Stars）

## 功能描述
muse-xkit 让 AI Agent 免费只读地使用 X，不需要 X API 密钥，也不需要账号 cookie：读帖全文、看评论、扒账号时间线、关键词搜索、趋势榜、中文平台热榜等十五条命令一条一个入口，全部支持结构化 JSON 输出。每条能力背后是多通道回退链（FxEmbed、Nitter 公开实例、本地 SearXNG、Exa 语义索引、RSSHub、浏览器兜底等），哪条通道死了自动落到下一条，status 命令一键查看全部通道的死活。整个工具只用 Python 3 标准库，零依赖，并同时提供 Muse 技能包与 MCP server 两种形态。

## 核心特性
- 十五条命令：read、comments、scrape、search、trends、hot、watch、user、followers、following、batch、thread、media、search-users、status
- 搜索七腿并行合并（Nitter、SearXNG、DuckDuckGo、Startpage、Tavily、You.com、Exa），中文查询有专项召回与互动数据回填
- 通道自愈：Nitter 实例池自刷新加健康探针，失败自动换腿并标注实际通道
- 统一 JSON 信封输出，失败时 stdout 仍是可解析 JSON，方便 agent 消费
- 只读设计，带 SSRF 守卫、敏感参数剥离等安全加固与离线回归测试

## 适合场景
- 让 agent 查 X 上的帖子、评论、账号动态与热点，又不想付 X API 费用或交出账号 cookie 时

## 安装/使用
克隆到 Muse 的 custom-skills 目录即成技能包：git clone https://github.com/Jonnyhlkw/muse-xkit.git ~/workspace/custom-skills/muse-xkit，再跑 python3 ~/workspace/custom-skills/muse-xkit/scripts/xkit.py status 验证通道；也可以直接跑脚本、pip install . 装成 xkit 命令，或按 README 把 mcp/server.py 接到 Claude Code、Codex、Cursor。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，569 Stars，README 内容非常充实，含命令表、通道链、实测数据与安全说明，仓库带 SKILL.md 与 MCP server。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`X` `爬虫` `AI Agent` `MCP` `开源`
