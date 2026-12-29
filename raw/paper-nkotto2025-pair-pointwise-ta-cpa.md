# Template and CPA Side Channel Attacks on the Kyber/ML-KEM Pair-Pointwise Multiplication

> **作者**: Sedric Nkotto（SRC Security Research & Consulting GmbH）
> **发表**: IACR ePrint 2025/1577（2025-09-02 收稿，2026-02-05 第六次修订）
> **类型**: ML-KEM 侧信道 — 公开数据集上的 pair-pointwise 乘法模板（LDA）+ CPA 攻击
> **原始资料**: 待手动下载（ePrint 直链被 Cloudflare 拦截）：https://eprint.iacr.org/2025/1577.pdf

## 摘要

Kyber（ML-KEM）已由 NIST 以 FIPS-203 标准化，将在未来数年实现在众多商业产品中——自 2024 年底起，后量子加密的 HTTPS 流量占比持续上升并已接近 **50%**。然而实现的侧信道抗性仍是未决的实际问题。PQC 侧信道研究的一个短板是**开源数据集的可获得性**，而 Rezaeezade et al.（ePrint 2025/811）最近发布的公开数据集正是这样一个资源：该数据集捕获了 ML-KEM 解封装过程中**涉及解封装（子）密钥与密文的 pair-pointwise 乘法**的功耗。本文针对该 pair-pointwise 乘法提出**剖析（模板）**与**非剖析（CPA）**两种侧信道攻击，二者均**完整恢复解封装秘密（子）密钥**。相比前一版本，本版以**线性判别分析（LDA）**改进模板攻击，所需迹数从约 **300 条降至最多 40 条**。

## 核心贡献

### 1. 基于公开数据集的可复现攻击
- 数据集：Rezaeezade et al. ePrint 2025/811（ML-KEM pair-pointwise 乘法功耗）
- 意义：PQC SCA 领域稀缺的公开基准，便于方法对比

### 2. 模板攻击 + LDA 降维
| 版本 | 恢复秘密所需迹数 |
|------|----------------|
| 初版模板 | ~300 |
| **LDA 增强模板** | **≤40** |

### 3. 非剖析 CPA
- 无需剖析设备，同样完整恢复解封装子密钥

## 与已有工作的关系
- 与 [[raw/paper-bock2023-breaking-dpa-kyber]]（pair-pointwise 模板，ACNS 2024）、[[raw/paper-huang2025-mulleak]]（pair-pointwise 周期级回归）构成 **pair-pointwise 乘法攻击三联作**
- 与 [[raw/paper-nie2026-hit]]（NTT 单迹）互补：HIT 攻 NTT 蝶形，本文攻 NTT 之后的 pair-pointwise
- 为 [[concepts/ntt-side-channel-attacks]] 新增"公开数据集基准"条目
- 为 [[concepts/deep-learning-sca]] 新增 LDA 降维模板方法

## 关联
- 相关实体: [[entities/kyber-kem]]
- 相关概念: [[concepts/ntt-side-channel-attacks]]、[[concepts/deep-learning-sca]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-bock2023-breaking-dpa-kyber]]、[[raw/paper-huang2025-mulleak]]、[[raw/paper-nie2026-hit]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页，PDF 待手动下载）
