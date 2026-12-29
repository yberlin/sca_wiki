# From Regression to Prior-Aware Inference: Solving the ILWE Family in Randomness Leakage Attacks against ML-DSA

> **作者**: Peiheng Zhang, Yuejun Liu, Wei Cheng, Muye Li, Honglin Shao, Yongbin Zhou（南京理工大学）
> **发表**: arXiv 2607.05921（2026-07）
> **类型**: ML-DSA 密钥恢复算法 — ILWE 族求解器从最小二乘到先验感知推断
> **原始资料**: `raw/From Regression to Prior-Aware Inference Solving the ILWE Family in Randomness Leakage Attacks against ML-DSA.pdf`

## 摘要

随机数比特泄漏攻击可将 ML-DSA 归约为 **Fiat-Shamir ILWE（FS-ILWE）** 问题：每签名一个泄漏的 y 比特 + 公开签名 → 关于秘密密钥的线性约束。已有工作主要关注**最小二乘回归（OLS）求解器**及其数值优化，未系统研究利用**离散小秘密结构**的方法。本文提出从回归到**先验感知推断**的求解器框架，系统求解 ILWE 族（FS-ILWE、带噪声 FS-ILWE、秘密依赖误差变体等）。核心思想：利用秘密系数的**离散先验分布**（小范数、稀疏）而非仅把它当作连续最小二乘问题。实验覆盖 ML-DSA-44/65/87 三个参数集，泄漏位 4–8，并测试噪声翻转率场景。结果表明先验感知求解器在**信息性关系需求量**上显著优于 BP 基线，并能处理 **p_flip 高达 0.43** 的噪声 FS-ILWE。

## 核心贡献

### 1. FS-ILWE 统一抽象
- Liu et al. → FS-ILWE 实例构造
- Wang et al. → 秘密依赖误差变体（仍可 OLS）
- Damm et al. → filter-and-shift（见 [[raw/paper-damm2026-one-noisy-bit]]）
- Schubert et al. → 爬山局部搜索；Bashiri et al. → ILP/NLP 比特级约束
- 本文：**统一为 ILWE 族 + 先验感知求解器**

### 2. 先验感知推断
- 利用 s 的离散小范数先验（β_eff 有效误差界取决于泄漏位 j：2^{j-1} > β 时 β_eff = β）
- 相比 BP 在相对信息性关系需求上显著降低（图中 hatched 为未恢复）

### 3. 实验设置
| 项目 | 数据 |
|------|------|
| 参数集 | ML-DSA-44 / 65 / 87 |
| 泄漏位 | 44/87：4,5,6,7；65：5,6,7,8 |
| 指标 | 最小信息性关系数（5 seeds 平均） |
| 噪声 | p_flip 最高 **0.43** 仍可恢复 |
| 恢复判定 | 目标子密钥 256 系数全部正确 |

## 与已有工作的关系
- 直接建立在 [[raw/paper-damm2026-one-noisy-bit]] 的 filter-and-shift 预处理之上（关系提取相同，求解器升级）
- 与 [[raw/paper-elghamrawy2026-ilwe]]（Keep Track of Your Errors）同属 ILWE 求解器谱系；ElGhamrawy 用 BP，本文用先验感知推断
- 与 [[raw/paper-bronchain2024-small-norm-bp]]（BP 跨签名累积）思路相通：均利用小范数先验，本文给出更系统的求解器比较
- 为 [[concepts/lwe-hints-framework]] 新增"ILWE 求解器第五代：先验感知推断"
- 为 [[concepts/greedy-solver]] 新增 ILWE 场景的 BP vs 先验推断对比

## 关联
- 相关实体: [[entities/dilithium]]
- 相关概念: [[concepts/lwe-hints-framework]]、[[concepts/distribution-hints]]、[[concepts/greedy-solver]]
- 相关主题: [[topics/lattice-reduction-attacks-on-lwe]]
- 相关: [[raw/paper-damm2026-one-noisy-bit]]、[[raw/paper-elghamrawy2026-ilwe]]、[[raw/paper-bronchain2024-small-norm-bp]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，PDF 已下载自 arXiv）
