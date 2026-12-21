# paper-review-and-digest ｜ 读单篇论文的两个 Claude Code 技能，评可信度与消化内容分开做

## 仓库 / 官网
- [GitHub: grimesprg/Paper-Review-And-Digest](https://github.com/grimesprg/Paper-Review-And-Digest)（MIT，73 Stars）

## 功能描述
paper-review-and-digest 是两个用来认真读单篇学术论文的 Claude Code 技能，一个负责评这篇论文可不可信、做得好不好，另一个负责讲清它说了什么、怎样最快吸收。评审技能做期刊可信度、作者背景、引用真实性核查、按研究设计路由的偏差风险评估和确定性的 GRADE 证据分级，消化技能则按论文类型组织三层渐进式内容摘要并以主动回忆自测卡收尾。

## 核心特性
- grade_judge.py 用纯标准库脚本重算 GRADE 等级，模型自报等级只作参考
- argdown_lint.py 确定性地标出从替代终点、相关性、单研究、亚组结果跳到因果结论的逻辑漏洞
- 每条被选引用先过 CrossRef 存在性核查，抓编造的 DOI 和张冠李戴
- 拿不到全文时消化技能直接停下，不做只靠摘要的假整理，失败的核查明确报为缺口

## 适合场景
- 读医学或循证类论文做 journal club 评审，或需要把一篇论文快速吃透并自测时

## 安装/使用
把 paper-review/ 与 paper-digest/ 两个文件夹放进 ~/.claude/skills/，按 SETUP.md 把 config.example.yaml 复制为 config.yaml 填自己的值，然后在 Claude Code 里用 `/paper-review <DOI>` 或 `/paper-digest <DOI>`。需 Claude Code 与 Python 3，CrossRef 核查需要联网。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，73 Stars，两个技能目录各含 SKILL.md，评审目录另有 grade_judge.py、argdown_lint.py 等实体脚本，README 内容充实并自述为参考实现而非持续维护的产品。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`论文评审` `循证医学` `Claude Code` `开源`
