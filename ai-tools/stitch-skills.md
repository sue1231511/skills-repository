# stitch-skills ｜ Google 开源 Stitch Skills：让 Claude Code、Cursor、Codex 直接调用 Google Stitch 的设计能力

## 仓库
- [GitHub: google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)（Apache-2.0，12,332 Stars）

## 功能描述
让 Claude Code、Cursor、Codex 直接调用 Google Stitch 的设计能力，治“AI 写的界面总差点意思”。

16 个 Agent Skills 分属 3 个插件包：stitch-design（生成设计、管理设计系统、提取 DESIGN.md 等 6 个）、stitch-build（转 React / React Native / shadcn-ui 等 5 个）、stitch-utilities（提示词增强、设计品味校验、建站循环等 5 个），均遵循 Agent Skills 开放标准。

## 安装
```bash
# Claude Code：装进当前项目
npx plugins add google-labs-code/stitch-skills --scope project --target claude-code

# Cursor：装进当前工作区
npx plugins add google-labs-code/stitch-skills --scope workspace --target cursor

# Codex：注册插件市场
codex plugin marketplace add google-labs-code/stitch-skills --ref main \
  --sparse .agents/plugins \
  --sparse plugins/stitch-design \
  --sparse plugins/stitch-build \
  --sparse plugins/stitch-utilities
```

前置条件：须先配置好 Stitch MCP 服务器。

## 收录笔记
Apache-2.0 开源许可；GitHub 页面已直接核验（12,332 Stars，1,514 Forks，2026-01-16 创建）。帖子说本周 GitHub 周榜第二、近 1.2 万星，与核验到的星数一致。非 Google 官方正式支持产品，仓库自注不参与 Google 开源漏洞奖励计划。（收录于 2026-11-24，链接与仓库内容已核验）

## 分类标签
`AI工具` `Agent Skills` `设计` `Stitch` `Claude Code`
