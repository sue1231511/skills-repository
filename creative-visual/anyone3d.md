# anyone3d ｜ 把一张肖像做成 Blender 里可编辑表情的 3D 头部

## 仓库 / 官网
- [GitHub: CharlieDreemur/Anyone3D](https://github.com/CharlieDreemur/Anyone3D)（MIT，370 Stars）

## 功能描述
Anyone3D 是一个 agent skill，把单张肖像照做成 Blender 里带可编辑面部绑定的 3D 头部，产出真实几何、可调的 shape keys 和连续的面部表情。它先用 GPT Image 生成微笑、闭嘴、张嘴三联表情表供人审核，再选起始网格，在 Blender 里对齐面部、分离嘴唇并建出牙齿、牙龈和舌头，最后交付可编辑的 blend 文件和五张评审渲染图。

## 核心特性
- 表情表先经人工批准才继续，闭嘴图作为默认静息姿态
- 起始网格可走可选的 Tripo、自备 GLB 或本地近似三条路线
- 交付的 Head.blend 带 smile 与 jawOpen 等滑杆，可在 Blender 里摆姿势渲染
- 附 Sam 示例场景下载与离线冒烟测试，不用个人图片和网络也能试跑

## 适合场景
- 做数字人、虚拟角色头部资产，需要在 Blender 里继续编辑表情和口型时

## 安装/使用
`git clone https://github.com/CharlieDreemur/Anyone3D.git "$HOME/.codex/skills/anyone3d"` 后在目录里 `python -m pip install -r requirements.txt`，需 Python 3.10 以上与 Blender，并把 blender 放进 PATH 或设置 BLENDER 环境变量。装好后附上肖像，用 $anyone3d 发起并等待表情表审核。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，370 Stars，根目录含 SKILL.md、scripts、references、examples 与 tests，README 内容充实。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`3D头部` `Blender` `数字人` `开源`
