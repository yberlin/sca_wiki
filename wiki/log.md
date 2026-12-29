# 变更日志

## 2026-12-29

### Ingest: 系统检索补遗——22 篇新论文 + ML-KEM/ML-DSA 攻防全景页

用户要求建立最全面的 ML-KEM/ML-DSA 侧信道与故障攻击全景。按攻击类型 × 目标算法 × 攻击阶段三维检索，补入 22 篇遗漏论文，新建全景总入口页，更新 11 个关联页。

#### 新增 raw 摘要页 (22)
- 新增: [[raw/paper-kumar2026-keyber]] — "Keyber: SIFA on ML-KEM Key Generation" (ePrint 2026/2766) — **首个 KG SIFA，≤30k 不等式端到端恢复**
- 新增: [[raw/paper-rohit2026-clock-glitch-keygen]] — "Clock Glitching ML-KEM KeyGen" (AsianHOST 2026) — **跳过 e 加法，2041 试验 4.07%**
- 新增: [[raw/paper-meng2026-mldsa-rejection-sampling-fi]] — "ML-DSA Rejection Sampling FI" (ePrint 2026/2567) — **30k 注入，第三检查与 sign-then-verify 互补**
- 新增: [[raw/paper-belaid2026-sucre]] — "SUCRE: Shuffle-Demasking Unified Gadget" (TCHES 2026) — **保持 ‖·‖∞，比 Coron 快 4-6×**
- 新增: [[raw/paper-tosun2026-risqrypt]] — "RISQrypt: Unified Masked HW/SW ML-KEM+ML-DSA" (ePrint 2026/312) — **首个统一掩码协同设计，11.3×**
- 新增: [[raw/paper-urrutibeaskoa2026-absorbing-problem]] — "An Absorbing Problem" (arXiv 2612.26575) — **硬件掩码 Keccak 同周期二阶泄漏，9M 迹破 ML-KEM-768**
- 新增: [[raw/paper-ulitzsch2022-bit-fiddling]] — "Bit-Fiddling SCA on Dilithium" (SAC 2022) — **ML-DSA 剖析 SCA 奠基**
- 新增: [[raw/paper-bronchain2024-small-norm-bp]] — "Small-Norm BP: ML-DSA Rejection Sampling Leak" (TCHES 2024) — **接受/拒绝 1 比特即泄漏**
- 新增: [[raw/paper-damm2026-one-noisy-bit]] — "One Noisy Bit to Rule Them All" (2026) — **filter-and-shift，容忍 43% 噪声**
- 新增: [[raw/paper-zhang2026-prior-aware-ilwe]] — "From Regression to Prior-Aware Inference" (2026) — **先验感知 ILWE 求解器**
- 新增: [[raw/paper-liu2025-rejected-signatures]] — "Release the Rejected Signatures" (TIFS 2025) — **被拒绝签名 SASCA，<30 迹**
- 新增: [[raw/paper-fan2025-mta-dilithium]] — "MTA on Dilithium" (TIFS 2025) — **新增 ŵ 泄漏源，15/11/9 迹**
- 新增: [[raw/paper-fan2026-template-masked-dilithium]] — "Masked MTA on Dilithium" (TCAD 2026) — **攻破一二阶掩码，14 迹**
- 新增: [[raw/paper-huang2025-mulleak]] — "MulLeak: Multiplication Cycle Leak" (TCHES 2025) — **乘法指令周期级回归**
- 新增: [[raw/paper-nkotto2025-pair-pointwise-ta-cpa]] — "Pair-Pointwise LDA Template + CPA" (2025) — **≤40 迹恢复 ML-KEM**
- 新增: [[raw/paper-karlov2021-power-analysis-kyber]] — "Power Analysis of Kyber on Cortex-M4" (2021) — **ML-KEM CPA 奠基**
- 新增: [[raw/paper-wang2024-masked-keccak-second-order]] — "二阶 CPA on Masked Keccak" (密码学报 2024) — **648 迹破一阶掩码 Kyber768**
- 新增: [[raw/paper-li2024-mv-pc-higher-order-kyber]] — "MV-PC Higher-Order Template on Kyber" (2024) — **多变量模板高阶扩展**
- 新增: [[raw/paper-shen2023-find-bad-apples]] — "Find the Bad Apples" (TCHES 2023) — **检错码 PC oracle，查询数减 41%**
- 新增: [[raw/paper-li2025-grafted-trees]] — "Grafted Trees for ML-KEM DF Attack" (DATE 2025) — **嫁接树再减 42.5%**
- 新增: [[raw/paper-yu2024-hints-from-hertz]] — "Hints from Hertz" (CHES 2024) — **DVFS 频率提示，≥35% 安全损失**
- 新增: [[raw/advisory-wolfssl-mlkem-cves]] — "wolfSSL ML-KEM CVEs" (2026) — **CVE-2026-10097 FO 比较遗漏 + CVE-2026-122046 KyberStar UMULL**

#### 新增主题页 (1)
- 新增: [[topics/ml-kem-ml-dsa-attack-defense-panorama]] — 知识库总入口：攻击类型分类表、ML-KEM/ML-DSA 攻击面矩阵、防护方案总表、五条元规律、研究空白

