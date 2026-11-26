# ACTIVE 2026 workshop @ CCS 2026：ML-KEM 泄漏评估与防护论文集

> **发表**: 1st ACM Workshop on Assisted Cryptographic Technologies for Implementation VErification (ACTIVE '26)，CCS 2026 co-located，2026-11-19，海牙
> **URL**: https://active.cs.ru.nl/2026/ / https://doi.org/10.1145/3847162
> **类型**: 格密码 SCA 实现验证前沿 — workshop 论文集（4 篇直接相关）

## 摘要

ACTIVE 2026 是 CCS 2026 的首届实现验证 co-located workshop，聚焦形式化方法与实测之间的密码实现安全鸿沟。其中 4 篇与格密码 SCA 直接相关，共同主题是**实现验证工具链的工程化**——泄漏评估从"事后攻击验证"走向"持续/自动验证"。本文档汇总收录，重点条目另建独立 raw 页。

## 收录论文

### 1. Too Small to Hide: Single-Trace Key Recovery from ML-KEM Key Generation
- Vahid Jahandideh
- KG 单迹密钥恢复——详见独立页 [[raw/paper-jahandideh2026-too-small]]

### 2. Understanding the Impact of Compiler Optimization Flags on Side-Channel Leakage: A Case Study of ML-KEM Inverse NTT
- Albin Durfors, Linus Backlund, Sönke Jendral, Elena Dubrova（KTH）
- **首次超越 -O0/-O1/-O2/-O3 等级对比**，深入单个编译器优化开关对 ML-KEM 逆 NTT 泄漏的影响
- 意义：KyberSlash 证明除法指令致命，本文证明**编译器决策**同样系统性改变泄漏面——实现验证必须绑定具体编译产物
- 呼应 [[raw/paper-bernstein2025-kyberslash]] 的"实现层意外泄漏"主题

### 3. Bagging and Boosting in ID Prediction for Side-Channel Analysis for ML-KEM
- Alberto Moro, Unai Rioja, Igor Armendariz, Libe Mori
- 集成学习（Bagging/Boosting）做泄漏中间值 ID 预测，评估其相对神经网络的性价比
- 呼应 [[concepts/deep-learning-sca]] 的分类器工具箱扩充（Avengers 用 AdaBoost 的延伸）

### 4. Masked NTT-Multiplication with Fresh Randomness on ML-KEM Decapsulation to Hinder Profiling-based Attacks for Cortex-M4
- Haruka Hirata, Daiki Miyahara, Kazuo Sakiyama, Yang Li
- **防护侧**: 新鲜随机性掩码 NTT 乘法阻止剖析攻击，Cortex-M4 落地
- 与 mkm4/掩码 Kyber 谱系衔接，见 [[concepts/masking-and-shuffling]]

## 与已有工作的关系

- **Workshop 信号**: CCS 主会收 SCA 论文 + 首届实现验证 workshop 全程聚焦物理攻击 → 格密码实现安全已成四大顶会固定议题
- **验证工具链趋势**: 编译器泄漏（#2）+ 集成学习评估（#3）+ 掩码防护（#4）+ KG 单迹（#1）共同指向"实现验证工程化"——与 KyberSlash 的 Valgrind/形式化工具呼应 [[raw/paper-bernstein2025-kyberslash]]
- **Keynote 阵容**: Chuengsatiansup（检测实现侧信道问题）+ Schwabe（Formosa 高保证密码软件）——顶级学者入场印证方向

## 关联
- KG 单迹: [[raw/paper-jahandideh2026-too-small]]
- KyberSlash（编译器/实现泄漏）: [[raw/paper-bernstein2025-kyberslash]]
- 深度学习 SCA: [[concepts/deep-learning-sca]]
- 掩码防护: [[concepts/masking-and-shuffling]]
- 防护综述: [[topics/sca-countermeasures-for-lattice-pqc]]
