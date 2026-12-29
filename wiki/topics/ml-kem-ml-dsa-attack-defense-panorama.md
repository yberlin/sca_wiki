# ML-KEM / ML-DSA 侧信道与故障攻击-防护全景

> **类型**: topic
> **创建时间**: 2026-12-29
> **最后更新**: 2026-12-29
> **来源**: [[raw/paper-ravi2022-sca-fia-survey]], [[raw/paper-kumar2026-keyber]], [[raw/paper-meng2026-mldsa-rejection-sampling-fi]], [[raw/paper-belaid2026-sucre]]

## 摘要

本页是知识库中 **ML-KEM（FIPS 203，原 Kyber）与 ML-DSA（FIPS 204，原 Dilithium）实现安全的总入口**：按"攻击类型 × 攻击目标 × 代表案例 × 攻击成本 × 防护方案 × 防护有效性"六个维度，把 70+ 篇 raw 文献组织为一张可检索的攻防矩阵。与 [[topics/sca-countermeasures-for-lattice-pqc]]（防护导向的综述）和各概念页（单类攻击深挖）互补，本页回答"**这个算法在哪个阶段、会被哪类攻击、以多少成本攻破、用什么防、防得住吗**"。

## 一、攻击类型总分类（SCA + FIA + 实现级）

| 大类 | 子类 | 泄漏/故障源 | 典型方法 | 详见 |
|------|------|------------|---------|------|
| **物理侧信道（SCA）** | 功耗/电磁剖析 | NTT 蝶形、pair-pointwise 乘法、bit-unpacking、Keccak | 模板、CNN、MTA、HIT | [[concepts/deep-learning-sca]] |
| | 功耗/电磁非剖析 | 同上 | CPA、HOCPA、水平融合 | [[concepts/ntt-side-channel-attacks]] |
| | 单迹分析（SASCA） | NTT 中间值 | loopy BP → HIT 树推断 | [[concepts/greedy-solver]] |
| | Oracle 攻击（选择密文） | FO 解封装结果 | PC / FD / DF oracle + 检错码/嫁接树/LDPC | [[concepts/oracle-attacks-pc-fd-df]] |
| | 随机数/采样器 | CBD 采样器、y 生成 | 跨设备模板、监督学习 | [[entities/kyber-kem]] |
| **微架构/实现级** | 时序 | 除法、UMULL 乘法 | KyberSlash、KyberStar | [[concepts/microarchitectural-sca]] |
| | 频率（DVFS） | NTT 汉明重量 | Hertzbleed → 频率提示 | [[entities/hertzbleed]] |
| | 硬件预取器 | Apple DMP | GoFetch | [[concepts/microarchitectural-sca]] |
| | 软件逻辑缺陷 | FO 密文比较 | CVE-2026-10097 | [[raw/advisory-wolfssl-mlkem-cves]] |
| **故障注入（FIA）** | FO 变换 | 指令跳过、glitch | Pessl / Roulette / Default Correct | [[concepts/fault-injection]] |
| | NTT twiddle / 抗故障 | 常量故障 | Fiddling Twiddle | [[concepts/fault-injection]] |
| | Keccak | 指令跳过 | Beware of Keccak | [[concepts/fault-injection]] |
| | 签名验证/拒绝采样 | 检查跳过 | Forging by Single FI / Rejection FI | [[concepts/fault-injection]] |
| | **密钥生成**（2026 新） | 过时钟/时钟毛刺 | Keyber / Clock Glitch | [[raw/paper-kumar2026-keyber]] |
| | 持久故障（软件层） | Rowhammer | Crowhammer | [[concepts/fault-injection]] |
| **密码分析后处理** | 格约减 + 提示 | 任意泄漏 → LWE hints | BKZ / DBDD / 两步估计器 | [[concepts/lwe-hints-framework]] |
| | ILWE（签名场景） | y 比特泄漏 → 线性约束 | filter-and-shift / 先验推断 | [[raw/paper-damm2026-one-noisy-bit]] |

## 二、ML-KEM 攻击面矩阵

