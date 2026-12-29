# One (Noisy) Bit to Rule Them All: Key Recovery from Randomness Leakage in ML-DSA

> **作者**: Simon Damm, Nicolai Kraus, Alexander May, Jonas Thietke（Ruhr-University Bochum）, Julian Nowakowski（CWI Amsterdam）
> **发表**: IACR Communications in Cryptology（CiC），2026（收稿 2026-01-30，录用 2026-07-14）
> **类型**: ML-DSA 密钥恢复算法 — 单比特随机数泄漏 → ILWE filter-and-shift（Liu et al. 改进）
> **原始资料**: `raw/One Noisy Bit to Rule Them All Key Recovery from Randomness Leakage in ML-DSA.pdf`

## 摘要

Fiat-Shamir 变换是最广泛使用的签名构造方法之一：从交互式零知识识别协议出发，经哈希转换为非交互式签名。协议的零知识性质保证签名不泄漏秘密密钥 s 的信息——这是通过随机数 y 对 s 进行盲化实现的。最著名的 Fiat-Shamir 例子是 EC-DSA 与新后量子标准 ML-DSA（Dilithium）。实践中 EC-DSA 已经历过"每签名泄漏少量 y 比特"的致命攻击，类似攻击现在也出现在 ML-DSA 等格基签名上。本文在 Liu, Zhou, Sun, Wang, Zhang, Ming 的开创性泄漏攻击基础上进行**改进与泛化**：通过转化为 Integer LWE（ILWE），他们的攻击可从**每签名单个 y 比特**（任意比特位 j ≥ 6）的泄漏中恢复 ML-DSA-44 的 256 维子密钥，但所需签名数随 4^j 指数增长。本文证明**并非所有泄漏签名都携带秘密子密钥信息**，提出"信息性签名关系"概念，定义了名为 **filter-and-shift** 的预处理步骤，得到需要更少样本的 ILWE 实例。与标准 ILWE 转换不同，filter-and-shift **利用秘密密钥的小范数性质**，可能具有独立的密码分析价值。与 Liu et al. 相比，j=6 时**仅需四分之一的签名数**，并把指数增长降为 **2^j**。此外，作者证明即使泄漏比特被**大量噪声破坏（理论上最高 50%）**仍可恢复秘密子密钥；实验中在 **43% 噪声**下仍能恢复，所需签名数为无噪声情形的 170 倍。该攻击可泛化到所有 Fiat-Shamir 型格基签名：对基于 ℓ 维模 MLWE 的签名方案，每签名 1 比特泄漏即可高效恢复 **1/ℓ 比例**的秘密密钥；在 Ring-LWE（ℓ=1）情形下可恢复**整个密钥**。

## 核心贡献

### 1. 信息性签名关系（Informative Signature Relations）
- 并非每条泄漏签名都给出关于 s 的信息——零知识样本不揭示 s
- 识别并**过滤**信息性关系 → 减少样本需求

### 2. Filter-and-Shift 预处理
- 过滤零知识关系 + 对信息性关系施加**移位变换**
- 关键：利用 **s 的小范数分布**（标准 ILWE 求解只看 A 和 e 的分布）
- 指数增长 4^j → **2^j**；j=6 时签名数降至 **1/4**

### 3. 噪声鲁棒性
| 噪声率 | 结果 |
|--------|------|
| 0% | 基线 |
| 43%（实验） | 仍可恢复，签名数 **170×** |
| 50%（理论上限） | 边界 |

### 4. 泛化
- 模 MLWE（ℓ 维）：1 比特/签名 → 恢复 1/ℓ 密钥
- Ring-LWE（ℓ=1）：恢复**整个密钥**

## 与已有工作的关系
- 直接改进 **Liu et al. 随机数泄漏攻击**（ILWE 奠基，密码学报 2022 王天宇等有中文改进版）
- 被 [[raw/paper-zhang2026-prior-aware-ilwe]]（From Regression to Prior-Aware Inference）作为基线进一步改进求解器
- 与 [[raw/paper-elghamrawy2026-ilwe]]（Keep Track of Your Errors: Solving ILWE）同属 ILWE 求解器谱系，但本文聚焦**实例构造**（预处理）而非求解器
- 与 [[raw/paper-qiao2023-ntt-meets-sis]]、[[raw/paper-wang2024-single-trace-dilithium]] 等 Dilithium SCA 互补：那些攻泄漏提取，本文攻**算法后处理**
- 与 [[concepts/lwe-hints-framework]] 关联：ILWE 是分布提示在签名场景的特例，参见 [[raw/paper-elghamrawy2026-ilwe]]

## 关联
- 相关实体: [[entities/dilithium]]
- 相关概念: [[concepts/lwe-hints-framework]]、[[concepts/distribution-hints]]、[[concepts/greedy-solver]]
- 相关主题: [[topics/lattice-reduction-attacks-on-lwe]]
- 相关: [[raw/paper-zhang2026-prior-aware-ilwe]]、[[raw/paper-elghamrawy2026-ilwe]]、[[raw/paper-ulitzsch2022-bit-fiddling]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，PDF 已下载自 CWI 开放获取）
