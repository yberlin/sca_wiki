# RISQrypt: Fast, Secure and Agile Hardware-Software Co-Design for Post-Quantum Cryptography

> **作者**: Tolun Tosun, Atıl Utku Ay, Melik Yazıcı, Erkay Savaş（Sabanci University）, Quinten Norga, Suparna Kundu, Ingrid Verbauwhede（COSIC, KU Leuven）
> **发表**: IACR ePrint 2026/312（2026-02-18 收稿，2026-10-22 第三次修订）
> **类型**: ML-KEM + ML-DSA 防护 — 首个统一掩码硬件/软件协同设计
> **原始资料**: 待手动下载（ePrint 直链被 Cloudflare 拦截）：https://eprint.iacr.org/2026/312.pdf

## 摘要

**RISQrypt** 是文献中**首个以掩码方式同时实现 ML-KEM 与 ML-DSA** 两个 NIST 标准格基 PQC 算法的统一架构。它是硬件-软件协同设计框架，集成专用密码加速器以加速多项式运算、哈希和**掩码转换**（后者是格基 PQC 掩码实现的主要瓶颈之一）。设计在提供低延迟的同时，通过 **t-probing 模型的形式化证明与实际实验**双重保证侧信道安全。掩码 ML-KEM-768 解封装需 **109K 时钟周期**，掩码 ML-DSA-65 签名平均需 **1230K 时钟周期**，相比现有掩码实现**时间性能提升 11.3×**。未防护函数性能同样领先：ML-KEM 封装/解封装分别加速 **10.64×/8.94×**，ML-DSA 签名/验签分别加速 **1.14×/2.23×**（资源用量相近的对比）。以往设计通常只支持单一方案、或缺乏侧信道防护、或缺乏统一 crypto-agile 框架；RISQrypt 通过 HW/SW 协同设计可用**固件重编程**支持其他（及未来）共享相似计算构件的 PQC 标准，并以 **FN-DSA（Falcon）与 SLH-DSA（SPHINCS+）** 的实现作为概念验证。

## 核心贡献

### 1. 统一掩码架构
- 首个同时覆盖 ML-KEM + ML-DSA 的掩码实现（此前方案各自独立）
- 专用加速器：多项式运算 / 哈希 / **掩码转换**（解决格基掩码的最大瓶颈）

### 2. 安全性
- **t-probing 模型形式化证明** + 实际侧信道实验双重验证

### 3. 性能
| 操作 | RISQrypt | 对比现有掩码实现 |
|------|---------|----------------|
| 掩码 ML-KEM-768 解封装 | 109K 周期 | 时间性能 **11.3×** 提升 |
| 掩码 ML-DSA-65 签名 | 1230K 周期 | （同上） |
| ML-KEM 封装（未防护） | — | **10.64×** |
| ML-KEM 解封装（未防护） | — | **8.94×** |
| ML-DSA 签名（未防护） | — | **1.14×** |
| ML-DSA 验签（未防护） | — | **2.23×** |

### 4. Crypto-agility
- 固件可重编程，支持未来共享计算构件的 PQC 标准
- 概念验证：FN-DSA（Falcon）、SLH-DSA（SPHINCS+）

## 与已有工作的关系
- 与 [[raw/paper-raj2024-mldsa-hardware-masking]]（首个一阶掩码 ML-DSA 硬件）同属硬件掩码路线；RISQrypt 把覆盖范围从单一方案扩展到 ML-KEM+ML-DSA 统一框架
- 与 [[raw/paper-belaid2026-sucre]]（拒绝采样掩码 gadget）互补：SUCRE 是算法级单点防护，RISQrypt 是系统级掩码硬件平台
- 与 [[raw/paper-urrutibeaskoa2026-absorbing-problem]]（统一 ML-KEM/ML-DSA FPGA 上掩码 Keccak 二阶泄漏）形成**重要对照**：同为统一 FPGA 架构，后者证明"一阶掩码硬件必要但不充分"——RISQrypt 的 t-probing 证明针对一阶，实际部署仍需二阶评估
- 为 [[concepts/masking-and-shuffling]] 新增"硬件掩码 + HW/SW 协同"条目

## 关联
- 相关实体: [[entities/kyber-kem]]、[[entities/dilithium]]
- 相关概念: [[concepts/masking-and-shuffling]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-raj2024-mldsa-hardware-masking]]、[[raw/paper-belaid2026-sucre]]、[[raw/paper-urrutibeaskoa2026-absorbing-problem]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页，PDF 待手动下载）