#### 更新已有页面 (11)
- 更新: [[entities/kyber-kem]] — 新增 7 条攻击面，引用扩至 46 篇
- 更新: [[entities/dilithium]] — SCA 新增 8 条，防护新增 SUCRE/RISQrypt，FI 新增拒绝采样评估，引用扩至 32 篇
- 更新: [[concepts/fault-injection]] — 新增 I 节密钥生成 FI、J 节拒绝采样 FI，引用扩至 22 篇
- 更新: [[concepts/masking-and-shuffling]] — 新增硬件掩码同周期软肋小节，引用扩至 19 篇
- 更新: [[concepts/oracle-attacks-pc-fd-df]] — 新增检错码型 PC oracle 小节，引用扩至 6 篇
- 更新: [[concepts/ntt-side-channel-attacks]] — 新增指令周期泄漏与 DVFS 频率提示，引用扩至 12 篇
- 更新: [[concepts/deep-learning-sca]] — 新增 MTA 与多泄漏源融合小节，引用扩至 10 篇
- 更新: [[concepts/microarchitectural-sca]] — 新增 KyberStar UMULL 时序，引用扩至 5 篇
- 更新: [[concepts/lwe-hints-framework]] — 新增 ILWE 谱系小节与两行提示映射，引用扩至 14 篇
- 更新: wiki/index.md — 索引更新至 74 raw 页面，主题数 3 至 4，全景页标为总入口

#### 关键发现
- 攻击面前移：Keyber 与 Clock Glitch 两篇独立工作把 ML-KEM 故障目标推到一次性密钥生成；ML-DSA 密钥生成 FI 仍是空白
- 防护互补性：Meng 2026 以 30k 注入证明专利第三检查与 sign-then-verify 必须并用，单用任一有完整攻击路径
- 掩码软肋精确化：Absorbing Problem 揭示硬件掩码 Keccak 同周期共享更新导致单变量二阶泄漏，一阶掩码是实现声明而非安全证明
- MTA 路线：ML-DSA 瓶颈在泄漏源未充分利用而非分类器不够强，新增一个泄漏点即把迹数从 1000 以上压到两位数
- 指令级时序成体系：KyberSlash（除法）、KyberStar（UMULL）、MulLeak（乘法周期）构成 Cortex-M 系列数据依赖指令周期攻击面

#### PDF 下载说明
- 已下载 3 篇真 PDF（arXiv/CWI 源）：Absorbing Problem、Prior-Aware ILWE、One Noisy Bit
- 其余 ePrint/TCHES 独有论文因 Cloudflare JS 挑战无法自动下载，各页已标注 PDF 待手动下载并附直链

## 2026-12-07

### Ingest: 用户投放两篇新论文（HIT + LWE Hints 优化）

用户在 raw/ 目录投放两篇 2026 最新论文 PDF（18 页 + 35 页），全文提取分析后入库。

#### 新增 raw 摘要页 (2)
- ✨ 新增: [[raw/paper-nie2026-hit]] — "HIT: Single-Pass Inference for Single-Trace NTT SCA" (上海交大, 2026) — **SASCA 求解器范式跃迁**
- ✨ 新增: [[raw/paper-yang2026-lwe-hints-optimized]] — "Optimized Solving Strategy and Two-Step Estimator for LWE with Hints" (信工大, 2026) — **两步攻击联合优化**

#### 更新已有页面 (6)
- 📝 更新: [[concepts/ntt-side-channel-attacks]] — 时间线新增 HIT（2026），弱点分析新增"求解器范式跃迁"第 4 条（loopy BP→树形单遍，与 q 解耦）
- 📝 更新: [[concepts/lwe-hints-framework]] — 新增"两步攻击策略优化"路线（求解器第四代：DDGR→MN→CJC→联合优化）
- 📝 更新: [[concepts/lattice-reduction]] — 新增"两步攻击：BKZ+终筛联合优化"小节，Kyber-512 提示攻击基线刷新至 7 分钟
- 📝 更新: [[entities/dilithium]] — SCA 攻击面扩展到 9 篇（+HIT：首个 ML-DSA NTT 单迹分析攻击）
- 📝 更新: [[entities/kyber-kem]] — 引用扩至 34 篇（+HIT/LWE-Opt）
- 📝 更新: [[topics/sca-countermeasures-for-lattice-pqc]] — 新增 H 节（两篇+合读威胁图景），引用扩至 44 篇
- 📝 更新: wiki/index.md — 索引更新至 52 raw 页面

#### 交叉引用建立
- 🔗 链接: [[raw/paper-nie2026-hit]] ↔ [[concepts/ntt-side-channel-attacks]]（SASCA 谱系第六代）↔ [[concepts/greedy-solver]]（贪心 vs BP 之外的第三条路）↔ [[entities/dilithium]]（ML-DSA NTT 首个单迹分析攻击）↔ [[concepts/masking-and-shuffling]]（层 0-2 蝶形洗牌/>2 共享防护量化）
- 🔗 链接: [[raw/paper-yang2026-lwe-hints-optimized]] ↔ [[concepts/lwe-hints-framework]]（求解器第四代）↔ [[raw/paper-cao2025-refined-attack]]（CJC 基线 13.7× 刷新）↔ [[concepts/lattice-reduction]]（两步攻击）
- 📝 关键发现:
  - SASCA 九年来首次换范式：loopy BP 的振荡/误收敛/O(q²) 三大痼疾被 HIT 的非循环树单遍推断一次性解决——求解器研究进入"精确推断"时代
  - ML-DSA 的 q=8,380,417 模数屏障失效：复杂度只依赖 η 与 K，NTT 前向变换成为 ML-DSA 最脆弱的确定执行点（20 剖析向量 100% 恢复 s₁）
  - 泄漏端与求解端同时提速：HIT 把提示提取推到单迹完美级，两步优化把格攻击压到分钟级——端到端组合威胁被系统性放大
  - 安全估计工具链需升级：块尺寸估计 → 成功率+时间+内存联合估计（两步估计器）
  - 防护量化新依据：层 0-2 蝶形洗牌与 >2 共享掩码的有效性首次被求解器复杂度分析背书

## 2026-11-26

