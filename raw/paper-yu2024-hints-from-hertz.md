# Hints from Hertz: Dynamic Frequency Scaling Side-Channel Analysis of Number Theoretic Transform in Lattice-Based KEMs

> **作者**: Tianrun Yu, Chi Cheng, Zilong Yang（中国地质大学（武汉））, Yingchen Wang（UT Austin，Hertzbleed 一作）, Yanbin Pan（中科院 AMSS）, Jian Weng（暨南大学）
> **发表**: IACR TCHES 2024(3): 200–223（CHES 2024，ePrint 2024/070）
> **类型**: ML-KEM 微架构侧信道 — 首个针对 NTT 的 CPU 频率（Hertzbleed 类）泄漏攻击，产生频率提示
> **原始资料**: 待手动下载（ePrint/TCHES 被 Cloudflare 拦截）：https://eprint.iacr.org/2024/070.pdf

## 摘要

数论变换（NTT）广泛用于加速格基密码计算，但也是实现中**最耗时的部分**，为攻击者提供了天然的时间窗口。本文研究**首个针对格基 KEM 中 NTT 的 CPU 频率泄漏（Hertzbleed 类）攻击**。核心观察：**NTT 的不同输入会在其输出与中间层引发不同的汉明重量**。通过测量 NTT 执行期间的 CPU 频率，作者提出简单有效的攻击思路——**寻找触发 NTT 处理数据汉明重量显著偏低的输入**。作者进一步把攻击应用于基于 NTT 的真实场景：**无压缩/解压缩函数的 CPA-secure Kyber** 与 **CCA-secure NTTRU**，从而提取关于秘密密钥的信息或**频率提示（frequency Hints）**。把这些提示整合进 **LWE-estimator 框架**，估计泄漏造成**至少 35% 的安全损失**。在 Kyber 与 NTTRU 的参考实现和 AVX2 实现上的频率与时序测量与理论分析吻合，证实 NTT 中存在频率侧信道泄漏。作者强调该观察**不限于特定实现，而是 NTT 算法本身**，呼吁更多关注格基密码中 NTT 的功耗泄漏分析。

## 核心贡献

### 1. 频率提示（Frequency Hints）
- Hertzbleed 原始工作（[[entities/hertzbleed]]）攻 SIKE；本文首次把 DVFS 频率信道对准 **NTT**
- 不同输入 → NTT 中间层汉明重量差异 → DVFS 频率差异 → 可远程测量的时序差异

### 2. 应用与安全估计
| 目标 | 结果 |
|------|------|
| CPA-secure Kyber（无压缩/解压缩） | 提取频率提示 |
| CCA-secure NTTRU | 提取频率提示 |
| LWE-estimator 整合 | **≥35% 安全损失** |

### 3. 实现范围
- Reference 与 AVX2 实现（Kyber、NTTRU）均验证
- **算法级**泄漏（非实现特定）

## 与已有工作的关系
- 与 [[entities/hertzbleed]]（DVFS 频率侧信道实体）直接延续：Hertzbleed → Kyber/NTTRU NTT
- 与 [[raw/paper-li2025-hertzbleed-hints]]（Improved Attacks Using Hints From Hertzbleed，TCHES 2025）为同一"Hertzbleed × 格基 KEM"系列的两篇：本文（CHES 2024）提出频率提示，Li 2025 改进攻击
- 与 [[raw/paper-chen2024-gofetch]]（GoFetch DMP）、[[raw/paper-bernstein2025-kyberslash]]（KyberSlash 除法时序）并列为**格基 PQC 三大微架构/实现级侧信道**
- 与 [[raw/paper-nie2026-hit]]（NTT 单迹）互补：HIT 攻本地功耗，本文攻远程频率
- 为 [[concepts/microarchitectural-sca]] 新增"NTT 频率提示"路线（三路线 → 四路线）
- 为 [[concepts/lwe-hints-framework]] 新增"频率提示"类型

## 关联
- 相关实体: [[entities/hertzbleed]]、[[entities/kyber-kem]]、[[entities/nttru]]
- 相关概念: [[concepts/microarchitectural-sca]]、[[concepts/lwe-hints-framework]]、[[concepts/ntt-side-channel-attacks]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]、[[topics/lattice-reduction-attacks-on-lwe]]
- 相关: [[raw/paper-li2025-hertzbleed-hints]]、[[raw/paper-chen2024-gofetch]]、[[raw/paper-bernstein2025-kyberslash]]、[[raw/paper-nie2026-hit]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页；PDF 待手动下载）
