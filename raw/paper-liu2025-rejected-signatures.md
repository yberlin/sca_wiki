# Release the Power of Rejected Signatures: An Efficient Side-Channel Attack on the ML-DSA Cryptosystem

> **作者**: Zheng Liu, An Wang, Yaoling Ding, Jingqi Zhang, Annyu Liu, Liehuang Zhu（北京理工大学）, Congming Wei（中国传媒大学）
> **发表**: IEEE TIFS 2025, 20: 13356–13369（ePrint 2025/582，2025-03-31 收稿）
> **类型**: ML-DSA 剖析 SCA — 统一因子图联合利用有效签名与被拒绝签名的泄漏（SASCA 实例化）
> **原始资料**: 待手动下载（ePrint 直链被 Cloudflare 拦截）：https://eprint.iacr.org/2025/582.pdf

## 摘要

ML-DSA（原 CRYSTALS-DILITHIUM）在**一次签名过程中产生一个有效签名和多个被拒绝签名**。已有侧信道攻击大多只关注有效签名，**很大程度上忽视了被拒绝签名中包含的提示（hints）**。本文在已有 ML-DSA SASCA 框架基础上，给出**联合利用有效签名与被拒绝签名泄漏**的私钥恢复攻击的高效、完全实用实例化——把二者纳入**统一的因子图**，最大化从单次签名尝试中提取的信息，最小化完整密钥恢复所需迹数。作者在 Cortex-M4 上对参考实现与汇编优化实现进行了概念验证实验：**纳入被拒绝签名使完整密钥恢复所需迹数减少至少 50.0%**； moreover，**仅使用被拒绝签名**即可在 **少于 30 条迹**内恢复密钥。作者强调**保护被拒绝签名至关重要**，强烈建议在签名过程中对被拒绝签名实施对策。

## 核心贡献

### 1. 被拒绝签名 = 被忽视的泄漏源
- 一次签名平均需 4–7 次尝试（Dilithium 重试率），每次尝试都执行完整 NTT/点乘
- 被拒绝的尝试**同样泄漏** y、c·s₁ 等中间值，且数量多于有效签名

### 2. 统一因子图 SASCA
- 有效 + 被拒绝签名的泄漏节点进入**同一因子图**
- 信念传播联合推理 → 单次签名信息量最大化

### 3. 实验数据
| 设置 | 结果 |
|------|------|
| 有效 + 被拒绝 | 迹数减少 **≥50.0%** |
| **仅被拒绝签名** | **<30 迹**完整恢复 |
| 实现 | Cortex-M4，参考 + ASM 优化 |
| 框架 | SASCA（BP） |

## 与已有工作的关系
- 与 [[raw/paper-bronchain2024-small-norm-bp]]（接受/拒绝比特即泄漏）**相互印证**：Bronchain 证明 1 比特拒绝信息可利用，本文进一步利用被拒绝签名的完整泄漏
- 与 [[raw/paper-zhao2026-rejection-matters]]（拒绝采样公开模板）同属"拒绝采样是 ML-DSA 软肋"三部曲
- 与 [[raw/paper-nie2026-hit]]（HIT 单遍推断替代 loopy BP）对照：本文仍用 loopy BP SASCA，HIT 可作为其求解器升级
- 为 [[concepts/fault-injection]] 与 [[concepts/ntt-side-channel-attacks]] 新增"被拒绝签名泄漏"警示
- 对 [[entities/dilithium]] 的防护建议：**对策必须覆盖所有签名尝试，而非仅最终签名**

## 关联
- 相关实体: [[entities/dilithium]]
- 相关概念: [[concepts/ntt-side-channel-attacks]]、[[concepts/greedy-solver]]、[[concepts/masking-and-shuffling]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-bronchain2024-small-norm-bp]]、[[raw/paper-zhao2026-rejection-matters]]、[[raw/paper-nie2026-hit]]、[[raw/paper-meng2026-mldsa-rejection-sampling-fi]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页，PDF 待手动下载）
