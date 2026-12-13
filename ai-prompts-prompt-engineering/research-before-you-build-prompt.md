# research-before-you-build-prompt ｜ AI 写不出功能时换个思路：先调研别人怎么实现

## 来源
- [X: @henrik404](https://x.com/henrik404/status/2128518053453234384)

## 功能描述
AI 硬写写不出某个功能时，别让它从零死磕，先让它去 GitHub、CodePen、组件库调研别人怎么实现的（帖子是葡语，提示词是英文）。完整英文提示词如下：

> Stop trying to brute-force this from scratch. Step back and research how people have already built this:
>
> Search broadly: GitHub repos, CodePen, component libraries (shadcn, Radix, Motion), design galleries (Mobbin, Awwwards), Figma/Framer community files, and forums. Don't stop at official docs or the most popular package. Search beyond English: translate the core keywords and search in Chinese, Japanese, Korean, Russian, etc. Many niche UI tricks and animation workarounds only exist on non-English blogs and repos. Look across stacks: if the best implementation is in vanilla JS, another framework, Swift, or Flutter, study how it works and port the logic to our stack. Compare the top 2–3 options (visual fidelity, performance, accessibility, bundle size) and decide whether to install a library or adapt the core logic into our code. Implement it following our design system, then verify it visually against the reference: all states (hover, focus, loading, empty, error), mobile, keyboard navigation, and reduced motion.

## 适合场景
- AI 反复写不出某个功能、卡在实现细节时
- 找现成实现参考：组件库、设计画廊、非英文博客里的冷门技巧

## 收录笔记
X 原帖已于 2026-12-04 直接打开核验，提示词全文与 2026-12-04 Grok 日报引文一致。来源为 2026-12-04 Grok 日报。（收录于 2026-12-04）

## 分类标签
`提示词` `编程` `调研` `实现思路` `英文提示词`
