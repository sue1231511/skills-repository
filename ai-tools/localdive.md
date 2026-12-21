# localdive ｜ 全本地语音电脑助手：说话下任务，它用本地模型看屏幕、指位置、点鼠标

## 仓库 / 官网
- [GitHub: EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive)（Apache-2.0，518 Stars）

## 功能描述
localdive 是一个完全本地运行的语音电脑助手，号称 OpenAI Skydive 的免费开源替代：它常驻后台持续聆听，用跑在自己机器上的模型听懂指令、开口回答、指出屏幕上的控件并实际点击操作，支持 macOS、Windows 与 Linux。它有两种工作模式，Do 模式直接执行任务（点击、输入、滚动、拖拽、打开应用、按键），Show me 模式只指位置画圈讲解、绝不点击；同时它还是一个本地 MCP server，能给 Claude、Cursor、Codex、Hermes Agent 等 MCP 客户端提供本地的屏幕、输入与语音工具。

## 核心特性
- 全本地：屏幕与音频不出本机，默认模型跑在 Ollama 上
- 持续聆听、可打断、可中途纠正，回复可显示也可语音播报
- 决策模型一次前向打分选动作，置信度不够时先问用户再动手
- 模型分 tiny / balanced / max 等档位，8GB 内存的机器也能跑小档
- 提供 MCP server 与 Hermes Agent 插件，别的 agent 也能借它的手眼

## 适合场景
- 想要一个不把屏幕和语音送上云、能真正操作电脑的语音助手时

## 安装/使用
先装 Ollama 0.12.11 或更新，再用 npx localdive 直接运行，或 npm install -g localdive 全局安装（macOS/Linux 也可 brew，Windows 可 Scoop）；首次运行 localdive setup 按硬件选模型档位并下载，localdive up 启动常驻助手。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，Apache-2.0，518 Stars，README 内容充实，含安装、模型档位、MCP 接入与安全隐私说明。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`本地 AI` `语音助手` `电脑操作` `MCP` `开源`
