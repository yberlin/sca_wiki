# CRYSTALS-Kyber KEM

> **类型**: entity
> **创建时间**: 2026-08-05
> **最后更新**: 2026-12-29
> **来源**: [[raw/paper-ravi2024-defeating-lcc]]

## 摘要

CRYSTALS-Kyber 是一种基于 Module Learning With Errors (MLWE) 问题的密钥封装机制（KEM），于 2022 年 7 月被 NIST 选为第一个标准化的后量子 KEM 算法。Kyber 即将大规模部署于各类计算设备，包括资源受限的嵌入式微控制器。

## 详情

### 数学基础

- **底层困难问题**: Module Learning With Errors (MLWE)
- **多项式环**: R_q = Z_q/(X^n + 1), 其中 q = 3329, n = 256
- **模维度**: R_q^k, k = 2/3/4 (对应 NIST 安全等级 1/3/5)
- **噪声分布**: 中心化二项分布 (Centered Binomial Distribution, CBD), 范围 [-η, η]

### 参数集

| 参数集 | 安全等级 | k | n | q |
|-------|---------|---|---|---|
| Kyber512 | NIST L1 | 2 | 256 | 3329 |
| Kyber768 | NIST L3 | 3 | 256 | 3329 |
| Kyber1024 | NIST L5 | 4 | 256 | 3329 |

### 密钥生成 (CPAPKE.KeyGen)
1. A ← U(R_q^{k×k}) — 均匀随机矩阵
2. (s, e) ← χ(R_q^k) × χ(R_q^k) — 从 CBD 采样秘密和错误
3. b = A·s + e — MLWE 实例
4. 公钥 pk = (A, b), 秘密密钥 sk = s

### 加密 (CPAPKE.Enc)
1. 采样 r, e1, e2 ← χ
2. u = A^T·r + e1
3. v = ⟨b, r⟩ + e2 + ⌊q/2⌉·m
4. 压缩 c1 = ⌊u⌉_{q→p}, c2 = ⌊v⌉_{q→T}

### 解密 (CPAPKE.Dec)
1. u' = ⌊c1⌉_{p→q} (解压)
2. v' = ⌊c2⌉_{T→q} (解压)
3. m' = v' - ⟨s, u'⟩ — 噪声消息多项式
4. m = ⌊m'⌉_{q→2} — 解码为消息比特

### CCA 安全性 (FO 变换)
- IND-CPA 安全的 PKE 通过 Fujisaki-Okamoto (FO) 变换转化为 IND-CCA 安全的 KEM
- 解封装时重新加密并比对密文，验证合法性
- 理论上提供强 CCA 安全保证，但侧信道攻击可绕过

### 噪声消息多项式 m'

解密中的核心中间值：
- m' = ⌊q/2⌉·m + Δm
- Δm = ⟨e, r⟩ - ⟨s, e1 + Δu⟩ + e2 + Δv
- Δm 的标准差 σ(Δm[i]) ≈ 79 (Kyber768)
- m'[i] 的分布围绕 q/2 (当 m[i]=1) 或 0 (当 m[i]=0) 的窄钟形分布

### 实现库
- **pqm4**: ARM Cortex-M4 上的后量子密码库，包含参考和汇编优化实现
- **mkm4**: 一阶掩码 Kyber 实现库

