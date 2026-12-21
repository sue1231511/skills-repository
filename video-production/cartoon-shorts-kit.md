# cartoon-shorts-kit ｜ 用 three.js 与 Remotion 做竖屏卡通短片的 Claude Code 技能包

## 仓库 / 官网
- [GitHub: WinkLore/cartoon-shorts-kit](https://github.com/WinkLore/cartoon-shorts-kit)（MIT，168 Stars）

## 功能描述
cartoon-shorts-kit 是一套免费的 Claude Code 技能包，用来制作竖屏动画故事短片，画面是扁平的 2D 纸片角色活动在手绘感的 3D 世界里，场景用 three.js 代码搭建、视频由 Remotion 渲染。它包含带全流程指引的技能、角色系统、一个海盗船示例场景，以及测量相机与接触点并给出 PASS 或 FAIL 的检查器。

## 核心特性
- 技能带 Claude 走完剧本、制作表、布景、角色、动画、相机、评审、检查与渲染，并在四个节点停下来等确认
- 角色系统有 3D 骨骼托着扁平绘图、脚掌钉地、衣服绕隐形圆柱转动、口型按词级时间对齐
- 检查器量相机和每个接触点并报出具体数字，另有声音处理工具
- 示例是 10 秒单镜头海盗船甲板场景，两个角色一条连续相机运动

## 适合场景
- 想用编码 agent 批量做竖屏卡通故事短片，并愿意逐轮量测修正而不是一键出片时

## 安装/使用
把仓库文件夹改名为 cartoon-shorts-kit 放进 ~/.claude/skills/，再复制一份工作副本，依次跑 `npm install`、`npm run fetch-assets`、`npm run typecheck`、`npm run check`、`npm run still` 验证。需付费 Claude 计划、Node.js 18 以上、约 1 GB 磁盘与 8 GB 以上内存，声音与视频检查另需 Python 3.10 以上和 ffmpeg。

## 收录笔记
GitHub 页已于 2026-12-20 打开核验：公开仓库，MIT，168 Stars，根目录含 SKILL.md、kit、examples、checkers、audio 与 references，README 内容充实并如实写明限制，如无配音音乐素材、目前只有户外航海布景。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`竖屏短片` `Remotion` `Claude Code` `开源`
