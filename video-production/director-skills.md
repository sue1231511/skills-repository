# director-skills ｜ 导演 Skill：面向 AI 视频创作的开源 Agent Skills（打戏、情绪表演、资产提示词一套）

## 仓库
- [GitHub: kangarooking/director-skills](https://github.com/kangarooking/director-skills)（MIT，315 Stars，创建于 2026-08-04）

## 功能描述
一套面向 AI 视频创作的开源 Agent Skills，每个 Skill 都是一位专项"AI 导演"，用结构化流程帮 Agent 完成从需求理解到可交付结果的创作任务。适用于 Claude Code、Codex 及其他支持 Agent Skills 开放标准的 Agent。

专治 AI 武打「挥空拳、肢体穿模」：打戏 Skill 把动作按 2–3 秒拆段，并要求写清动作因果和环境反馈。

## 核心特性
- seedance-motion-studio：品牌宣传片等需求组织为研究、创意、分镜、参考映射、生成、剪辑与验收流程（可用 · V0.1）
- travel-skill：真实素材与 AI 镜头混合制作的文旅宣传片规划、编写、审阅与修复
- travel-photo-to-video：将真实旅拍照片组织成文旅分镜，输出统一视觉母版与逐镜头首帧图生视频提示词
- cinematic-asset-prompts：从剧本提取角色、场景、道具与载具，输出中英双语视觉资产提示词
- action-fight-prompt：2–3 秒时序拆段、动作因果链、环境反馈和参考图映射，设计电影级动作打戏提示词
- emotion-performance-director：将情绪、台词与潜台词转成按时间展开的可观察微表演提示词
- miora-video-studio：WorkBuddy / Miora 视频生成的参数闸门、任务轮询、落盘核验与失败恢复

## 适合场景
- 用 Claude Code 等 Agent 做 AI 视频：分镜、打戏、情绪表演、资产提示词一次配齐
- 品牌宣传片、文旅宣传片、产品介绍、科普视频的策划与制作工作流

## 安装/使用
```bash
git clone https://github.com/kangarooking/director-skills.git
# Codex
mkdir -p ~/.codex/skills && cp -R director-skills/<skill-name> ~/.codex/skills/
# Claude Code
mkdir -p ~/.claude/skills && cp -R director-skills/<skill-name> ~/.claude/skills/
```
也可直接对 Agent 说：`帮我安装这个 skill：https://github.com/kangarooking/director-skills/tree/main/<skill-name>`。

## 收录笔记
GitHub 页已于 2026-11-28 直接打开核验：公开仓库，MIT，315 Stars，创建于 2026-08-04，7 个 Skill 均标记可用，各有真实 SKILL.md。来源为 2026-11-27 Grok 日报（X: @mylifcc 转发，原帖作者 kangarooking）。（收录于 2026-11-28）

## 分类标签
`视频` `Agent Skills` `Claude Code` `分镜` `开源`
