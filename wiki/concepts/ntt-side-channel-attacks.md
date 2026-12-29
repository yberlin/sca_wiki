# NTT 侧信道攻击

> **类型**: concept
> **创建时间**: 2026-08-06
> **最后更新**: 2026-12-29
> **来源**: [[raw/paper-primas2017-single-trace-lattice]], [[raw/paper-pessl2019-practical-ntt]], [[raw/paper-hermelink2022-bp-shuffling-ntt]], [[raw/paper-bock2023-breaking-dpa-kyber]], [[raw/paper-qiao2023-ntt-meets-sis]], [[raw/paper-nie2026-hit]]

## 摘要

数论变换（NTT）是几乎所有高效格密码实现的核心计算组件，用于多项式乘法。由于其结构特点和在实现中的核心地位，NTT 已成为格密码侧信道攻击的**最主要攻击面**。从 2017 年 Primas 的奠基性工作到 2025 年的最新攻击，NTT 攻击经历了从变时间到常时间、从多变量到单变量模板、从纯被动到主动故障注入的演进。

## 攻击演进时间线

| 年份 | 论文 | 关键进展 |
|------|------|----------|
| 2017 | [[raw/paper-primas2017-single-trace-lattice]] | 首个 NTT 单迹攻击（变时间，~10^6 多变量模板）|
| 2019 | [[raw/paper-pessl2019-practical-ntt]] | 实用化（常时间，213 单变量模板，改 BP）|
| 2021 | Hamburg 2021 | 选择密文 SCA，稀疏多项式，k 条迹 |
| 2022 | [[raw/paper-hermelink2022-bp-shuffling-ntt]] | 突破洗牌防护（shuffle node + BP）|
| 2022 | [[raw/paper-ravi2022-fiddling-twiddle-ntt]] | NTT 故障注入（twiddle 常数 EMFI）|
| 2023 | [[raw/paper-bock2023-breaking-dpa-kyber]] | 不完整 NTT 弱点（pair-pointwise mult）|
| 2023 | [[raw/paper-qiao2023-ntt-meets-sis]] | SIS 辅助恢复（仅需 32-64 系数）|
| 2024 | [[raw/paper-ravi2024-blind-sca-kyber]] | 盲 SCA（不需密文知识）|
| 2026 | [[raw/paper-nie2026-hit]] | **范式跃迁**: 层次推断树替代 loopy BP，900× 加速 + 首个 ML-DSA NTT 单迹分析攻击 |

## 攻击分类

### 被动侧信道（SCA）
1. **模板攻击 + BP**: Primas 2017 → Pessl 2019 → Hermelink 2022 演进线
2. **CPA 攻击**: 直接 CPA 恢复 NTT 域系数 → Qiao 2023 的 SIS 辅助
3. **盲 SCA**: Ravi 2024 无需密文知识的 pointwise multiplication 泄露
4. **模板攻击（不使用 ML）**: Bock 2023 的相关匹配方法

### 主动故障注入（FI）
1. **Twiddle 常数故障**: Ravi 2022 的 EMFI 攻击
2. **洗牌绕过**: Jendral 2023 的电压故障绕过洗牌

## 关键弱点分析

### 1. 不完整 NTT 弱点
Kyber-768 使用**不完整 NTT**，导致每个秘密系数在 pair-pointwise multiplication 中被多次使用，引入额外侧信道弱点（Bock 2023）。

### 2. 洗牌防护不足
虽然 Fisher-Yates 洗牌旨在破坏时间相关性，但：
- BP 的 shuffle node 可迭代学习置换（Hermelink 2022）
- 故障注入可绕过洗牌（Jendral 2023）
- 统计特征仍泄露（Zhang 2025）

### 3. 系数子集即可恢复
Qiao 2023 证明仅需要 32-64 个（共 256 个）NTT 域系数即可通过 SIS 问题恢复完整私钥。

### 4. 求解器范式跃迁（HIT, 2026 新增）
SASCA 九年来一直依赖 loopy BP，HIT [[raw/paper-nie2026-hit]] 以非循环区域二叉树的单遍自底向上推断**整体替换 BP**：
- 消除置信振荡与误收敛（循环图上 BP 两大失败模式）
- 复杂度从 O(256·T·D·q²) 降为 O(256·ΣKₙ²)——**与模数 q 无关**
- ML-KEM-768 单多项式 0.17 s（BP 需 161-188 s）；**首个 ML-DSA NTT（q≈8.4M）单迹分析攻击**
- 20-80 条剖析迹即达 98-100% 恢复（此前最优需 160-9000 条）
- 防护启示：层 0-2 细粒度蝶形洗牌破坏 HIT 候选配对；>2 共享掩码使精确边缘化不可行

### 5. 乘法指令周期级泄漏与模板攻击效率线（2021-2025）

NTT 点乘（basemul/pair-pointwise multiplication）长期是 NTT 攻击的焦点，2021-2025 年的工作把泄漏模型从"算法层"细化到"指令周期层"，并系统压缩了所需迹数：

