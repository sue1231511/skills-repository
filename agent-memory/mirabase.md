# mirabase ｜ 开源 agent 上下文系统：版本化文件、知识库与长期记忆合一，按任务编译带引用的上下文包

## 仓库 / 官网
- [GitHub: mirabase/mirabase](https://github.com/mirabase/mirabase)（Apache-2.0，961 Stars）

## 功能描述
Mirabase 是一个开源的 AI agent 上下文系统，把版本化文件系统、可检索知识库和长期记忆放在同一份数据上，再由它的 Context Compiler 按每个任务、在 token 预算内编译出一份带引用的上下文包。Claude Code、Codex、Cursor 等 MCP 客户端共享同一个 Space，应用则通过 REST API 或 TypeScript、Python、Go SDK 接入，各有自己的权限。文件一改，从中抽取的记忆会跟着更新且每条都引用来源版本与原句，换 agent 或交接工作时下一个人从同一套文件、知识与记忆继续。

## 核心特性
- 文件系统：每次修改生成不可变版本，可 diff、可回退，支持分支
- 知识库：写入 main 的文本立即可按词检索，后台再做全文与语义索引，含表格
- 长期记忆：每条记忆引用来源版本与句子，文件变化时自动更新，被取代的事实留在历史里
- Context Compiler：一次调用返回任务所需的引用段落与记忆，官方 LoCoMo 基准称输入 token 少 82%、保留 96% 全上下文准确率
- 可自托管（Docker），也有同引擎同 API 的 Mirabase Cloud；提供从 Mem0、Zep、Letta 等迁移的工具

## 适合场景
- 多个 agent 或团队要共享同一套文件、知识与记忆，且不想让记忆和源文件脱节时

## 安装/使用
最快是连 Mirabase Cloud：在 AI 工具里按官网指引接入，或注册拿 API key 走 REST API 与 SDK；自托管需要 Docker（6GiB 内存、12GB 磁盘），可让 agent 按 README 的 starter 帮忙装，或跑官方 installer、单容器快速体验。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，Apache-2.0，961 Stars，README 内容非常充实，含基准数据、快速上手、集成与部署说明。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`Agent 记忆` `上下文工程` `MCP` `知识库` `开源`
