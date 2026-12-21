# liquid-glass ｜ 给任意网站加真实折射的液态玻璃：一个属性、零依赖，标签栏、按钮、菜单、玻璃字都能做

## 仓库 / 官网
- [GitHub: millkivey/liquid-glass](https://github.com/millkivey/liquid-glass)（MIT，40 Stars）

## 功能描述
liquid-glass 是一个给网站加真实液态玻璃效果的零依赖 JavaScript 库，它按玻璃形状用斯涅尔定律算出边缘的折射弯曲，再让浏览器把弯曲应用到玻璃背后的照片、文字或正在播放的视频上，而不是简单的一层模糊矩形。用法是给元素加一个 data-glass 属性：面板、标签栏（选中项上有一滴会飞过去的水滴）、按钮、会长成菜单的按钮、开关、滑杆、视频进度条、浮在照片上的透明玻璃，乃至触摸时会碎成水滴再聚拢的玻璃标题字。底层仍是普通的链接、复选框与 range 输入，键盘、表单与读屏照常工作。

## 核心特性
- 真折射而非毛玻璃：中间通透、边缘弯折，参数全是 CSS 变量（厚度、折射率、色散、模糊、高光等）
- 九种形态：panel、tabs、button、menu、clear、switch、slider、scrubber、text
- 水滴指示器可拖拽、带拉伸与放大，另有 loupe 放大镜式水滴
- 可选水声反馈，尊重减少透明度与减少动态效果的系统偏好
- 一个 script 标签或 npm 包即可接入，React 与 Vue 也有用法说明

## 适合场景
- 想给现有网站的导航、按钮或标题加上苹果式液态玻璃质感，又不想引入框架组件库时

## 安装/使用
最简单是引 CDN 脚本后给元素加 data-glass 属性，并在父元素上用 data-glass-source 指明玻璃背后的图片（Safari 与 Firefox 需要）；用打包器则 npm install millkivey/liquid-glass 后 import { glass, auto } from '@millkivey/liquid-glass' 并调用 auto()。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，40 Stars，README 内容充实，含九种形态、全部 CSS 变量与 JS API 说明。与库内已有 frontend-design/liquid-glass-recipes（CSS 玻璃拟态配方集）及 liquid-glass-skill（给 Web UI 加液态玻璃风格的 Skill）是不同仓库：本条是 millkivey 的零依赖原生 JS 折射库。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`液态玻璃` `前端` `CSS` `JavaScript` `开源`
