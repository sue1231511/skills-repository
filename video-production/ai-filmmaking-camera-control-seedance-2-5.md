# ai-filmmaking-camera-control-seedance-2-5 ｜ 137 种 Seedance 2.5 电影运镜库：Three.js 预览镜头运动再生成

## 仓库 / 官网
- [GitHub: sirioberati/ai-filmmaking-camera-control-seedance-2-5](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5)（MIT，573 Stars，创建于 2026-11-07）
- [X: @ChrisSlacker](https://x.com/ChrisSlacker/status/2132280439809462480)

## 功能描述
GitHub 开源的 AI 电影运镜资源库：137 种镜头运动模板（dolly、crane、orbit、whip pan、FPV、一镜到底、动作与名场面镜头等），每种带代码、参考视频（pill clip）、现成视频提示词与 Seedance 结果。核心思路是给模型一条只有条纹「药丸」人偶的参考视频，让它只学镜头怎么走、不学人怎么动，人物与场景交给提示词和参考图。用 Three.js（Remotion 渲染）先预览镜头运动再生成，省额度。

## 核心特性
- 137 个运镜模板，各带模板代码、参考视频、提示词与结果预览，templates/INDEX.md 有全表
- 参考视频路线精确控镜；另有素描联系表路线，成本低但切镜时机约漂移半秒
- 附 cinematic-previs skill、24 个场景参考、方法文档与 Tein MCP/API 接入说明
- 生成走 Tein 的 Seedance 2.5，需自备 Tein 账号与 API key，仓库不存 key

## 适合场景
- 用 Seedance 做 AI 短片、想精确控制运镜而不是靠模型猜时
- 先选运镜再生成，少烧废片额度

## 安装/使用
需 Node 22.12+ 与 ffmpeg：进 engine/cinematic 执行 npm install，再用 tools/render-pill.sh 渲染某个模板的参考视频；生成按 docs/tein-endpoint.md 接 Tein 的 Seedance 2.5。gallery/index.html 可直接打开看画廊，无需安装。

## 收录笔记
GitHub 页已于 2026-12-14 直接打开核验：公开仓库，MIT，573 Stars，5 commits，含 templates、engine/cinematic、skills/cinematic-previs、gallery 等目录，README 与日报描述对得上。来源为 2026-12-14 Grok 日报。（收录于 2026-12-14）

## 分类标签
`视频` `运镜` `Seedance` `提示词` `开源` `Three.js`
