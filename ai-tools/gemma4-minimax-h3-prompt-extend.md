# gemma4-minimax-h3-prompt-extend ｜ MiniMax H3 提示词扩写器：Gemma4 微调模型，一句大白话扩成带运镜音效的长提示词

## 仓库 / 官网
- [Hugging Face: Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend](https://huggingface.co/Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend)（Apache-2.0）
- [X: @hiwise_aigc](https://x.com/hiwise_aigc/status/2129133007969853594)

## 功能描述
开源的 MiniMax H3 前置提示词扩写器：基于 Gemma4-12B-IT 微调的提示词增强模型，一句大白话自动扩成带运镜、音效、首尾帧的长提示词，文生音视频、首尾帧、多参考图主体编号、运镜节奏和环境音效全自动补齐。一套权重通吃 FL2VA 和 Ref2VA 两种输入格式，自带两套 ComfyUI 工作流和 FP8 / Int8 量化版，本地跑视频的救星。

## 核心特性
- 一句大白话扩成千字提示词：运镜、音效、首尾帧自动补齐
- 两套 ComfyUI 工作流：FL2VA（首尾帧）与 Ref2VA（多参考图）各一套
- 标准版 + FP8 / Int8 量化版，本地低配也能跑
- Apache-2.0 开源

## 适合场景
- 本地搭好 MiniMax H3 但不会写专业分镜词
- 文生视频、图生视频、首尾帧与多参考图生成前先扩写提示词

## 安装/使用
去 Hugging Face 仓库按 README 下载对应工作流与模型文件，导入 ComfyUI 使用（FL2VA 与 Ref2VA 工作流按生成任务二选一）。

## 收录笔记
X 原帖与 Hugging Face 仓库页已于 2026-12-06 直接打开核验：仓库公开，Apache-2.0，模型卡写明基于 Gemma4-12B-IT 微调、FL2VA / Ref2VA 双工作流与 FP8 / Int8 量化版均在，ComfyUI 工作流文件 minimax_h3_gemma4_pe_fl2va.json 与 minimax_h3_gemma4_pe_ref2va.json 已确认。来源为 2026-12-06 Grok 日报。（收录于 2026-12-06）

## 分类标签
`AI工具` `生视频` `提示词扩写` `MiniMax` `ComfyUI` `开源` `Hugging Face`
