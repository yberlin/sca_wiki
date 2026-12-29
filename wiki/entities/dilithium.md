# CRYSTALS-Dilithium 签名方案

> **类型**: entity
> **创建时间**: 2026-08-05
> **最后更新**: 2026-12-29
> **来源**: [[raw/paper-may2023-too-many-hints]], [[raw/paper-cao2025-refined-attack]]

## 摘要

CRYSTALS-Dilithium（标准化名称 ML-DSA）是基于 Module-LWE 的后量子数字签名方案，由 NIST 于 2022 年选为标准化签名算法之一。与 Kyber 共享 Crystals 家族的数学基础，但用于签名而非密钥封装。

## 详情

### 数学基础
- **底层问题**: Module-LWE (与 Kyber 相同)
- **秘密密钥**: (s, e) 同时存储（Kyber 仅存 s）
- **签名计算**: 对加盐哈希 h 计算 ⟨h, s⟩ 和 ⟨h, e⟩
- **泄漏面**: s 和 e 的内积都可能泄漏

### 参数集

| 参数集 | 安全等级 | n | q | 密钥维度 |
|-------|---------|---|---|---------|
| Dilithium-512 | NIST L2 | 512 | 大 q | — |
| Dilithium-1024 | NIST L5 | 1024 | 大 q | — |

### 在侧信道研究中的位置
- Dilithium 存储 (s, e)，签名计算涉及两者的内积 → 泄漏面比 Kyber 更宽
- [[raw/paper-may2023-too-many-hints]]: Dilithium-1024 需 876 个 mod-q 提示（85%）或 463 个完美提示（45%），大 q 允许最大剩余维度 148
- [[raw/paper-cao2025-refined-attack]]: Dilithium-1024 too-many-hints 门槛 450（vs MN 463），44.9 min
- > ⚠️ 知识空白（已填补）: 以下论文填补了 Dilithium SCA 的空白

### 与 Kyber 的对比
- Kyber (ML-KEM): 仅存 s, 解密计算 ⟨c, s⟩
- Dilithium (ML-DSA): 存 (s, e), 签名计算 ⟨h, s⟩ 和 ⟨h, e⟩
- Dilithium 的泄漏面更宽，但大 q 提供更好的抗 LLL 能力

