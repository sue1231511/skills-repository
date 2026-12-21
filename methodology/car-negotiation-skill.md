# car-negotiation-skill ｜ 把买车谈判搬到邮件里：多家经销商竞价，只认落地价书面报价

## 仓库 / 官网
- [GitHub: IdentityCop/car-negotiation-skill](https://github.com/IdentityCop/car-negotiation-skill)（MIT）

## 功能描述
这是一个把买车当成调研与邮件行动来打的 Claude 技能，它把谈判从展厅搬到邮件里，同时向十几家经销商询价，让经销商的信息差与耗时间两大优势同时失效。技能源自一次真实购车经历并已泛化，任意品牌、车型、配置都能用，你不需要擅长谈判，只需要信息更全、且明显愿意去别家买。

## 核心特性
- 扒出厂家激励、区域政策等常被经销商冒充自家优惠的部分，并标记积压库存车
- 解码 VIN 核对配置，8 到 15 家销售经理同时邮件竞价，报价逐项记分牌跟踪
- 铁律写死：只邮件不电话、只谈落地价不谈月供、车价置换贷款分开谈、没书面不算数

## 适合场景
- 准备买车，想避开展厅拉锯、用书面竞价拿到真实低价时

## 安装/使用
Claude.ai 或桌面版从 Releases 下载 car-negotiation-skill.skill，在设置的能力与技能里上传；Claude Code 则把仓库克隆到 ~/.claude/skills/car-negotiation-skill。装好后直接说想买什么车即可触发。

## 收录笔记
GitHub 仓库已于 2026-12-20 经 GitHub API 核验：公开仓库，根目录、README 与 LICENSE 文件均已读，内容充实，MIT 许可证。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`买车` `谈判` `方法论` `Claude` `开源`
