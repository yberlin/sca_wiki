# Wiki 索引

> 总页面数: 31 | 最后更新: 2026-12-29

## 按类型

### 实体 (6)
- [[entities/kyber-kem]] — CRYSTALS-Kyber KEM (ML-KEM)，NIST 标准化的后量子密钥封装机制
- [[entities/dilithium]] — CRYSTALS-Dilithium (ML-DSA)，基于 MLWE 的后量子签名方案
- [[entities/nttru]] — NTTRU，基于 NTRU 假设的 NTT 友好加密方案
- [[entities/hertzbleed]] — Hertzbleed，将功率侧信道转化为远程频率侧信道的攻击方法
- [[entities/ravi-research-group]] — Prasanna Ravi 领衔的格基密码 SCA 研究团队
- [[entities/pqm4-library]] — ARM Cortex-M4 上的后量子密码实现库

### 概念 (16)
- [[concepts/sca-classification-kc-vs-cc]] — 侧信道攻击分类：已知密文 vs 选择密文
- [[concepts/oracle-attacks-pc-fd-df]] — 三种 Oracle 攻击：PC / FD / DF（含 DF 效率翻案、时序 oracle 与检错码多比特 oracle）
- [[concepts/ciphertext-sanity-check]] — 密文完整性检查防护
- [[concepts/decapsulation-failure-check]] — 解封装失败检查防护
- [[concepts/greedy-solver]] — 贪心求解器用于线性不等式密钥恢复
- [[concepts/masking-and-shuffling]] — 掩码与洗牌防护（含高阶掩码攻防动态）
- [[concepts/lwe-hints-framework]] — LWE with Hints 框架：DDGR → 几何扩展 → MN → Cao → Fouque → Hhan 演进
- [[concepts/modular-hints]] — 模提示：mod-q 提示的线性代数降维
- [[concepts/lattice-reduction]] — 格约减攻击：LLL 与 BKZ
- [[concepts/distribution-hints]] — 分布提示：统一概率信息的提示类型
- [[concepts/dbdd]] — DBDD（畸变有界距离解码）：LWE→uSVP 的中间问题
- [[concepts/sparse-secret-lwe]] — 稀疏三值秘密 LWE：O(h log²h) 提示恢复阈值
- [[concepts/ntt-side-channel-attacks]] — NTT 侧信道攻击：从 Primas 2017 到 HIT 2026 的演进（含指令周期泄漏与 DVFS 频率提示）
- [[concepts/fault-injection]] — 故障注入攻击：10 大类分类 + 持久故障新范式 + 密钥生成 FI 攻击面前移
- [[concepts/deep-learning-sca]] — 深度学习侧信道攻击：CNN/MLP/AdaBoost 方法
- [[concepts/microarchitectural-sca]] — 微架构侧信道攻击：GoFetch/KyberSlash/Hertzbleed/KyberStar 四路线

### 主题 (4)
- [[topics/ml-kem-ml-dsa-attack-defense-panorama]] — **总入口**：ML-KEM/ML-DSA 侧信道与故障攻击全景（攻击类型分类 × 攻击面矩阵 × 防护总表 × 研究空白）
- [[topics/sca-countermeasures-for-lattice-pqc]] — 格基 PQC 的侧信道防护全景综述（含 2025-2026 攻防前沿）
- [[topics/comparison-ravi2024-vs-prior-work]] — Ravi 2024 与已有 CC-SCA 工作的对比分析
- [[topics/lattice-reduction-attacks-on-lwe]] — 格约减攻击 LWE with Hints 全景

## 按来源

### 原始资料 (74)
#### 格约减攻击路线 (9)
- [[raw/paper-ddgr2020-lwe-side-info]] — "LWE with Side Information" (CRYPTO 2020) — **奠基论文**
- [[raw/paper-dachman2023-geometric]] — "Revisiting Security Estimation for LWE with Hints from a Geometric Perspective" (CRYPTO 2023)
- [[raw/paper-ravi2024-defeating-lcc]] — "Defeating Low-Cost Countermeasures against SCA in Lattice-based Encryption" (TCHES 2024)
- [[raw/paper-hermelink2025-generic-framework]] — "A Generic Framework for SCAs against LWE-based Cryptosystems" (2025)
- [[raw/paper-li2025-hertzbleed-hints]] — "Improved Attacks Against Lattice-Based KEMs Using Hints From Hertzbleed" (TCHES 2025)
- [[raw/paper-cao2025-refined-attack]] — "Refined Attack on LWE with Hints" (CRYPTO 2025)
- [[raw/paper-may2023-too-many-hints]] — "Too Many Hints – When LLL Breaks LWE" (Asiacrypt 2023)
- [[raw/paper-fouque2025-avengers]] — "Avengers assemble! Supervised learning meets lattice reduction" (TCHES 2025) — **CBD 采样器攻击**
- [[raw/paper-hhan2025-perfect-to-approx]] — "From Perfect to Approximate Hints" (IEEE S&P 2026) — **稀疏秘密 O(h log²h)**