### Dilithium 侧信道攻击面
- **单迹 DL 攻击** [[raw/paper-wang2023-single-trace-dilithium]]: 密钥解包泄露，深度学习辅助功率分析，9% 单迹成功率
- **高效单迹攻击** [[raw/paper-wang2024-single-trace-dilithium]]: CNN 模板 + 线性回归，60% 单迹成功率，5 分钟
- **NTT+SIS 攻击** [[raw/paper-qiao2023-ntt-meets-sis]]: Dilithium2 仅需 32 系数，2000 迹，0.5 分钟，快 400×
- **掩码 ML-DSA 攻击** [[raw/paper-hermelink2025-masked-mldsa-attack]]: 分析掩码 ML-DSA 的最薄弱环节 y，CRYPTO 2025
- **拒绝采样 PTA** [[raw/paper-zhao2026-rejection-matters]]: 拒绝+接受尝试泄漏并用公开模板，96 迹恢复 c、约 300 迹恢复密钥，hedged 不设防 (ePrint 2026/056)
- **水平融合攻击** [[raw/paper-zhao2026-horizontal-fusion]]: Â·ŷ 逐行复用 ŷ 的模格结构泄漏，非剖析 4 迹恢复 ML-DSA-87、一阶掩码 ≤90 迹——**CCS 2026 主会，非剖析纪录** (DOI 10.1145/3830454.3846766)
- **ILWE 软解析** [[raw/paper-elghamrawy2026-ilwe]]: ILWE 样本导出分布提示+BP 求解，时序泄漏场景签名需求 1.39 亿→225 万（62×），证明 CILWE 攻击影响被系统性低估 (ePrint 2026/2091)
- **HIT 单迹分析攻击** [[raw/paper-nie2026-hit]]: 层次推断树替代 loopy BP，突破 q=8,380,417 模数屏障——**首个 ML-DSA NTT 单迹分析攻击**，ML-DSA-44 多项式 100%（80 迹）/完整 s₁ 100%（20 剖析向量）/每多项式 <1s (2026)
- **剖析 SCA 奠基：bit-unpacking 微泄漏** [[raw/paper-ulitzsch2022-bit-fiddling]]: 签名生成 polyz_unpack 微小泄漏 + ML 剖析 + 最小二乘 + ILP → 端到端等价密钥恢复，2 签名 10 分钟/单签名 60%（SAC 2022）
- **多变量模板攻击 MTA** [[raw/paper-fan2025-mta-dilithium]]: 首次利用 ŵ=Âŷ 泄漏（可达 û 的 K 倍），联合 û=ĉ·ŝ₁ 双源，**15/11/9 迹**恢复 Dilithium 2/3/5 的 s₁（TIFS 2025）
- **掩码 MTA（攻破一二阶掩码）** [[raw/paper-fan2026-template-masked-dilithium]]: 双损失相似度学习 + NTT 域 Ŵ=Âŷ 泄漏源，攻破一阶与二阶掩码 Dilithium，非掩码 14 迹完整恢复（TCAD 2026）
- **小范数乘法 BP（攻破洗牌）** [[raw/paper-bronchain2024-small-norm-bp]]: 观察或注入后验偏差 + 信念传播跨签名累积；仅"接受/拒绝"1 比特即可利用；对洗牌实现有效（TCHES 2024）
- **被拒绝签名的力量** [[raw/paper-liu2025-rejected-signatures]]: 统一因子图联合有效+被拒绝签名 SASCA，迹数减 ≥50%，**仅被拒绝签名 <30 迹**恢复（TIFS 2025）
- **ILWE 随机数泄漏谱系** [[raw/paper-damm2026-one-noisy-bit]] / [[raw/paper-zhang2026-prior-aware-ilwe]]: 1 比特 y/签名 → FS-ILWE；filter-and-shift 把 4^j 降为 2^j、43% 噪声仍可恢复；先验感知求解器进一步降低样本需求（CiC 2026 / arXiv 2026）

### Dilithium 防护措施
- **高阶掩码 gadgets** [[raw/paper-coron2023-masked-dilithium-gadgets]]: ShiftMod + 布尔到算术转换，TCHES 2023
- **硬件一阶掩码** [[raw/paper-raj2024-mldsa-hardware-masking]]: 首个 ML-DSA 受保护硬件，100 万迹验证
- **SUCRE 拒绝采样防护** [[raw/paper-belaid2026-sucre]]: 洗牌-去掩码一体化 gadget，保持 ‖·‖∞ 免掩码转换，比 Coron TCHES 2024 快 4-6×，πnt-MLWR 假设形式化证明（TCHES 2026）
- **RISQrypt 统一掩码硬件** [[raw/paper-tosun2026-risqrypt]]: 首个 ML-KEM+ML-DSA 统一掩码 HW/SW 协同设计，掩码 ML-DSA-65 签名 1230K 周期，11.3× 提速，t-probing 证明（ePrint 2026/312）

### Dilithium 故障注入
- **NTT twiddle 故障** [[raw/paper-ravi2022-fiddling-twiddle-ntt]]: 签名伪造 + 验证绕过
- **Keccak 故障** [[raw/paper-wang2024-keccak-fault]]: 7 种策略（签名伪造、验证绕过）