### Ingest: CCS 2026 批次补遗（用户巡检指正，6 篇新论文）

用户指出首轮网上对照遗漏了 CCS 2026（11 月海牙）批次论文。检索确认后补入 6 篇（含 1 篇 CCS 2026 主会、1 篇 SAC 2025、1 篇 ePrint 2026 同期、1 篇 ACTIVE@CCS workshop 单篇 + 1 个 workshop 论文集条目）。

#### 新增 raw 摘要页 (6)
- ✨ 新增: [[raw/paper-zhao2026-horizontal-fusion]] — "When Module Lattice Leaks: Horizontal Fusion Attacks on ML-DSA" (**CCS 2026 主会**) — **模格结构泄漏，非剖析 4 迹破 ML-DSA-87 / ≤90 迹破一阶掩码**
- ✨ 新增: [[raw/paper-elghamrawy2026-ilwe]] — "Keep Track of Your Errors: Solving ILWE" (ePrint 2026/2091) — **ILWE 软解析：分布提示+BP 外溢到签名场景，1.39 亿→225 万签名**
- ✨ 新增: [[raw/paper-jaiswal2026-default-correct]] — "Default Correct" (ePrint 2026/2069) — **FO 比较布尔化新故障面，36 配置全破 Xagawa default-fail 防护**
- ✨ 新增: [[raw/paper-wang2025-onepiece]] — "Secret in OnePiece" (SAC 2025) — **掩码消息解码器单比特故障放大，掩码反直觉第二例**
- ✨ 新增: [[raw/paper-jahandideh2026-too-small]] — "Too Small to Hide" (ACTIVE 2026 @ CCS) — **ML-KEM KG 单迹密钥恢复，KG 攻击面第三证**
- ✨ 新增: [[raw/paper-active2026-workshop]] — ACTIVE 2026 论文集 — **编译器优化开关泄漏/Bagging-Boosting/新鲜随机性掩码 NTT**

#### 更新已有页面 (6)
- 📝 更新: [[entities/dilithium]] — SCA 攻击面从 4 篇扩展到 8 篇（+水平融合/ILWE/PTA/HOCPA），Dilithium SCA 与 FI 双线齐备
- 📝 更新: [[entities/kyber-kem]] — 新增"实现级与微架构攻击面"小节（KyberSlash/GoFetch/Default-Correct/OnePiece/KG 单迹），引用扩至 32 篇
- 📝 更新: [[concepts/fault-injection]] — A 类（FO 变换攻击）新增 OnePiece 与 Default Correct，FO 攻击链延伸至比较流水线，新增"防护绕过警示"
- 📝 更新: [[concepts/lwe-hints-framework]] — 新增"ILWE 软解析外溢"路线（框架从 KEM 泄漏外溢到 Fiat-Shamir 签名）
- 📝 更新: [[topics/sca-countermeasures-for-lattice-pqc]] — 新增 G 节 CCS 2026 批次（6 篇+关键信号分析），引用扩至 42 篇
- 📝 更新: wiki/index.md — 索引更新至 50 raw 页面

#### 交叉引用建立
- 🔗 链接: [[raw/paper-zhao2026-horizontal-fusion]] ↔ [[entities/dilithium]] ↔ [[raw/paper-zhao2026-rejection-matters]]（同团队 Zhao/Cheng/Liu/Zhou 双联作）↔ [[raw/paper-tosun2025-nonprofiled-hocpa]]（非剖析三连击）
- 🔗 链接: [[raw/paper-elghamrawy2026-ilwe]] ↔ [[concepts/lwe-hints-framework]], [[concepts/distribution-hints]], [[concepts/greedy-solver]]（分布提示外溢+BP 优势再证）↔ [[raw/paper-hermelink2025-masked-mldsa-attack]]（同系 Hermelink，开放问题被回答）
- 🔗 链接: [[raw/paper-jaiswal2026-default-correct]] ↔ [[raw/paper-pessl2021-fault-cca-kem]] ↔ [[raw/paper-delvaux2022-roulette]]（FO FI 演进链）↔ [[concepts/fault-injection]]（A 类）
- 🔗 链接: [[raw/paper-wang2025-onepiece]] ↔ [[raw/paper-delvaux2022-roulette]]（掩码反直觉第二例）
- 🔗 链接: [[raw/paper-jahandideh2026-too-small]] ↔ [[raw/paper-fouque2025-avengers]] ↔ [[raw/paper-peng2025-adaptive-template-cbd]]（KG 攻击面三连证）
- 📝 关键发现:
  - CCS 2026 主会+co-located workshop 全覆盖格密码实现安全——四大顶会已成固定战场
  - 非剖析攻击到达 4 迹水平（水平融合），逼近剖析攻击，掩码防御价值进一步崩塌
  - LWE with Hints/分布提示框架外溢到 ILWE/签名场景——框架的通用性被独立团队验证
  - FO 比较的"原子检查"迷思破灭——布尔化阶段是三大代码库共有单点故障
  - 掩码在 FI 场景的"反直觉"从线性组件（Roulette）扩展到非线性解码器（OnePiece）

## 2026-11-25

### Ingest: 网上对照巡检——2025-2026 攻防前沿系统补齐（8 篇新论文）

对照网上最新文献（TCHES/CRYPTO/USENIX/CiC/ePrint 2024-2026）系统性检查知识库完备性，发现六类缺口并全部补齐。

