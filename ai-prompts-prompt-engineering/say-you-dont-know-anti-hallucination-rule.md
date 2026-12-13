# say-you-dont-know-anti-hallucination-rule ｜ 一条防胡编规则：让模型在不知道时直说不知道

## 来源
- [X: @phoenix_ykp](https://x.com/phoenix_ykp/status/2130994815311696016)

## 功能描述
短到能直接贴进 system prompt 的建议：加一条“不知道就直说不知道”的规则，再用数据答不上的问题测它。原文如下：

> Add a “say you don’t know” rule to your system prompt, then test it with questions your data can’t answer

## 核心特性
- 一句话规则：直接贴进 system prompt 即可
- 自带验证方法：用数据覆盖不到的问题测试模型是否真的会说不知道

## 适合场景
- 给 Agent 或助手写 system prompt 防胡编时
- 想快速验证模型的诚实度时：拿几个无解问题试一轮

## 安装/使用
把这条规则写进 system prompt，再准备几个数据答不上的问题测试。

## 收录笔记
本轮 X 原帖无法直接打开（x.com 全站 HTTP 403，live browser 2026-12-11 10:28–10:29 核查为 403，browser.open 报域名被策略拦截），规则原文以 2026-12-11 Grok 日报引文为准，沿用 2026-11-22 同情况做法；全库查重无重复。来源为 2026-12-11 Grok 日报。（收录于 2026-12-11）

## 分类标签
`提示词` `system prompt` `防幻觉` `技巧`
