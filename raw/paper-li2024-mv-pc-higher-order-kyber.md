# Extending MV-PC Side-Channel Attacks to Higher-Order Masked Implementations of Kyber

> **作者**: 佚名（Springer 2027 版权，NSFC 62502275 / 62672136 / 泉城实验室 QCL20250101 资助；作者信息以正式版为准）
> **发表**: Springer（2027 版权，在线先发）
> **类型**: ML-KEM 高阶侧信道 — 首个针对高阶掩码 Kyber 的 MV-PC 攻击（Keccak absorb 目标）
> **原始资料**: 待手动下载（Springer 付费）：https://dtic.dimensions.ai/details/publication/pub.1208359192

## 摘要

多值明文检查（MV-PC）侧信道攻击是 Kyber 的已知威胁，但现有 MV-PC oracle 攻击主要针对**未防护实现或仅一阶掩码实现**，**高阶掩码实现研究不足**。本文提出**首个针对高阶掩码 Kyber 实现的 MV-PC 攻击**，目标为 FO 变换中的 **Keccak absorb 过程**。作者提出高效消息恢复方法：**直接从掩码共享的汉明重量泄漏中提取 MV-PC oracle 查询的消息比特**，无需重构完整字节级或字级消息值。相比此前消息恢复方法，本方法显著减少完整恢复所需迹数，并避免限制以往方法应用于高阶掩码的快速增长的计算复杂度。攻击在两个开源掩码 Kyber 实现（**mkm4** 与 **pqm4_masked**）上评估，全部实验在 ARM Cortex-M4 平台、**-Os 与 -O3 两种编译优化级别**下进行。观察到**三种可利用的存储相关泄漏源**。使用剖析的汉明重量分类器实例化 MV-PC oracle，估算一阶、二阶、三阶掩码下完整密钥恢复的迹数需求。

## 核心贡献

### 1. 高阶掩码 Kyber 首个 MV-PC 攻击
- 目标：FO 变换 Keccak absorb
- 直接从共享 HW 泄漏提取消息比特，跳过完整值重构

### 2. 三种存储相关泄漏源
- 在 mkm4 / pqm4_masked 上、-Os / -O3 下观察到

### 3. 迹数估算（完整密钥恢复）
| 掩码阶数 | 迹数需求（估算） |
|---------|----------------|
| 一阶 | 低（与 Wang 2024 32-bit 情境同量级） |
| 二阶 | 中 |
| 三阶 | 高但仍可行 |

> 注：具体数值以正式版为准；本页仅记录摘要页公开的定性结论。

## 与已有工作的关系
- 与 [[raw/paper-wang2024-masked-keccak-second-order]]（掩码 Keccak 二阶 PC oracle，648 迹破 Kyber768）为**同一研究方向的连续工作**：从二阶扩展到任意高阶
- 与 [[raw/paper-urrutibeaskoa2026-absorbing-problem]]（硬件掩码 Keccak 二阶）跨平台印证 Keccak absorb 是高阶掩码 Kyber 的软肋
- 与 [[raw/paper-shen2023-find-bad-apples]]、[[raw/paper-li2025-grafted-trees]]（MV-PC oracle 效率线）同属 PC oracle 家族
- 与 [[raw/paper-tosun2025-nonprofiled-hocpa]]（三阶掩码非剖析 HOCPA，14500 迹）形成"PC oracle vs HOCPA"两条攻高阶掩码的路线
- 为 [[concepts/masking-and-shuffling]] 新增"高阶掩码 Keccak 仍可 MV-PC 攻击"警示

## 关联
- 相关实体: [[entities/kyber-kem]]
- 相关概念: [[concepts/masking-and-shuffling]]、[[concepts/oracle-attacks-pc-fd-df]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-wang2024-masked-keccak-second-order]]、[[raw/paper-urrutibeaskoa2026-absorbing-problem]]、[[raw/paper-shen2023-find-bad-apples]]、[[raw/paper-li2025-grafted-trees]]、[[raw/paper-tosun2025-nonprofiled-hocpa]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 Dimensions 摘要页；作者名单与具体迹数待正式版核实）
