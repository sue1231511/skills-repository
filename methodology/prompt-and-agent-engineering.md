# prompt-and-agent-engineering ｜ 提示词工程与智能体辅助软件开发：一本实用教材加 16 项编程智能体技能

## 仓库 / 官网
- [GitHub: O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering)（Apache-2.0，1154 Stars）

## 功能描述
这是一本讲提示词工程与智能体辅助软件开发的实用教材兼参考手册，以一项功能的开发为例，从最初的需求一路讲到代码实现、独立审查与验收，读者可以把书中的项目规则、智能体技能、测试场景和代码审查提示词按自己的项目改造。书中方法另整理成 16 项编程智能体技能（如 project-onboarding 追踪陌生代码的执行路径、test-audit 找出测试会漏掉的缺陷、stabilization-review 判断能否开始下一个功能），可直接装进 Codex CLI、Claude Code 或 Kimi Code CLI 使用。教材有英、俄、西、简体中文、韩五种语言版本，均带全文搜索、概念图、可运行的 Python 练习和带解析的测验，入门路线不需要机器学习基础。

## 核心特性
- 讲清项目规则、技能与 harness 各管什么，一次给 agent 派多少活、什么时候停下来审查
- 提示词设计部分含 few-shot、ReAct、分类模板、回归检测与错误答案排查的实例
- 16 项技能是可直接复制使用的指令包，不只是书中概念
- 五个语言版本加离线版，含练习与测验，适合系统学也适合当手册查

## 适合场景
- 团队想用编程智能体加快交付、又怕省下的时间全花在返工上，想建立一套可复用的协作方法时

## 安装/使用
在线读教材（README 顶部有五种语言入口）或下载离线版；试技能则把 skills/ 下某个技能文件夹整体复制到项目对应目录（Codex 与 Kimi Code 用 .agents/skills/，Claude Code 用 .claude/skills/），新开会话后用对应命令加具体要求调用。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，Apache-2.0，1154 Stars，README 内容充实，含简体中文版完整目录与技能安装说明，仓库带 book 与 skills 目录。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`提示词工程` `智能体开发` `方法论` `教材` `开源`
