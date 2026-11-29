# comfyui-reavideobreakdown ｜ ComfyUI 视频拆镜节点：把参考视频按镜头拆开、逐镜生成视频提示词

## 仓库
- [GitHub: benjiyaya/ComfyUI-ReaVideoBreakdown](https://github.com/benjiyaya/ComfyUI-ReaVideoBreakdown)（MIT，151 Stars，2026-11-22 发布）

## 功能描述
ComfyUI 自定义节点：导入参考视频，自动识别镜头切换、实测运镜（光流测平移/变焦、区分固定/平滑/手持），再用 ComfyUI 原生 VLM 文本编码器逐镜头生成视频提示词，复刻爆款不用一帧帧暂停。输出 VIDEO.md 风格报告、结构化 JSON 和每镜头的即用提示词；另有第二个节点，可把拆镜结果加参考图改写成一整条 MiniMax H3 Ref2VA 提示词。

## 核心特性
- 节点 1 Video Breakdown：按镜头切分视频，每镜头给出制作方式（实拍/AI 视频/3D 渲染/代码动效等）、画面内容（主体、场景、光线、色彩、风格）、实测运镜数据（平移 px/s、变焦 %/s）、一条即用文生视频提示词
- 镜头检测用 HSV 直方图 + 像素差自适应阈值，运镜用 Lucas–Kanade 光流 + RANSAC 拟合实测，不是猜的
- 输出 VIDEO.md 报告、breakdown_json、逐镜头 prompts、摘要和每镜头首帧预览
- 节点 2 VideoPrompt Mod With References：接节点 1 的 JSON、最多 9 张参考图和一句话改写指令，输出 MiniMax H3 六段式 Ref2VA 提示词
- 报告和提示词支持中英文（`language: zh`）
- 仅依赖 numpy 与 opencv-python-headless，VLM 走 ComfyUI 原生 CLIPLoader（如 qwen_image、joyimage、qwen3vl、minimax），普通 SD CLIP 看不了图会告警

## 适合场景
- 复刻参考视频的分镜、运镜和画面：拆镜后把逐镜头提示词喂给 Wan / Kling / Veo 等视频模型
- 广告、预告片等快切视频的镜头分析
- 把整段视频改写成带参考图的 MiniMax H3 提示词

## 安装/使用
```bash
cd ComfyUI/custom_nodes
git clone https://github.com/benjiyaya/ComfyUI-ReaVideoBreakdown.git
cd ComfyUI-ReaVideoBreakdown
pip install -r requirements.txt
```
重启 ComfyUI 即可用（ComfyUI 须较新版本，节点用到原生 Text Generate V2；节点 2 须带原生 MiniMax H3 节点的版本）。仓库自带 example_workflows/rea_breakdown.json 示例工作流。

## 收录笔记
GitHub 页已于 2026-11-26 直接打开核验：公开仓库，MIT，151 Stars，创建于 2026-11-22，README、双节点说明、安装步骤与示例工作流齐全；Comfy Registry 已上架，也可走 ComfyUI Manager 安装。注意：日报里发帖人是 @superfang119，仓库作者是 benjiyaya（rea-video 思路的 ComfyUI 移植，原 CLI 项目 JuneYaooo/rea-video）。（收录于 2026-11-26）

## 分类标签
`视频` `ComfyUI` `视频拆镜` `提示词` `开源`