#### 新增 raw 摘要页 (8)
- ✨ 新增: [[raw/paper-bernstein2025-kyberslash]] — "KyberSlash: 秘密依赖除法时序" (TCHES 2025) — **实现级时序漏洞类别**
- ✨ 新增: [[raw/paper-chen2024-gofetch]] — "GoFetch: DMP 预取器攻击常时间 Kyber/Dilithium" (USENIX Security 2024) — **微架构攻击类别**
- ✨ 新增: [[raw/paper-abouhaidar2025-crowhammer]] — "Crowhammer: Rowhammer 攻击 Falcon RCDT" (CRYPTO 2025) — **持久故障类别**
- ✨ 新增: [[raw/paper-kaihara2026-falcon-sqrt]] — "Square Root of All Evil: Falcon 平方根单故障攻击" (2026) — **Falcon 专用 FI**
- ✨ 新增: [[raw/paper-tosun2025-nonprofiled-hocpa]] — "Non-Profiled Higher-Order SCA against LBC" (IACR CiC 2025) — **高阶掩码非剖析攻破**
- ✨ 新增: [[raw/paper-zhao2026-rejection-matters]] — "Rejection Matters: ML-DSA 拒绝采样公开模板攻击" (ePrint 2026/056) — **拒绝采样泄漏**
- ✨ 新增: [[raw/paper-2026-ldpc-df-oracle]] — "Unlocking DF Oracles: LDPC 混合攻击" (ePrint 2026/070) — **DF oracle 效率翻案**
- ✨ 新增: [[raw/paper-peng2025-adaptive-template-cbd]] — "Adaptive Template Attacks on Kyber CBD Sampler" (TCHES 2025) — **密钥生成攻击面再确认**

#### 新增概念页 (1)
- ✨ 新增: [[concepts/microarchitectural-sca]] — 微架构侧信道攻击（GoFetch/KyberSlash/Hertzbleed 三路线统一视图），填补"非物理接触类攻击"知识空白

#### 更新已有页面 (5)
- 📝 更新: [[concepts/fault-injection]] — 新增 E2 持久故障/软件层故障注入类别（Crowhammer/SLasH-DSA/Falcon-sqrt），故障方法表新增 Rowhammer 行，攻击目标全景图新增 Falcon 与 SLH-DSA 条目
- 📝 更新: [[concepts/masking-and-shuffling]] — 新增高阶掩码攻防动态（Tosun 三阶掩码 2400 迹攻破、bit-dropping 失效、带符号算术泄漏、KyberSlash 实现级审计警示）
- 📝 更新: [[concepts/oracle-attacks-pc-fd-df]] — DF oracle 效率翻案（LDPC 2950 查询超越 PC oracle、香农比 1.35），新增 KyberSlash 实现级时序 oracle 小节
- 📝 更新: [[topics/sca-countermeasures-for-lattice-pqc]] — 新增 2025-2026 攻防前沿章节（六条攻击路线 A-F），防护体系新增实现级审计工具链、微架构缓解、持久故障对策，引用来源扩至 36 篇
- 📝 更新: wiki/index.md — 索引更新至 30 wiki 页面 + 44 raw 页面

#### 交叉引用建立
- 🔗 链接: [[raw/paper-chen2024-gofetch]] ↔ [[concepts/microarchitectural-sca]], [[concepts/lwe-hints-framework]] (DMP 泄漏→格约减后处理)
- 🔗 链接: [[raw/paper-bernstein2025-kyberslash]] ↔ [[concepts/oracle-attacks-pc-fd-df]], [[entities/hertzbleed]] (恒时性迷思对照)
- 🔗 链接: [[raw/paper-abouhaidar2025-crowhammer]] ↔ [[raw/paper-kaihara2026-falcon-sqrt]] (Tibouchi 团队 Falcon FI 双联作) ↔ [[raw/paper-bauer2025-forging-dilithium-falcon]] (Falcon 签名/验证两端单故障)
- 🔗 链接: [[raw/paper-tosun2025-nonprofiled-hocpa]] ↔ [[concepts/masking-and-shuffling]], [[raw/paper-coron2023-masked-dilithium-gadgets]] (gadget 安全证明≠实现安全)
- 🔗 链接: [[raw/paper-zhao2026-rejection-matters]] ↔ [[entities/dilithium]], [[raw/paper-jendral2024-hedged-dilithium-fi]] (hedged 无 SCA/FI 防护双重证明)
- 🔗 链接: [[raw/paper-2026-ldpc-df-oracle]] ↔ [[concepts/oracle-attacks-pc-fd-df]], [[concepts/greedy-solver]] (BP 家族从求解器扩展为查询编码器)
- 🔗 链接: [[raw/paper-peng2025-adaptive-template-cbd]] ↔ [[raw/paper-fouque2025-avengers]] (CBD 采样器攻击工具箱扩充)
- 📝 关键发现:
  - 故障注入范式转变: 2025 年起从物理注入（VFI/EMFI/LFI）向软件层持久故障（Rowhammer）迁移，攻击门槛降为无特权本地软件攻击者
  - 恒时实现三重打击: GoFetch（DMP 硬件层）、KyberSlash（除法器实现层）、Hertzbleed（DVFS 频率层）共同证明"常时间编码≠物理安全"
  - 掩码防护重定价: 三阶掩码 Dilithium 2400 迹即被非剖析攻破，阶数提升边际价值需重估
  - DF oracle 登顶: LDPC 信念传播使 DF oracle 首次超越 PC oracle，oracle 攻击效率排序被改写
  - hedged 模式双重失守: FI（Jendral 2024）与 SCA（Zhao 2026）两线证明 hedging 不提供物理安全防护
  - Falcon 实现安全系统性瓦解: RCDT（Rowhammer）+ 平方根（单 glitch）+ 验证（Bauer 2025），FN-DSA 标准化前夜实现风险全面暴露

## 2026-08-05

### Ingest: 论文 "Defeating Low-Cost Countermeasures against SCA in Lattice-based Encryption" (TCHES 2024)