### 实现级与微架构攻击面（2024-2026 新增）
- **秘密依赖除法时序** [[raw/paper-bernstein2025-kyberslash]]: KyberSlash1/2，官方参考代码在内多个实现的 `poly_frommsg`/`poly_compress` 含变时除法，远程计时分钟级恢复（TCHES 2025）
- **DMP 预取器** [[raw/paper-chen2024-gofetch]]: Apple M 系列 DMP 击穿常时间实现，Kyber-512 约 54 分钟（USENIX Security 2024）
- **FO 比较布尔化故障** [[raw/paper-jaiswal2026-default-correct]]: 比较=累加→布尔化→cmov 流水线，布尔化 glitch 强制 accept-everything，36 配置全破且绕过 Xagawa default-fail 防护（ePrint 2026/2069）
- **掩码解码器单比特 FI** [[raw/paper-wang2025-onepiece]]: 掩码放大单比特故障，stuck-at 等效 bit-flip，36K-4M 不等式恢复（SAC 2025）
- **密钥生成单迹** [[raw/paper-jahandideh2026-too-small]] / [[raw/paper-peng2025-adaptive-template-cbd]] / [[raw/paper-fouque2025-avengers]]: KG 阶段三次独立证实脆弱
- **密钥生成故障注入（2026 新攻击面）** [[raw/paper-kumar2026-keyber]] / [[raw/paper-rohit2026-clock-glitch-keygen]]: 单故障 SIFA（≤30k 不等式）或单指令跳过（t′=As 高斯消元，4.07%），KG 成为 SCA+FI 双重软肋
- **pair-pointwise 乘法指令泄漏** [[raw/paper-karlov2021-power-analysis-kyber]] / [[raw/paper-huang2025-mulleak]] / [[raw/paper-nkotto2025-pair-pointwise-ta-cpa]]: 从 CPA（2021）→ 周期级回归攻 stack-optimized（2025）→ 公开数据集 LDA 模板 ≤40 迹（2025）
- **掩码 Keccak 二阶/高阶** [[raw/paper-wang2024-masked-keccak-second-order]] / [[raw/paper-li2024-mv-pc-higher-order-kyber]] / [[raw/paper-urrutibeaskoa2026-absorbing-problem]]: 软件 648 迹破一阶掩码 Kyber768；硬件同周期共享更新 9M 迹破 ML-KEM-768——掩码 Keccak 是 FO 变换软肋
- **PC oracle 效率线** [[raw/paper-shen2023-find-bad-apples]] / [[raw/paper-li2025-grafted-trees]]: 检错码减 41% 迹，嫁接树再减 42.5%
- **NTT 频率提示** [[raw/paper-yu2024-hints-from-hertz]]: DVFS 频率信道攻 NTT，≥35% 安全损失（CHES 2024）
- **wolfSSL 实现 CVE** [[raw/advisory-wolfssl-mlkem-cves]]: CVE-2026-10097（FO 比较漏 32 字节，~350 密文破 ML-KEM-1024）、CVE-2026-122046（KyberStar UMULL 时序）

## 关联
- 相关概念: [[concepts/sca-classification-kc-vs-cc]], [[concepts/oracle-attacks-pc-fd-df]]
- 相关攻击: [[concepts/sca-classification-kc-vs-cc]], [[concepts/oracle-attacks-pc-fd-df]]
- 相关防护: [[concepts/ciphertext-sanity-check]], [[concepts/decapsulation-failure-check]], [[concepts/masking-and-shuffling]]
- 相关格约减: [[concepts/lwe-hints-framework]], [[concepts/lattice-reduction]], [[concepts/modular-hints]], [[concepts/distribution-hints]]
- 相关攻击面: [[concepts/ntt-side-channel-attacks]], [[concepts/fault-injection]], [[concepts/deep-learning-sca]]
- 相关团队: [[entities/ravi-research-group]]
- 相关方案: [[entities/dilithium]], [[entities/nttru]]
- 参见: [[topics/sca-countermeasures-for-lattice-pqc]], [[topics/lattice-reduction-attacks-on-lwe]], [[topics/comparison-ravi2024-vs-prior-work]], [[topics/ml-kem-ml-dsa-attack-defense-panorama]]（**攻防全景总入口**）

