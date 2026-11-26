# Too Small to Hide: Single-Trace Key Recovery from ML-KEM Key Generation

> **作者**: Vahid Jahandideh
> **发表**: ACTIVE 2026（1st ACM Workshop on Assisted Cryptographic Technologies for Implementation Verification，CCS 2026 co-located，2026-11-19 海牙）
> **URL**: https://doi.org/10.1145/3847162.3849237
> **类型**: ML-KEM SCA — 密钥生成单迹密钥恢复（KG 攻击面第三证）

## 摘要

ML-KEM（CRYSTALS-Kyber）的密钥生成从中心二项分布（CBD）采样短秘密并随即做 NTT 变换。每次执行抽取新鲜随机数，攻击者对同一秘密只能获得**一条迹**——单迹攻击是密钥生成唯一可行的物理攻击形式。本文提出针对 ML-KEM 密钥生成的**单迹密钥恢复**攻击，证明"一次性执行"的密钥生成阶段在剖析攻击者面前**无所遁形（Too Small to Hide）**。这是继 Avengers（Fouque 2025，AdaBoost+格约减）与 Peng 2025（自适应模板+EM 算法跨设备）之后，密钥生成阶段脆弱性的第三次独立证实，且明确面向标准化后的 ML-KEM。

## 核心贡献

### 1. 密钥生成单迹攻击
- CBD 采样 + NTT 一次性执行 → 剖析单迹恢复
- 呼应知识库"密钥生成阶段新攻击面"路线判断

### 2. KG 防护缺位警示
- KG 通常不设掩码/洗牌（防护集中在解封装）
- 单条迹 = 无需多次访问、无需 oracle——防护设计需前移

## 关键技术细节

| 维度 | 详情 |
|------|------|
| 攻击目标 | ML-KEM 密钥生成（CBD 采样 + NTT） |
| 迹数 | 1（KG 结构性限制） |
| 攻击类别 | 剖析型单迹 |
| 发表 | ACTIVE 2026 @ CCS 2026 |

## 与已有工作的关系

- **CBD 采样器攻击三部曲**: Avengers [[raw/paper-fouque2025-avengers]]（AdaBoost+格约减, TCHES 2025）→ Peng 2025 [[raw/paper-peng2025-adaptive-template-cbd]]（自适应模板跨设备, TCHES 2025）→ 本文（ACTIVE 2026）——三个团队、两年内三次证实 KG 是 Kyber/ML-KEM 最脆弱且最少防护的阶段
- **防护启示**: FO 变换防护全在解封装侧；KG 无 oracle、无重试机会，掩码化 KG（采样器掩码）是知识库防护综述"研究空白"的新增项

## 关联
- CBD 攻击: [[raw/paper-fouque2025-avengers]], [[raw/paper-peng2025-adaptive-template-cbd]]
- Kyber 实体: [[entities/kyber-kem]]
- 深度学习 SCA: [[concepts/deep-learning-sca]]
- 防护综述: [[topics/sca-countermeasures-for-lattice-pqc]]
