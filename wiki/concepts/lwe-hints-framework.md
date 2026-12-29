# LWE with Hints 框架

> **类型**: concept
> **创建时间**: 2026-08-05
> **最后更新**: 2026-12-29
> **来源**: [[raw/paper-ddgr2020-lwe-side-info]], [[raw/paper-dachman2023-geometric]], [[raw/paper-may2023-too-many-hints]], [[raw/paper-cao2025-refined-attack]], [[raw/paper-hermelink2025-generic-framework]], [[raw/paper-yang2026-lwe-hints-optimized]]

## 摘要

LWE with Hints 框架系统化地建模侧信道泄漏对 LWE 密钥恢复的帮助。DDGR [CRYPTO 2020] 首次定义了四种提示类型并将其集成到格约减问题中；后续工作 (MN, Cao, Hermelink) 不断改进提示集成的效率和通用性。

## 详情

### 提示类型 (DDGR 定义)

| 提示类型 | 定义 | 信息量 | 实际来源 |
|---------|------|--------|---------|
| 完美提示 (Perfect) | ⟨v, x⟩ = l | 最强 | 泄漏精确值（NTT 前未 mod q） |
| 模提示 (Modular) | ⟨v, x⟩ = l mod m | 中 | 泄漏 mod q 后的值 |
| mod-q 提示 | ⟨v, x⟩ = l mod q | 中 | NTT 后 mod q 的值 |
| 近似提示 (Approximate) | ⟨v, x⟩ = l + N(0,σ) | 弱 | 有噪声的泄漏 |

### 方法演进

```
DDGR [CRYPTO 2020]          MN [Asiacrypt 2023]        Cao [CRYPTO 2025]
  逐步集成 → 一次处理(LLL) → 一次处理(高斯消元/REF)
  理论估计   → 实际验证     → 大幅加速

  Hermelink [2025]: 分布提示统一框架
  (BP + 贪心 = 统一求解器, 贪心是 BP 近似)

  Hhan [S&P 2026]: 稀疏三值秘密 O(h log²h) 阈值
  Fouque [TCHES 2025]: "Way too many hints" → 高斯消元
```

### DDGR 框架 [CRYPTO 2020] — 奠基论文
- **方法**: 逐步将提示集成到 [[concepts/dbdd|DBDD]]（畸变有界距离解码）实例中
- **转换**: DBDD → uSVP（唯一最短向量问题）→ 格约减
- **局限**: 逐步集成计算密集，无法处理密码学维度的提示量
- **提示类型**: 完美、模、近似、短向量
- **Sage 工具**: 提供开源 SageMath 安全估计工具包
- **Frodo 案例**: 5 个完美提示安全从 448→220 bikz，10 个→29 bikz

### 几何视角扩展 [CRYPTO 2023]
- **椭球表示**: DBDD 实例 = 椭球，提示集成 = 椭球几何运算
- **新提示类型**: 不等式提示（半空间切割）、组合提示（椭球融合）
- **Löwner-John 椭球**: 近似交叉结果，保持椭球形式
- **修正**: 修正了 DDGR 完美提示偏乐观、近似提示偏保守的估计偏差

### MN 方法 [Asiacrypt 2023] — "Too Many Hints"
- **创新**: 一次处理所有提示，定义 "too many hints" 制度
- **mod-q**: 线性代数降维 n → n-k（极其高效，秒级构造格基）
- **完美**: 构建提示矩阵 → LLL 降维 → 集成 LWE 样本
- **制度定义**: mod-q k≈0.9n, perfect k≈n/2 即可用 LLL 恢复密钥
- **局限**: 完美提示用 LLL 归约，仍较慢

### Cao 方法 [CRYPTO 2025] — "Refined Attack"
- **创新**: SIS-LWE 分解——将提示转化为 Z-SIS 问题
- **降维**: 高斯消元（REF 归约）代替 LLL 归约
- **优势**: Kyber-512 从 7h→1h, NTRU 加速 10×
- **通用性**: 处理完美、模、mod-q、近似提示

### Hermelink 分布提示 [2025]
- **创新**: 将概率信息纳入提示定义——"分布提示"
- **统一**: BP 和贪心求解器都是分布提示的求解算法
- **贪心 vs BP**: 贪心是 BP 的近似——互补而非简单优于