| 论文 | 年份 | 泄漏点 | 关键数据 |
|------|------|--------|----------|
| [[raw/paper-karlov2021-power-analysis-kyber]] | 2021 | NTT 点乘 CPA | **ML-KEM CPA 奠基**：单迹 SPA + 多迹 CPA 两条路线，首次在 Cortex-M4 上实测 Kyber |
| [[raw/paper-huang2025-mulleak]] | 2025 | 乘法指令周期级 | **MulLeak**：乘法指令耗时与操作数相关，对 stack-optimized pqm4 做单指令周期回归，无需剖析模板 |
| [[raw/paper-nkotto2025-pair-pointwise-ta-cpa]] | 2025 | pair-pointwise 乘法 | LDA 模板 + CPA 组合，**≤40 迹**恢复 ML-KEM 系数，延续 Bock 2023 不完整 NTT 弱点 |

> ⚠️ **实现层警示**: MulLeak 说明即便算法常时，**具体乘法指令（如 UMULL/MLA）的周期数仍可能随操作数变化**。这与 KyberSlash（变时除法）、KyberStar（UMULL 时序）构成同一类"指令级时序泄漏"，扫描变时指令应成为 ML-KEM 实现发布的标准检查项。

### 6. 频率提示：从 DVFS 侧信道攻击 NTT（2024）

Yu 2024 [[raw/paper-yu2024-hints-from-hertz]]（CHES 2024）提出 **Hints from Hertz**：利用动态电压频率调节（DVFS）在 NTT 计算期间引入频率扰动，把 NTT 的**计算量差异**转化为可观测的频率提示，再以 LWE Hints 框架求解。对 ML-KEM 造成 ≥35% 的安全损失。这是 NTT 攻击中首个**跨泄漏模型**（物理频率 → 代数提示）的实例，说明 NTT 的"计算量"本身是信息源，而不只是"时序"。

## 关联
- 基础工作: [[raw/paper-primas2017-single-trace-lattice]], [[raw/paper-pessl2019-practical-ntt]]
- 洗牌突破: [[raw/paper-hermelink2022-bp-shuffling-ntt]], [[raw/paper-zhang2025-cc-sca-shuffled-kyber]]
- 故障注入: [[raw/paper-ravi2022-fiddling-twiddle-ntt]]
- SIS 辅助: [[raw/paper-qiao2023-ntt-meets-sis]]
- 盲攻击: [[raw/paper-ravi2024-blind-sca-kyber]]
- Kyber 实体: [[entities/kyber-kem]]
- 相关概念: [[concepts/sca-classification-kc-vs-cc]], [[concepts/greedy-solver]], [[concepts/masking-and-shuffling]], [[concepts/fault-injection]]
- 综述: [[raw/paper-ravi2022-sca-fia-survey]]
- 防护综述: [[topics/sca-countermeasures-for-lattice-pqc]]
- 全景页: [[topics/ml-kem-ml-dsa-attack-defense-panorama]]

## 引用来源
- [1] [[raw/paper-primas2017-single-trace-lattice]] — 首个 NTT 单迹攻击
- [2] [[raw/paper-pessl2019-practical-ntt]] — 实用化改进
- [3] [[raw/paper-hermelink2022-bp-shuffling-ntt]] — 突破洗牌
- [4] [[raw/paper-bock2023-breaking-dpa-kyber]] — 不完整 NTT 弱点
- [5] [[raw/paper-qiao2023-ntt-meets-sis]] — SIS 辅助恢复
- [6] [[raw/paper-ravi2024-blind-sca-kyber]] — 盲 SCA
- [7] [[raw/paper-ravi2022-sca-fia-survey]] — 综述
- [8] [[raw/paper-nie2026-hit]] — HIT 层次推断树：单遍推断替代 loopy BP，首个 ML-DSA NTT 单迹分析攻击 (2026)
- [9] [[raw/paper-karlov2021-power-analysis-kyber]] — ML-KEM NTT CPA 奠基（2021）
- [10] [[raw/paper-huang2025-mulleak]] — MulLeak 乘法指令周期级回归（TCHES 2025）
- [11] [[raw/paper-nkotto2025-pair-pointwise-ta-cpa]] — pair-pointwise LDA 模板 + CPA，≤40 迹（2025）
- [12] [[raw/paper-yu2024-hints-from-hertz]] — DVFS 频率提示攻击 NTT（CHES 2024）

## 变更记录
- 2026-08-06: 初始创建，涵盖 NTT SCA 演进时间线、攻击分类、弱点分析
- 2026-12-07: 更新——新增 HIT 范式跃迁（时间线+弱点分析第 4 条），SASCA 求解器从 loopy BP 演进为树形单遍推断
- 2026-12-29: 新增弱点 5（Karlov CPA 奠基 / MulLeak 指令周期泄漏 / Nkotto ≤40 迹模板）与弱点 6（Hints from Hertz DVFS 频率提示）；引用来源扩至 12 篇