## 引用来源
- [1] [[raw/paper-ravi2024-defeating-lcc]] — Kyber KEM 规范与 SCA 分析
- [2] [ABD+20] CRYSTALS-Kyber (version 3.0) 规范文档
- [3] [[raw/paper-may2023-too-many-hints]] — Kyber 的 LWE with hints 攻击门槛
- [4] [[raw/paper-cao2025-refined-attack]] — Kyber 的高斯消元改进攻击
- [5] [[raw/paper-li2025-hertzbleed-hints]] — Kyber 的 Hertzbleed + 低维格攻击
- [6] [[raw/paper-hermelink2025-generic-framework]] — Kyber 的分布提示框架
- [7] [[raw/paper-ddgr2020-lwe-side-info]] — LWE with Hints 奠基框架（通用安全估计工具）
- [8] [[raw/paper-dachman2023-geometric]] — 几何视角安全估计修正
- [9] [[raw/paper-fouque2025-avengers]] — CBD 采样器单迹攻击，密钥生成阶段攻击面
- [10] [[raw/paper-hhan2025-perfect-to-approx]] — 稀疏秘密 O(h log²h) 阈值（FHE 场景参考）
- [11] [[raw/paper-primas2017-single-trace-lattice]] — 首个 Kyber NTT 单迹攻击（奠基）
- [12] [[raw/paper-pessl2019-practical-ntt]] — 实用化 NTT 单迹攻击（213 模板）
- [13] [[raw/paper-hermelink2022-bp-shuffling-ntt]] — BP 突破洗牌防护
- [14] [[raw/paper-ravi2022-fiddling-twiddle-ntt]] — NTT twiddle 常数故障注入
- [15] [[raw/paper-bock2023-breaking-dpa-kyber]] — 不完整 NTT pair-pointwise mult 模板攻击
- [16] [[raw/paper-jendral2023-single-trace-masked-kyber]] — VFI+DL 组合攻击掩码+洗牌
- [17] [[raw/paper-qiao2023-ntt-meets-sis]] — SIS 辅助恢复（64 系数即可）
- [18] [[raw/paper-ravi2024-blind-sca-kyber]] — 首个盲 SCA（无需密文）
- [19] [[raw/paper-zhang2025-cc-sca-shuffled-kyber]] — CC-SCA 突破洗牌（MLP 分类器）
- [20] [[raw/paper-ravi2022-sca-fia-survey]] — SCA/FIA 综述（Ravi, ACM TECS 2024）
- [21] [[raw/paper-pessl2021-fault-cca-kem]] — 首个格 KEM FI 攻击（FO 变换, TCHES 2021）
- [22] [[raw/paper-hermelink2021-fault-cc-kyber]] — FI+CC 组合攻击（INDOCRYPT 2021）
- [23] [[raw/paper-delvaux2022-roulette]] — Roulette 掩码反直觉攻击（TCHES 2022）
- [24] [[raw/paper-valsaraj2025-randomness-fault-pqc]] — 种子指针 LFI 攻击，100% 成功率（2025）
- [25] [[raw/paper-bernstein2025-kyberslash]] — KyberSlash 秘密依赖除法时序漏洞，远程分钟级恢复（TCHES 2025）
- [26] [[raw/paper-chen2024-gofetch]] — GoFetch DMP 微架构攻击，常时间实现被硬件层击穿（USENIX Security 2024）
- [27] [[raw/paper-2026-ldpc-df-oracle]] — DF oracle LDPC 信念传播，2950 查询超越 PC oracle（ePrint 2026/070）
- [28] [[raw/paper-peng2025-adaptive-template-cbd]] — CBD 采样器跨设备自适应模板单迹攻击（TCHES 2025）
- [29] [[raw/paper-jaiswal2026-default-correct]] — Default Correct：FO 比较布尔化新故障面，36 配置全破含 default-fail 防护（ePrint 2026/2069）
- [30] [[raw/paper-wang2025-onepiece]] — OnePiece：掩码消息解码器单比特故障攻击，掩码放大效应（SAC 2025）
- [31] [[raw/paper-jahandideh2026-too-small]] — KG 单迹密钥恢复（ACTIVE 2026 @ CCS）
- [32] [[raw/paper-tosun2025-nonprofiled-hocpa]] — 高阶非剖析 HOCPA，三阶掩码 Kyber 14500 迹（CiC 2025）
- [33] [[raw/paper-nie2026-hit]] — HIT 层次推断树：NTT 单迹攻击 900× 加速，20 迹 100% 恢复 KG 秘密（2026）
- [34] [[raw/paper-yang2026-lwe-hints-optimized]] — LWE with Hints 两步攻击优化：190 提示 7 分钟恢复 Kyber-512 密钥（2026）
- [35] [[raw/paper-kumar2026-keyber]] — Keyber：ML-KEM 密钥生成首个 SIFA，单故障 + ≤30k 不等式端到端恢复（ePrint 2026/2766）
- [36] [[raw/paper-rohit2026-clock-glitch-keygen]] — 时钟毛刺跳过 e 加法 → t′=As 高斯消元，4.07% 完整恢复（AsianHOST 2026）
- [37] [[raw/paper-karlov2021-power-analysis-kyber]] — Kyber 解封装多项式乘法 CPA 早期奠基（ePrint 2021/1311）
- [38] [[raw/paper-huang2025-mulleak]] — MulLeak：乘法指令周期级泄漏攻 stack-optimized pqm4（TCHES 2025）
- [39] [[raw/paper-nkotto2025-pair-pointwise-ta-cpa]] — 公开数据集上 pair-pointwise LDA 模板 ≤40 迹 + CPA（ePrint 2025/1577）
- [40] [[raw/paper-wang2024-masked-keccak-second-order]] — 掩码 Keccak 二阶 PC oracle，648 迹破一阶掩码 Kyber768（密码学报 2024）
- [41] [[raw/paper-li2024-mv-pc-higher-order-kyber]] — MV-PC 扩展到高阶掩码 Kyber，Keccak absorb 目标（Springer 2027）
- [42] [[raw/paper-urrutibeaskoa2026-absorbing-problem]] — 统一 FPGA 掩码 Keccak 二阶单变量泄漏，9M 迹破 ML-KEM-768（arXiv 2026）
- [43] [[raw/paper-shen2023-find-bad-apples]] — 不完美 PC oracle 检错码，迹数减 41%（TCHES 2023）
- [44] [[raw/paper-li2025-grafted-trees]] — 嫁接树 MV-PC oracle，查询数再减 42.5%（DATE 2025）
- [45] [[raw/paper-yu2024-hints-from-hertz]] — NTT 频率提示（DVFS），≥35% 安全损失（CHES 2024）
- [46] [[raw/advisory-wolfssl-mlkem-cves]] — wolfSSL CVE-2026-10097（FO 比较不完整）与 CVE-2026-122046（KyberStar）