### Fouque "Way too many hints" [TCHES 2025]
- **创新**: 当恢复系数 >37-46% 时，直接高斯消元（无需格约减）
- **来源**: 单迹攻击 Kyber CBD 采样器，AdaBoost 分类器
- **制度**: 超越 MN 的"too many hints"——h_e ≥ n-h_s 时线性代数即可

### Hhan 稀疏秘密 O(h log²h) [S&P 2026]
- **创新**: 利用稀疏三值结构（h≪n），将阈值从 O(n) 降至 O(h log²h)
- **算法**: NonZeroEntryGuess — 贪心选最大内积，更新剥离
- **适用**: FHE 方案（n=2^15-2^16, h=32-192）
- **分析**: GAA 下的保守下界

### ILWE 软解析外溢 [ePrint 2026/2091]
- **创新**: 分布提示+BP 求解器从 SCA 泄漏推广到 **ILWE 代数样本**（Fiat-Shamir 签名攻击）
- **效果**: ML-DSA 时序泄漏场景签名需求 1.39 亿 → 225 万（62×）
- **信号**: LWE with Hints 框架开始外溢到非 KEM 场景，[[raw/paper-elghamrawy2026-ilwe]]

### 两步攻击策略优化 [2026 新增，求解器第四代]
- **创新**: BKZ 调度（块尺寸+tour 数）× 终格筛配置**联合选择**，替代"块尺寸估计+固定规则"——构格之后的"后半程"首次被系统优化
- **两步估计器**: 预测约减后 GS 剖面 + 秘密恢复概率（筛命中+提升）+ 时间/内存，择最低耗时可行策略
- **效果**: KYBER-512 + 190 完美提示单线程 **7 分钟**（CJC 1.6 小时、MN 7.4 小时，13.7×/63× 加速）；64 线程 170 提示 82 分钟；KYBER-768 325-330 提示 4.6-5.4 小时
- **技术栈**: flatter → BLASterDeepLLL → BLASterBKZ → BGJ 筛（现代格计算工程）
- **修正**: 块尺寸估计单独不足以比较两步策略——安全估计工具需升级为成功率+时间+内存联合估计，[[raw/paper-yang2026-lwe-hints-optimized]]

### ILWE 谱系：从 2020 奠基到 2026 先验感知求解（ML-DSA 随机性泄漏专用线）

与 DDGR 的"格约减提示"并行，ILWE（Inequality/Information LWE）路线把 ML-DSA 签名中的随机性泄漏建模为**带噪线性方程组**，用统计推断而非格约减求解。2024-2026 年该谱系在噪声容忍度和先验利用上快速演进：

| 论文 | 年份 | 关键创新 | 关键数据 |
|------|------|----------|----------|
| [[raw/paper-bronchain2024-small-norm-bp]] | 2024 | small-norm BP：拒绝采样**接受/拒绝 1 比特**即泄漏 | 攻破洗牌，TCHES 2024 |
| [[raw/paper-damm2026-one-noisy-bit]] | 2026 | filter-and-shift：噪声翻转概率 4^j→2^j | 容忍 **43% 噪声**，1/ℓ 密钥恢复 |
| [[raw/paper-zhang2026-prior-aware-ilwe]] | 2026 | 先验感知推断求解器 | p_flip 0.43 下仍可恢复，ML-DSA 时序泄漏场景 |
| [[raw/paper-liu2025-rejected-signatures]] | 2025 | 被拒绝签名也是泄漏源 | **<30 迹**恢复 ML-DSA，TIFS 2025 |

> ⚠️ **提示框架的"软解析"分支**: ILWE 谱系与 LWE Hints 共享"泄漏 → 线性约束"的建模思想，但用 BP/先验推断替代 BKZ。对 ML-DSA 而言，这条分支往往比格约减更高效——**当泄漏足够多时线性代数/统计推断即可，格约减只在泄漏稀疏时才必要**（与 Fouque "way too many hints" 结论一致）。

### 提示与攻击类型的映射

