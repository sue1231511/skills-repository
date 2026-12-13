# promptforge ｜ PromptForge：一句话出完整分镜的本地开源视频提示词工具

## 来源
- [X: @lis1091fu](https://x.com/lis1091fu/status/2129568577984618611)
- [GitHub: lis022892-dot/promptforge-ai](https://github.com/lis022892-dot/promptforge-ai)
- [PyPI: promptforge-video](https://pypi.org/project/promptforge-video/)

## 功能描述
作者自己做的免费开源工具，本地跑，一句话生成带分镜、剪辑点和 16 项自检的视频提示词，支持 Seedance、Kling、Veo、Sora 各家写法。本地优先、零依赖（Python 3.10+ 标准库），不联网也能用；可选接 Grok、OpenAI、Claude、Gemini、DeepSeek、OpenRouter 等模型增强分镜，无 key 时自动本地回退。

核心能力：

- 分镜生成器：一句话出带分镜、剪辑点、运镜、时间戳、音乐方向和英文旁白的分镜表，15 种类型、10 段故事节拍，支持 9:16 / 16:9 / 1:1
- 角色一致性表：一次锁定角色形象（@C01 身份锁 + 动作特征），多镜头不串样
- 16 项自检：每段生成提示词都过 16 项 lint→修复循环，`promptforge lint-prompt` 可给任意提示词打分
- 各家模型方言校验：Seedance / Kling / Veo / Sora 的时长、比例、字数上限等真实限制，超限会明确警告
- Agent Skill 安全检查：给 SKILL.md 做带评分的安全体检（0–100 分 + A–F 评级）
- MCP 服务器：10 个工具，可供 Claude Code、Cursor、Gemini CLI 等调用；也打包成 Agent Skill（`skills/promptforge/SKILL.md`）

安装/使用：

```bash
pip install promptforge-video
promptforge storyboard "一只小羊在海边看日落的治愈日常" --seconds 25 --shots 5
promptforge auto "a boy rides a bicycle carrying a girl along the sea in Japan"
```

## 适合场景
- 一句话出可直接喂给 Seedance / Kling / Veo / Sora 的分镜提示词
- 做 AI 短片、短视频前的分镜与剪辑规划
- 检查已下载的 Agent Skill 是否安全

## 收录笔记
本轮 X 原帖无法直接打开（x.com 全站 HTTP 403），仓库改走站外直接核验：GitHub 页已于 2026-12-07 直接打开核验，公开仓库，MIT，创建于 2026-12-05，2 Stars，115 次提交，README 内容充实；PyPI 同日核验，promptforge-video 1.4.1 于 2026-12-06 发布。仓库名、本地运行、16 项自检、Seedance / Kling / Veo / Sora 四家写法均与 2026-12-07 Grok 日报描述对得上。来源为 2026-12-07 Grok 日报。（收录于 2026-12-07）

## 分类标签
`AI 工具` `视频` `分镜` `提示词` `开源` `本地运行` `MCP` `Agent Skill`
