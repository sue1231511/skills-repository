# icon-design ｜ 给编码 agent 的产品图标技能：匹配现有图标集、修偏心、审计 SVG

## 仓库 / 官网
- [GitHub: Jaksenc/icon-design](https://github.com/Jaksenc/icon-design)（MIT）

## 功能描述
这是一个专门处理产品图标的 agent 技能，能让 agent 先看懂你应用现有的图标包与相邻 SVG，再去补齐缺失图标、修正偏心的工具栏图标、审计一整文件夹的 SVG，或从零画一整套新图标。交付前它会把图标放在文字旁边，在真实 UI 尺寸、浅色与深色背景下逐个检查效果。

## 核心特性
- 动手前先检查现有图标包与描边宽度，补的图标与原集风格一致
- 无现成风格时用干净的几何描边默认规范，16px 与 24px 两档母版
- 附带零依赖 Python 本地工具，可审计 SVG 并打开浅深色对比画廊

## 适合场景
- 应用图标缺失、风格不统一、SVG 有描边或镂空问题需要批量检查时

## 安装/使用
运行 npx skills add Jaksenc/icon-design -g 全局安装（去掉 -g 只装当前项目）；Cursor 用户也可在插件设置里粘贴仓库地址安装。

## 收录笔记
GitHub 仓库已于 2026-12-20 经 GitHub API 核验：公开仓库，根目录、README 与 LICENSE 文件均已读，内容充实，MIT 许可证。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`图标` `SVG` `设计` `Claude Code` `开源`
