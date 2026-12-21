# maiyulao-cad ｜ 卖鱼佬看图王：不用 AutoCAD，让 AI 读、画、改、量 DWG/DXF 图纸

## 仓库 / 官网
- [GitHub: daugf2527/maiyulao-cad](https://github.com/daugf2527/maiyulao-cad)（MIT，618 Stars）

## 功能描述
Maiyulao CAD（卖鱼佬看图王）让任意 AI 工具在不装 AutoCAD 的情况下打开、读取、编辑和测量 DWG/DXF 图纸，图纸全程本地处理、从不上传。它直接读几何、图块、图层与文字里的真实数字，支持自动算量（图块计数、线长、房间净面积导出 CSV/JSON）、假尺寸审查、版本差异红线对比、DWG 批量转可检索的矢量 PDF/SVG/JPG，以及一句话文字生成 CAD 图纸；编辑永远写新文件、不覆盖原图。工具以 MCP server 或 CLI 形态接入 Claude Code、Cursor、Codex 等，约 21MB 一个小文件，支持 Windows、macOS、Linux 与安卓手机。

## 核心特性
- 无 AutoCAD、无 ODA、无授权费，MIT 可商用，完全本地离线
- 算量、查假尺寸、审图、图纸拆分、批量转 PDF 一套齐全
- 支持 GB、ISO、DIN、JIS、KS 图框、.shx 钢筋字体与天正实体
- 提供 Python、Node.js、Docker 与各平台安装包，命令行 maiyulao-cad --help 看全部功能
- README 给了精度与局限说明：施工采购前须确认单位比例，关键量建议独立复核

## 适合场景
- 手上有 DWG 图纸要看、要算量、要审图或转 PDF，又不想装几 GB 的 CAD 套件时

## 安装/使用
把 README 里的一句话安装指令粘给自己的 AI 工具，它会自行下载、配置成 MCP server 或 CLI 并自测教学；手动装则 Windows 用 PowerShell 跑 install.ps1，Linux/macOS/Termux 跑 install.sh，或从 Releases 下载对应平台包，手动 MCP 配置只需 command 填 maiyulao-cad、args 填 mcp。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，618 Stars，README 内容充实，含功能演示、安装方式与精度局限说明，仓库带 skills/maiyulao-cad。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`CAD` `DWG` `MCP` `AI 审图` `开源`