### Dilithium 专用故障注入攻击（扩展）
- **确定性 DFA 奠基** [[raw/paper-bruinderink2018-dfa-deterministic-lattice]]: nonce 重用，65.2% 执行时间易受攻击 (TCHES 2018)
- **MLWE→RLWE 降维** [[raw/paper-elghamrawy2023-mlwe-to-rlwe]]: 指令跳过 → MLWE 降为 RLWE + LWE Hints 框架 (TCHES 2023)
- **校正故障** [[raw/paper-krahmer2024-correction-fault-dilithium]]: 两种攻击（指令跳过 + 矩阵 A 故障），512-1024 签名 (TCHES 2024)
- **Hedged 单迹** [[raw/paper-jendral2024-hedged-dilithium-fi]]: VFI 跳过 SHAKE256 种子，58.2% 单迹成功率 (FDTC 2024)
- **验证绕过** [[raw/paper-bauer2025-forging-dilithium-falcon]]: 单次故障使任意消息签名被验证通过 (FDTC 2023)
- **种子指针** [[raw/paper-valsaraj2025-randomness-fault-pqc]]: LFI 破坏种子指针，签名伪造 100% 成功率 (2025)
- **拒绝采样 FI 系统评估** [[raw/paper-meng2026-mldsa-rejection-sampling-fi]]: 证明专利"第三检查"非独立（重复检查 2），30k 注入实证 z 范数检查跳过检测率 0%，完整恢复 s₁（1024 系数）；**第三检查与 sign-then-verify 互补，单用任一不够**（x86 开销 0.04-0.05% vs 22-24%）（ePrint 2026/2567）
- **密钥生成 FI** : 尚无公开工作——**研究空白**（ML-KEM 已有 Keyber/Clock Glitch 双联作）

## 关联
- 相关实体: [[entities/kyber-kem]]
- 相关概念: [[concepts/lwe-hints-framework]], [[concepts/lattice-reduction]], [[concepts/ntt-side-channel-attacks]], [[concepts/fault-injection]], [[concepts/deep-learning-sca]]
- 参见: [[topics/sca-countermeasures-for-lattice-pqc]], [[topics/ml-kem-ml-dsa-attack-defense-panorama]]（**攻防全景总入口**）

