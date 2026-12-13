# h3-ncnn-vulkan ｜ 低配本地跑 MiniMax H3 视频 + 音频：nihui 的 ncnn Vulkan 版，4GB 内存 + 6GB 显存就能跑

## 仓库 / 官网
- [GitHub: nihui/h3-ncnn-vulkan](https://github.com/nihui/h3-ncnn-vulkan)（Apache-2.0，371 Stars，创建于 2026-11-19）

## 功能描述
nihui 出的 MiniMax H3 ncnn Vulkan 推理版本：最低 4GB 内存 + 6GB 显存就能在本地跑非量化版 MiniMax H3，同时生成视频和立体声音频。不量化、不蒸馏、纯本地运行，不需要英伟达显卡，AMD、Intel 等支持 Vulkan 的显卡也能参与。注意模型文件要约 128GB 硬盘。

运行命令：

```bash
h3-ncnn-vulkan -p "你的提示词" -s 640,352 -f 124 -o output.webm
```

## 核心特性
- 保留基础模型 BF16 精度，无需量化
- 最低 4GB 内存 + 6GB 显存即可尝试运行
- Vulkan GPU 加速，摆脱 CUDA 生态限制
- 零额外推理框架依赖，无需安装 CUDA、PyTorch、Python、FFmpeg
- 支持文生视频 + 音频、首尾帧、多模态参考输入
- 支持 LoRA、Pika Turbo、pi-H3 2/4 步加速推理

## 适合场景
- 低配电脑本地跑视频生成，不想买积分
- A 卡 / I 卡用户：不用英伟达显卡也能跑

## 安装/使用
去 GitHub Releases 下载对应系统的便携包，按 README 下载模型文件放入 models/h3 目录，打开终端执行上方命令。支持 Windows、Linux、macOS。

## 收录笔记
GitHub 页已于 2026-11-30 直接打开核验：公开仓库，Apache-2.0，371 Stars，创建于 2026-11-19，README 约 25KB。注意：低显存能跑不代表生成速度快，模型文件约 128GB。来源为 2026-11-30 Grok 日报（X: @HeLi8866）。（收录于 2026-11-30）

## 分类标签
`视频` `AI视频` `本地推理` `MiniMax` `开源`
