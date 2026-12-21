# typepatchllm ｜ TypePatch：在 Ghidra 里用本地小模型恢复 C/C++ 类型，agent 还能经 MCP 查结构体

## 仓库 / 官网
- [GitHub: Elfonie/TypePatchLLM](https://github.com/Elfonie/TypePatchLLM)（MIT，206 Stars）

## 功能描述
TypePatch 把去符号的二进制恢复成可在 Ghidra 里查看的 C 结构体，也能让编码 agent 通过 MCP 查询已保存的结构体。推理全在本机完成：一个 1.7B 模型（量化后 1.16GiB）负责类型、指针与 vtable 恢复，覆盖 x64、x86、ARM64、ARM32/Thumb-2、MIPS32、PowerPC32、RISC-V 与 Rust，不需要 API key 或云端 token。官方给出的 v2.0 评测中，200 个 C++ -O2 留出函数上字段类型准确率 92.1%、指针精确率 98.0%，并附了 967 个未见函数的完整基准表与局限说明。

## 核心特性
- Ghidra 插件：右键对单个函数跑 TypePatch，或 Sweep & Stitch Binary 跨函数恢复共享结构体，Ctrl+Z 可整体撤销
- MCP 四工具接口，agent 可查询结构体字段的来历与使用位置
- 静态证据标注加约束 JSON 输出，偏移锁定在实际观察到的内存访问上，再经 stitcher 跨调用方合并
- 本地推理零云端成本，模型与校准文件首次运行自动下载并校验 SHA-256

## 适合场景
- 逆向去符号的 C/C++ 二进制时，想快速把裸偏移还原成可读结构体，又不想把样本送上云时

## 安装/使用
只给 agent 用：克隆仓库后跑 python agent_setup.py --demo（需 Git 与 Python 3.12+，demo 不需要 GPU、模型下载或 Ghidra）。交互式 Ghidra 插件需 Python 3.12+、Ghidra 12.2 加 JDK 25 与 llama.cpp：pip 装 release 的 wheel 后依次跑 typepatch setup、typepatch serve，再在 Ghidra 里装扩展 ZIP 并启用 TypePatchPlugin。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，源码 MIT（模型权重另受 LiquidAI LFM Open License v1.0 约束，README 已注明），206 Stars，README 内容充实，含基准、注意事项与原理说明。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`逆向工程` `Ghidra` `本地模型` `MCP` `开源`
