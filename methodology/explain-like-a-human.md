# explain-like-a-human ｜ 让 AI 用人话讲清概念的六支柱讲解技能与提示词包

## 仓库 / 官网
- [GitHub: jefferyjfy/explain-like-a-human](https://github.com/jefferyjfy/explain-like-a-human)（MIT，0 Stars）

## 功能描述
explain-like-a-human 是一个可直接装进 Claude Code、Codex、Gemini、Cursor 和 ChatGPT 的讲解技能与提示词包，目的是让 AI 不再堆砌术语，而是给出通俗直觉、图示、公平的取舍对比和能运行的真实代码。它把一句口语化的中文要求拆成六个支柱，要求先讲日常心智模型、配 Mermaid 或 ASCII 图、非二元地比较选项、给出何时用哪个的决策矩阵、用真实场景和可运行代码落地，并把因果链讲透不偷工减料。

## 核心特性
- 六支柱结构加六点自检，缺图示、堆术语或走捷径就打回重写
- 附 WebSocket 与 SSE 的前后对比完整示例
- 提供英、中、日三语可直接粘贴的系统提示词
- 附零依赖校验脚本，Node 20 以上跑 npm test 即可验仓库

## 适合场景
- 学新概念、做技术选型对比，或嫌 AI 讲解太像教科书条目时

## 安装/使用
Claude Code：建好 ~/.claude/skills/explain-like-a-human 后把仓库的 SKILL.md 下载进去，Codex、Gemini、Cursor 各有对应目录的同类命令。网页版 ChatGPT、Claude 或 Gemini Gems 则直接粘贴 prompts 目录下对应语言的系统提示词。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，0 Stars，根目录含 SKILL.md、prompts、examples 与 scripts，README 内容充实。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`讲解方法` `提示词` `技术写作` `开源`
