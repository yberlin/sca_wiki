# Multivariate Template Attack Against NTT-Based Polynomial Multiplication of Dilithium

> **作者**: Hao-Peng Fan, Hai-Long Zhang, Yong-Juan Wang, Wen-Hao Wang, Hao-Jin Zhang, Qing-Jun Yuan
> **发表**: IEEE TIFS 2025, 20: 8570–8582（DOI 10.1109/TIFS.2025.3598577）
> **类型**: ML-DSA 剖析侧信道 — 多变量模板攻击（MTA）联合利用 ŵ=Âŷ 与 û=ĉ·ŝ₁ 双泄漏源
> **原始资料**: 待手动下载（IEEE 付费；作者在 Science Data Bank 公开一阶/二阶掩码 POI 数据集：DOI 10.57760/sciencedb.23596）

## 摘要

仅通过 CPA 评估 Dilithium 中基于 NTT 的多项式乘法的侧信道抗性是不够的。鉴于**模板攻击（TA）是信息论意义上最强的侧信道攻击形式**，必须在 TA 下评估 Dilithium NTT 多项式乘法的抗性。此外，以往研究**未利用 ŵ = Â·ŷ 的泄漏恢复 s₁**。本文**首次证明 ŵ 的泄漏可被 TA 有效利用于密钥恢复**——ŵ 的泄漏可达 û 泄漏的 **K 倍**（K 为模块维度），显著提升 TA 效率。作者进一步提出**多变量模板攻击（MTA）**，联合利用 ŵ=Âŷ 与 û=ĉ·ŝ₁ 两种泄漏源恢复 s₁，实现更高效率。在信噪比 1–0.1 的模拟场景和 Cortex-M4 上 Dilithium 参考实现的真实场景中评估三种 TA 版本，**MTA 始终表现最佳**：真实场景中恢复 Dilithium 2/3/5 的 s₁ 分别仅需 **15、11、9 条迹**。

## 核心贡献

### 1. 新泄漏源：ŵ = Â·ŷ
- 以往 TA 只用 û = ĉ·ŝ₁（挑战×秘密）
- ŵ 中 ŷ 是随机数（非秘密），但 ŵ 泄漏与 s₁ 恢复的关系可通过后续签名方程建立
- ŵ 泄漏强度可达 û 的 **K 倍**

### 2. 多变量模板攻击（MTA）
- 联合建模两个泄漏源 → Mahalanobis 距离模板
- 模拟（SNR 1→0.1）与真实（Cortex-M4）均最优

### 3. 实验数据
| Dilithium | 恢复 s₁ 所需迹数（MTA） |
|-----------|------------------------|
| Dilithium 2 | **15** |
| Dilithium 3 | **11** |
| Dilithium 5 | **9** |

> 注：同作者前作 SLST-MTA（TIFS 2024）针对随机多项式生成 y，5 轮筛选后 38/40/39 迹 100% 恢复 Dilithium 2/3/5；MTA 把目标转向 NTT 域乘法。

## 与已有工作的关系
- 与 [[raw/paper-tosun2025-nonprofiled-hocpa]]（非剖析高阶）对照：本文是**剖析**攻击的信息论上界
- 与 [[raw/paper-zhao2026-horizontal-fusion]]（非剖析 4 迹破 ML-DSA-87）形成"剖析 vs 非剖析"效率对照
- 与 [[raw/paper-fan2026-template-masked-dilithium]]（同作者，攻破一二阶掩码）为同谱系：MTA → 掩码 MTA
- 为 [[concepts/deep-learning-sca]] 新增"多变量模板/多泄漏源融合"条目
- 对 [[entities/dilithium]]：NTT 域乘法 Â·ŷ 也必须防护（以往只护 ĉ·ŝ₁）

## 关联
- 相关实体: [[entities/dilithium]]
- 相关概念: [[concepts/deep-learning-sca]]、[[concepts/ntt-side-channel-attacks]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-fan2026-template-masked-dilithium]]、[[raw/paper-tosun2025-nonprofiled-hocpa]]、[[raw/paper-zhao2026-horizontal-fusion]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 IEEE/DBLP/Semantic Scholar；PDF 需 IEEE 订阅或作者数据集）