- ✨ 新增: [[raw/paper-ravi2024-defeating-lcc]] — 论文原始资料摘要页
- ✨ 新增: [[entities/kyber-kem]] — CRYSTALS-Kyber KEM 实体页
- ✨ 新增: [[entities/ravi-research-group]] — 研究团队实体页
- ✨ 新增: [[entities/pqm4-library]] — pqm4/mkm4 库实体页
- ✨ 新增: [[concepts/sca-classification-kc-vs-cc]] — KC-SCA vs CC-SCA 概念页
- ✨ 新增: [[concepts/oracle-attacks-pc-fd-df]] — PC/FD/DF Oracle 攻击概念页
- ✨ 新增: [[concepts/ciphertext-sanity-check]] — 密文完整性检查概念页
- ✨ 新增: [[concepts/decapsulation-failure-check]] — 解封装失败检查概念页
- ✨ 新增: [[concepts/greedy-solver]] — 贪心求解器概念页
- ✨ 新增: [[concepts/masking-and-shuffling]] — 掩码与洗牌防护概念页
- ✨ 新增: [[topics/sca-countermeasures-for-lattice-pqc]] — 格基 PQC SCA 防护全景综述
- ✨ 新增: [[topics/comparison-ravi2024-vs-prior-work]] — 与已有工作对比分析
- 🔗 链接: [[entities/kyber-kem]] ↔ [[concepts/sca-classification-kc-vs-cc]]
- 🔗 链接: [[entities/kyber-kem]] ↔ [[concepts/oracle-attacks-pc-fd-df]]
- 🔗 链接: [[concepts/ciphertext-sanity-check]] ↔ [[concepts/oracle-attacks-pc-fd-df]]
- 🔗 链接: [[concepts/decapsulation-failure-check]] ↔ [[concepts/greedy-solver]]
- 🔗 链接: [[concepts/masking-and-shuffling]] ↔ [[concepts/greedy-solver]]

### 知识库初始化
- ✨ 新增: SCHEMA.md — Wiki 规则配置文件
- ✨ 新增: wiki/index.md — 内容目录索引
- ✨ 新增: wiki/log.md — 变更时间线日志（本文件）

### Ingest: 4 篇新论文（格约减攻击路线）

- ✨ 新增: [[raw/paper-hermelink2025-generic-framework]] — "A Generic Framework for SCAs against LWE-based Cryptosystems" (Hermelink 2025)
- ✨ 新增: [[raw/paper-li2025-hertzbleed-hints]] — "Improved Attacks Against Lattice-Based KEMs Using Hints From Hertzbleed" (Li, TCHES 2025)
- ✨ 新增: [[raw/paper-cao2025-refined-attack]] — "Refined Attack on LWE with Hints" (Cao, CRYPTO 2025)
- ✨ 新增: [[raw/paper-may2023-too-many-hints]] — "Too Many Hints – When LLL Breaks LWE" (May, Asiacrypt 2023)
- ✨ 新增: [[entities/dilithium]] — CRYSTALS-Dilithium (ML-DSA) 签名方案实体页
- ✨ 新增: [[entities/nttru]] — NTTRU 加密方案实体页
- ✨ 新增: [[entities/hertzbleed]] — Hertzbleed DVFS 频率侧信道攻击实体页
- ✨ 新增: [[concepts/lwe-hints-framework]] — LWE with Hints 框架概念页（DDGR→MN→Cao 演进）
- ✨ 新增: [[concepts/modular-hints]] — 模提示概念页
- ✨ 新增: [[concepts/lattice-reduction]] — 格约减攻击 LLL/BKZ 概念页
- ✨ 新增: [[concepts/distribution-hints]] — 分布提示概念页
- ✨ 新增: [[topics/lattice-reduction-attacks-on-lwe]] — 格约减攻击 LWE with Hints 全景综述
- 📝 更新: [[entities/kyber-kem]] — 添加 4 篇新论文交叉引用（格约减攻击路线）
- 📝 更新: [[concepts/greedy-solver]] — 添加 Hermelink 2025 理论统一分析
- 📝 更新: [[topics/sca-countermeasures-for-lattice-pqc]] — 扩展为两条攻击路线的交叉视角
- 📝 更新: wiki/index.md — 更新索引至 18 页面
- 🔗 链接: [[entities/kyber-kem]] ↔ [[entities/dilithium]], [[entities/nttru]], [[entities/hertzbleed]]
- 🔗 链接: [[concepts/greedy-solver]] ↔ [[concepts/distribution-hints]] (理论统一)
- 🔗 链接: [[concepts/lwe-hints-framework]] ↔ [[concepts/modular-hints]], [[concepts/lattice-reduction]], [[concepts/distribution-hints]]
- 🔗 链接: [[entities/hertzbleed]] ↔ [[concepts/modular-hints]] (DVFS→模提示)
- ⚠️ 矛盾: [[concepts/greedy-solver]] — Ravi 2024 称贪心优于 BP vs Hermelink 2025 称贪心是 BP 近似（已标注调和）
- ⚠️ 矛盾: [[concepts/distribution-hints]] — 同上矛盾标注

### Ingest: 2 篇奠基论文（DDGR CRYPTO 2020 + 几何视角 CRYPTO 2023）

