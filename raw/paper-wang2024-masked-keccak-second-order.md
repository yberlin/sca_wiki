# 对 Kyber 算法的二阶侧信道攻击：针对掩码哈希函数

> **作者**: 王亚琦 等（密码学报 2024, 11(6): 1415–1436）
> **发表**: 密码学报 Journal of Cryptologic Research, 2024, 11(6): 1415–1436（NSFC 62472397）
> **类型**: ML-KEM 二阶侧信道 — 掩码 Keccak 二阶 PC oracle，攻破一阶掩码 Kyber768
> **原始资料**: 待手动下载（密码学报开放获取）：http://www.jcr.cacrnet.org.cn/

## 摘要

近期多种基于 PC oracle 的侧信道攻击针对 Kyber，但大多关注**未防护实现**，掩码被视为对策。本文将 PC oracle 攻击扩展到**二阶场景**，成功对**一阶掩码 Kyber** 实施密钥恢复攻击。首先分析潜在的联合信息泄漏：受 Qin et al.（Asiacrypt 2021）二进制 PC oracle 攻击启发，识别掩码 Keccak 实现中的 **1-bit 泄漏情境**；进一步修改 Tanaka et al.（CHES 2023）的密文构造，把泄漏情境从 1-bit 扩展到 **32-bit**。在 TVLA 协助下通过实验验证这些泄漏。其次针对两种情境分别构建**基于 t-test 的二进制 PC oracle**与**基于神经网络的多值 PC oracle**，并在 ARM Cortex-M4 上对掩码 Kyber 实施实际攻击：**1-bit 情境最少 15,788 条迹、32-bit 情境 648 条迹**即可完整恢复 Kyber768 密钥。分析可扩展到使用相同掩码哈希函数的其他后量子方案。最后作者在一阶掩码 Kyber 上应用**洗牌策略**并进行泄漏测试，实验表明**洗牌与掩码组合策略可有效抵御**所提攻击。

## 核心贡献

### 1. 掩码 Keccak 的二阶泄漏情境
| 情境 | 来源 | 迹数（Kyber768） |
|------|------|----------------|
| 1-bit | Qin et al. Asiacrypt 2021 启发 | 15,788 |
| **32-bit** | 本文修改 Tanaka et al. CHES 2023 密文构造 | **648** |

### 2. 两种 PC oracle
- 二进制 PC oracle：t-test
- 多值 PC oracle：神经网络分类器

### 3. 防护结论
- 一阶掩码 + **洗牌** → 有效抵御（TVLA 验证）

## 与已有工作的关系
- 与 [[raw/paper-urrutibeaskoa2026-absorbing-problem]]（FPGA 掩码 Keccak 二阶单变量泄漏）**跨平台印证**：软件（本文）与硬件（Absorbing Problem）均证明掩码 Keccak 是二阶攻击的突破口
- 与 [[raw/paper-li2024-mv-pc-higher-order-kyber]]（MV-PC 扩展到高阶掩码，Keccak absorb）为同一研究方向的连续工作
- 与 [[raw/paper-shen2023-find-bad-apples]]、[[raw/paper-li2025-grafted-trees]]（PC/MV-PC oracle 效率线）同属 PC oracle 家族
- 与 [[raw/paper-delvaux2022-roulette]]、[[raw/paper-wang2025-onepiece]] 同属"掩码反直觉"现象：掩码 Keccak 反而提供二阶泄漏点
- 为 [[concepts/masking-and-shuffling]] 新增"掩码+洗牌组合有效"实证

## 关联
- 相关实体: [[entities/kyber-kem]]
- 相关概念: [[concepts/masking-and-shuffling]]、[[concepts/oracle-attacks-pc-fd-df]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-urrutibeaskoa2026-absorbing-problem]]、[[raw/paper-li2024-mv-pc-higher-order-kyber]]、[[raw/paper-shen2023-find-bad-apples]]、[[raw/paper-li2025-grafted-trees]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自密码学报/DBLP；PDF 可从密码学报官网开放获取）
