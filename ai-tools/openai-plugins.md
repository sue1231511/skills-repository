# openai-plugins ｜ OpenAI 官方 Codex 插件示例集：Figma、Notion、iOS/macOS/Web 应用等插件包

## 仓库 / 官网
- [GitHub: openai/plugins](https://github.com/openai/plugins)（无许可证，12355 Stars）

## 功能描述
这是 OpenAI 官方维护的 Codex 插件示例集，每个插件放在 plugins/<name>/ 下，带必需的 .codex-plugin/plugin.json 清单，并可附带 skills、.app.json、.mcp.json、插件级 agents、commands、hooks.json 和 assets 等配套文件。默认 marketplace 在 .agents/plugins/marketplace.json，API key 登录用户另有 .agents/plugins/api_marketplace.json。仓库里较丰富的示例包括 figma（use_figma、Code to Canvas、Code Connect 与设计系统规则）、notion（规划、研究、会议与知识沉淀）、build-ios-apps、build-macos-apps、build-web-apps、expo，以及 netlify、remotion、google-slides 等技能与 MCP 配套的插件包。

## 核心特性
- 官方精选的 Codex 插件示例，结构可直接当作自写插件的模板
- 每个插件自带 manifest，可组合 skills、MCP、agents、commands 与 hooks
- 覆盖设计、知识管理、移动与 Web 开发、部署等常见工作流

## 适合场景
- 给 Codex 装现成插件，或照着官方结构自己写插件时

## 安装/使用
通过 Codex 的插件 marketplace 浏览安装；默认 marketplace 清单在仓库的 .agents/plugins/marketplace.json，API key 登录走 .agents/plugins/api_marketplace.json。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，无许可证（仓库内无 LICENSE 文件，审卷亦标注无许可证，收录时如实注明），12355 Stars，README 说明了插件结构与代表性示例。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`Codex` `插件` `OpenAI` `MCP`