| 阶段 | 攻击类型 | 代表案例 | 攻击成本 | 有效防护 | 防护有效性 |
|------|---------|---------|---------|---------|-----------|
| **密钥生成** | SCA 单迹 CBD/采样器 | [[raw/paper-fouque2025-avengers]]、[[raw/paper-peng2025-adaptive-template-cbd]]、[[raw/paper-jahandideh2026-too-small]] | 单迹/跨设备模板 | 掩码 KG | 阶数不足时被模板攻破 |
| | **FI：SIFA** | [[raw/paper-kumar2026-keyber]] | **1 故障** + ≤30k 不等式 | KG 故障检测 | 开放问题 |
| | **FI：指令跳过** | [[raw/paper-rohit2026-clock-glitch-keygen]] | **1 故障** → 高斯消元（4.07%） | KG 冗余/校验 | 开放问题 |
| **封装** | 时序（除法） | [[raw/paper-bernstein2025-kyberslash]] | 远程分钟级 | 恒时除法 | 需审计 |
| **解封装** | NTT 单迹 SASCA | [[raw/paper-primas2017-single-trace-lattice]] → [[raw/paper-nie2026-hit]] | 1 迹（20 剖析向量） | 层 0-2 蝶形洗牌、>2 共享掩码 | HIT 量化：复杂度仅依赖 η、K |
| | pair-pointwise 乘法 | [[raw/paper-karlov2021-power-analysis-kyber]]、[[raw/paper-bock2023-breaking-dpa-kyber]]、[[raw/paper-huang2025-mulleak]]、[[raw/paper-nkotto2025-pair-pointwise-ta-cpa]] | 15–40 迹 | 一阶掩码 | 被二阶/模板攻破 |
| | Oracle（PC/FD/DF） | [[raw/paper-ravi2024-defeating-lcc]]、[[raw/paper-shen2023-find-bad-apples]]、[[raw/paper-li2025-grafted-trees]]、[[raw/paper-2026-ldpc-df-oracle]] | 1,663 迹（α=0.998） | 检测型防护 | 被低成本对策击败 |
| | 掩码 Keccak 二阶 | [[raw/paper-wang2024-masked-keccak-second-order]]、[[raw/paper-li2024-mv-pc-higher-order-kyber]] | 648 迹（32-bit 情境） | 掩码+洗牌 | 有效（TVLA 验证） |
| | 硬件掩码二阶 | [[raw/paper-urrutibeaskoa2026-absorbing-problem]] | 9M 迹 | 预吸收状态随机化 | 有效 |
| | 微架构 | [[raw/paper-chen2024-gofetch]]（DMP）、[[raw/paper-yu2024-hints-from-hertz]]（DVFS） | 54 分钟 / ≥35% 安全损失 | 硬件层 | 依赖平台 |
| | 软件缺陷 | [[raw/advisory-wolfssl-mlkem-cves]]（CVE-10097/122046） | ~350 选择密文 | 全字节恒时比较 | 已修复（5.9.2/5.9.6） |
| | FI：FO 变换 | [[raw/paper-pessl2021-fault-cca-kem]]、[[raw/paper-delvaux2022-roulette]]、[[raw/paper-jaiswal2026-default-correct]]、[[raw/paper-wang2025-onepiece]] | 单 glitch | 故障检测+校验 | 比较流水线是单点故障 |
| | FI：NTT/Keccak/种子 | [[raw/paper-ravi2022-fiddling-twiddle-ntt]]、[[raw/paper-wang2024-keccak-fault]]、[[raw/paper-valsaraj2025-randomness-fault-pqc]] | 单故障 | 抗故障 NTT | 部分有效 |
| | 格约减后处理 | [[raw/paper-li2025-hertzbleed-hints]]、[[raw/paper-yang2026-lwe-hints-optimized]] | 190 提示 7 分钟 | 减少提示数量 | 端到端威胁放大 |

## 三、ML-DSA 攻击面矩阵

