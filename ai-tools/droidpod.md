# droidpod ｜ 把闲置安卓机变成远程 MCP 服务器：一个 APK，agent 就能读屏、点按、回通知

## 仓库 / 官网
- [GitHub: HyunSeob/droidpod](https://github.com/HyunSeob/droidpod)（MIT，605 Stars）

## 功能描述
DroidPod 把一台闲置的安卓手机变成远程 MCP 服务器，只需装一个 APK，不用电脑、不用 root：MCP server 直接跑在手机里，agent 通过 HTTPS 加 OAuth 2.0 连进来，就能打开原生应用、读取屏幕内容、汇总和回复通知。手机关在 Wi-Fi 上即可，电脑可以关机；访问随时能在手机上 Pause 或 Revoke All 切断。项目还提供通知 webhook，把选定应用的新通知转发到自己的端点，做事件驱动的工作流。

## 核心特性
- 服务器跑在手机本体，经 Tailscale 的 Public Funnel 或 Tailnet Only 暴露，TLS 在手机上终止
- 读屏以紧凑文本树为主，需要时可要截图；控制权限包含点按、输入与发消息
- Sensitive App Guard 可指定受保护应用，配对走六位码加 OAuth 同意页
- 手机端可查 Recent activity，且不记录屏幕内容与输入文本
- 附带可选的 DroidPod skill，教 agent 导航屏幕、内联回复与中断恢复

## 适合场景
- 想给 agent 一台真手机去读通知、回消息、操作原生应用，又不想常开电脑挂 ADB 时

## 安装/使用
准备一台 Android 9 或更新的闲置 ARM 手机和 Tailscale 账号，从 GitHub Releases 或项目安装页装 APK，在应用内授予通知、无障碍与通知访问权限并豁免电池优化，登录 Tailscale 等状态变 LIVE 后，把手机的 MCP URL 作为远程连接器加到支持 Streamable HTTP 加 OAuth 的客户端里配对。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，605 Stars，README 内容充实，含快速上手、安全隐私与已知限制说明，仓库带 SKILL.md。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`Android` `MCP` `AI Agent` `手机自动化` `开源`
