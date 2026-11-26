# Default Correct: A New Fault Surface in the Comparison Booleanisation of Kyber-KEM

> **作者**: Anirudh Jaiswal, Abhilash Kumar Das, Dhiman Saha（IIT Bhilai, de.ci.phe.red Lab）
> **发表**: IACR ePrint 2026/2069（2026-09-17）
> **URL**: https://eprint.iacr.org/2026/2069
> **类型**: ML-KEM FI — FO 密文比较布尔化的新故障面（绕过 default-fail 防护）

## 摘要

FO 变换保护 Kyber-KEM 免受选择密文攻击，核心是密文比较步骤。该比较通常被视为**单个原子检查**，但在所有主流实现中它是一条由**独立可故障的阶段**组成的短流水线：逐字节失配累加 → 二进制补码**布尔化（Booleanisation）** → 条件移动（cmov）。本文暴露此前未被审视的**布尔化阶段**为新攻击面：单个子指令时钟 glitch 即可把失配标志 fail 强制为 0，使解封装**接受任意密文**。既往对该比较的故障攻击全部针对等式测试或 cmov——Xagawa 等提出的 default-fail cmov 排序防护亦然——而本攻击面位于 cmov **上游**，两者皆逃过。在 ARM Cortex-M4（ChipWhisperer-Lite）上跨 pqm4、PQClean、参考实现三类代码库、全部优化等级（-O0~-O3）验证：**所有实现均已携带 Xagawa default-fail 防护，攻击仍全部成功**（36 配置全破），布尔化是三大代码库共有的**单点故障**。利用"接受一切"行为，配标准明文检查（PC）oracle，Kyber-512/768/1024 各**单次设备运行**即完整恢复密钥。提出生产端对策：完整性检查的布尔化（折叠执行计数器），开销 <0.01%。

## 核心贡献

### 1. FO 比较的"原子性"迷思打破
- 比较 = 逐字节累加 → 布尔化 → cmov 三段流水线，每段独立可故障
- 布尔化阶段首次被识别为攻击面（位于 default-fail 防御的上游）

### 2. 全代码库、全优化等级攻破
- pqm4 + PQClean + 参考实现 × Kyber-512/768/1024 × -O0~-O3 = 36 配置全破
- 全部已带 Xagawa default-fail 防护 → **结构性绕过 SOTA 防御**

### 3. 单次运行完整密钥恢复
- accept-everything 行为 → PC oracle → 三个安全级别各一次连续运行恢复完整密钥
- ChipWhisperer-Lite 低成本时钟 glitch（约百美元级设备）

### 4. 生产端对策
- 完整性检查布尔化：同一 fail 标志折叠执行计数器 → 部分指令跳过即被检出
- 开销 <0.01%（解封装），近乎免费

## 关键技术细节

| 维度 | 详情 |
|------|------|
| 故障面 | FO 密文比较的布尔化阶段（two's-complement Booleanisation） |
| 故障方法 | 单子指令时钟 glitch（ChipWhisperer-Lite, ARM Cortex-M4） |
| 防御绕过 | Xagawa default-fail cmov 排序（上游逃逸） |
| 覆盖 | 3 代码库 × 3 参数集 × 4 优化等级 = 36 配置全破 |
| 密钥恢复 | 每安全级别单次连续运行 |
| 后处理 | 标准 PC oracle |
| 对策开销 | <0.01% + 执行计数器 |

## 与已有工作的关系

- **FO 变换 FI 演进链延伸**: Pessl 2021（解码指令跳过）→ Hermelink 2021（FI+CC）→ Delvaux 2022（Roulette）之后，本文把矛头指向比较检查本身的**实现流水线分解**——知识库 fault-injection A 类（FO 变换攻击）新增最细粒度条目 [[concepts/fault-injection]]
- **default-fail 防护失效**: Xagawa 排序是 FO 比较的 SOTA 防御，被结构性绕过——"保护最后一步（cmov/单一 fail 标志）不足以对抗上游故障"是防护设计通用教训
- **与 Pessl 2021 对比**: Pessl 攻击解码过程需 6500 迹建立不等式；本文攻击比较布尔化直接获得 accept-everything oracle，配合 PC oracle 单次运行恢复——故障位置更靠后反而收益更大
- **KyberSlash 互补**: KyberSlash [[raw/paper-bernstein2025-kyberslash]] 是被动时序（秘密依赖除法），本文是主动时钟故障——两者都证明"标准描述 ≠ 安全实现"且官方代码同样中招

## 关联
- FO 故障攻击链: [[raw/paper-pessl2021-fault-cca-kem]], [[raw/paper-hermelink2021-fault-cc-kyber]], [[raw/paper-delvaux2022-roulette]]
- Kyber 实体: [[entities/kyber-kem]]
- 故障注入概念: [[concepts/fault-injection]]
- Oracle 攻击: [[concepts/oracle-attacks-pc-fd-df]]
- KyberSlash（被动时序对照）: [[raw/paper-bernstein2025-kyberslash]]
- 防护综述: [[topics/sca-countermeasures-for-lattice-pqc]]
