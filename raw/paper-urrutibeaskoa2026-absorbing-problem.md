# An Absorbing Problem: Second-Order Key Recovery from the Masked Keccak Absorption of a Unified ML-KEM/ML-DSA FPGA Implementation

> **作者**: Peio Urrutibeaskoa, Diego Munuera, Unai Rioja（Ikerlan Technological Research Centre）, Patrik Dobias, Lukas Malina（Brno University of Technology）
> **发表**: arXiv 2612.26575（2026-12-16，27 页）
> **类型**: ML-KEM 硬件侧信道 — 一阶掩码 FPGA 上的"同周期共享更新"单变量二阶泄漏
> **原始资料**: `raw/An Absorbing Problem Second-Order Key Recovery from Masked Keccak Absorption Unified ML-KEM-ML-DSA FPGA.pdf`

## 摘要

针对 NIST 标准 FIPS 203（ML-KEM）与 FIPS 204（ML-DSA）的硬件加速器正在走向部署，通常采用**掩码**抵抗侧信道分析。然而在硬件中，**一阶掩码实现可能在同一时钟周期内更新一个值的两个共享**——此时**二阶依赖会坍缩为单个单变量样本**，使一阶安全的设计仍存在远比掩码阶数暗示的更廉价的攻击。本文在最近提出的一个**统一一阶掩码 ML-DSA/ML-KEM FPGA 架构**上研究该效应：未发现可利用的一阶泄漏，但在 **ML-KEM 解封装的 Fujisaki-Okamoto 重加密阶段之掩码 Keccak 吸收**中识别出二阶泄漏——**同周期共享更新使未掩码消息的汉明重量暴露于泄漏的方差中**。利用把每个消息比特归约到单个秘密系数的选择密文，**单变量二阶 CPA** 从 **900 万条迹**恢复完整 ML-KEM-768 私钥（每个秘密多项式 300 万迹）并辅以轻量密钥枚举。作者进一步提出**不修改掩码方案、仅随机化预吸收状态**的低成本对策，实验验证未见可利用的二阶泄漏。结论：**对掩码后量子硬件而言，一阶掩码必要但不充分**，需进行二阶评估以了解实现的真实安全水平。功耗迹数据集与对策源代码公开。

## 核心贡献

### 1. 根因：RTL 级"同周期共享更新"
- 消息的两个共享在**单个周期**内同时进入状态寄存器
- 一阶安全的值 → 转变为**单变量二阶泄漏**（泄漏方差携带未掩码消息汉明重量）
- 无可利用一阶泄漏（TVLA |t|=4.5，组件级 + 全阶段级）

### 2. 攻击构造
| 项目 | 数据 |
|------|------|
| 目标 | 统一一阶掩码 ML-DSA/ML-KEM FPGA 架构 |
| 泄漏点 | FO 重加密阶段掩码 Keccak 吸收 |
| 选择密文 | 使每个消息比特仅依赖单个秘密系数 |
| 方法 | 单变量二阶 CPA + 轻量密钥枚举 |
| 迹数 | **9M**（ML-KEM-768 完整；每多项式 3M） |

### 3. 低成本对策
- **随机化预吸收状态**，不改动掩码方案
- 实验验证：无可利用二阶泄漏

## 与已有工作的关系
- 与 [[raw/paper-tosun2026-risqrypt]]（统一掩码 HW/SW 协同设计）**直接对照**：同为统一 ML-KEM/ML-DSA 架构，本文实证一阶掩码在硬件上不够
- 与 [[raw/paper-wang2024-keccak-fault]]（Keccak 故障）同指 Keccak 是 FO 变换的软肋，但本文是 SCA 而非 FI
- 与 [[raw/paper-wang2025-onepiece]]（掩码解码器单比特 FI 放大）同属"掩码硬件反直觉"现象
- 与 [[raw/paper-tosun2025-nonprofiled-hocpa]]（软件高阶非剖析攻击）互补：本文专攻**硬件**单变量二阶
- 为 [[concepts/masking-and-shuffling]] 新增关键警示：**掩码阶数 ≠ 实际安全阶数（硬件）**

## 关联
- 相关实体: [[entities/kyber-kem]]、[[entities/dilithium]]
- 相关概念: [[concepts/masking-and-shuffling]]、[[concepts/oracle-attacks-pc-fd-df]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-tosun2026-risqrypt]]、[[raw/paper-wang2024-keccak-fault]]、[[raw/paper-wang2025-onepiece]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，PDF 已下载自 arXiv；arXiv 版本含数据集与对策源码链接）
