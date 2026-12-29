# Find the Bad Apples: An efficient method for perfect key recovery under imperfect SCA oracles – A case study of Kyber

> **作者**: Muyan Shen, Chi Cheng, Peng Chen（中国地质大学（武汉））, Xiaohan Zhang, Qian Guo（Lund University）, Tao Jiang（华中科技大学）
> **发表**: IACR TCHES 2023(1): 89–112（ePrint 2022/563，DOI 10.46586/tches.v2023.i1.89-112）
> **类型**: ML-KEM 选择密文 SCA — 不完美 PC oracle 下的检错码完美恢复（通用框架）
> **原始资料**: 待手动下载（ePrint/TCHES 被 Cloudflare 拦截）：https://eprint.iacr.org/2022/563.pdf

## 摘要

侧信道韧性是评估后量子密码方案是否成熟可部署的关键特征。本文提出一种**通用、高效的自适应方法**，改进明文检查（PC）oracle 侧信道攻击的样本复杂度（所需迹数）——这是格基 KEM 上一类主要的密钥恢复选择密文 SCA。当构造的 PC oracle **不完美**时（实践中常见），该方法尤为可取：其基本思想是设计新的**检测码**，确定初始恢复密钥中的错误位置，再用少量额外迹纠正这些秘密项。该方法受益于 PC oracle 的通用性，适用于多种方案与实现。作者在 Kyber512 上实例化该通用攻击并完整实现，针对 Kyber512 与 FireSaber 进行了大量计算机仿真，并在 **STM32F407G（ARM Cortex-M4）上 pqm4 的优化 Kyber512 实现**上实施了**电磁（EM）攻击**。仿真与真实实验表明新方法大幅改进了 SOTA 迹数：**在原始 oracle 准确率固定的条件下，新攻击仅需多数投票攻击 41% 的 EM 迹**。

## 核心贡献

### 1. 不完美 oracle 的检错码框架
- 传统：多数投票（3× 理想查询数）
- 本文：**检测码定位错误系数** → 少量追加迹纠正
- 通用：适用任何 PC oracle（不依赖具体泄漏模型）

### 2. 实验数据
| 准确率 α₀ | 方案 | 总迹数 | vs 多数投票 |
|----------|------|--------|------------|
| 0.998 | Kyber512 | 1,663（基线 3,072） | **-45.9%** |
| 0.998 | FireSaber | 3,724（基线 6,144） | **-39.4%** |
| 0.960 | Kyber512 | 3,425（基线 7,680） | **-55.4%** |
| 0.960 | FireSaber | 6,746（基线 15,360） | **-56.1%** |

### 3. 理论-实验一致性
- 自动化 SCA 测试平台（EM），实测与理论模拟平均误差 **<1%**

## 与已有工作的关系
- 与 [[raw/paper-li2025-grafted-trees]]（同团队后续，嫁接树 MV-PC，再减 42.5%）为同一效率改进线
- 与 [[raw/paper-2026-ldpc-df-oracle]]（LDPC 信念传播攻 DF oracle）同属"**编码理论工具攻 oracle 攻击**"范式
- 与 [[raw/paper-ravi2024-defeating-lcc]]（Ravi PC oracle 攻破低成本对策）互补：Ravi 攻防护，本文改效率
- 为 [[concepts/oracle-attacks-pc-fd-df]] 新增"不完美 oracle 检错码"小节
- 为 [[concepts/greedy-solver]] 新增"检错码 vs 贪心/BP"对照

## 关联
- 相关实体: [[entities/kyber-kem]]、[[entities/pqm4-library]]
- 相关概念: [[concepts/oracle-attacks-pc-fd-df]]、[[concepts/greedy-solver]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-li2025-grafted-trees]]、[[raw/paper-2026-ldpc-df-oracle]]、[[raw/paper-ravi2024-defeating-lcc]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页；PDF 待手动下载）
