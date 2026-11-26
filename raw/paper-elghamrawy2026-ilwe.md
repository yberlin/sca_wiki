# Keep Track of Your Errors: Solving ILWE and Improving Attacks on ML-DSA

> **作者**: Mohamed ElGhamrawy, Thomas Eisenbarth, Julius Hermelink, Anja Rabich, Florian Sieck, Silvan Streit, Jonas Thietke, Zhiyuan Zhang（吕贝克大学 / MPI-SP / Fraunhofer AISEC / RUB）
> **发表**: IACR ePrint 2026/2091（2026-09-18；CCS 2026 周期发表系列）
> **URL**: https://eprint.iacr.org/2026/2091
> **类型**: ML-DSA SCA — ILWE 软解析求解（分布提示+BP）

## 摘要

从侧信息推导（Concealed）Integer Learning With Errors（ILWE）样本来攻击 ML-DSA 的现有方法，即使在无噪条件下也需要数十万签名，实用性受限。本文证明**所需签名数量被大幅高估**：推导 ILWE 样本时保留误差概率分布信息，即可采用**软解析（soft-analytic）方法**——从 ILWE 样本导出**分布提示（distribution hints, Eurocrypt 2025）**，并用对应的**信念传播（BP）求解器**高效恢复密钥。概念上系统对比了既往求解器与软解析方法；并给出信息论分析，回答了另一条 ML-DSA 攻击路线（CRYPTO 2025）提出的"如何过滤关系"开放问题。评估覆盖多组 ILWE/Concealed-ILWE 参数；还分析了 ML-DSA 最近发现的时序泄漏，展示以**远少于既往**的签名求解密钥：无噪场景下平均签名需求**从 1.39 亿降至 225 万（62 倍改进）**，有噪时改进更大。结论：ILWE/CILWE 类攻击的影响此前被系统性低估。

## 核心贡献

### 1. ILWE 软解析求解
- 传统：线性回归丢弃误差分布 → 样本需求巨大
- 本文：保留误差分布 → 导出分布提示 → BP 求解器 → 62× 样本缩减

### 2. 分布提示框架的新应用
- Hermelink 等 Eurocrypt 2025 的分布提示+BP 求解器从 SCA 泄漏推广到 ILWE 代数样例
- 概念层面系统对比软解析 vs 回归类求解器

### 3. 信息论分析 + 开放问题解答
- 回答 CRYPTO 2025 ML-DSA 攻击路线（即 [[raw/paper-hermelink2025-masked-mldsa-attack]] 一系）提出的"关系过滤"开放问题
- 提出这些求解器应用上的改进

### 4. 实际时序泄漏分析
- 针对 ML-DSA 最近发现的时序泄漏（如 KyberSlash 类实现级时序泄漏在 ML-DSA 上的对应物）
- 225 万签名（无噪平均）即可解出密钥

## 关键技术细节

| 维度 | 详情 |
|------|------|
| 问题实例 | ILWE / Concealed-ILWE (CILWE) |
| 求解器 | 分布提示 + 信念传播（BP）软解析 |
| 无噪签名需求 | 1.39 亿 → **225 万**（62×） |
| 有噪场景 | 改进更大 |
| 泄漏源 | 侧信道/时序 → ILWE 样本 |
| 框架根基 | LWE with Hints / 分布提示 (Eurocrypt 2025) |

## 与已有工作的关系

- **分布提示直系应用**: 知识库 lwe-hints-framework 与 distribution-hints 页记录的 Hermelink 分布提示+BP 统一框架（[[raw/paper-hermelink2025-generic-framework]]），本文将其从"SCA 泄漏分布"推广到"ILWE 代数样本分布"——**框架外溢到 Fiat-Shamir 签名攻击**是重要信号
- **与 Hermelink 掩码攻击互补**: Hermelink 2025 CRYPTO [[raw/paper-hermelink2025-masked-mldsa-attack]] 找最薄弱环节（y），本文回答其后处理求解器的信息论优化——同作者 Hermelink 参与两文
- **拒绝采样路线对照**: Zhao 2026 PTA [[raw/paper-zhao2026-rejection-matters]] 需 300 迹（功耗），本文需 225 万签名（时序/低质量泄漏）——泄漏质量决定样本量，两条路线互补
- **贪心 vs BP 矛盾再确认**: 知识库已有矛盾标注——BP 家族在保留分布信息的代数样本场景再现优势 [[concepts/greedy-solver]]

## 关联
- LWE Hints 框架: [[concepts/lwe-hints-framework]]
- 分布提示: [[concepts/distribution-hints]]
- 贪心 vs BP: [[concepts/greedy-solver]]
- Dilithium 实体: [[entities/dilithium]]
- 掩码 ML-DSA 攻击（同作者一系）: [[raw/paper-hermelink2025-masked-mldsa-attack]]
- 拒绝采样攻击: [[raw/paper-zhao2026-rejection-matters]]
- 防护综述: [[topics/sca-countermeasures-for-lattice-pqc]]
