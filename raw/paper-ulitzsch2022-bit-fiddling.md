# Profiling Side-Channel Attacks on Dilithium: A Small Bit-Fiddling Leak Breaks It All

> **作者**: Soundes Marzougui, Vincent Ulitzsch, Mehdi Tibouchi, Jean-Pierre Seifert
> **发表**: SAC 2022（IACR ePrint 2022/106，2022-01-31 收稿）
> **类型**: ML-DSA 剖析侧信道 — 签名生成中 bit-unpacking 微小泄漏 → 端到端密钥恢复（奠基）
> **原始资料**: 待手动下载（ePrint 直链被 Cloudflare 拦截）：https://eprint.iacr.org/2022/106.pdf

## 摘要

本文给出针对 Dilithium 格基签名的**端到端（等价）密钥恢复攻击**。攻击基于作者在 Dilithium **签名生成的 bit-unpacking 过程**中识别出的一个**微小侧信道泄漏**。作者将**基于机器学习的剖析**与多种算法技术相结合——包括**最小二乘回归**与**整数线性规划（ILP）**——把这一微小泄漏放大为**近乎完整的密钥恢复**：从**中等数量的侧信道迹**中恢复足以对任意消息签名的信息。作者在 ARM Cortex-M4 的 Dilithium 实现上通过具体实验确认了实用性，并验证攻击对**噪声功耗测量**等真实条件具有鲁棒性。该攻击**在没有对整个签名算法进行掩码等强侧信道对策的情况下难以可靠防御**，凸显了实施此类对策的必要性——尽管其成本高昂。

## 核心贡献

### 1. 攻击链
| 阶段 | 技术 |
|------|------|
| 泄漏源 | 签名生成中 **polyz_unpack（bit-unpacking）** 的微小泄漏 |
| 剖析 | 机器学习分类器恢复 y 的系数信息 |
| 算法后处理 | 最小二乘回归 + 整数线性规划（ILP） |
| 结果 | 足以对任意消息签名（等价密钥恢复） |

### 2. 关键数据
- 平台：ARM Cortex-M4 Dilithium 实现
- 可在**十秒内**恢复 s₁（两签名）或**单签名 60% 成功率**（后续工作引用数据）
- 对噪声功耗测量鲁棒

### 3. 历史地位
- **ML-DSA 剖析 SCA 奠基论文**：开启了"微小泄漏 + 算法后处理 = 完整恢复"范式
- 与 [[raw/paper-wang2023-single-trace-dilithium]]、[[raw/paper-wang2024-single-trace-dilithium]] 同为 Dilithium SCA 第一波

## 与已有工作的关系
- 被 [[raw/paper-elghamrawy2026-ilwe]]（Keep Track of Your Errors）称为"剖析 SCA + CILWE"路线的源头之一
- 与 [[raw/paper-qiao2023-ntt-meets-sis]]（NTT+SIS）互补：Ulitzsch 攻 unpacking，Qiao 攻 NTT 乘法
- 与 [[raw/paper-fan2025-mta-dilithium]]（MTA）同属剖析攻击，但泄漏源不同（unpacking vs NTT 乘法）
- 为 [[concepts/deep-learning-sca]] 的 Dilithium 攻击谱系补充 2022 奠基节点

## 关联
- 相关实体: [[entities/dilithium]]
- 相关概念: [[concepts/deep-learning-sca]]、[[concepts/greedy-solver]]、[[concepts/ntt-side-channel-attacks]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-wang2023-single-trace-dilithium]]、[[raw/paper-wang2024-single-trace-dilithium]]、[[raw/paper-qiao2023-ntt-meets-sis]]、[[raw/paper-fan2025-mta-dilithium]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页，PDF 待手动下载）
