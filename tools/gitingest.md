# gitingest ｜ Gitingest：GitHub 链接改一个词，整个仓库变成喂 AI 的文本

## 仓库 / 官网
- [GitHub: coderamp-labs/gitingest](https://github.com/coderamp-labs/gitingest)（MIT）
- [官网: gitingest.com](https://gitingest.com)
- [PyPI: gitingest](https://pypi.org/project/gitingest/)

## 功能描述
把任意 Git 仓库转成适合喂 LLM 的文本摘要：目录结构、全部文件内容和预估 token 数一并给出，直接粘进任何 AI 聊天里问代码。用法原文：

> Simply replace "hub" with "ingest" in a GitHub URL

## 核心特性
- 网页版零安装：github.com 改成 gitingest.com 即得文本摘要
- CLI / Python 包：`pip install gitingest`，支持本地目录、子目录、私有仓库（配 GitHub PAT）
- 有 Chrome / Firefox 浏览器扩展

## 适合场景
- 想把一个开源仓库整包喂给 AI 问结构、改代码时
- 评估仓库体量（token 数）再决定要不要全量喂入时

## 安装/使用
网页：把仓库 URL 里的 `hub` 换成 `ingest` 打开；或 `pip install gitingest` 后 `gitingest <仓库URL或本地路径>`，默认写出 digest.txt。

## 收录笔记
已于 2026-12-12 通过搜索核验：coderamp-labs/gitingest，MIT，官网 gitingest.com，PyPI 有包，README 与日报描述一致（改 hub 为 ingest、目录+内容+token 预估）。X 原帖无法直接打开（x.com 被策略拦截），收录以仓库实况为准。来源为 2026-12-12 Grok 日报（X: @DailyDoseOfDS_）。（收录于 2026-12-12）

## 分类标签
`工具` `GitHub` `LLM` `代码上下文` `开源`