- ✨ 新增: [[raw/paper-ddgr2020-lwe-side-info]] — "LWE with Side Information" (DDGR, CRYPTO 2020) — **LWE with Hints 框架奠基论文**
- ✨ 新增: [[raw/paper-dachman2023-geometric]] — "Revisiting Security Estimation from a Geometric Perspective" (CRYPTO 2023)
- ✨ 新增: [[concepts/dbdd]] — DBDD（畸变有界距离解码）概念页
- 📝 更新: [[concepts/lwe-hints-framework]] — 添加 DDGR raw 页面引用、几何视角扩展、不等式提示、DBDD 链接
- 📝 更新: [[concepts/lattice-reduction]] — 添加 DDGR 来源、DBDD 链接、Sage 工具说明
- 📝 更新: [[concepts/modular-hints]] — 添加 DDGR raw 页面引用（原始模提示定义）
- 📝 更新: [[concepts/distribution-hints]] — 添加几何视角论文来源（不等式提示起源）
- 📝 更新: [[topics/lattice-reduction-attacks-on-lwe]] — 添加 DDGR/几何来源、DBDD 链接、组合提示、SCA+DF 组合泄漏
- 📝 更新: [[topics/sca-countermeasures-for-lattice-pqc]] — 添加两篇奠基论文来源
- 📝 更新: [[entities/kyber-kem]] — 添加 DDGR 和几何视角引用
- 📝 更新: wiki/index.md — 更新索引至 22 页面（7 raw + 6 实体 + 10 概念 + 3 主题 = 26... 实际 wiki 页面 19+3=22）
- 🔗 链接: [[concepts/dbdd]] ↔ [[concepts/lwe-hints-framework]], [[concepts/lattice-reduction]], [[concepts/modular-hints]]
- 🔗 链接: [[raw/paper-ddgr2020-lwe-side-info]] ↔ 所有格约减路线页面（奠基引用）
- 🔗 链接: [[raw/paper-dachman2023-geometric]] ↔ [[concepts/distribution-hints]]（不等式提示起源）
- 📝 知识图谱完善: DDGR [CRYPTO 2020] 此前仅作为 [4] 占位引用存在于 lwe-hints-framework 中，现已建立完整 raw 页面和 DBDD 概念页，使知识库的引用链从"占位符→实际页面"升级为"全链接"

### Lint: 健康巡检（第三轮后）

- 🔧 修复: [[entities/kyber-kem]] — 将 3 个占位链接(mlwe-problem, fo-transform, side-channel-attack)替换为实际页面链接(sca-classification-kc-vs-cc, oracle-attacks-pc-fd-df)
- 🔧 修复: [[entities/pqm4-library]] — 将 side-channel-attack 占位链接替换为 sca-classification-kc-vs-cc
- 🔧 修复: [[entities/ravi-research-group]] — 将 2 个占位链接(cc-based-sca, pc-oracle-attack)替换为实际页面链接(sca-classification-kc-vs-cc, oracle-attacks-pc-fd-df)
- 🔧 修复: [[concepts/sca-classification-kc-vs-cc]] — 将 3 个子类占位链接(pc/fd/df-oracle-attack)合并为 oracle-attacks-pc-fd-df 单链接
- ✅ 索引完整性: index.md 列出全部 22 个 wiki 页面 + 7 个 raw 页面，无遗漏
- ✅ 断裂链接: 修复后 0 个断裂链接（排除别名语法后全部有效）
- ✅ 孤立页面: 0 个孤立页面（所有 wiki 页面均被至少 1 个其他页面引用）
- ✅ 矛盾标注: 1 个矛盾（greedy-solver vs distribution-hints，已调和），在 greedy-solver.md + distribution-hints.md + log.md 三处标注
- ✅ 来源引用: 所有 7 个 raw 页面均被 wiki 页面引用，无孤立原始资料

### Ingest: 2 篇新论文（Avengers TCHES 2025 + Perfect-to-Approx S&P 2026）

- ✨ 新增: [[raw/paper-fouque2025-avengers]] — "Avengers assemble! Supervised learning meets lattice reduction" (TCHES 2025)
- ✨ 新增: [[raw/paper-hhan2025-perfect-to-approx]] — "From Perfect to Approximate Hints" (IEEE S&P 2026)
- ✨ 新增: [[concepts/sparse-secret-lwe]] — 稀疏三值秘密 LWE 概念页（O(h log²h) 阈值）
- 📝 更新: [[concepts/lwe-hints-framework]] — 添加 Fouque "way too many hints" 制度和 Hhan O(h log²h) 路线
- 📝 更新: [[concepts/lattice-reduction]] — 添加 Avengers 实际 BKZ 实验数据、新制度阈值
- 📝 更新: [[topics/lattice-reduction-attacks-on-lwe]] — 添加 2 条新路线、CBD/OpenFHE 泄漏源、新增 2 行求解器对比
- 📝 更新: [[topics/sca-countermeasures-for-lattice-pqc]] — 添加 CBD 采样器和 FHE 稀疏秘密来源
- 📝 更新: [[entities/kyber-kem]] — 添加 Avengers 和 Hhan 引用
- 📝 更新: wiki/index.md — 更新索引至 25 页面（7 实体+概念 + 9 raw + ... 总 wiki 页面 25）
- 🔗 链接: [[concepts/sparse-secret-lwe]] ↔ [[concepts/lwe-hints-framework]], [[concepts/lattice-reduction]], [[topics/lattice-reduction-attacks-on-lwe]]
- 🔗 链接: [[raw/paper-fouque2025-avengers]] ↔ [[entities/kyber-kem]] (CBD 攻击面), [[concepts/lwe-hints-framework]] (way too many hints)
- 🔗 链接: [[raw/paper-hhan2025-perfect-to-approx]] ↔ [[concepts/sparse-secret-lwe]], [[concepts/lwe-hints-framework]]
- 📝 关键发现: Fouque 开辟密钥生成阶段新攻击面（CBD 采样器），Hhan 将 FHE 稀疏秘密的提示阈值从 O(n) 降至 O(h log²h)

### Ingest: 16 篇 SCA/FIA 论文（全面覆盖 Kyber/Dilithium 侧信道攻击与防护）