## 变更记录
- 2026-08-05: 初始创建，来源 [[raw/paper-ravi2024-defeating-lcc]]
- 2026-08-05: 更新——添加 4 篇新论文的交叉引用（格约减攻击路线）
- 2026-08-05: 更新——添加 DDGR 和几何视角两篇奠基论文引用
- 2026-08-05: 更新——添加 Fouque (CBD 采样器攻击) 和 Hhan (稀疏秘密) 引用
- 2026-08-06: 更新——添加 10 篇 SCA/FIA 论文引用（NTT 攻击、故障注入、洗牌突破、盲 SCA 等），新增 NTT/故障/DL 攻击面交叉引用
- 2026-11-24: 更新——添加 4 篇故障注入论文引用（FO 变换 FI 奠基、Roulette、种子指针 LFI），Kyber FI 攻击面从 1 篇扩展到 5 篇
- 2026-11-26: 更新——补入 KyberSlash/GoFetch/LDPC-DF/Peng 模板/OnePiece/Default-Correct/KG 单迹/HOCPA 8 篇引用，新增实现级时序、微架构、掩码解码器 FI、FO 布尔化 FI、密钥生成五个攻击面维度
- 2026-12-07: 更新——补入 HIT（NTT 单迹求解器范式跃迁，20 迹 100% KG 恢复）与 LWE Hints 两步攻击优化（190 提示 7 分钟）两篇用户投放论文
- 2026-12-29: 更新——系统检索补遗 12 篇：新增密钥生成 FI（Keyber/Clock Glitch）、pair-pointwise 三联作、掩码 Keccak 二阶/高阶三联作、PC oracle 效率线、NTT 频率提示、wolfSSL CVE 案例集；引用扩至 46 篇；新增全景入口 [[topics/ml-kem-ml-dsa-attack-defense-panorama]]