#### NTT 侧信道攻击路线 (7)
- [[raw/paper-primas2017-single-trace-lattice]] — "Single-Trace SCA on Masked Lattice-Based Encryption" (CHES 2017) — **NTT 单迹攻击奠基**
- [[raw/paper-pessl2019-practical-ntt]] — "More Practical Single-Trace Attacks on the NTT" (LATINCRYPT 2019)
- [[raw/paper-hermelink2022-bp-shuffling-ntt]] — "Adapting BP to Counter Shuffling of NTTs" (TCHES 2023)
- [[raw/paper-bock2023-breaking-dpa-kyber]] — "Breaking DPA-Protected Kyber via Pair-Pointwise Multiplication" (ACNS 2024)
- [[raw/paper-qiao2023-ntt-meets-sis]] — "When NTT Meets SIS: Efficient SCA on Dilithium and Kyber" (2023)
- [[raw/paper-ravi2024-blind-sca-kyber]] — "ML-based Blind SCA on PQC-based KEMs" (ICCAD 2023)
- [[raw/paper-zhang2025-cc-sca-shuffled-kyber]] — "CC-SCA on Shuffled CRYSTALS-Kyber" (2025)

#### Dilithium SCA 与防护 (4)
- [[raw/paper-wang2023-single-trace-dilithium]] — "Single-Trace SCA on CRYSTALS-Dilithium: Myth or Reality?" (2023)
- [[raw/paper-wang2024-single-trace-dilithium]] — "Single Trace is All It Takes: Efficient SCA on Dilithium" (2024)
- [[raw/paper-hermelink2025-masked-mldsa-attack]] — "Finding and Protecting the Weakest Link in Masked ML-DSA" (CRYPTO 2025)
- [[raw/paper-coron2023-masked-dilithium-gadgets]] — "Improved Gadgets for High-Order Masking of Dilithium" (TCHES 2023)

#### 故障注入攻击 (14)
- [[raw/paper-bruinderink2018-dfa-deterministic-lattice]] — "Differential Fault Attacks on Deterministic Lattice Signatures" (TCHES 2018) — **格签名 FI 奠基**
- [[raw/paper-pessl2021-fault-cca-kem]] — "Fault Attacks on CCA-secure Lattice KEMs" (TCHES 2021) — **格 KEM FI 奠基**
- [[raw/paper-hermelink2021-fault-cc-kyber]] — "Fault-Enabled CC Attacks on Kyber" (INDOCRYPT 2021) — **FI+CC 组合**
- [[raw/paper-delvaux2022-roulette]] — "Roulette: Diverse Fault Attacks on Masked Kyber" (TCHES 2022) — **掩码反直觉**
- [[raw/paper-ravi2022-fiddling-twiddle-ntt]] — "Fiddling the Twiddle Constants — NTT FI" (2022) — **NTT FI**
- [[raw/paper-jendral2023-single-trace-masked-kyber]] — "Single-Trace on Masked+Shuffled Kyber" (HOST 2024) — **FI+DL 组合**
- [[raw/paper-elghamrawy2023-mlwe-to-rlwe]] — "From MLWE to RLWE: DFA on Dilithium" (TCHES 2023) — **MLWE→RLWE 降维**
- [[raw/paper-wang2024-keccak-fault]] — "Beware of Keccak: Fault Attacks on SHA-3" (2024) — **Keccak FI**
- [[raw/paper-bauer2024-fault-resistant-ntt]] — "A Fault-Resistant NTT" (TCHES 2024) — **NTT FI 防护**
- [[raw/paper-krahmer2024-correction-fault-dilithium]] — "Correction Fault Attacks on Randomized Dilithium" (TCHES 2024) — **校正故障**
- [[raw/paper-jendral2024-hedged-dilithium-fi]] — "Single Trace FI on Hedged Dilithium" (FDTC 2024) — **Hedged 单迹**
- [[raw/paper-mishra2024-probabilistic-fault-countermeasure]] — "Probabilistic Algorithms for Countering FI" (2024) — **概率化防护**
- [[raw/paper-bauer2025-forging-dilithium-falcon]] — "Forging Dilithium and Falcon by Single FI" (FDTC 2023) — **验证绕过**
- [[raw/paper-valsaraj2025-randomness-fault-pqc]] — "When Randomness Isn't Random: FI on PQ Standards" (2025) — **种子指针**

