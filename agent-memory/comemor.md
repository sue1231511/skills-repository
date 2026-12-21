# comemor ｜ CoMemor：仓库级持久记忆，别让智能体把同一个错误调两遍

## 仓库 / 官网
- [GitHub: CoMemor/CoMemor](https://github.com/CoMemor/CoMemor)（GPL-3.0，90 Stars）
- [官网](https://comemor.tech)

## 功能描述
CoMemor 是一个开源 MCP 服务器，给 AI 编程智能体一份按仓库划分的持久记忆，专门记下过去命令失败的原因和确认有效的修法。同一个错误再出现时，它把当时的解法直接递回来，免得每个会话都从头排查一遍。

## 核心特性
- 记录存在仓库内的 records.jsonl，人可读、能进 git 做 diff，索引是可重建的 SQLite FTS5
- 召回先走 SHA-256 精确指纹再走词项重叠，不用向量检索，每条结果都带匹配理由
- 置信度只来自明确上报的验证结果，另有过期信号提示旧修法可能已不适用
- 落盘前做密钥脱敏，可疑记录进隔离区；服务器从不执行命令，只给策略评估
- 本地 Memory Console 面板看活动、记录、隔离与审批，零遥测、无云同步

## 适合场景
- 同一个仓库反复踩同样的构建、依赖或部署错误时
- 多个智能体或多人共用一个代码库，想共享排错经验时

## 安装/使用
需 Node.js 22.5+。运行 `npx comemor` 启动 MCP 服务器与本地面板，Claude Code 用 `claude mcp add comemor -- npx comemor` 接入，Cursor、VS Code、Windsurf 等按官网配置；再把使用规则写进项目的 AGENTS.md。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，90 Stars，源码、面板、文档与测试齐全，README 内容充实。特别标注：许可证为 GPL-3.0（徽章标 GPL-3.0-only），二次分发或改作需遵守 GPL 条款。来源为 2026-12-20 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`智能体记忆` `MCP` `排错` `Claude Code` `开源`
