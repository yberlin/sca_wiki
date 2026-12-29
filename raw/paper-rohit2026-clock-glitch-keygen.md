# Clock Glitching based Fault Injection Attack on ML-KEM Key Generation

> **作者**: Rohit L（NIT Karnataka / IISc Bangalore）, Madhumitha Ramaswamy（IISc）, Puja Mondal（IIT Kanpur）, Suparna Kundu（KU Leuven）, Angshuman Karmakar（IIT Kanpur）, Debayan Das（IISc）
> **发表**: AsianHOST 2026（IACR ePrint 2026/3527，2026-12-22）
> **类型**: ML-KEM 故障攻击 — 时钟毛刺跳过错误向量加法→无误差公钥→高斯消元
> **原始资料**: 待手动下载（ePrint 直链被 Cloudflare 拦截）：https://eprint.iacr.org/2026/3527.pdf

## 摘要

本文提出针对 **ML-KEM 密钥生成**的实用时钟毛刺故障注入攻击，在 STM32F303 微控制器 + ChipWhisperer-Lite 上实现。通过**跳过一条调用错误向量加法的指令**，公钥关系从 t = As + e 变为无误差的 **t′ = As**，于是可通过**高斯消元直接恢复完整秘密向量**。2041 次试验中 **4.07% 的尝试实现完整恢复**，脆弱时序窗口位于密钥生成执行进度约 **82.3%** 处；每次恢复仅需**一个成功故障**，且**无需硅级空间定位**。

## 核心贡献

### 1. 攻击原理：去掉 e，MLWE 退化为线性方程组
- 正常 KeyGen：t = As + e（MLWE 实例，e 是安全根基）
- 指令跳过后：t′ = As —— 只剩线性关系，A 由公开种子展开、可逆
- 对 A 求逆（或高斯消元）即得 s，**不需要任何侧信道迹、不需要格约减**

### 2. 实验验证
| 项目 | 数据 |
|------|------|
| 平台 | STM32F303 + ChipWhisperer-Lite（时钟毛刺） |
| 故障模型 | 单指令跳过（error vector addition 调用） |
| 试验数 | 2041 |
| 完整恢复率 | **4.07%** |
| 脆弱窗口 | KeyGen 执行进度约 82.3% |
| 每次恢复故障数 | **1 个** |
| 空间定位 | 不需要 |

### 3. 与 Keyber 的互补性
| | Keyber（2026/2766） | 本文 Clock Glitch（2026/3527） |
|---|---|---|
| 故障效果 | e → e+δ（δ 已知），A 种子完好 | 跳过 +e，t′=As |
| 恢复方式 | SIFA：多次 Decaps 累积不等式后求解 | 单次高斯消元，无需后续查询 |
| 故障数 | 1 | 1 |
| 后续查询 | ≤30,000 条不等式 | **0** |
| 实测平台 | Cortex-M4，ML-KEM-512 | STM32F303，ChipWhisperer |

> ⚠️ 矛盾标注: 两篇 KG FI 论文同月出现（2026-11 与 2026-12），均声称是针对 ML-KEM KeyGen 的故障攻击。Keyber 自称"首个 KeyGen SIFA"，本文未在摘要中声称"首个"。二者为独立并行工作，技术路线互补而非矛盾。

## 与已有工作的关系
- 与 [[raw/paper-kumar2026-keyber]] 同为 **ML-KEM 密钥生成 FI** 双联作，共同把 KG 确立为独立攻击面
- 与 [[raw/paper-jahandideh2026-too-small]]（KG 单迹 SCA）、[[raw/paper-peng2025-adaptive-template-cbd]]、[[raw/paper-fouque2025-avengers]]（CBD 采样器）构成 KG 阶段"SCA + FI"完整威胁图景
- 与 [[raw/paper-pessl2021-fault-cca-kem]]（解封装 FO FI 奠基）对照：故障目标从 Decaps 前移到 KeyGen
- 防护含义：KeyGen 必须纳入故障检测（指令冗余/校验），参见 [[concepts/fault-injection]]、[[topics/sca-countermeasures-for-lattice-pqc]]

## 关联
- 相关实体: [[entities/kyber-kem]]
- 相关概念: [[concepts/fault-injection]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 同期 KG 攻击: [[raw/paper-kumar2026-keyber]]、[[raw/paper-jahandideh2026-too-small]]、[[raw/paper-peng2025-adaptive-template-cbd]]、[[raw/paper-fouque2025-avengers]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页，PDF 待手动下载）
