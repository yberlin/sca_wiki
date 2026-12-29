# Enhanced Template Attack Against Dilithium: Leveraging Dual-Loss Feature Extraction

> **作者**: Hao-Jin Zhang, Qing-Jun Yuan, Yong-Juan Wang, Haopeng Fan 等
> **发表**: IEEE TCAD 2026, 45(8): 4028–4041（2026-07-10 在线）
> **类型**: ML-DSA 剖析侧信道 — DL 增强模板攻击，攻破一阶与二阶掩码 Dilithium
> **原始资料**: 待手动下载（IEEE 付费；作者公开一阶/二阶掩码 Dilithium POI 数据集 Science Data Bank DOI 10.57760/sciencedb.23596，约 600GB 完整迹）

## 摘要

当前针对 Dilithium 的侧信道攻击存在四点局限：(1) 未利用功耗迹中的低相关特性；(2) 损失函数局限于分类信息提取；(3) 依赖特定系数恢复条件而忽视系数间统计依赖；(4) 需为每个中间值单独建立剖析模型，造成大量信息损失。本文提出**融合深度学习与经典模板攻击的增强模板攻击框架**：采用**双损失相似度学习**机制从高维功耗迹提取特征，在保留弱相关特征的同时构建更具判别力的模板。通过对 y 多项式生成例程的汇编级分析，作者揭示系数 y_{k,0}, y_{k,1}, y_{k,2}, y_{k,3} 之间的**内在相关性**，并据此设计双损失相似度框架，保持系数间依赖并实现类间分离/类内聚合。Cortex-M4 功耗迹实验表明：y 多项式系数恢复精度 **32.94%**，优于 SOD（+83%）、T-Test（+97%）、PCA（+197%）模板攻击；特定条件下**仅 14 条迹即可完整恢复私钥**。更重要的是，该框架是**首个针对 NTT 域多项式矩阵-向量乘法 Ŵ=Âŷ 的模板攻击**（以往掩码 Dilithium 中未探索的泄漏源），用于恢复一阶与二阶掩码 Dilithium 实现的私钥 s₁。

## 核心贡献

### 1. 双损失相似度学习
- 保留弱相关特征 + 类间分离/类内聚合
- 利用 y 系数间内在依赖（汇编级发现）

### 2. 攻破掩码 Dilithium
| 目标 | 结果 |
|------|------|
| 泄漏源 | NTT 域 Ŵ = Â·ŷ（掩码 Dilithium 中首次利用） |
| 一阶掩码 Dilithium | 恢复 s₁ |
| 二阶掩码 Dilithium | 恢复 s₁ |
| 数据集 | ~600GB 功耗迹（Science Data Bank 公开 POI） |

### 3. 非掩码 Dilithium 结果
| 方法 | y 系数恢复精度 |
|------|---------------|
| 本文双损失 | **32.94%** |
| SOD 模板 | +83% 提升 |
| T-Test 模板 | +97% |
| PCA 模板 | +197% |
| 完整私钥 | **14 迹**（特定条件） |

## 与已有工作的关系
- 与 [[raw/paper-fan2025-mta-dilithium]]（同作者 MTA，15/11/9 迹）同谱系：MTA 攻非掩码 → 本文攻**掩码**
- 与 [[raw/paper-tosun2025-nonprofiled-hocpa]]（非剖析三阶 2400 迹）对照：本文剖析攻击在**一阶/二阶掩码**上更高效
- 与 [[raw/paper-hermelink2025-masked-mldsa-attack]]（掩码 ML-DSA 最弱环节）互补：Hermelink 找弱点，本文给出模板攻击上界
- 为 [[concepts/masking-and-shuffling]] 新增"一二阶掩码 Dilithium 被模板攻击攻破"实证

## 关联
- 相关实体: [[entities/dilithium]]
- 相关概念: [[concepts/deep-learning-sca]]、[[concepts/masking-and-shuffling]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-fan2025-mta-dilithium]]、[[raw/paper-tosun2025-nonprofiled-hocpa]]、[[raw/paper-hermelink2025-masked-mldsa-attack]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 DBLP/作者主页；PDF 需 IEEE 订阅）
