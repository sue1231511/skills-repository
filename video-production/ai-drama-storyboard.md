# ai-drama-storyboard ｜ AI 漫剧分镜运镜 Skill：讲故事，自动拆节拍、推分镜、出视频提示词

## 仓库 / 官网
- [GitHub: aehyok/Skills](https://github.com/aehyok/Skills)（MIT，5 Stars，创建于 2026-02-08）
- [X: @MinLiBuilds（原帖）](https://x.com/MinLiBuilds/status/2127772199864205612)

## 功能描述
AI 漫剧分镜运镜开源 Skill：整理了几十种漫剧常用分镜和镜头场景，把故事丢给 Agent，它帮你选景别、运镜并写视频提示词。讲一个故事，自动按叙事功能拆成节拍，每一拍从内置的 90 条导演级分镜里推荐 2～3 个候选镜头，挑完后输出可以直接交给图像或视频模型的分镜提示词。不懂导演语言、不懂摄影也能上手，从故事到分镜、再到视频生成，把专业的影视创作经验封装成 Skill。

## 核心特性
- 90 条导演级分镜库：内置 shot-library.md，按叙事功能拆节拍推荐
- 角色卡与场景卡：先建角色卡和场景卡，保证每个镜头里人物、场景前后一致
- A/B/C 候选 + 推荐：每拍给候选镜头并附一句理由和推荐，换场景处额外推荐转场镜头
- 输出即用：输出视频提示词和首帧图提示词，保留原分镜的景别、运镜和约束，只替换角色与场景

## 适合场景
- 做 AI 漫剧：把故事变成带分镜、运镜的视频提示词
- 不懂导演语言时，让 Agent 辅助选景别和运镜

## 安装/使用
仓库为个人 Claude Code / Agent Skills 合集，每个目录是一个独立的 Skill（入口为 SKILL.md），取 ai-drama-storyboard 目录使用；分镜库见 ai-drama-storyboard/references/shot-library.md。按仓库 README 的说明使用。

## 收录笔记
GitHub 页已于 2026-12-02 直接打开核验：公开仓库，MIT，5 Stars，创建于 2026-02-08；ai-drama-storyboard/SKILL.md 约 4.6KB，references/shot-library.md 约 16.3KB，内容充实，按 2026-11-14 质量口径（不看星数、只看内容）收录。注意：shot-library.md 中的分镜内容整理自公众号「苏然的AI笔记」，版权归原作者所有，不在仓库 MIT 许可范围内。来源为 2026-12-02 Grok 日报。（收录于 2026-12-02）

## 分类标签
`Agent Skill` `视频` `漫剧` `分镜` `运镜` `开源`
