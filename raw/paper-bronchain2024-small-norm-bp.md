# Exploiting Small-Norm Polynomial Multiplication with Physical Attacks: Application to CRYSTALS-Dilithium

> **作者**: Olivier Bronchain, Melissa Azouaoui, Mohamed ElGhamrawy, Joost Renes, Tobias Schneider（NXP Semiconductors）
> **发表**: IACR TCHES 2024(2): 359–383（ePrint 2023/1545，2023-10-09 收稿）
> **类型**: ML-DSA 剖析 SCA+FI — 小范数多项式乘法后验偏差 + BP 跨签名累积（攻破洗牌）
> **原始资料**: 待手动下载（ePrint 直链被 Cloudflare 拦截）：https://eprint.iacr.org/2023/1545.pdf

## 摘要

本文提出一组针对 CRYSTALS-Dilithium 的**物理剖析攻击**，通过**跨多个签名累积关于秘密密钥的噪声知识**，最终实现完整密钥恢复。方法论分两步：第一步**观察或注入敏感变量后验分布的偏差**；第二步是基于**信念传播（BP）**的信息处理阶段，有效利用该偏差。具体攻击可依赖侧信道信息、故障注入或二者组合。值得注意的是，**敌手从已释放签名的知识中获益最大，但并不严格依赖它**：作者证明**物理攻击与"签名被接受/拒绝"的二元知识相结合**也能产生关于秘密密钥的可利用信息。最后，作者证明该方法对**洗牌（shuffled）实现的 CRYSTALS-Dilithium 同样有效**。

## 核心贡献

### 1. 两步范式：偏差 + BP
- 步骤一：观察（SCA）或注入（FI）敏感变量后验分布偏差
- 步骤二：**信念传播**跨签名累积噪声知识 → 完整密钥
- 目标：签名中 **小范数多项式乘法**（c·s₁、c·s₂ 等，系数范围小 → 泄漏可区分）

### 2. 三种信息来源
| 来源 | 说明 |
|------|------|
| 侧信道 | 物理迹上的偏差观察 |
| 故障注入 | 主动注入偏差 |
| **接受/拒绝比特** | 仅知签名是否被拒绝即可——无需签名内容 |

### 3. 攻破洗牌
- 洗牌打乱系数顺序，但 BP 可在**置换未知**下对联合分布推理
- 对 shuffled Dilithium 实现同样有效 → 洗牌不是小范数乘法泄漏的充分防护

## 与已有工作的关系
- 与 [[raw/paper-hermelink2025-masked-mldsa-attack]]（掩码 ML-DSA 最弱环节）同属"BP 攻破防护"路线，Hermelink 攻掩码，本文攻洗牌
- 与 [[raw/paper-zhao2026-rejection-matters]]（拒绝采样公开模板）、[[raw/paper-liu2025-rejected-signatures]]（被拒绝签名的力量）**共同揭示"拒绝/接受比特本身即泄漏"**
- 与 [[raw/paper-elghamrawy2023-mlwe-to-rlwe]]（同 NXP 团队，MLWE→RLWE DFA）互补：同一团队 FI+SCA 双线
- 为 [[concepts/masking-and-shuffling]] 新增警示：**洗牌对小范数乘法 + BP 无效**
- 为 [[concepts/greedy-solver]] 新增 BP 在签名场景的应用

## 关联
- 相关实体: [[entities/dilithium]]
- 相关概念: [[concepts/greedy-solver]]、[[concepts/masking-and-shuffling]]、[[concepts/ntt-side-channel-attacks]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-hermelink2025-masked-mldsa-attack]]、[[raw/paper-zhao2026-rejection-matters]]、[[raw/paper-liu2025-rejected-signatures]]、[[raw/paper-elghamrawy2023-mlwe-to-rlwe]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页，PDF 待手动下载）
