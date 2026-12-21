# flyer-carousel ｜ Flyer Carousel：在智能体里设计传单与社媒轮播图并导出

## 仓库 / 官网
- [GitHub: KyaniteHQ/flyer-carousel](https://github.com/KyaniteHQ/flyer-carousel)（MIT，3 Stars）

## 功能描述
这是一个在 Claude Code、Codex 或普通聊天里设计传单和社交媒体轮播图的技能。它先出分镜稿让你逐页审，改到满意再导出 PNG 和 PDF，没有生图工具时智能体也能用代码画插图顶上。

## 核心特性
- 分镜先行：整套图先以 storyboard 形式预览，逐页提修改或整套批准再导出
- 支持 guided 逐阶段审和 autonomous 直接看完整候选两种节奏，文案改动与付费调用由你控制
- 可保存品牌规则，也可把某一页重排成故事尺寸且保持已批准文案不变
- 聊天版提供完整与精简两份提示词，粘贴进任意聊天即可用

## 适合场景
- 做 Instagram 轮播图、活动传单或产品介绍图组时
- 想先审版式和文案、确认后再批量出图时

## 安装/使用
运行 `npx skills add KyaniteHQ/flyer-carousel --skill flyer-carousel`，或用 Claude Code 原生插件方式安装。设计与审稿不需要生图 API key；PNG 与 PDF 导出需 Node.js 22+、Chromium 和一次性渲染器设置，可让智能体代办。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，3 Stars，含 skills/flyer-carousel、模板与示例，README 内容充实。来源为 2026-12-20 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`轮播图` `传单` `社媒设计` `Agent Skill` `开源`
