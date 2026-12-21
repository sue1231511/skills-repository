# imap-mail-mcp ｜ IMAP Mail MCP：把任意 IMAP 邮箱接给 Claude 与 ChatGPT

## 仓库 / 官网
- [GitHub: vectorlens/imap-mail-mcp](https://github.com/vectorlens/imap-mail-mcp)（AGPL-3.0，团队版为商业 ee 许可，0 Stars）

## 功能描述
这是一个邮件 MCP 服务器，把任意 IMAP 邮箱接给 Claude 和 ChatGPT，用大白话就能问这周哪些邮件要回、上个月来了哪些发票。它能搜邮件、读整条往来和附件、把回复草稿存进邮箱，发送、移动、删除等改动都要先预览并经你批准才执行。

## 核心特性
- 三种用法：官方托管连接器、自家邮件服务器上的 Plesk 扩展或 Docker、任意服务器的远程模式
- 附件文本抽取覆盖 PDF、Word、Excel、CSV 等，且在无密钥的受限进程里完成
- 邮件内容以隔离标记喂给模型，隐藏文本与不可见字符会被剥掉，读信不标记已读
- 每次工具调用写审计日志，连接撤销或改密码即断开

## 适合场景
- 邮箱在主机商、cPanel、Plesk 或自建服务器上，想让 AI 帮忙管邮件时
- 公司邮箱想自托管接入，又要求发送类动作必须人工批准时

## 安装/使用
单邮箱可直接把官方托管地址加为 Claude 或 ChatGPT 连接器并用邮箱登录；自托管走 Docker 镜像或 Plesk 扩展，远程模式用 MAILMCP_MODE=remote。微软邮箱与 Proton Mail 不支持，Gmail 需应用专用密码。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，README、源码、测试与部署目录齐全，内容充实。特别标注：核验时为 0 星、仅 1 个提交，项目很新且未经社区检验；许可证为 AGPL-3.0，但 src/imap_mail_mcp/ee/ 下的团队版（共享邮箱与审批）是商业 ee 许可，需付费密钥才启用。来源为 2026-12-20 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`邮件` `IMAP` `MCP` `自托管` `开源`
