# openskydive ｜ 开源桌面 Agent，语音或文字指挥电脑干活

## 仓库 / 官网
- [GitHub: ThinkFlowLab/openSkydive](https://github.com/ThinkFlowLab/openSkydive)（Apache-2.0，157 Stars）

## 功能描述
openSkydive 是 OpenAI Skydive 的开源替代品，是一个支持 macOS、Windows 与 Linux 的桌面 Agent，说出或打出任务后它会自己点击和输入，跨应用把事情做完。它可以接任意模型，包括 Ollama 或 LM Studio 的本地模型，也能被 Claude Code、Codex、Cursor 等通过 MCP 驱动。

## 核心特性
- 快捷键唤出悬浮条，语音或文字下任务，步骤实时可见
- 付款、发送、删除等动作前先询问，用户动鼠标即暂停
- 一次模型调用可连做多步，官方给了与传统电脑操作 Agent 的对比
- 本地模型可选，密钥存系统钥匙串

## 适合场景
- 想让 AI 直接操作桌面应用完成重复流程时
- 给编码 Agent 接一个能点能打字的电脑操作通道时

## 安装/使用
从仓库 Releases 下载对应系统安装包，首次启动按提示授予辅助功能与屏幕录制权限并填模型密钥，或改选本地模型；安装包尚未签名，系统拦截时按 README 说明放行。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，Apache-2.0，157 Stars，README 内容充实。仓库含 Tauri 桌面端、桥接与测试，README 对权限与数据去向说明详细。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`桌面Agent` `电脑操作` `语音控制` `MCP` `开源`
