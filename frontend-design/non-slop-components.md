# non-slop-components ｜ 给编码 agent 的去 AI 味 UI 组件挑选与适配方法技能

## 仓库 / 官网
- [GitHub: Arthur-Bressan/non-slop-components](https://github.com/Arthur-Bressan/non-slop-components)（MIT，14 Stars）

## 功能描述
non-slop-components 是一个面向 Claude Code、Codex 和 Cursor 的 agent skill，用策展目录加方法论的方式帮编码 agent 挑选 UI 组件、把组件适配到项目自己的品牌上，并逐个决定组件在移动端与桌面端的响应式行为。它的目录按决策类型拆成八份指南，覆盖导航模式、组件库、基础原语、落地页区块、动效词汇、灵感来源、样机和 DESIGN.md，号称收录 120 多个组件条目并标注许可证与基础约束。

## 核心特性
- 先读项目 DESIGN.md、优先复用项目已有组件，目录只在有缺口时才打开
- 写代码前先定响应式行为，在约 390px 与桌面宽度分别验证
- 组件搬入后必须换成项目自己的颜色、圆角和字体 token，动效有 120 到 320 毫秒的预算
- 附 DESIGN.md 模板，项目没有设计规则时可从模板起步

## 适合场景
- 让编码 agent 做界面又不想得到紫蓝渐变、玻璃卡片那套默认 AI 味时

## 安装/使用
`npx skills add Arthur-Bressan/non-slop-components`；Claude Code 里也可先 `/plugin marketplace add Arthur-Bressan/non-slop-components` 再 `/plugin install non-slop-components`。装好后让 agent 用 non-slop-components 构建或评审一个页面。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，14 Stars，skills/non-slop-components 下有真实技能与 references 指南，内容充实，目录条目为第三方链接时逐条标注许可证提醒。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`UI组件` `去AI味` `Claude Code` `开源`
