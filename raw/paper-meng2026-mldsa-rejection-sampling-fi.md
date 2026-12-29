# A Systematic Evaluation of Fault Attacks and Countermeasures on ML-DSA Rejection Sampling

> **作者**: Yulong Meng（河南师范大学）
> **发表**: IACR ePrint 2026/2567（2026-10-21，预印本）
> **类型**: ML-DSA 故障攻击 — 拒绝采样 FI 系统评估 + 防护盲区发现（30k 注入实验）
> **原始资料**: 待手动下载（ePrint 直链被 Cloudflare 拦截）：https://eprint.iacr.org/2026/2567.pdf

## 摘要

本文对 ML-DSA（FIPS 204）**拒绝采样**环节的故障攻击及其防护进行系统评估。利用恒等式 Az − ct = Ay − c·s₂ = r，作者证明专利 WO2025261784A1 中"第三拒绝检查"所比较的量恰好就是签名过程中已产生的 **r₁**，而检查 2 通过本身就蕴含 r₁ = w₁——因此**第三检查只是在重复验证检查 2 已保证的条件，并非独立测试**。进一步证明该专利的六个实施例可归约为**仅两个独立条件**，且都只覆盖"跳过第二检查"的情形。**30,000 次故障注入**实验证实：六个实施例对"跳过 z 范数检查"（直接恢复签名密钥 s₁ 的路径）的检测率为**零**。基于该盲区，作者在**随机化签名（FIPS 204 默认形式）**下，对受第三检查保护的实现完整恢复 s₁（四个多项式全部 1024 个系数）。随后给出 3 种故障模型 × 2 种实现变体的完整评估矩阵，证明**第三检查与 sign-then-verify 互补、任何单独部署都不充分**：后者对参考实现上的第二检查跳过完全失效（所有故障签名均通过验证），而前者最廉价的实施例可检测所有可利用签名；但对 z 检查跳过只有 sign-then-verify 有效。二者之并集覆盖全部攻击路径。开销测量显示该实施例在 x86-64 上仅为签名的 **0.04–0.05%**、Cortex-M4 上为 **0.83%**，比 sign-then-verify 分别低约 **460–590 倍和 48 倍**（后者为 22–24% 与 40.0%）。作者建议**两者同时部署**，总开销几乎完全由 sign-then-verify 贡献。

## 核心贡献

### 1. 揭示"第三检查"的结构性冗余
- 恒等式：Az − ct = Ay − c·s₂ = r（签名过程自然产生）
- 第三检查比较的量 ≡ r₁；检查 2 通过 ⟹ r₁ = w₁
- 结论：第三检查 **非独立**，专利 6 个实施例 → **2 个独立条件**，且仅覆盖第二检查跳过

### 2. 盲区实证：z 范数检查跳过检测率为零
| 路径 | 第三检查（6 实施例） | sign-then-verify |
|------|------------------|----------------|
| 跳过 z 范数检查（直接恢复 s₁） | **0% 检测**（30k 注入） | 有效 |
| 跳过第二检查 | 有效 | **完全失效**（故障签名全通过） |

### 3. 端到端密钥恢复
- 在受第三检查保护的实现上，随机化签名下完整恢复 s₁（4 多项式 × 1024 系数）

### 4. 防护开销
| 防护 | x86-64 | Cortex-M4 |
|------|--------|-----------|
| 第三检查（最廉价实施例） | 0.04–0.05% | 0.83% |
| sign-then-verify | 22–24% | 40.0% |
| 倍数 | 460–590× | 48× |

## 与已有工作的关系
- 与 [[raw/paper-zhao2026-rejection-matters]]（拒绝采样 SCA 公开模板）共同确立**拒绝采样是 ML-DSA 的 SCA+FI 双重软肋**
- 与 [[raw/paper-bauer2025-forging-dilithium-falcon]]（单故障伪造）同属"绕过签名检查"路线，但本文给出**防护侧**的系统评估矩阵
- 与 [[raw/paper-bauer2024-fault-resistant-ntt]]（抗故障 NTT）对照：后者护 NTT，本文护拒绝采样
- 对 [[concepts/fault-injection]] 的 Dilithium 分类新增"拒绝采样 FI + 防护互补性"小节

## 关联
- 相关实体: [[entities/dilithium]]
- 相关概念: [[concepts/fault-injection]]、[[concepts/ciphertext-sanity-check]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-zhao2026-rejection-matters]]、[[raw/paper-belaid2026-sucre]]、[[raw/paper-bauer2025-forging-dilithium-falcon]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页，PDF 待手动下载）
