# owlr-ai ｜ 在 VS Code 里实时看 Claude Code 与 Codex 改代码，并生成项目结构地图

## 仓库 / 官网
- [GitHub: JJordan0C/owlr-ai](https://github.com/JJordan0C/owlr-ai)（MIT，1037 Stars）

## 功能描述
owlr 是一个 VS Code 扩展，让你实时看着 Claude Code、Codex 和 Gemini 在编辑器里干活：agent 读哪个文件就打开到对应行，编辑以带 agent 名字的光标逐字回放，shell 命令在可见的终端标签里运行。它还从仓库生成一张本地的项目结构地图（组件、页面、HTTP 路由、数据库表与它们之间的调用关系），agent 工作时地图上会点亮它读过和改过的卡片，每条 prompt 的改动按组汇总成结构 diff 供复查。扫描、快照与 diff 都在本地运行，agent hooks 只通过 127.0.0.1 与编辑器通信。

## 核心特性
- 编辑实时回放：Follow 设为 Auto 后文件自动打开，改动逐字呈现，可暂停、加速或跳到结果
- Project Map：本地生成组件、页面、路由、数据表的结构图，Live Impact 标出 agent 触碰与可能受影响的部分
- 每条 prompt 一组变更记录，关联到对应 commit，附结构层面的增删汇总
- owlr run 把 agent 的 shell 命令放到可见终端执行并回传退出码
- 支持 VS Code、Cursor、Antigravity IDE，Windsurf 与 VSCodium 走 Open VSX

## 适合场景
- 用编码 agent 改大项目时，想看清它到底读了什么、改了什么、影响到哪时

## 安装/使用
从 VS Code Marketplace 装 Owlr AI 扩展（或 code --install-extension JJordan0C.owlr），打开受信任的项目后选 Install & Set Up Agents，它会装 owlr CLI 并运行 owlr init 给所选 agent 加 hooks 与 skill；再运行 Owlr AI: Scan Project 生成地图，状态栏切到 Auto 即可跟随。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，1037 Stars，README 内容充实，有完整的快速上手、CLI 说明与文档目录。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`Claude Code` `Codex` `VS Code` `开发工具` `开源`
