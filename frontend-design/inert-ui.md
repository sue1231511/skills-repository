# inert-ui ｜ 默认零客户端 JS 的 HTML 与 CSS UI 组件库

## 仓库 / 官网
- [GitHub: inert-ui/inert-ui](https://github.com/inert-ui/inert-ui)（MIT，11 Stars）

## 功能描述
inert-ui 是一套以 HTML 为先的交互式 UI 组件库，对话框、下拉、弹出层和选择器等组件默认不依赖客户端 JavaScript，靠现代 HTML 标准与浏览器 API 完成打开、关闭和提交。它面向服务端渲染应用，可用于 React 与 Next.js Server Components、Astro、Svelte、Solid 和 htmx，需要更强交互时再按需开启内置的 JS 行为。

## 核心特性
- 默认零客户端 JS、零依赖，关掉 JavaScript 也能交互
- 同一套组件可跨 React、Astro、Svelte、Solid 与 htmx 使用，无框架时只引一份样式表写纯 HTML
- 40 个 CSS 变量控制外观，可让 agent 把 DESIGN.md 映射到变量上
- 附带 agent skills，可用一条命令把使用规范装进编码 agent

## 适合场景
- 做以表单和服务端渲染为主的网站，想少发客户端 JS 又要完整的对话框、下拉等交互时

## 安装/使用
`npm i inert-ui`，React 里从 `inert-ui/react` 引入组件；无框架时引用 unpkg 上的样式表后直接写 HTML。给 agent 装技能：`npx -y skills add inert-ui/inert-ui`。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，11 Stars，README 与 components、css、examples、tests 等目录齐全，内容充实。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`UI组件库` `零JS` `服务端渲染` `开源`
