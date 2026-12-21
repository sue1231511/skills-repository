# quantum-safe ｜ 把代码库迁到后量子密码的 agent 技能，先盘点再迁移不弄坏现有系统

## 仓库 / 官网
- [GitHub: DrCintas/quantum-safe](https://github.com/DrCintas/quantum-safe)（MIT）

## 功能描述
这是一个把代码库平滑迁到后量子密码的 agent 技能，对着现有应用或新项目说一句「让它量子安全」，它会像谨慎的安全工程师一样先盘点、再排优先级、然后迁移、验证并出报告。盘点靠内置扫描器找 RSA、ECDH、ECDSA、老旧密码与哈希、阻碍后量子密钥交换的 TLS 与 SSH 设置等，迁移目标包括混合 ML-KEM 密钥交换、ML-DSA 与 SLH-DSA 签名。

## 核心特性
- 按数据保密年限排优先级，先处理「先窃取后解密」风险最高的部分
- 迁移收敛到一个密码敏捷模块，带算法标识，方便以后再换算法
- 每步改动后跑测试与旧数据兼容测试，最后写 QUANTUM_SAFE.md 报告并给项目加防回退规则

## 适合场景
- 维护需要长期保密数据的系统，想提前做后量子迁移又怕改坏现有功能时

## 安装/使用
Claude Code 里 /plugin marketplace add DrCintas/quantum-safe 后 /plugin install quantum-safe@quantum-safe；也可把 skills/quantum-safe 拷进个人或项目技能目录，其他支持 SKILL.md 的 agent 可直接使用。

## 收录笔记
GitHub 仓库已于 2026-12-20 经 GitHub API 核验：公开仓库，根目录、README 与 LICENSE 文件均已读，内容充实，MIT 许可证。来源为 2026-12-19 新 Hark 审卷 GitHub 素材侦察。（收录于 2026-12-20）

## 分类标签
`安全` `后量子密码` `代码迁移` `Claude Code` `开源`
