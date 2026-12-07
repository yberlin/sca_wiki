# HIT: Single-Pass Inference for Single-Trace NTT Side-Channel Attacks

> **作者**: Yihan Nie, Yuxuan Wang, Yubo Zhao, Zixin He, Wenjing Zheng, Jintong Yu, Shifeng Sun, Chi Zhang, Pei Cao, Dawu Gu（上海交通大学）
> **发表**: 2026（最新论文，用户提供 PDF）
> **类型**: ML-KEM+ML-DSA SCA — 单迹 NTT 分析攻击新范式（替代 loopy BP）

## 摘要

现有软解析侧信道攻击（SASCA）在 NTT 的循环 Z_q 因子图上运行 loopy Belief Propagation——BP 在高噪声下不收敛或收敛到错误边缘分布，且每节点 O(q²) 消息更新使 ML-DSA（q=8,380,417，O(q²)≈7×10¹³/节点）完全不可行。本文提出**层次推断树（Hierarchical Inference Tree, HIT）**：利用"小秘密输入域确定性固定全部 NTT 中间值"的洞察，把 loopy BP 替换为**非循环二叉树上的单遍自底向上推断**——从叶到根逐层合并候选输入并剪枝，消除置信振荡、保证常数运行时间、复杂度与 q 解耦。ML-KEM-768 上比 SOTA SASCA 快 **900×以上**、噪声容忍度翻倍以上；并实现**首个 ML-DSA NTT 单迹分析攻击**（每多项式 <1 秒）。物理 ARM Cortex-M4 上，两个标准均达 **98%+ 多项式恢复率，仅需 20-80 条剖析迹**。

## 核心贡献

### 1. 新分析范式：树形单遍推断替代 loopy BP
- NTT 区域按 radix-2 蝶形网络构成**非循环二叉树**（每区域输入 2ⁿ 个系数）
- 候选合并：父候选 = 两个子候选拼接，边界向量直接由子边界经第 n 层蝶形映射，无需重算
- 每节点至多保留 K 个候选 → 合并代价 O(K²) 而非 O(q²)
- 根级恢复：系数级 MAP 从根候选集直接读出，**单遍完成**

### 2. 精确整数边界 + lazy reduction 泄漏保全
- 候选赋值确定后按目标实现的精确约减规则求值**原始带符号整数**（16/32 位）
- 模 q 同余但汉明重量不同的值在似然中被区分——Z_q 残差平均化丢失的信息被找回

### 3. 掩码 NTT 扩展（HIT+BP）
- 二共享掩码：深度二 HIT 区域内精确边缘化掩码（O(q³)/候选，矩阵收缩）
- 边界采样近似因子 → 接入 BP 图在 t≥2 层传播

### 4. ML-KEM 攻击效果
| 指标 | HIT | PP19 | Neur-SASCA |
|------|-----|------|-----------|
| ML-KEM-768 100% 恢复所需剖析迹 | **20** | 未达（97%@1000） | 160 |
| 单多项式推断时间（σ=2.0） | **0.17 s** | 188.0 s | 161.5 s |
| 加速比 | — | **1104×** | 948× |
| 噪声容忍（模拟） | σ≤3.5 保持 ≥95% | σ=1.5 即失效 | σ=1.5 |
| 完整 s 向量恢复（768 系数） | **20 组剖析向量 100%** | 160 组 0 | 160 组 |

- EM 低 SNR 场景：BP 系全部 0%，HIT 仍达 43.3%（768, N=2000）
- 跨设备（4 台 SAM4S 全配对）：85.7-98.7%（N=10）
- 编译器优化 -O0~-Os：N=320 内全部达到 100%

### 5. ML-DSA 首个单迹分析攻击
- 突破 q=8,380,417 的 O(q²) 模数壁垒（复杂度只依赖 η 与 K）
- ML-DSA-44: 100.0%（N=80）/ ML-DSA-65: 98.7%（N=80）多项式恢复
- 完整 s₁ 向量（1024 系数）：**20 组剖析向量 100%**
- 单多项式 <1 s（RTX 4090）；此前 Qiao 2023 需 200 签名+50k 迹仅 60%，Fan 需 9000 迹/分量+38 攻击迹

## 关键技术细节

| 维度 | 详情 |
|------|------|
| 攻击目标 | ML-KEM KG 的 NTT(s) / ML-DSA 签名的 NTT(s₁)（前向 NTT） |
| 推断结构 | 非循环区域二叉树（ML-KEM 两棵 128 叶树；ML-DSA 单棵 256 叶树） |
| 候选管理 | 深度 1-2 全保留，深度 ≥3 Top-K 剪枝（K=1024 默认） |
| 泄漏模型 | 高斯模板（按 HW 分类，逐层逐角色拟合） |
| 复杂度 | O(256·ΣKₙ²)，与 q 和迭代数无关 |
| 硬件 | SAM4S@CW313 + ChipWhisperer Husky，功耗/EM |
| 代码 | 匿名仓库公开 |

## 与已有工作的关系

- **SASCA 演进的范式跃迁**: Primas 2017（奠基）→ Pessl 2019（BP 精化）→ Hermelink 2022（BP+洗牌）→ Assael 2023（lazy reduction 因子图）→ Neur-SASCA（神经剖析）→ **HIT（抛弃 loopy BP）**——NTT 单迹攻击求解器史上第一次换范式 [[concepts/ntt-side-channel-attacks]]
- **对知识库"贪心 vs BP"矛盾的第三条路**: greedy（Ravi 2024）/loopy BP（PP19 系）之争被 HIT 的"树形单遍精确推断"绕开——非循环图上推断是**精确**的，振荡与误收敛问题不存在 [[concepts/greedy-solver]]
- **ML-DSA 攻击密度跃升**: 与 Wang 2024（60% 单迹）/ Qiao 2023（NTT+SIS 2000 迹）相比，HIT 以 20-80 剖析迹+单攻击迹达 98-100%——NTT 前向变换被确认为 ML-DSA 最脆弱的确定执行点 [[entities/dilithium]]
- **掩码/洗牌防护启示**: 论文明确指出细粒度蝶形洗牌（层 0-2）破坏 HIT 初始候选配对；>2 共享掩码使精确边缘化不可行（q^{4(m-1)}）——防护设计的有效杠杆被量化 [[concepts/masking-and-shuffling]]
- **模板校准教训**: TA+HIT 优于 Neur+HIT（高噪）——神经模型过自信使似然近零，乘法级联惩罚候选；似然分布校准比 top-1 准确率更重要 [[concepts/deep-learning-sca]]
- **SUCRE 等 2026 防护对比**: 与水平融合攻击（CCS 2026）同为对一阶掩码 ≤90 迹量级——掩码在分析攻击下的边际价值再次被压缩 [[raw/paper-zhao2026-horizontal-fusion]]

## 关联
- NTT SCA 概念: [[concepts/ntt-side-channel-attacks]]
- 贪心 vs BP: [[concepts/greedy-solver]]
- 深度学习 SCA（校准教训）: [[concepts/deep-learning-sca]]
- 掩码防护: [[concepts/masking-and-shuffling]]
- Kyber 实体: [[entities/kyber-kem]]
- Dilithium 实体: [[entities/dilithium]]
- SASCA 谱系: [[raw/paper-primas2017-single-trace-lattice]], [[raw/paper-pessl2019-practical-ntt]], [[raw/paper-hermelink2022-bp-shuffling-ntt]]
- 防护综述: [[topics/sca-countermeasures-for-lattice-pqc]]