| 阶段 | 攻击类型 | 代表案例 | 攻击成本 | 有效防护 | 防护有效性 |
|------|---------|---------|---------|---------|-----------|
| **签名生成** | 剖析：bit-unpacking | [[raw/paper-ulitzsch2022-bit-fiddling]] | 2 签名（10 分钟） | 全算法掩码 | 无掩码时难防 |
| | 剖析：NTT 乘法 MTA | [[raw/paper-fan2025-mta-dilithium]] | **15/11/9 迹**（D2/3/5） | 一阶掩码 | **被掩码 MTA 攻破** |
| | 剖析：掩码 MTA | [[raw/paper-fan2026-template-masked-dilithium]] | 14 迹（非掩码）；攻破 1-2 阶 | 二阶掩码 | **不够** |
| | 非剖析：水平融合 | [[raw/paper-zhao2026-horizontal-fusion]] | **4 迹**破 ML-DSA-87 | 一阶掩码（≤90 迹） | 掩码价值再崩塌 |
| | 非剖析：HOCPA | [[raw/paper-tosun2025-nonprofiled-hocpa]] | 700/2400 迹（2/3 阶） | 三阶掩码 | 2400 迹即破 |
| | 单迹 SASCA | [[raw/paper-wang2024-single-trace-dilithium]]、[[raw/paper-nie2026-hit]] | 1 迹 | 蝶形洗牌 | HIT 证明 q 不再是屏障 |
| | 拒绝采样泄漏 | [[raw/paper-zhao2026-rejection-matters]]、[[raw/paper-liu2025-rejected-signatures]]、[[raw/paper-bronchain2024-small-norm-bp]] | <30 迹（仅被拒绝签名） | **SUCRE** | SUCRE 快 4-6×，保持 ‖·‖∞ |
| | ILWE 随机数泄漏 | [[raw/paper-damm2026-one-noisy-bit]]、[[raw/paper-zhang2026-prior-aware-ilwe]]、[[raw/paper-elghamrawy2026-ilwe]] | 1 比特/签名，43% 噪声仍可恢复 | 保护 y 生成 | 必须全流程保护 |
| | **FI：拒绝采样** | [[raw/paper-meng2026-mldsa-rejection-sampling-fi]] | 单故障 → s₁ | 第三检查 + sign-then-verify | **互补，单用任一不够** |
| | FI：MLWE→RLWE | [[raw/paper-elghamrawy2023-mlwe-to-rlwe]] | 少量指令跳过 | 算法级对策 | 可参数化至忽略开销 |
| | FI：校正/hedged | [[raw/paper-krahmer2024-correction-fault-dilithium]]、[[raw/paper-jendral2024-hedged-dilithium-fi]] | 单迹 | — | hedged 无 SCA/FI 防护 |
| **签名验证** | FI：验证绕过 | [[raw/paper-bauer2025-forging-dilithium-falcon]] | 单故障 | sign-then-verify | 必要 |
| **密钥生成** | FI | 尚无 ML-DSA KG FI 公开工作 | — | — | **研究空白** |

## 四、防护方案总表

| 防护类别 | 方案 | 防什么 | 成本 | 被攻破记录 | 详见 |
|---------|------|--------|------|-----------|------|
| **掩码** | 一阶/高阶软件掩码 | NTT/点乘/unpacking | 3.5× 开销 | 二阶 648 迹、三阶 2400 迹 | [[concepts/masking-and-shuffling]] |
| | Coron 高阶 gadget | ML-DSA 全流程 | 高 | 掩码 MTA 攻破 1-2 阶 | [[raw/paper-coron2023-masked-dilithium-gadgets]] |
| | **SUCRE**（2026） | 拒绝采样 | 比 Coron 快 4-6× | 尚无 | [[raw/paper-belaid2026-sucre]] |
| | 硬件掩码（RISQrypt） | ML-KEM+ML-DSA 统一 | 11.3× 提速 | 需二阶评估 | [[raw/paper-tosun2026-risqrypt]] |
| | 预吸收随机化 | 硬件 Keccak 二阶 | 低 | 尚无 | [[raw/paper-urrutibeaskoa2026-absorbing-problem]] |
| **洗牌/乱序** | 蝶形洗牌 | NTT 单迹 | 中 | 层 0-2 有效，>2 共享需掩码 | [[raw/paper-hermelink2022-bp-shuffling-ntt]] |
| | 2-D shuffling | 多项式运算 | 中 | 小范数乘法+BP 仍可攻 | [[raw/paper-bronchain2024-small-norm-bp]] |
| **隐藏** | 随机伪轮（PWM） | FPGA 点乘 | 面积+17.99% | 10k 迹不破 | [[entities/kyber-kem]] |
| **故障检测** | 抗故障 NTT | NTT FI | 中 | 部分有效 | [[raw/paper-bauer2024-fault-resistant-ntt]] |
| | 第三检查 + sign-then-verify | 拒绝采样 FI | 0.04-0.83% + 22-40% | 单用任一有盲区 | [[raw/paper-meng2026-mldsa-rejection-sampling-fi]] |
| | 概率化算法 | 通用 FI | 低 | — | [[raw/paper-mishra2024-probabilistic-fault-countermeasure]] |
| **实现级** | 恒时比较/除法/乘法 | KyberSlash/Star、CVE | 审计 | 持续发现新指令泄漏 | [[concepts/microarchitectural-sca]] |
| | ETSI TR 104 239 / NIST 指南 | 全部 | — | — | [[topics/sca-countermeasures-for-lattice-pqc]] |

## 五、跨攻击类型的五条元规律

