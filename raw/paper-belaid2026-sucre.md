# ML-DSA masking sweetened with SUCRE: Shuffle-and-Unmask Countermeasure for REjection sampling

> **作者**: Sonia Belaïd, Ryad Benadjila, Matthieu Rivain, Mélissa Rossi（CryptoExperts）, Julien Devevey, Ange Martinelli（ANSSI）, Morgane Guerreau（PQShield）, Thomas Legavre（ANSSI / Thales / Sorbonne）, Thomas Ricosset（Thales）
> **发表**: IACR TCHES 2026(1): 618–659（ePrint 2026/2248，DOI 10.46586/tches.v2026.i1.618-659）
> **类型**: ML-DSA 防护 — 拒绝采样专用掩码 gadget（洗牌+去掩码一体化）
> **原始资料**: 待手动下载（ePrint 直链被 Cloudflare 拦截）：https://eprint.iacr.org/2026/2248.pdf

## 摘要

**SUCRE** 是专为 ML-DSA **拒绝采样**步骤设计的物理防护方案。核心是一个掩码 gadget，在**安全去掩码一个向量的同时对其系数施加随机置换**。该轻量机制**保持向量的无穷范数不变**，使拒绝采样可以照常进行，**无需任何复杂的掩码转换**。作者形式化证明：d-probing 敌手至多学到"某个置换后的被拒绝值"——并证明这些信息不足以危及签名方案安全。该安全论证依赖一种新的 **Module Learning with Rounding（MLWR）变体假设**（πnt-MLWR），作者对其给出专门的具体安全分析。实现上，SUCRE 比 Coron et al.（TCHES 2024）的掩码非比特切片拒绝采样实现**快 4–6 倍**，代价是内存占用增加。由于拒绝步骤约占掩码 ML-DSA 总运行时间的 **25%**，该加速对嵌入式平台部署意义重大。

## 核心贡献

### 1. 洗牌-去掩码一体化 gadget
- 传统做法：去掩码与洗牌是两道独立工序，各自有开销且需掩码转换
- SUCRE：单个 gadget 同时完成"去掩码 + 随机置换系数"
- 关键性质：**保持 ‖·‖∞ 不变** → 拒绝采样逻辑零修改

### 2. 形式化安全
- d-probing 模型下，敌手至多获得 **置换后的被拒绝值**
- 证明该信息不足危害签名安全，依赖新假设 **πnt-MLWR**（置换-噪声 MLWR）
- 对 πnt-MLWR 给出具体安全性分析（相对标准 MLWR 的困难度评估）

### 3. 性能
| 指标 | SUCRE | Coron et al. TCHES 2024 |
|------|-------|------------------------|
| 拒绝采样速度 | **快 4–6×** | 基线 |
| 内存 | 增加 | 基线 |
| 拒绝步骤占掩码 ML-DSA 总时间 | ~25% | ~25% |

> ⚠️ 矛盾标注: ePrint 页面注明"此版本修正了 πnt-MLWR 假设定义中的一个问题（见原文 Section 1.4）"，引用时应以 TCHES 2026 正式版为准。

## 与已有工作的关系
- 直接对标并改进 [[raw/paper-coron2023-masked-dilithium-gadgets]]（Coron 高阶掩码 gadget）——同一研究谱系，SUCRE 聚焦拒绝采样单一瓶颈
- 与 [[raw/paper-hermelink2025-masked-mldsa-attack]]（掩码 ML-DSA 最弱环节）呼应：Hermelink 指出签名阶段泄漏点，SUCRE 为拒绝采样提供专用防护
- 与 [[raw/paper-meng2026-mldsa-rejection-sampling-fi]] 形成拒绝采样的 **SCA（SUCRE）+ FI（Meng）双防护**图景
- 与 [[raw/paper-mishra2024-probabilistic-fault-countermeasure]]（概率化 FI 防护）同属"轻量算法级防护"
- 为 [[concepts/masking-and-shuffling]] 新增"洗牌与去掩码融合"范式条目

## 关联
- 相关实体: [[entities/dilithium]]
- 相关概念: [[concepts/masking-and-shuffling]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-coron2023-masked-dilithium-gadgets]]、[[raw/paper-hermelink2025-masked-mldsa-attack]]、[[raw/paper-meng2026-mldsa-rejection-sampling-fi]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页，PDF 待手动下载）
