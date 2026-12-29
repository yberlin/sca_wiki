# Keyber: Recovering the Signal by Amplifying the Noise in ML-KEM

> **作者**: Vipin Kumar, Prathamesh Ram, Dhiman Saha（IIT Bhilai）, Suparna Kundu（KU Leuven）
> **发表**: IACR ePrint 2026/2766（2026-11-05，预印本）
> **类型**: ML-KEM 故障攻击 — 密钥生成首个 SIFA，单故障端到端密钥恢复
> **原始资料**: `raw/Keyber - Recovering the Signal by Amplifying the Noise in ML-KEM.pdf`（待手动下载：https://eprint.iacr.org/2026/2766.pdf）

## 摘要

ML-KEM（FIPS 203）的故障攻击此前全部针对解封装，密钥生成从故障视角几乎无人关注。本文提出 **Keyber**——**首个针对 ML-KEM 密钥生成的统计无效故障攻击（SIFA）**。仅需在密钥生成阶段注入**单个故障**，该故障向错误向量 e 加上一个已知值，使公钥 b 变为 faulty 而种子 ρ（公矩阵 A 的种子）保持完好。此后每次解封装都携带一个已知的诱导误差：攻击者在本地封装并只保留"诱导误差恰在某一个系数处达峰"的密文，则一次解封装失败即可归因到该系数，**每次查询得到一条关于私钥的线性不等式，无需再注入故障**。不同参数集下约 0.2–27% 的封装可用，全部安全等级下用至多 **30,000 条不等式**恢复完整私钥。作者在 ARM Cortex-M4 上对 ML-KEM-512 用**单次过时钟故障**实现了该攻击，并端到端恢复全部密钥——**一次性操作中的单故障即永久危及密钥终身安全**。作者强调：保护 ML-KEM 不仅需要加固解封装，也必须加固密钥生成。

## 核心贡献

### 1. 攻击面迁移：从解封装到密钥生成
- 传统 ML-KEM FI 全部针对 Decaps（FO 变换/NTT/Keccak）；本文首次系统化 KeyGen FI
- 密钥生成是**一次性操作**，防护往往最薄弱；一旦被注入，所有后续 Decaps 都带"已知偏差"

### 2. SIFA 机制：故障→已知诱导误差→线性不等式
- 故障使 e → e+δ（δ 已知），公钥 b = As+e+δ；A 的种子未受影响
- 攻击者本地封装后，通过解封装失败将每个系数单独归因
- 每次查询给出一条线性不等式 → 贪心/BP 求解（参见 [[concepts/greedy-solver]]）

### 3. 实际验证
| 项目 | 数据 |
|------|------|
| 目标 | ARM Cortex-M4（ChipWhisperer），ML-KEM-512 |
| 故障数 | **1 次**（过时钟 glitch） |
| 可用封装比例 | 0.2–27%（随参数集） |
| 恢复所需不等式 | ≤30,000（全部安全等级） |
| 结果 | **端到端完整私钥恢复** |

## 与已有工作的关系
- 与 [[raw/paper-jahandideh2026-too-small]]（KG 单迹 SCA）、[[raw/paper-peng2025-adaptive-template-cbd]]（CBD 模板）、[[raw/paper-fouque2025-avengers]]（CBD 监督学习）共同构成 **密钥生成阶段四重威胁**：两篇 SCA + Keyber（FI）+ 下一节 Clock Glitch（FI）
- 与 [[raw/paper-valsaraj2025-randomness-fault-pqc]]（种子指针 LFI）同属"故障一次性改变密钥材料"范式
- 与 [[raw/paper-jaiswal2026-default-correct]]（FO 比较布尔化）形成对照：Default Correct 攻 FO 的**比较**环节，Keyber 攻**密钥来源**环节
- 防护含义：**ML-KEM 的物理防护必须覆盖密钥生成**，不能只保护解封装——参见 [[concepts/masking-and-shuffling]]、[[topics/sca-countermeasures-for-lattice-pqc]]

## 关联
- 相关实体: [[entities/kyber-kem]]
- 相关概念: [[concepts/fault-injection]]、[[concepts/greedy-solver]]、[[concepts/oracle-attacks-pc-fd-df]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 同期: [[raw/paper-rohit2026-clock-glitch-keygen]]（同为 KG FI，指令跳过→高斯消元）
- 关联攻击面: [[raw/paper-jahandideh2026-too-small]]、[[raw/paper-peng2025-adaptive-template-cbd]]、[[raw/paper-fouque2025-avengers]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页，PDF 待手动下载）
