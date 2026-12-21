# banana3-3d-poster ｜ 一张商品图或人像做成 60fps 3D 空间文字动态海报

## 仓库 / 官网
- [GitHub: maobao-ai/banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster)（MIT，215 Stars）

## 功能描述
banana3-3d-poster 是面向 Google Antigravity 的 Agent Skill，能把一张静态商品图或人像拆成原生透明图层，再排上前后穿插的商业文案，渲染成 60fps 的 3D 空间文字动态海报。它依托 Nano Banana 3 的 RGBA 拆层与 HyperFrames 渲染，主体内部像素无损贴回原图，尽量避免商品细节和人脸被 AI 重绘变形。

## 核心特性
- 按画面景深动态拆分多层原生 RGBA 透明图层，并补全被遮挡背景
- 卖点驱动的商业文案与排版，内置 50 款开源商业字体、10 大品类
- 低、中、高三档立体感强度，支持横屏、竖屏与原图画幅
- 图层自动对齐与还原度评分，问题层可单独重拆

## 适合场景
- 电商商品图做动态大片或杂志风封面时
- 人像照片做空间文字穿插的动态海报时

## 安装/使用
需 Google Antigravity 环境、Python 3.10+、Node.js 18+、HyperFrames 与 FFmpeg。按仓库 README 把 Skill 放进 Antigravity 的全局或项目 skills 目录并装好 Python 依赖，之后在对话里拖入图片并说明想要的风格即可。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，215 Stars，README 内容充实。仓库含 SKILL.md、scripts 与 references，内容与描述对得上。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`动态海报` `3D排版` `Antigravity` `Nano Banana` `开源`
