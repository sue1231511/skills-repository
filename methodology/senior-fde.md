# senior-fde ｜ 规格门禁先行、禁止 agent 抢跑写代码的 11 个 FDE 技能

## 仓库 / 官网
- [GitHub: Harrypatria/senior-fde](https://github.com/Harrypatria/senior-fde)（MIT，71 Stars）

## 功能描述
senior-fde 把资深 Forward Deployed Engineer 的部署方法论做成 11 个模块化 agent skills，核心规矩是规格没有通过确定性门禁之前，mvp 目录里不许出现任何文件。它强制产出可追溯的规格链，从发现、侦察、BRD、SRD 到 UML 和波次计划，每条需求编号都要映射到系统规格，并对 ERP 写回做限流、幂等和熔断治理。

## 核心特性
- validate_spec.py 做规格门禁，需求追溯不完整就以非零退出码拦住代码生成
- docs/STATE.md 跨会话保存阶段状态，新 agent 能在原阶段续上
- 完成信号是运行时验证报告，用真实 HTTP 响应写成 VERIFICATION.md
- 附三个可运行的 showcase 示例与技能触发回归测试

## 适合场景
- 让编码 agent 交付工业或企业级 MVP，又怕它跳过规格、编造模型和治理细节时

## 安装/使用
在项目目录跑 `npx senior-fde` 即可把 11 个技能与各 harness 上下文文件装进去，也可用 `npx senior-fde install --target ./my-project` 指定目标文件夹。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，71 Stars，skills、examples、cli、tests 目录齐全，README 内容充实。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`规格驱动` `Agent Skills` `企业部署` `开源`