## 引用来源
- [1] [[raw/paper-may2023-too-many-hints]] — Dilithium 的提示需求量
- [2] [[raw/paper-cao2025-refined-attack]] — Dilithium 的改进攻击
- [3] [[raw/paper-wang2023-single-trace-dilithium]] — 首个 Dilithium 单迹 DL 攻击
- [4] [[raw/paper-wang2024-single-trace-dilithium]] — 高效单迹攻击（CNN + 线性回归）
- [5] [[raw/paper-qiao2023-ntt-meets-sis]] — SIS 辅助 Dilithium 密钥恢复
- [6] [[raw/paper-hermelink2025-masked-mldsa-attack]] — 掩码 ML-DSA 最薄弱环节攻击 (CRYPTO 2025)
- [7] [[raw/paper-coron2023-masked-dilithium-gadgets]] — 高阶掩码 gadgets (TCHES 2023)
- [8] [[raw/paper-raj2024-mldsa-hardware-masking]] — 硬件一阶掩码实现
- [9] [[raw/paper-ravi2022-fiddling-twiddle-ntt]] — NTT 故障注入
- [10] [[raw/paper-wang2024-keccak-fault]] — Keccak 故障攻击
- [11] [[raw/paper-ravi2022-sca-fia-survey]] — SCA/FIA 综述
- [12] [[raw/paper-bruinderink2018-dfa-deterministic-lattice]] — 格签名 DFA 奠基 (TCHES 2018)
- [13] [[raw/paper-elghamrawy2023-mlwe-to-rlwe]] — MLWE→RLWE 降维 (TCHES 2023)
- [14] [[raw/paper-krahmer2024-correction-fault-dilithium]] — 校正故障 (TCHES 2024)
- [15] [[raw/paper-jendral2024-hedged-dilithium-fi]] — Hedged 单迹 FI (FDTC 2024)
- [16] [[raw/paper-bauer2025-forging-dilithium-falcon]] — 验证绕过 (FDTC 2023)
- [17] [[raw/paper-valsaraj2025-randomness-fault-pqc]] — 种子指针 LFI (2025)
- [18] [[raw/paper-zhao2026-horizontal-fusion]] — 水平融合非剖析攻击 (CCS 2026)
- [19] [[raw/paper-elghamrawy2026-ilwe]] — ILWE 软解析求解 (ePrint 2026/2091)
- [20] [[raw/paper-zhao2026-rejection-matters]] — 拒绝采样 PTA (ePrint 2026/056)
- [21] [[raw/paper-tosun2025-nonprofiled-hocpa]] — 高阶非剖析 HOCPA (CiC 2025)
- [22] [[raw/paper-nie2026-hit]] — HIT：首个 ML-DSA NTT 单迹分析攻击，q 屏障突破，20 剖析向量 100% 恢复 s₁（2026）
- [23] [[raw/paper-ulitzsch2022-bit-fiddling]] — 剖析 SCA 奠基：bit-unpacking 微泄漏 + ML + ILP 端到端恢复（SAC 2022）
- [24] [[raw/paper-fan2025-mta-dilithium]] — MTA：ŵ=Âŷ 新泄漏源，15/11/9 迹恢复 s₁（TIFS 2025）
- [25] [[raw/paper-fan2026-template-masked-dilithium]] — 掩码 MTA：攻破一阶/二阶掩码 Dilithium（TCAD 2026）
- [26] [[raw/paper-bronchain2024-small-norm-bp]] — 小范数乘法后验偏差 + BP，攻破洗牌（TCHES 2024）
- [27] [[raw/paper-liu2025-rejected-signatures]] — 被拒绝签名 SASCA，<30 迹恢复（TIFS 2025）
- [28] [[raw/paper-damm2026-one-noisy-bit]] — One Noisy Bit：filter-and-shift，43% 噪声可恢复（CiC 2026）
- [29] [[raw/paper-zhang2026-prior-aware-ilwe]] — 先验感知 ILWE 求解器（arXiv 2026）
- [30] [[raw/paper-belaid2026-sucre]] — SUCRE：拒绝采样洗牌-去掩码 gadget（TCHES 2026）
- [31] [[raw/paper-tosun2026-risqrypt]] — RISQrypt：统一掩码 HW/SW 协同设计（ePrint 2026/312）
- [32] [[raw/paper-meng2026-mldsa-rejection-sampling-fi]] — 拒绝采样 FI 系统评估，第三检查 vs sign-then-verify 互补（ePrint 2026/2567）

## 变更记录
- 2026-08-05: 初始创建，来源 [[raw/paper-may2023-too-many-hints]]
- 2026-08-06: 大幅更新——添加 Dilithium SCA/FIA 攻击面（单迹攻击、NTT+SIS、掩码攻击）、防护措施（高阶掩码 gadgets、硬件掩码）、故障注入，共 8 篇新引用
- 2026-11-24: 大幅更新——添加 6 篇 Dilithium 专用故障注入论文（DFA 奠基、MLWE→RLWE、校正故障、Hedged 单迹、验证绕过、种子指针），Dilithium FI 攻击面从 2 篇扩展到 8 篇
- 2026-11-26: 更新——补入 CCS 2026 主会水平融合攻击（4 迹破 ML-DSA-87）、ILWE 软解析（62× 样本缩减）、PTA、HOCPA，Dilithium SCA 攻击面从 4 篇扩展到 8 篇
- 2026-12-07: 更新——补入 HIT（首个 ML-DSA NTT 单迹分析攻击，20 剖析向量 100% 恢复 s₁），Dilithium SCA 攻击面扩展到 9 篇
- 2026-12-29: 更新——系统检索补遗 10 篇：剖析 SCA 奠基（Ulitzsch）、MTA/掩码 MTA 谱系、小范数 BP、被拒绝签名、ILWE 谱系（Damm/Zhang）、SUCRE/RISQrypt 防护、拒绝采样 FI 评估；SCA 攻击面扩至 16 篇、防护 4 篇、FI 9 篇；标注 ML-DSA KG FI 研究空白；新增全景入口 [[topics/ml-kem-ml-dsa-attack-defense-panorama]]