#### 综述与硬件 (2)
- [[raw/paper-ravi2022-sca-fia-survey]] — "SCA and FIA over Lattice-based PQC (Kyber, Dilithium): Survey" (ACM TECS 2024) — **最全面综述**
- [[raw/paper-raj2024-mldsa-hardware-masking]] — "Improved ML-DSA Hardware with First-Order Masking" (2024)

#### 2025-2026 前沿补充 (8)
- [[raw/paper-bernstein2025-kyberslash]] — "KyberSlash: Exploiting secret-dependent division timings" (TCHES 2025) — **实现级时序漏洞，官方参考代码中招**
- [[raw/paper-chen2024-gofetch]] — "GoFetch: Breaking Constant-Time via DMPs" (USENIX Security 2024) — **Apple DMP 微架构攻击 Kyber/Dilithium**
- [[raw/paper-abouhaidar2025-crowhammer]] — "Crowhammer: Rowhammer Attack on Falcon" (CRYPTO 2025) — **软件层持久故障，Falcon RCDT**
- [[raw/paper-kaihara2026-falcon-sqrt]] — "Square Root of All Evil" (2026) — **单故障 100% Falcon 密钥恢复**
- [[raw/paper-tosun2025-nonprofiled-hocpa]] — "Non-Profiled Higher-Order SCA against LBC" (IACR CiC 2025) — **三阶掩码非剖析攻破**
- [[raw/paper-zhao2026-rejection-matters]] — "Rejection Matters: ML-DSA via Public Templates" (ePrint 2026/056) — **拒绝采样泄漏+公开模板**
- [[raw/paper-2026-ldpc-df-oracle]] — "Unlocking DF Oracles: LDPC Attack on ML-KEM" (ePrint 2026/070) — **DF oracle 效率超越 PC**
- [[raw/paper-peng2025-adaptive-template-cbd]] — "Adaptive Template Attacks on Kyber's Binomial Sampler" (TCHES 2025) — **跨设备单迹 CBD 攻击**

#### CCS 2026 批次与同期 (6)
- [[raw/paper-zhao2026-horizontal-fusion]] — "When Module Lattice Leaks: Horizontal Fusion Attacks on ML-DSA" (**ACM CCS 2026 主会**) — **非剖析 4 迹破 ML-DSA-87，模格结构泄漏**
- [[raw/paper-elghamrawy2026-ilwe]] — "Keep Track of Your Errors: Solving ILWE" (ePrint 2026/2091) — **分布提示外溢签名场景，62× 样本缩减**
- [[raw/paper-jaiswal2026-default-correct]] — "Default Correct: Comparison Booleanisation of Kyber-KEM" (ePrint 2026/2069) — **FO 比较布尔化新故障面，36 配置全破**
- [[raw/paper-wang2025-onepiece]] — "Secret in OnePiece: Single-Bit Fault Attack on Kyber" (SAC 2025) — **掩码解码器放大效应**
- [[raw/paper-jahandideh2026-too-small]] — "Too Small to Hide: Single-Trace Key Recovery from ML-KEM KG" (ACTIVE 2026 @ CCS) — **KG 攻击面第三证**
- [[raw/paper-active2026-workshop]] — "ACTIVE 2026 论文集" (@ CCS 2026) — **编译器泄漏/集成学习/掩码 NTT**

