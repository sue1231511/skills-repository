# well-architected ｜ 面向关键业务软件的完整架构技能集与确定性检查 CLI

## 仓库 / 官网
- [GitHub: DrHazemAli/well-architected](https://github.com/DrHazemAli/well-architected)（MIT，199 Stars）

## 功能描述
well-architected 是一套为 AI 辅助软件开发准备的完整架构框架，包含 143 个 agent skills、57 章长篇参考、确定性检查、护栏 hooks 和一个 wa 命令行工具，覆盖系统与企业架构、领域设计、API 与消息、安全与零信任、可靠性与可观测性、多区域容灾等主题。它的做法是把每个任务路由到负责的技能，技能给出决策、取舍、失败模式和清单，能机器验证的决策再用确定性检查证明。

## 核心特性
- 143 个技能分 14 类，其中 56 个技能附带 63 项确定性检查
- wa CLI 提供项目脚手架、技能路由、检查、计划、护栏、评估与审计命令
- 护栏 hooks 可拦截疑似密钥与破坏性 shell 命令，另有内泄扫描与计划漂移检查
- 技能遵循开放的 Agent Skills 规范，可用于 Claude Code、Codex、Cursor、Copilot 等

## 适合场景
- 让编码 agent 做架构级决策、评审关键业务系统设计，或给仓库加推送前门禁时

## 安装/使用
CLI 需 Node.js 22 以上：`npm install -g well-architected-cli`，然后用 `wa create my-app --yes` 脚手架、`wa skills route` 路由任务。Claude Code 也可按分类装插件，如 `/plugin marketplace add DrHazemAli/well-architected` 后 `/plugin install software-design@well-architected`。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，199 Stars，skills、references、hooks、packages、tests 等目录齐全，README 内容充实。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`软件架构` `Agent Skills` `确定性检查` `开源`
