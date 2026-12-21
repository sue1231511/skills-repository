# context-mode ｜ 本地插件把工具输出挡在上下文外，省 token 又不上传数据

## 仓库 / 官网
- [GitHub: mksglu/context-mode](https://github.com/mksglu/context-mode)（Elastic License 2.0，README 自报约 43K Stars）

## 功能描述
这是一个给编码 agent 用的免费本地插件，支持 11 种编码 agent，它把读文件、跑命令、抓网页产生的庞大工具输出留在本地沙箱与 SQLite 索引里，只把 agent 真正需要的部分放进上下文窗口。全部使用数据都留在本机、零遥测，装好后可离线工作，官方基准称大输出的中位回复体积可缩小 99.4%。

## 核心特性
- 工具输出全量存本地索引，agent 按需检索片段，长会话压缩后也能恢复
- Code Mode 让 agent 写短脚本处理数据，只有脚本打印结果进上下文
- 插件本体免费且本地运行，另有独立的托管 Gateway 服务与之区分

## 适合场景
- 编码 agent 上下文总被日志、文件与命令输出塞满，想省 token 又不想把数据交出去时

## 安装/使用
按所用 agent 在 README 的 Install 区选对应安装命令，支持 Claude Code、Codex、Gemini CLI、Qwen Code、OpenCode、Kiro、VS Code、ZCode 等；需要 Node 24.15.0 以上，Windows 另需 Git for Windows。

## 收录笔记
GitHub 仓库已于 2026-12-20 经 GitHub API 核验：公开仓库，根目录、README 与 LICENSE 文件均已读，内容充实，Elastic License 2.0（ELv2，源码可见但非 OSI 开源许可证）。星数约 43K 为 README 于 2026-12-20 自报并附 stats.json，未独立复核。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`上下文` `省token` `本地优先` `Claude Code` `源码可见`
