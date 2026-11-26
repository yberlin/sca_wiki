# When Module Lattice Leaks: Horizontal Fusion Attacks on ML-DSA Implementation

> **作者**: Yuhan Zhao, Dalin He, Wei Cheng, Yuejun Liu, Jingdian Ming, Yongbin Zhou（南京理工大学 / Télécom Paris / 中科院信安所）
> **发表**: ACM CCS 2026（主会，Cycle B，DOI 10.1145/3830454.3846766）
> **URL**: https://dl.acm.org/doi/10.1145/3830454.3846766
> **类型**: ML-DSA SCA — 模格结构泄漏 + 水平融合非剖析攻击

## 摘要

本文挑战"非剖析攻击需要海量迹"的普遍认知，提出**水平融合攻击（Horizontal Fusion Attacks）**：利用 ML-DSA **模格结构本身**的侧信道脆弱性——签名计算中矩阵-向量乘法 Â·ŷ 对临时敏感向量 ŷ 的**逐行复用**，使一次签名中同一秘密相关中间值暴露 k 次（k = Â 行数），每次对应 Â 的不同已知系数。攻击者用**方差加权融合策略**（按首候选与次候选分离度加权）+ 签名关系 y = z − c·s₁ 提取带符号密钥系数，再配 INTT 快速代数筛提升成功率。结果：**非剖析相关分析仅 4 条迹完全恢复 ML-DSA-87（最高安全级别）密钥**；对最先进一阶掩码实现仅需 ≤90 条迹——同时刷新无防护与一阶掩码 ML-DSA 的非剖析攻击纪录，逼近剖析攻击水平。

## 核心贡献

### 1. 模格结构级新攻击面
- Â·ŷ 逐行复用 ŷ → 单次签名内 k 个同中间值泄漏实例
- 模格结构（module structure）第一次被系统性识别为侧信道放大器

### 2. 方差加权融合策略
- 噪声/编译器优化使直接利用困难 → 按候选分离度加权融合
- 签名关系 y = z − c·s₁ 直接提取 s₁ 带符号系数

### 3. INTT 快速代数筛
- 进一步提升密钥恢复成功率（附录 B 筛基准测试）

### 4. 非剖析攻击纪录刷新
| 目标 | 迹数 | 说明 |
|------|------|------|
| ML-DSA-87 无防护 | **4 迹** | 非剖析相关分析完全恢复 |
| 一阶掩码 ML-DSA | **≤90 迹** | SOTA 掩码实现（含 SUCRE 等最新防护对比） |

## 关键技术细节

| 维度 | 详情 |
|------|------|
| 攻击类别 | 非剖析（non-profiling）水平 CPA |
| 结构弱点 | Â·ŷ 逐行复用临时向量 ŷ（k = 行尺寸次泄漏/签名） |
| 融合策略 | 方差加权（首候选-次候选分离度） |
| 后处理 | 签名关系 + INTT 代数筛 |
| 硬件平台 | STM32F405 / STM32F303 |
| 数据集 | Zenodo 公开（未掩码 44/65/87 + 一阶掩码 44/87 迹线） |
| 对比基线 | SUCRE (TCHES 2026) 洗牌-去掩码防护等最新对策 |

## 与已有工作的关系

- **非剖析攻击浪潮**: 与 Tosun 2025 HOCPA [[raw/paper-tosun2025-nonprofiled-hocpa]]、Zhao PTA [[raw/paper-zhao2026-rejection-matters]] 构成 2025-2026 "去剖析化+低迹数" 三连击——本文以 4 迹刷新纪录，且作者团队与 PTA 相同（Zhao/Cheng/Liu/Zhou）
- **掩码防护再评估**: 一阶掩码 90 迹被破，与知识库 masking-and-shuffling 页 2025-2026 攻防动态一致；SUCRE（Bel/aïd 等, TCHES 2026, 洗牌+去掩码抗拒绝采样）是当前最新防护，本文证明其仍有结构泄漏
- **ILWE 路线对比**: 同期 ElGhamrawy 2026 [[raw/paper-elghamrawy2026-ilwe]] 从时序泄漏导出 ILWE 需 225 万签名，本文从功耗结构泄漏 4 迹即成——两条路线泄漏密度差距 5 个数量级，印证"结构化水平泄漏 >> 比特级时序泄漏"
- **水平攻击谱系**: 延续 Primas 2017/共享操作水平分析思想 [[raw/paper-primas2017-single-trace-lattice]]，但首次以"模块行复用"为杠杆

## 关联
- Dilithium 实体: [[entities/dilithium]]
- 掩码防护: [[concepts/masking-and-shuffling]]
- 拒绝采样攻击（同团队）: [[raw/paper-zhao2026-rejection-matters]]
- ILWE 求解（同期对照）: [[raw/paper-elghamrawy2026-ilwe]]
- 防护综述: [[topics/sca-countermeasures-for-lattice-pqc]]