| 攻击/泄漏源 | 提示类型 | 来源论文 |
|------------|---------|---------|
| Hertzbleed NTT 泄漏 | mod-q | [[raw/paper-li2025-hertzbleed-hints]] |
| 解密失败不等式 | 不等式(半空间) | [[raw/paper-ravi2024-defeating-lcc]], [[raw/paper-dachman2023-geometric]] |
| HW(m') 泄漏 | 分布(概率) | [[raw/paper-ravi2024-defeating-lcc]] |
| CBD 采样器单迹 | 完美(坐标) | [[raw/paper-fouque2025-avengers]] |
| NTT 逆变换单迹 | 完美/模 | [PPM17, ADP18] |
| OpenFHE NTT 泄漏 | 完美/近似 | [[raw/paper-hhan2025-perfect-to-approx]] |
| Cold boot | 近似 | [ADP18] |
| DVFS 频率扰动（NTT 计算量） | 频率提示（跨泄漏模型） | [[raw/paper-yu2024-hints-from-hertz]] |
| ML-DSA 拒绝采样接受/拒绝 | 不等式（1 比特） | [[raw/paper-bronchain2024-small-norm-bp]] |

## 关联
- 相关实体: [[entities/kyber-kem]], [[entities/dilithium]], [[entities/nttru]]
- 相关概念: [[concepts/modular-hints]], [[concepts/lattice-reduction]], [[concepts/greedy-solver]], [[concepts/distribution-hints]], [[concepts/dbdd]], [[concepts/sparse-secret-lwe]]
- 参见: [[topics/lattice-reduction-attacks-on-lwe]], [[topics/sca-countermeasures-for-lattice-pqc]]

## 引用来源
- [1] [[raw/paper-ddgr2020-lwe-side-info]] — DDGR 原始框架，4 种提示类型，DBDD 定义
- [2] [[raw/paper-dachman2023-geometric]] — 几何视角扩展，不等式提示，组合提示
- [3] [[raw/paper-may2023-too-many-hints]] — "Too Many Hints" 制度定义
- [4] [[raw/paper-cao2025-refined-attack]] — 高斯消元改进
- [5] [[raw/paper-hermelink2025-generic-framework]] — 分布提示统一框架
- [6] [[raw/paper-fouque2025-avengers]] — "Way too many hints" 制度，CBD 采样器攻击
- [7] [[raw/paper-hhan2025-perfect-to-approx]] — 稀疏秘密 O(h log²h) 阈值
- [8] [[raw/paper-elghamrawy2026-ilwe]] — ILWE 软解析：分布提示外溢到 Fiat-Shamir 签名攻击（ePrint 2026/2091）
- [9] [[raw/paper-yang2026-lwe-hints-optimized]] — 两步攻击策略优化：KYBER-512 190 提示 7 分钟（2026）
- [10] [[raw/paper-bronchain2024-small-norm-bp]] — small-norm BP，拒绝采样 1 比特泄漏（TCHES 2024）
- [11] [[raw/paper-damm2026-one-noisy-bit]] — filter-and-shift，容忍 43% 噪声（2026）
- [12] [[raw/paper-zhang2026-prior-aware-ilwe]] — 先验感知 ILWE 推断求解器（2026）
- [13] [[raw/paper-liu2025-rejected-signatures]] — 被拒绝签名 SASCA，<30 迹（TIFS 2025）
- [14] [[raw/paper-yu2024-hints-from-hertz]] — DVFS 频率提示，ML-KEM 安全损失 ≥35%（CHES 2024）

## 变更记录
- 2026-08-05: 初始创建，来源 [[raw/paper-may2023-too-many-hints]] 等
- 2026-08-05: 更新——添加 DDGR [CRYPTO 2020] 和几何视角 [CRYPTO 2023] 的 raw 页面引用，添加 DBDD 概念链接，添加不等式提示
- 2026-08-05: 更新——添加 Fouque (way too many hints) 和 Hhan (O(h log²h)) 两条新路线，添加 sparse-secret-lwe 概念链接
- 2026-11-26: 更新——新增 ILWE 软解析路线（分布提示+BP 外溢到 ML-DSA 签名攻击，62× 样本缩减）
- 2026-12-07: 更新——新增两步攻击策略优化（求解器第四代：BKZ+终筛联合选择，KYBER-512 190 提示 7 分钟刷新 CJC 基线 13.7×）
- 2026-12-29: 新增 ILWE 谱系小节（small-norm BP / filter-and-shift 43% 噪声 / 先验感知求解器 / 被拒绝签名 <30 迹），提示映射表新增频率提示与拒绝采样不等式两行；引用来源扩至 14 篇