1. **"微小泄漏 + 算法后处理 = 完整恢复"**：Ulitzsch 2022（bit-unpacking）、Damm 2026（1 比特 y）、Bronchain 2024（接受/拒绝比特）反复证明——泄漏量不再重要，**后处理能力决定攻击成败**。
2. **掩码阶数 ≠ 实际安全阶数**：硬件同周期共享更新（Absorbing Problem）、掩码 MTA（Fan 2026）、掩码 Keccak 二阶（Wang 2024）三重实证。
3. **拒绝/被拒绝签名是被忽视的泄漏源**：ML-DSA 每次签名的多次尝试全部泄漏，防护必须覆盖**每一次尝试**。
4. **密钥生成成为 2026 年新前线**：ML-KEM KG 已有 SCA 三连证 + FI 双联作；**ML-DSA KG FI 仍是空白**。
5. **实现级缺陷 = 无需物理接触的 PC oracle**：CVE-2026-10097（纯逻辑）与 KyberStar（UMULL 时序）证明"标准安全 ≠ 实现安全"。

## 六、研究空白与开放问题

- **ML-DSA 密钥生成 FI**：尚无公开工作（ML-KEM 已有 Keyber/Clock Glitch）
- **KG 阶段故障检测**：Keyber/Clock Glitch 均未给出防护方案
- **高阶掩码硬件的二阶评估方法论**：Absorbing Problem 呼吁但未系统化
- **SUCRE 的 FI 抗性**：仅证明 SCA 安全，未评估故障
- **RISQrypt 二阶泄漏**：t-probing 一阶证明不够，需实测
- **全流程 y 保护成本**：ILWE 攻击要求 y 生成到使用全程防护

## 关联
- 相关实体: [[entities/kyber-kem]]、[[entities/dilithium]]、[[entities/hertzbleed]]
- 相关概念: [[concepts/fault-injection]]、[[concepts/masking-and-shuffling]]、[[concepts/oracle-attacks-pc-fd-df]]、[[concepts/ntt-side-channel-attacks]]、[[concepts/deep-learning-sca]]、[[concepts/microarchitectural-sca]]、[[concepts/lwe-hints-framework]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]、[[topics/lattice-reduction-attacks-on-lwe]]

## 引用来源
- [1] [[raw/paper-ravi2022-sca-fia-survey]] — 攻击分类体系基础（ACM TECS 2024）
- [2] [[raw/paper-kumar2026-keyber]] — ML-KEM KG SIFA
- [3] [[raw/paper-rohit2026-clock-glitch-keygen]] — ML-KEM KG 指令跳过
- [4] [[raw/paper-meng2026-mldsa-rejection-sampling-fi]] — ML-DSA 拒绝采样 FI 评估
- [5] [[raw/paper-belaid2026-sucre]] — 拒绝采样掩码防护
- [6] [[raw/paper-tosun2026-risqrypt]] — 统一掩码硬件
- [7] [[raw/paper-urrutibeaskoa2026-absorbing-problem]] — 硬件掩码二阶泄漏
- [8] [[raw/paper-damm2026-one-noisy-bit]] / [9] [[raw/paper-zhang2026-prior-aware-ilwe]] — ILWE 谱系
- [10] [[raw/paper-fan2025-mta-dilithium]] / [11] [[raw/paper-fan2026-template-masked-dilithium]] — MTA 谱系
- [12] [[raw/advisory-wolfssl-mlkem-cves]] — 实现级 CVE 案例集
- [13] [[raw/paper-yu2024-hints-from-hertz]] — NTT 频率提示
- [14] [[raw/paper-shen2023-find-bad-apples]] / [15] [[raw/paper-li2025-grafted-trees]] — Oracle 效率线
- [16] [[raw/paper-bronchain2024-small-norm-bp]] — 小范数乘法 BP
- [17] [[raw/paper-liu2025-rejected-signatures]] — 被拒绝签名泄漏
- [18] [[raw/paper-ulitzsch2022-bit-fiddling]] — ML-DSA 剖析 SCA 奠基
- [19] [[raw/paper-huang2025-mulleak]] / [20] [[raw/paper-nkotto2025-pair-pointwise-ta-cpa]] / [21] [[raw/paper-karlov2021-power-analysis-kyber]] — pair-pointwise 三联作
- [22] [[raw/paper-wang2024-masked-keccak-second-order]] / [23] [[raw/paper-li2024-mv-pc-higher-order-kyber]] — 掩码 Keccak 高阶

## 变更记录
- 2026-12-29: 初始创建——系统检索 2021-2026 文献后建立"攻击类型×目标×案例×成本×防护×有效性"六维矩阵，覆盖 70+ 篇 raw 文献，作为 ML-KEM/ML-DSA 实现安全总入口
