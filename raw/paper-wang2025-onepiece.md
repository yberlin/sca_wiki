# Secret in OnePiece: Single-Bit Fault Attack on Kyber

> **作者**: Jian Wang, Weiqiong Cao, Hua Chen, Haoyuan Li（中科院软件所 / 中关村实验室）
> **发表**: SAC 2025（Selected Areas in Cryptography, 2025-08, Toronto）
> **URL**: https://doi.org/10.1007/978-3-032-10536-3_29
> **类型**: ML-KEM FI — 掩码消息解码器单比特故障攻击（掩码反直觉再证）

## 摘要

掩码作为防护实现攻击的主流手段已被证明可有效保护 Kyber 免遭侧信道攻击，但掩码过程使原方案复杂化并引入额外运算——这些改动是否打开新攻击面？本文提出针对**掩码 Kyber 消息解码器**的新型故障攻击：通用**单比特故障攻击反而被掩码实现放大**；掩码引入的随机性使 stuck-at 故障以一定翻转概率表现为 bit-flip 故障，从而**简化故障注入复杂度**。基于实用攻击者模型，每次被故障的解封装以不等式形式泄漏部分私钥信息；用基于统计理论的求解器与两种过滤技术，求解不等式系统即可恢复完整密钥。仅需 **36,000（Kyber512）/ 54,000（Kyber768）/ 4,000,000（Kyber1024）条不等式**。STM32F4 目标板时钟 glitch 实验验证，故障解封装次数可从 54 万降至 38 万。

## 核心贡献

### 1. 掩码实现的故障放大效应
- 单比特通用故障攻击在掩码实现上被**放大**（掩码反直觉又一例）
- stuck-at 故障借掩码随机性等效 bit-flip → 注入门槛降低

### 2. 掩码非线性组件攻击
- Delvaux 2022 首探掩码随机性助功（线性运算）；本文继 BGR+21 掩码 Kyber 新消息解码器后攻击其**非线性组件**故障面

### 3. 统计求解器 + 双过滤
- 故障解封装 → 不等式积累 → 统计理论求解器 + 两种过滤技术 → 完整密钥

## 关键技术细节

| 维度 | 详情 |
|------|------|
| 攻击目标 | 掩码 Kyber 消息解码器（BGR+21 一阶掩码实现） |
| 故障模型 | 单比特（stuck-at，掩码随机性下等效 bit-flip） |
| 注入方法 | 时钟 glitch, STM32F4 |
| 不等式需求 | 36K (512) / 54K (768) / 4M (1024) |
| 故障解封装 | 54 万 → 38 万次 (Kyber512 实测) |
| 后处理 | 统计求解器 + 2 种过滤 |

## 与已有工作的关系

- **掩码反直觉谱系**: Delvaux 2022 Roulette [[raw/paper-delvaux2022-roulette]] 首证掩码在 FI 场景反帮攻击（线性运算）；本文证明**非线性解码器**同样存在放大效应——fault-injection 页"掩码反直觉"条目获得第二例证
- **FO/解码故障链**: Pessl 2021 攻解码过程（6500 迹不等式）[[raw/paper-pessl2021-fault-cca-kem]]，本文攻掩码解码器（不等式需求增大但突破掩码防护）——掩码把 Pessl 式攻击的成本推高但未封死
- **贪心/统计求解器传统**: 不等式+求解器路线与 Ravi 2024 贪心求解器 [[concepts/greedy-solver]] 同族，本文强调统计理论求解器
- **与 Default Correct 对照**: Jaiswal 2026 [[raw/paper-jaiswal2026-default-correct]] 攻比较布尔化（无掩码场景单次运行），本文攻掩码解码器（需数十万级故障注入）——掩码对不同故障位置的防御收益差异巨大

## 关联
- 掩码反直觉: [[raw/paper-delvaux2022-roulette]]
- 掩码防护概念: [[concepts/masking-and-shuffling]]
- FO 故障链: [[raw/paper-pessl2021-fault-cca-kem]]
- 故障注入概念: [[concepts/fault-injection]]
- 贪心求解器（不等式求解）: [[concepts/greedy-solver]]
- Kyber 实体: [[entities/kyber-kem]]
- 防护综述: [[topics/sca-countermeasures-for-lattice-pqc]]