#### 系统检索补遗 (22)
- [[raw/paper-kumar2026-keyber]] — "Keyber: SIFA on ML-KEM Key Generation" (ePrint 2026/2766) — **首个 KG SIFA，≤30k 不等式端到端恢复**
- [[raw/paper-rohit2026-clock-glitch-keygen]] — "Clock Glitching ML-KEM KeyGen" (AsianHOST 2026) — **跳过 e 加法，2041 试验 4.07%**
- [[raw/paper-meng2026-mldsa-rejection-sampling-fi]] — "ML-DSA Rejection Sampling FI" (ePrint 2026/2567) — **30k 注入，第三检查与 sign-then-verify 互补**
- [[raw/paper-belaid2026-sucre]] — "SUCRE: Shuffle-Demasking Unified Gadget" (TCHES 2026) — **保持 ‖·‖∞，比 Coron 快 4-6×**
- [[raw/paper-tosun2026-risqrypt]] — "RISQrypt: Unified Masked HW/SW ML-KEM+ML-DSA" (ePrint 2026/312) — **首个统一掩码协同设计，11.3×**
- [[raw/paper-urrutibeaskoa2026-absorbing-problem]] — "An Absorbing Problem" (arXiv 2612.26575) — **硬件掩码 Keccak 同周期二阶泄漏，9M 迹破 ML-KEM-768**
- [[raw/paper-ulitzsch2022-bit-fiddling]] — "Bit-Fiddling SCA on Dilithium" (SAC 2022) — **ML-DSA 剖析 SCA 奠基**
- [[raw/paper-bronchain2024-small-norm-bp]] — "Small-Norm BP: ML-DSA Rejection Sampling Leak" (TCHES 2024) — **接受/拒绝 1 比特即泄漏**
- [[raw/paper-damm2026-one-noisy-bit]] — "One Noisy Bit to Rule Them All" (2026) — **filter-and-shift，容忍 43% 噪声**
- [[raw/paper-zhang2026-prior-aware-ilwe]] — "From Regression to Prior-Aware Inference" (2026) — **先验感知 ILWE 求解器**
- [[raw/paper-liu2025-rejected-signatures]] — "Release the Rejected Signatures" (TIFS 2025) — **被拒绝签名 SASCA，<30 迹**
- [[raw/paper-fan2025-mta-dilithium]] — "MTA on Dilithium" (TIFS 2025) — **新增 ŵ 泄漏源，15/11/9 迹**
- [[raw/paper-fan2026-template-masked-dilithium]] — "Masked MTA on Dilithium" (TCAD 2026) — **攻破一二阶掩码，14 迹**
- [[raw/paper-huang2025-mulleak]] — "MulLeak: Multiplication Cycle Leak" (TCHES 2025) — **乘法指令周期级回归**
- [[raw/paper-nkotto2025-pair-pointwise-ta-cpa]] — "Pair-Pointwise LDA Template + CPA" (2025) — **≤40 迹恢复 ML-KEM**
- [[raw/paper-karlov2021-power-analysis-kyber]] — "Power Analysis of Kyber on Cortex-M4" (2021) — **ML-KEM CPA 奠基**
- [[raw/paper-wang2024-masked-keccak-second-order]] — "二阶 CPA on Masked Keccak" (密码学报 2024) — **648 迹破一阶掩码 Kyber768**
- [[raw/paper-li2024-mv-pc-higher-order-kyber]] — "MV-PC Higher-Order Template on Kyber" (2024) — **多变量模板高阶扩展**
- [[raw/paper-shen2023-find-bad-apples]] — "Find the Bad Apples" (TCHES 2023) — **检错码 PC oracle，查询数减 41%**
- [[raw/paper-li2025-grafted-trees]] — "Grafted Trees for ML-KEM DF Attack" (DATE 2025) — **嫁接树再减 42.5%**
- [[raw/paper-yu2024-hints-from-hertz]] — "Hints from Hertz" (CHES 2024) — **DVFS 频率提示，≥35% 安全损失**
- [[raw/advisory-wolfssl-mlkem-cves]] — "wolfSSL ML-KEM CVEs" (2026) — **CVE-2026-10097 FO 比较遗漏 + CVE-2026-122046 KyberStar UMULL**

#### 用户投放新论文 (2)
- [[raw/paper-nie2026-hit]] — "HIT: Single-Pass Inference for Single-Trace NTT SCA" (2026, 上海交大) — **SASCA 范式跃迁：树形单遍推断替代 loopy BP，首个 ML-DSA NTT 单迹分析攻击**
- [[raw/paper-yang2026-lwe-hints-optimized]] — "Optimized Solving Strategy and Two-Step Estimator for LWE with Hints" (2026, 信工大) — **两步攻击联合优化：KYBER-512 190 提示 7 分钟**
