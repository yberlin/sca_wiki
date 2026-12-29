# MulLeak: Exploiting Multiply Instruction Leakage to Attack the Stack-optimized Kyber Implementation on Cortex-M4

> **作者**: Fan Huang, Xiaolin Duan, Chengcong Hu, Honggang Hu（中国科学技术大学）, Mengce Zheng（浙江万里学院）
> **发表**: IACR TCHES 2025(2): 23–68（2025-03，DOI 10.46586/tches.v2025.i2.23-68）
> **类型**: ML-KEM 剖析侧信道 — 乘法指令周期级泄漏模型攻 stack-optimized pqm4（无内存访问迹）
> **原始资料**: 待手动下载（TCHES/ePrint 被 Cloudflare 拦截）：https://tches.iacr.org/index.php/TCHES/article/view/12041

## 摘要

针对 Kyber 的侧信道研究已探索多种目标，但**针对 Cortex-M4 的 stack-optimized 实现**因**缺乏内存访问操作**而难以提取秘密信息，相关研究稀少。本文将焦点转向**乘法指令的泄漏**，提出一种新的**周期级回归泄漏模型**。目标为 stack-optimized 实现解密过程中的多项式乘法，提出两种基于回归的剖析攻击——分别利用**已知密文**与**选择密文**方法论逐个恢复秘密系数；后者还可扩展到**受防护实现**。在 pqm4 仓库的 stack-optimized Kyber-768 实现上的实际评估表明：聚焦 **pair-pointwise 乘法**（具体为宏 `doublebasemul_frombytes_asm`）的泄漏，两种攻击均以**适中的迹数**成功恢复所有秘密系数，**成功率超过 95%**。

## 核心贡献

### 1. 周期级回归泄漏模型
- 传统 CPA 依赖内存总线汉明重量——stack-optimized 实现把操作数留在寄存器，无内存访问
- 本文建模 **UMULL/SMULL 乘法指令本身的周期级功耗**（操作数依赖）
- 回归模型替代汉明重量模型 → 适配"无内存访问"实现

### 2. 两种攻击
| 攻击 | 密文知识 | 适用 |
|------|---------|------|
| 已知密文回归攻击 | 被动观察 | stack-optimized pqm4 |
| 选择密文回归攻击 | 主动构造 | 可扩展到受防护实现 |

### 3. 实验数据
| 项目 | 数据 |
|------|------|
| 目标 | pqm4 stack-optimized Kyber-768 |
| 泄漏点 | `doublebasemul_frombytes_asm`（pair-pointwise 乘法） |
| 成功率 | **>95%** 全部秘密系数 |
| 迹数 | 适中（每系数少量迹） |

## 与已有工作的关系
- 与 [[raw/paper-bock2023-breaking-dpa-kyber]]（pair-pointwise 模板攻 DPA 保护 Kyber）**同目标**：均攻 pair-pointwise 乘法，Bock 用模板，本文用周期级回归
- 与 [[raw/paper-nkotto2025-pair-pointwise-ta-cpa]]（pair-pointwise 模板+CPA）构成 pair-pointwise 攻击三联作
- 与 [[raw/paper-bernstein2025-kyberslash]]（KyberSlash 除法时序）同属"**指令级**泄漏"——KyberSlash 攻除法，MulLeak 攻乘法
- 与 [[raw/paper-zhang2025-cc-sca-shuffled-kyber]]、[[raw/paper-ravi2024-blind-sca-kyber]] 同属 Ravi/亚洲团队对 pqm4 实现的持续攻击
- 为 [[concepts/ntt-side-channel-attacks]] 新增"stack-optimized 实现的乘法指令泄漏"小节

## 关联
- 相关实体: [[entities/kyber-kem]]、[[entities/pqm4-library]]
- 相关概念: [[concepts/ntt-side-channel-attacks]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-bock2023-breaking-dpa-kyber]]、[[raw/paper-nkotto2025-pair-pointwise-ta-cpa]]、[[raw/paper-bernstein2025-kyberslash]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 TCHES/DOAJ；PDF 待手动下载）
