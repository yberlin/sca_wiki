# Grafted Trees Bear Better Fruit: An Improved Multiple-Valued Plaintext-Checking Side-Channel Attack against Kyber

> **作者**: Jinnuo Li, Chi Cheng, Peng Chen（中国地质大学（武汉））, Muyan Shen（中国科学院大学）, Qian Guo（Lund University）, Dongsheng Liu（华中科技大学）, Liji Wu（清华大学）, Jian Weng（暨南大学）
> **发表**: DATE 2025（ePrint 2024/1174，2024-07-20 收稿）
> **类型**: ML-KEM 选择密文 SCA — 嫁接树改进 MV-PC oracle，不完美 oracle 下查询数再减 42.5%
> **原始资料**: 待手动下载（ePrint 直链被 Cloudflare 拦截）：https://eprint.iacr.org/2024/1174.pdf

## 摘要

作为一类重要的侧信道攻击，明文检查（PC）oracle 攻击具有通用性与操作简便的优点。TCHES 2023 上 Rajendran et al. 与 Tanaka et al. **独立提出多值（MV）PC oracle**，显著减少所需查询（迹）数。然而实践中面对环境噪声或波形分类器误差，它们仍依赖多数投票或其他技术，通常导致**三倍于理想情况的查询数**。本文提出改进方法，进一步减少 MV-PC oracle 的查询数，**尤其适用于 oracle 不完美的场景**：相比 TCHES 2023 SOTA，完整密钥恢复所需查询数**减少 42.5% 以上**。方法分三轮，关键观察是**第一轮恢复的系数可作为先验信息**，显著辅助第二轮系数恢复——通过新设计的**嫁接树（grafted tree）**实现。该方法通用，可应用于 NIST KEM 标准 Kyber 以及 Saber、Frodo 等其他重要候选。作者对 Kyber-512/768/1024、FireSaber、Frodo-1344 进行了大量软件仿真，并在 **STM32F407G（ARM Cortex-M4）上 pqm4 的 Kyber 实现**上实施电磁攻击，实测与仿真吻合。

## 核心贡献

### 1. 嫁接树（Grafted Tree）
- 三轮恢复：第一轮系数 → 先验 → 嫁接到第二轮的决策树
- 不完美 oracle 下查询数再减 **≥42.5%**

### 2. 通用性
| 方案 | 验证方式 |
|------|---------|
| Kyber-512/768/1024 | 仿真 + EM 实测（Cortex-M4 pqm4） |
| FireSaber | 仿真 |
| Frodo-1344 | 仿真 |

### 3. 实验平台
- STM32F407G，ARM Cortex-M4，pqm4，EM 泄漏

## 与已有工作的关系
- 直接延续 [[raw/paper-shen2023-find-bad-apples]]（同团队，检错码减 41% 迹）——同一效率改进线的第二代
- 与 [[raw/paper-2026-ldpc-df-oracle]]（LDPC BP 攻 DF oracle）同属"编码/树结构工具攻 oracle"
- 与 [[raw/paper-ravi2024-defeating-lcc]]（Ravi PC oracle）互补
- 为 [[concepts/oracle-attacks-pc-fd-df]] 新增"嫁接树 MV-PC"条目

## 关联
- 相关实体: [[entities/kyber-kem]]
- 相关概念: [[concepts/oracle-attacks-pc-fd-df]]、[[concepts/greedy-solver]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-shen2023-find-bad-apples]]、[[raw/paper-2026-ldpc-df-oracle]]、[[raw/paper-ravi2024-defeating-lcc]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页；PDF 待手动下载）
