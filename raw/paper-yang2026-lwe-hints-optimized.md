# Optimized Solving Strategy and Two-Step Estimator for LWE with Hints

> **作者**: Hanbin Yang, Jinzheng Cao, Risheng Yin, Qingfeng Cheng（信息工程大学，郑州）
> **发表**: 2026（最新论文，用户提供 PDF；信工大 CJC 团队后续工作）
> **类型**: LWE with Hints — 两步攻击策略优化（BKZ+终筛联合选择）与估计器

## 摘要

侧信道提示可降低 LWE 求解成本，但现有工作聚焦于"提示如何构格"与"所需 BKZ 块尺寸估计"，而**约减与最终求解的联合策略选择**被忽视。本文优化 LWE with Hints 的**两步攻击策略**（BKZ 约减 → 终格筛），对给定提示构造的格与约减/筛法组合，**联合选择 BKZ 块尺寸、tour 数与终筛配置**；并提出**两步估计器**：预测约减后基的 Gram-Schmidt 剖面、估计秘密恢复概率（含投影目标命中与提升成功），结合时间/内存成本模型选择满足成功率与资源约束的最低耗时策略。实验以 BLASterBKZ+BGJ 筛实例化：**CRYSTALS-KYBER 512 + 190 条完美提示单线程 7 分钟恢复秘密**（Cao et al. CRYPTO 2025 需 1.6 小时，MN ASIACRYPT 2023 需 7.4 小时）；64 线程 170 条提示 82 分钟；KYBER 768 325-330 条提示 4.6-5.4 小时。

## 核心贡献

### 1. 两步策略联合优化
- 此前做法：块尺寸估计（CJC/MN）→ 约减"越强越好"或按固定规则
- 本文：BKZ 调度（块尺寸+tour 数）× 终筛配置（投影子格维度+筛参数）**联合枚举择优**
- 权衡：强约减耗时但终筛便宜，弱约减反之——总时间最优在中间

### 2. 两步估计器
- **GS 剖面预测**: 预测约减后基的 Gram-Schmidt 剖面
- **成功率估计**: 投影格 + 提示条件下的目标分布 → 筛命中概率 + 提升恢复概率
- **资源模型**: 约减时间+筛时间+内存（含重试）
- 选择满足成功率/内存约束的最低期望时间策略

### 3. 实测大幅超越 CJC 与 MN
| 场景 | 本文 | CJC (CRYPTO 2025) | MN (ASIACRYPT 2023) |
|------|------|-------------------|---------------------|
| KYBER-512, 190 完美提示, 单线程 | **7 分钟** | 1.6 小时 | 7.4 小时 |
| KYBER-512, 170 提示, 64 线程 | 82 分钟 | — | — |
| KYBER-512, 189 提示, 64 线程 | ~3 分钟 | — | — |
| KYBER-768, 325-330 提示, 64 线程 | 4.6-5.4 小时 | — | — |

- 提示越多 → 格维越低 → 选定的块尺寸与筛维越小（170→80 分钟递减）
- 硬件: Xeon Gold 6254 / 192 GB RAM（单核性能与 MN/CJC 报告平台相当）

### 4. 技术栈现代化
- 预处理 flatter + BLASterDeepLLL → BLASterBKZ（现代 LLL/BKZ 实现）→ BGJ 筛（近邻搜索加速）
- 呼应格计算工程前沿（Ducas-Pulles-Stevens ASIACRYPT 2025、EUROCRYPT 2026 大规模筛记录等）

## 关键技术细节

| 维度 | 详情 |
|------|------|
| 问题 | LWE with Hints（完美提示为主） |
| 格构造 | CJC（Z-SIS 构造），d = 513−k_p（512）/ 769−k_p（768） |
| 策略空间 | BKZ 调度 × 终筛维度（各阶段 2 tours） |
| 估计器 | GS 剖面预测 + 恢复概率 + 时间/内存 |
| 算法栈 | flatter → BLASterDeepLLL → BLASterBKZ → BGJ sieve |
| 提示类型 | 完美提示（Z-SIS 构造通用） |

## 与已有工作的关系

- **LWE with Hints 求解器演进第四代**: DDGR 2020（逐步集成+估计）→ MN 2023（too many hints+LLL）→ CJC 2025（高斯消元构格+块尺寸估计）→ **本文（约减+终筛联合策略优化）**——构格之后的"后半程"首次被系统优化 [[concepts/lwe-hints-framework]]
- **CJC 直系后续**: 格构造沿用 CJC（信工大 Cao Jinzheng 是两文共同作者），改进全部在两步求解策略层——知识库 Cao 页面记录的 1.6 小时基线被刷新到 7 分钟（13.7×）[[raw/paper-cao2025-refined-attack]]
- **对 DDGR/MN/CJC 估计器的修正**: 块尺寸估计单独不足以比较两步策略——需要成功率+时间+内存的联合估计，安全估计工具链应升级
- **与 HIT 的互补**: HIT 解决"泄漏→提示提取"（NTT 单迹完美恢复），本文解决"提示→密钥恢复"（格攻击成本最小化）——**泄漏端与求解端同时提速**，侧信道+格攻击组合的端到端威胁被系统性放大 [[raw/paper-nie2026-hit]]
- **安全评估影响**: 提示阈值重估——190 条完美提示 7 分钟意味着 Kyber-512 的"部分泄漏安全余量"进一步收窄；工程上应按两步攻击成本（而非单纯块尺寸）评估泄漏后果 [[concepts/lattice-reduction]]

## 关联
- LWE Hints 框架: [[concepts/lwe-hints-framework]]
- 格约减: [[concepts/lattice-reduction]]
- CJC 前作: [[raw/paper-cao2025-refined-attack]]
- MN 前作: [[raw/paper-may2023-too-many-hints]]
- DDGR 奠基: [[raw/paper-ddgr2020-lwe-side-info]]
- HIT（泄漏端配套）: [[raw/paper-nie2026-hit]]
- Kyber 实体: [[entities/kyber-kem]]
- 防护综述: [[topics/sca-countermeasures-for-lattice-pqc]]
