# blender-anything ｜ 把真实地点的手机视频重建成 Blender 场景，尺寸与光照都对齐

## 仓库 / 官网
- [GitHub: TiElixir/blender-anything](https://github.com/TiElixir/blender-anything)（MIT）

## 功能描述
这是一个把真实空间搬进 Blender 的 agent 技能，你给编码 agent 一段手机拍的房间或地点视频，它会反推出相机位置、量出场景尺寸、在 Blender 里重建几何、匹配光照，并明确告诉你哪些是量出来的、哪些是估的、哪些是猜的。重建结果是普通可编辑几何，可以选中、修改、重新打光，还附带一条跟随手机轨迹的相机镜头。

## 核心特性
- 用地砖、砖块或一扇已知高度的门做比例尺，全部尺寸以米为单位
- 每个物体标注实测、估计或猜测，并给出厘米级误差说明
- 拟合手机曝光变化与镜头辉光，颜色对照原视频校正

## 适合场景
- 想把实拍房间、庭院等空间快速变成可编辑 3D 场景做设计或预演时

## 安装/使用
需要 Blender 5、ffmpeg 与 Python 3.10 以上。在 Claude Code 里先 /plugin marketplace add TiElixir/blender-anything，再 /plugin install blender-anything@blender-anything，然后把视频路径和已知尺寸告诉 agent 即可。

## 收录笔记
GitHub 仓库已于 2026-12-20 经 GitHub API 核验：公开仓库，根目录、README 与 LICENSE 文件均已读，内容充实，MIT 许可证。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`Blender` `3D重建` `视频转场景` `Claude Code` `开源`