#### 新增 raw 摘要页 (16)
- ✨ 新增: [[raw/paper-primas2017-single-trace-lattice]] — "Single-Trace SCA on Masked Lattice-Based Encryption" (CHES 2017) — **NTT 单迹攻击奠基**
- ✨ 新增: [[raw/paper-pessl2019-practical-ntt]] — "More Practical Single-Trace Attacks on NTT" (LATINCRYPT 2019)
- ✨ 新增: [[raw/paper-hermelink2022-bp-shuffling-ntt]] — "Adapting BP to Counter Shuffling of NTTs" (TCHES 2023)
- ✨ 新增: [[raw/paper-ravi2022-sca-fia-survey]] — "SCA/FIA over Lattice-based PQC: Survey" (ACM TECS 2024) — **最全面综述**
- ✨ 新增: [[raw/paper-ravi2022-fiddling-twiddle-ntt]] — "Fiddling the Twiddle Constants — NTT FI" (2022)
- ✨ 新增: [[raw/paper-bock2023-breaking-dpa-kyber]] — "Breaking DPA-Protected Kyber via Pair-Pointwise Mult" (ACNS 2024)
- ✨ 新增: [[raw/paper-coron2023-masked-dilithium-gadgets]] — "Improved Gadgets for High-Order Masking of Dilithium" (TCHES 2023)
- ✨ 新增: [[raw/paper-jendral2023-single-trace-masked-kyber]] — "Single-Trace on Masked+Shuffled Kyber" (HOST 2024)
- ✨ 新增: [[raw/paper-qiao2023-ntt-meets-sis]] — "When NTT Meets SIS: SCA on Dilithium and Kyber" (2023)
- ✨ 新增: [[raw/paper-wang2023-single-trace-dilithium]] — "Single-Trace SCA on Dilithium: Myth or Reality?" (2023)
- ✨ 新增: [[raw/paper-ravi2024-blind-sca-kyber]] — "ML-based Blind SCA on Kyber KEM" (ICCAD 2023)
- ✨ 新增: [[raw/paper-wang2024-single-trace-dilithium]] — "Single Trace is All It Takes: Efficient SCA on Dilithium" (2024)
- ✨ 新增: [[raw/paper-wang2024-keccak-fault]] — "Beware of Keccak: Fault Attacks on SHA-3" (2024)
- ✨ 新增: [[raw/paper-raj2024-mldsa-hardware-masking]] — "Improved ML-DSA Hardware with First-Order Masking" (2024)
- ✨ 新增: [[raw/paper-hermelink2025-masked-mldsa-attack]] — "Finding and Protecting Weakest Link in Masked ML-DSA" (CRYPTO 2025)
- ✨ 新增: [[raw/paper-zhang2025-cc-sca-shuffled-kyber]] — "CC-SCA on Shuffled CRYSTALS-Kyber" (2025)

#### 新增概念页 (3)
- ✨ 新增: [[concepts/ntt-side-channel-attacks]] — NTT 侧信道攻击演进（2017-2025）
- ✨ 新增: [[concepts/fault-injection]] — 故障注入攻击分类（NTT/洗牌/Keccak）
- ✨ 新增: [[concepts/deep-learning-sca]] — 深度学习侧信道攻击方法分类

#### 更新已有页面 (6)
- 📝 更新: [[entities/kyber-kem]] — 添加 10 篇 SCA/FIA 论文引用，新增 NTT/故障/DL 攻击面交叉引用
- 📝 更新: [[entities/dilithium]] — 大幅扩展：添加 Dilithium SCA 攻击面（单迹 DL、NTT+SIS、掩码攻击）、防护措施（高阶掩码、硬件掩码）、故障注入，共 8 篇新引用，**填补知识空白**
- 📝 更新: [[entities/ravi-research-group]] — 添加 Ravi 团队 4 篇新论文（综述、NTT FI、盲 SCA、硬件掩码），扩展研究贡献至 9 项
- 📝 更新: [[concepts/masking-and-shuffling]] — 添加 7 篇掩码/洗牌攻击与防护论文
- 📝 更新: [[concepts/sca-classification-kc-vs-cc]] — 添加扩展攻击模型（盲 SCA、FI+SCA 组合）
- 📝 更新: [[concepts/greedy-solver]] — 添加 Hermelink 2025 CRYPTO 过滤技术引用
- 📝 更新: [[topics/sca-countermeasures-for-lattice-pqc]] — 新增 NTT 攻击/Dilithium SCA/故障注入/DL SCA 四条攻击路线，引用增至 28 篇

#### 交叉引用建立
- 🔗 链接: [[raw/paper-primas2017-single-trace-lattice]] ↔ [[concepts/ntt-side-channel-attacks]], [[entities/kyber-kem]]
- 🔗 链接: [[raw/paper-hermelink2022-bp-shuffling-ntt]] ↔ [[concepts/ntt-side-channel-attacks]], [[concepts/masking-and-shuffling]]
- 🔗 链接: [[raw/paper-ravi2022-fiddling-twiddle-ntt]] ↔ [[concepts/fault-injection]], [[concepts/ntt-side-channel-attacks]]
- 🔗 链接: [[raw/paper-wang2023-single-trace-dilithium]] ↔ [[concepts/deep-learning-sca]], [[entities/dilithium]]
- 🔗 链接: [[raw/paper-hermelink2025-masked-mldsa-attack]] ↔ [[entities/dilithium]], [[concepts/greedy-solver]]
- 🔗 链接: [[raw/paper-coron2023-masked-dilithium-gadgets]] ↔ [[concepts/masking-and-shuffling]], [[entities/dilithium]]
- 🔗 链接: [[raw/paper-ravi2022-sca-fia-survey]] ↔ 所有攻击/防护概念页（综述引用）
- 🔗 链接: [[concepts/ntt-side-channel-attacks]] ↔ [[concepts/fault-injection]], [[concepts/deep-learning-sca]], [[concepts/masking-and-shuffling]]
- 📝 知识空白填补: Dilithium 的 SCA/FIA 分析已从空白变为覆盖 8 篇论文（单迹攻击、NTT+SIS、掩码攻击、故障注入、掩码防护、硬件防护）
- 📝 知识图谱完善: 知识库从"格约减攻击为主"扩展为"格约减 + NTT SCA + 故障注入 + 深度学习 SCA + Dilithium 专用"的多维度知识图谱

