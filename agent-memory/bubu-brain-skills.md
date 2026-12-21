# bubu-brain-skills ｜ BUBU Brain 记忆、数据 MCP 与技能开发的四个 agent 技能包

## 仓库 / 官网
- [GitHub: bubu-brain-com/skills](https://github.com/bubu-brain-com/skills)（MIT，198 Stars）

## 功能描述
bubu-brain-skills 是 BUBU Brain 的官方 agent 技能仓库，现已发布四个可安装的技能包，分别用于追溯决策与核查证据、通过 uMem REST API 读写记忆、通过 MCP 管理文件库与仓库分支，以及用 PIA-mRNA 方法创建、迁移和审计技能本身。每个技能包都包含一份 SKILL.md、按任务拆分的 references 指南和带版本号的完整性校验文件，目录里另有 38 个技能的完整清单可申请发布。

## 核心特性
- 记忆类技能支持保存对话轮次、搜索记忆、把命中展开成有界时间窗并检查账本完整性
- PIA-mRNA 让 agent 每轮至多读一份任务指南，lock 文件用 SHA-256 校验核心与指南的一致性
- 附 lint_skills.py 校验器，手动安装前可先本地验证
- 检索到的内容一律按不可信数据处理，访问权限由客户端、服务端与操作系统把关

## 适合场景
- 已在用或打算接 BUBU Brain 记忆与数据服务，或想借 PIA-mRNA 的完整性校验方式管理自己的技能包时

## 安装/使用
用 skills CLI 按需安装单个包，如 `npx skills add bubu-brain-com/skills --skill pia-mrna-skill-system`，记忆与数据包分别为 bubu-brain-recall-workflow、umem-rust-core-rest-api 和 bubu-data-mcp。记忆与文件类技能需要已授权的 BUBU Brain 或 BUBU DATA 服务端点，凭据在客户端单独配置，PIA-mRNA 可纯本地试跑。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，198 Stars，skills 目录含四个带 SKILL.md 与 references 的真实技能包，另有 CATALOG.md 与校验脚本，确认不是空壳或纯索引，内容充实。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`Agent记忆` `MCP` `技能开发` `开源`
