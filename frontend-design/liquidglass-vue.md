# liquidglass-vue ｜ LiquidGlass-Vue：Vue 3 液态玻璃组件库，WebGL2 实时折射加弹簧交互

## 仓库 / 官网
- [GitHub: TuDouPn/LiquidGlass-Vue](https://github.com/TuDouPn/LiquidGlass-Vue)（MIT，98 Stars）

## 功能描述
LiquidGlass-Vue 是为 Vue 3 打造的液态玻璃组件库，玻璃表面会实时折射背后的颜色和图案，边缘带有高光和轻微色散，交互带弹簧动效。项目包含 25 个组件与扫幕页面转场，覆盖操作、展示、表单、反馈等类别，并附带交互演示、源码和 API 说明的中英文文档站。渲染依赖 WebGL2 做背景折射，浏览器不支持时自动回退为 CSS 磨砂样式，动态背景可开 live 持续采样。

## 核心特性
- 25 个组件：GlassButton、GlassTabBar、GlassCard、GlassInput、GlassSlider、GlassSwitch、GlassSheet、GlassDialog 等
- WebGL2 实时折射加色散，弹簧驱动的按压与拖拽反馈
- sweepPage 与 sweepFrom 扫幕转场，基于 View Transition API
- 内置样式与 TypeScript 类型声明，按需导入，附玻璃实验室可调折射、色散、磨砂参数
- 是上游 Liquid Glass UI 的 Vue 3 移植版，保留上游版权与许可

## 适合场景
- Vue 3 项目想做苹果式液态玻璃界面，又要真实折射而不是一层毛玻璃时

## 安装/使用
适用于 Vue 3.5 项目：npm install @thegw/liquidglass-vue，在应用入口引入一次 @thegw/liquidglass-vue/style.css，再在单文件组件中按需导入组件；本地预览文档站需 Node.js 22.12 或更高，克隆后 npm ci 再 npm run dev。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT（随源码保留上游许可），98 Stars，README 内容充实，含组件一览、安装示例与兼容性说明。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`Vue` `液态玻璃` `UI 组件` `WebGL` `开源`