### Ingest: 11 篇故障注入攻击论文（系统性检索 ML-KEM/ML-DSA FIA）

#### 新增 raw 摘要页 (11)
- ✨ 新增: [[raw/paper-bruinderink2018-dfa-deterministic-lattice]] — "Differential Fault Attacks on Deterministic Lattice Signatures" (TCHES 2018) — **格签名 FI 奠基**
- ✨ 新增: [[raw/paper-pessl2021-fault-cca-kem]] — "Fault Attacks on CCA-secure Lattice KEMs" (TCHES 2021) — **格 KEM FI 奠基**
- ✨ 新增: [[raw/paper-hermelink2021-fault-cc-kyber]] — "Fault-Enabled CC Attacks on Kyber" (INDOCRYPT 2021) — **FI+CC 组合**
- ✨ 新增: [[raw/paper-delvaux2022-roulette]] — "Roulette: Diverse Fault Attacks on Masked Kyber" (TCHES 2022) — **掩码反直觉**
- ✨ 新增: [[raw/paper-elghamrawy2023-mlwe-to-rlwe]] — "From MLWE to RLWE: DFA on Dilithium" (TCHES 2023) — **MLWE→RLWE 降维**
- ✨ 新增: [[raw/paper-jendral2024-hedged-dilithium-fi]] — "Single Trace FI on Hedged Dilithium" (FDTC 2024) — **Hedged 单迹**
- ✨ 新增: [[raw/paper-bauer2024-fault-resistant-ntt]] — "A Fault-Resistant NTT" (TCHES 2024) — **NTT FI 防护**
- ✨ 新增: [[raw/paper-krahmer2024-correction-fault-dilithium]] — "Correction Fault Attacks on Randomized Dilithium" (TCHES 2024) — **校正故障**
- ✨ 新增: [[raw/paper-mishra2024-probabilistic-fault-countermeasure]] — "Probabilistic Algorithms for Countering FI" (2024) — **概率化防护**
- ✨ 新增: [[raw/paper-bauer2025-forging-dilithium-falcon]] — "Forging Dilithium and Falcon by Single FI" (FDTC 2023) — **验证绕过**
- ✨ 新增: [[raw/paper-valsaraj2025-randomness-fault-pqc]] — "When Randomness Isn't Random: FI on PQ Standards" (2025) — **种子指针**

#### 重构概念页 (1)
- 📝 重构: [[concepts/fault-injection]] — 从 3 篇论文的 4 类分类**大幅重构**为 14 篇论文的 8 大类系统性分类，新增攻击目标全景图、故障防护措施表、演进链分析、Dilithium 专用分类

#### 更新已有页面 (2)
- 📝 更新: [[entities/kyber-kem]] — 添加 4 篇 FI 论文引用（FO 变换 FI 奠基、Roulette、FI+CC 组合、种子指针），Kyber FI 攻击面从 1 篇扩展到 5 篇
- 📝 更新: [[entities/dilithium]] — 添加 6 篇 Dilithium 专用 FI 论文引用（DFA 奠基、MLWE→RLWE、校正故障、Hedged 单迹、验证绕过、种子指针），Dilithium FI 攻击面从 2 篇扩展到 8 篇

#### 交叉引用建立
- 🔗 链接: [[raw/paper-pessl2021-fault-cca-kem]] ↔ [[raw/paper-hermelink2021-fault-cc-kyber]] ↔ [[raw/paper-delvaux2022-roulette]] (FO 变换 FI 演进链)
- 🔗 链接: [[raw/paper-bruinderink2018-dfa-deterministic-lattice]] ↔ [[raw/paper-elghamrawy2023-mlwe-to-rlwe]] ↔ [[raw/paper-krahmer2024-correction-fault-dilithium]] ↔ [[raw/paper-jendral2024-hedged-dilithium-fi]] (Dilithium FI 演进链)
- 🔗 链接: [[raw/paper-elghamrawy2023-mlwe-to-rlwe]] ↔ [[concepts/lwe-hints-framework]] (使用 DDGR 框架)
- 🔗 链接: [[raw/paper-valsaraj2025-randomness-fault-pqc]] ↔ [[entities/ravi-research-group]] (Ravi 团队)
- 📝 关键发现: 
  - FO 变换 FI 演进链: Pessl 2021 → Hermelink 2021 → Delvaux 2022 (从指令跳过到多样化故障模型)
  - Dilithium FI 演进链: Bruinderink 2018 (确定性) → ElGhamrawy 2023 (随机化) → Krahmer 2024 (校正) + Jendral 2024 (hedged 单迹)
  - 掩码反直觉: Delvaux 2022 证明掩码在某些 FI 场景中反而帮助攻击
  - NIST 政策影响: Bruinderink 2018 对确定性模式的攻击直接导致 NIST 将 hedged 模式设为默认，但后续论文证明 hedged 同样可被攻击
  - 种子指针: Valsaraj 2025 发现的随机种子指针单点故障影响 PQM4/LibOQS/PQClean/WolfSSL，成功率 100%
