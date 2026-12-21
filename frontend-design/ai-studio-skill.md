# ai-studio-skill ｜ Scrolltide AI Studio：滚动驱动的电影感落地页技能

## 仓库 / 官网
- [GitHub: scrolltide/ai-studio-skill](https://github.com/scrolltide/ai-studio-skill)（许可证 Other，技能指令部分 MIT，1669 Stars）

## 功能描述
这是 Scrolltide 出的免费 Claude 技能，专门做一滚动就有戏的网站，比如滚动播放的影片、多层视差和自绘路径。它不是凭空描述效果，而是从真实上线作品的完整源码出发改，改完还要在桌面和手机上按滚动检查点逐段截图核对。

## 核心特性
- 内置 9 个免费成品的完整源码：481 帧滚动影片橱窗、六层视差探险站、可拉伸 WebGL 脸等
- house-style.md 是从 317 个已发布作品里量出来的配色、字体、形状与滚动长度规范
- patterns/ 提供滚动主循环、帧序列影片、分层舞台、自绘路径等可直接用的原生代码
- 检查点截图脚本会揪出滚到一半不动的卡死场景，也可只生成给 Lovable、v0 等工具的提示词

## 适合场景
- 做落地页、作品集首屏或品牌站，想要一个滚动表演的记忆点时
- 不想从零写滚动动画，想站在成品源码上改成自己的品牌时

## 安装/使用
Claude Code 里先 `/plugin marketplace add scrolltide/ai-studio-skill`，再 `/plugin install ai-studio@scrolltide`；也可把 skills/scrolltide-ai-studio 手动复制进技能目录。截图检查需在项目里装 Playwright 与 Chromium。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，1669 Stars，README 内容充实。许可证为 Other（NOASSERTION）：技能指令、house style、patterns 与脚本是 MIT，但 library 里的模板源码与素材为 Scrolltide 版权所有，可用于自己和客户的网站，模板源码不可再分发、不得当模板转售或转赠；这 9 个是免费层，完整库（370 多个模板）为付费计划。来源为 2026-12-20 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`滚动动画` `落地页` `视差` `Claude Code` `前端设计`
