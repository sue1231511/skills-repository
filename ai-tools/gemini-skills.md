# gemini-skills ｜ Google 官方 Gemini API 技能库，给编码 agent 补最新 API 知识

## 仓库 / 官网
- [GitHub: google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)（Apache-2.0）

## 功能描述
这是 Google 官方维护的 Gemini API 技能库，把 Gemini API、SDK 与模型交互的最新最佳实践打包成 agent skill，弥补模型训练截止带来的知识缺口。仓库含 gemini-api-dev、gemini-api-cli、gemini-embeddings-rag、gemini-live-api-dev、gemini-omni-flash-api、genie-4-live-world 等多个技能，覆盖文本与多模态生成、函数调用、结构化输出、嵌入与 RAG、实时音视频流、视频生成编辑等场景，官方评测称加装后 agent 生成正确 API 代码的比例明显提升。

## 核心特性
- 官方维护，紧跟 Gemini API 与 Python、TypeScript 双 SDK 的变化
- 技能按场景拆分：API 开发、命令行调用、RAG、Live 实时流、视频与世界生成
- 含已弃用模型的护栏提示，避免 agent 写出过时调用

## 适合场景
- 用编码 agent 开发 Gemini API 应用、怕它写出过时或错误调用时

## 安装/使用
用 Vercel skills CLI 按需安装单个技能，例如 npx skills add google-gemini/gemini-skills --skill gemini-api-dev；也支持 Context7 CLI、Antigravity 与 Claude Code 插件方式。

## 收录笔记
GitHub 仓库已于 2026-12-20 经 GitHub API 核验：公开仓库，根目录、README 与 LICENSE 文件均已读，内容充实，Apache-2.0 许可证。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`Gemini` `API` `官方技能` `开源`
