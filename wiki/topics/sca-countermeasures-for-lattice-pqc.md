# 主题综述：格基 PQC 的侧信道防护全景

> **类型**: topic
> **创建时间**: 2026-08-05
> **最后更新**: 2026-11-25
> **来源**: [[raw/paper-ravi2024-defeating-lcc]]

## 摘要

本文档综合分析后量子格基密码（以 Kyber KEM 为代表）面临的侧信道攻击威胁及防护措施全景，涵盖从攻击分类到防护评估的完整图景。

## 攻击全景

```
                    Kyber KEM 解封装 SCA
                           │
              ┌────────────┴────────────┐
           KC-SCA                    CC-SCA
           (合法密文)               (选择密文)
              │                        │
    ┌─────────┴────────┐     ┌────────┬────────┬────────┐
    │                  │     │        │        │        │
  模板攻击           CPA   PC Oracle FD Oracle DF Oracle 合法密文CC
  (INTT/逐点乘)     (多迹)  (二进制区分)(≈10迹)(6500-7000)(本文·新颖)
```

## 防护全景

| 防护类型 | 防护对象 | 成本 | 本文结论 |
|---------|---------|------|---------|
| 掩码 (Masking) | 多项式乘法泄漏 | 高 | 增加成本但不阻止 |
| 洗牌 (Shuffling) | 操作顺序 | 中 | 增加成本但不阻止 |
| 密文完整性检查 | 低熵恶意密文 | ≈5% | ✓ 可被公钥掩码绕过 |
| 解封装失败检查 | 无效密文 | 极低 | ✓ 可被合法密文 CC-SCA 绕过 |
| 掩码+洗牌组合 | 综合 | 很高 | 增加成本但不阻止 |

## 核心问题：低成本检测型防护的脆弱性

### 设计者视角
- 标准防护（掩码+洗牌）成本高昂，资源受限平台难以承受
- 低成本检测型防护（完整性检查、失败检查）看似经济高效
- 但本文证明它们不能提供独立防护

### 攻击者视角
- 公钥掩码：几乎零成本绕过完整性检查（成功率 57.8%，平均 1.73 次）
- 合法密文攻击：从根本上绕过失败检查
- 贪心求解器：使不等式密钥恢复效率翻倍

### 关键研究空白
1. ~~**Dilithium 签名方案的类似分析**~~: **已填补** — 见下方 Dilithium SCA/FIA 攻击面
2. **更强检测型防护**：如何设计能抵抗公钥掩码的完整性检查？
3. **合法密文攻击的扩展**：是否还有其他操作可被合法密文攻击利用？
4. **硬件实现分析**：Raj 2024 已实现 ML-DSA 硬件掩码 [[raw/paper-raj2024-mldsa-hardware-masking]]
5. **组合防护的最优配置**：检测+掩码+洗牌的成本-安全最优组合？

## 本文在知识库中的位置

本文是**低成本防护措施安全性分析**的里程碑工作：
- 首次系统分析检测型防护 vs CC-SCA
- 首个合法密文 CC-SCA（模糊 KC/CC 边界）
- 新型贪心求解器（超越 BP 范式）

## 更新：格约减攻击路线（2026-08-05 增量）

知识库新增 4 篇论文后，防护全景需扩展为两条攻击路线的交叉视角：

### 贝叶斯更新路线（本文 Ravi 2024 所属）
- **求解器演进**: BP [PP21, Del22] → 贪心 [Ravi 2024] → 统一框架 [Hermelink 2025]
- **关键修正**: Hermelink 2025 证明贪心是 BP 的近似（非简单优于），两者互补
- **最新改进**: Hermelink 的分布提示框架可将 Ravi 攻击的信息需求减少 >2×

### 格约减路线（新增）
- **框架演进**: DDGR [CRYPTO 2020] → MN "too many hints" [Asiacrypt 2023] → Cao 高斯消元 [CRYPTO 2025]
- **直接低维格**: Li 2025 用 Hertzbleed 模提示直接构造低维格，400 秒恢复简化 Kyber 密钥
- **攻击门槛**: mod-q 需 0.9n 提示，perfect 需 n/2 提示即可用 LLL 恢复
- 详见 [[topics/lattice-reduction-attacks-on-lwe]]

### 两条路线的交叉影响
- 格约减路线的**确定性提示**（完美、模）可通过格约减高效处理
- 贝叶斯路线的**概率性提示**（分布、HW 泄漏）需 BP/贪心
- Hermelink 2025 提出 BP 输出可集成到 primal attack 格——**两条路线可结合**
- **防护启示**: 需同时防御确定性泄漏（防止格约减攻击）和概率性泄漏（防止贝叶斯攻击）

## 更新：NTT/Dilithium/故障注入攻击路线（2026-08-06 增量）

知识库新增 16 篇 SCA/FIA 论文后，防护全景进一步扩展：

### NTT 攻击演进路线
- **奠基** [[raw/paper-primas2017-single-trace-lattice]]: 首个 NTT 单迹攻击 (CHES 2017)
- **实用化** [[raw/paper-pessl2019-practical-ntt]]: 常时间实现，213 模板 (LATINCRYPT 2019)
- **洗牌突破** [[raw/paper-hermelink2022-bp-shuffling-ntt]]: shuffle node + BP (TCHES 2023)
- **不完整 NTT 弱点** [[raw/paper-bock2023-breaking-dpa-kyber]]: pair-pointwise mult (ACNS 2024)
- **SIS 辅助** [[raw/paper-qiao2023-ntt-meets-sis]]: 32-64 系数即可恢复 (2023)
- **盲 SCA** [[raw/paper-ravi2024-blind-sca-kyber]]: 无需密文 (ICCAD 2023)
- **CC-SCA + 洗牌突破** [[raw/paper-zhang2025-cc-sca-shuffled-kyber]]: MLP 97% 分类 (2025)
- 详见 [[concepts/ntt-side-channel-attacks]]

### Dilithium SCA/FIA 路线（填补知识空白）
- **单迹 DL 攻击** [[raw/paper-wang2023-single-trace-dilithium]]: DL 辅助模板，9% 单迹 (2023)
- **高效单迹** [[raw/paper-wang2024-single-trace-dilithium]]: CNN+线性回归，60% 单迹 (2024)
- **掩码 ML-DSA 攻击** [[raw/paper-hermelink2025-masked-mldsa-attack]]: y 是最薄弱环节 (CRYPTO 2025)
- **高阶掩码 gadgets** [[raw/paper-coron2023-masked-dilithium-gadgets]]: ShiftMod+布尔转换 (TCHES 2023)
- **硬件掩码** [[raw/paper-raj2024-mldsa-hardware-masking]]: 首个 ML-DSA 硬件 (2024)
- **NTT 故障** [[raw/paper-ravi2022-fiddling-twiddle-ntt]]: twiddle 常数 EMFI (2022)
- **Keccak 故障** [[raw/paper-wang2024-keccak-fault]]: SHA-3 循环中止 (2024)

### 故障注入路线
- **NTT FI** [[raw/paper-ravi2022-fiddling-twiddle-ntt]]: EMFI 修改 twiddle 常数
- **洗牌绕过** [[raw/paper-jendral2023-single-trace-masked-kyber]]: VFI + DL 组合
- **Keccak FI** [[raw/paper-wang2024-keccak-fault]]: 循环中止故障，6 策略→8+7 攻击
- 详见 [[concepts/fault-injection]]

### 深度学习 SCA 路线
- **CNN 模板** [[raw/paper-wang2024-single-trace-dilithium]]: cs1 恢复 74%
- **MLP 分类** [[raw/paper-zhang2025-cc-sca-shuffled-kyber]]: HW 分类 97.11%
- **DL+VFI 组合** [[raw/paper-jendral2023-single-trace-masked-kyber]]: 突破掩码+洗牌
- **AdaBoost** [[raw/paper-fouque2025-avengers]]: CBD 采样器系数恢复
- 详见 [[concepts/deep-learning-sca]]

### G. CCS 2026 与同期论文（2026-11-26 补遗）

用户巡检发现首轮网上对照遗漏了 CCS 2026（11 月海牙）批次，共补 6 篇：

- **水平融合攻击** [[raw/paper-zhao2026-horizontal-fusion]]（**CCS 2026 主会**）: ML-DSA Â·ŷ 逐行复用 ŷ 的模格结构泄漏，方差加权融合+INTT 代数筛——非剖析 **4 迹**破 ML-DSA-87、**≤90 迹**破一阶掩码（对比 SUCRE 等最新防护），非剖析纪录逼近剖析攻击
- **ILWE 软解析** [[raw/paper-elghamrawy2026-ilwe]]: ILWE 样本导出分布提示+BP 求解（Hermelink Eurocrypt 2025 框架外溢），ML-DSA 时序泄漏 1.39 亿→225 万签名（62×），证明 CILWE 攻击影响被系统性低估
- **Default Correct** [[raw/paper-jaiswal2026-default-correct]]: FO 比较的布尔化阶段为单点故障——36 配置（pqm4/PQClean/参考 × 512/768/1024 × -O0~-O3）全破且全部已带 Xagawa default-fail 防护；对策（完整性检查布尔化）开销 <0.01%
- **OnePiece** [[raw/paper-wang2025-onepiece]]（SAC 2025）: 掩码消息解码器单比特故障被掩码**放大**，stuck-at 借掩码随机性等效 bit-flip——掩码反直觉第二例证（非线性组件）
- **Too Small to Hide** [[raw/paper-jahandideh2026-too-small]]（ACTIVE 2026 @ CCS）: ML-KEM 密钥生成单迹密钥恢复——KG 攻击面第三次独立证实（Avengers→Peng→本文），KG 无掩码/无重试的防护缺位
- **ACTIVE workshop 论文集** [[raw/paper-active2026-workshop]]: 编译器优化开关级泄漏分析（逆 NTT）、Bagging/Boosting ID 预测、新鲜随机性掩码 NTT 乘法（Cortex-M4）——**实现验证工程化**成为 CCS 固定议题

**CCS 2026 批次的关键信号**:
1. 四大顶会已成格密码实现安全固定战场（主会+co-located workshop 全覆盖）
2. "非剖析+低迹数"浪潮到达顶点（4 迹），掩码阶数防御价值进一步崩塌
3. LWE with Hints/分布提示框架开始外溢到签名场景（ILWE）
4. FO 比较"原子性"迷思破灭——防护设计需覆盖比较流水线每一阶段

### H. 用户投放新论文两篇（2026-12-07）

- **HIT 层次推断树** [[raw/paper-nie2026-hit]]（上海交大, 2026）: SASCA 求解器**范式跃迁**——非循环区域二叉树单遍推断替代 loopy BP，消除振荡/误收敛，复杂度与 q 解耦（O(K²) 而非 O(q²)）。ML-KEM-768 快 900×+、噪声容忍翻倍、**20 条剖析迹 100% 恢复 KG 秘密**；**首个 ML-DSA NTT（q=8.4M）单迹分析攻击**，20 剖析向量 100% 恢复 s₁。防护启示：层 0-2 蝶形洗牌破坏候选配对、>2 共享掩码使精确边缘化不可行；模板校准（似然分布）比 top-1 准确率重要
- **LWE with Hints 两步攻击优化** [[raw/paper-yang2026-lwe-hints-optimized]]（信工大, 2026）: BKZ 调度×终筛配置**联合选择**+两步估计器（GS 剖面预测+恢复概率+时间/内存）。KYBER-512+190 完美提示**单线程 7 分钟**（CJC 1.6h/MN 7.4h）；求解器进入第四代（DDGR→MN→CJC→两步优化），安全估计需按攻击总成本而非单纯块尺寸
- **两文合读的威胁图景**: HIT 把"泄漏→提示提取"推到 20 迹/单攻击迹 100% 完美提示水平，本文把"提示→密钥恢复"压到分钟级——**泄漏端与求解端同时提速**，侧信道+格攻击的端到端组合威胁被系统性放大

### 综述参考
- [[raw/paper-ravi2022-sca-fia-survey]]: 最全面的 SCA/FIA 系统性综述 (ACM TECS 2024)

## 更新：2025-2026 攻防前沿（2026-11-25 增量）

系统性对照网上最新文献后，知识库补入七项关键进展，攻击与防护两端格局均有重大变化：

### A. 微架构与实现级攻击路线（新增）
- **GoFetch DMP 攻击** [[raw/paper-chen2024-gofetch]]: Apple M 系列 DMP 预取器端到端攻破常时间 Kyber/Dilithium（USENIX Security 2024，Pwnie 奖），Kyber-512 约 54 分钟——"恒时=安全"假设被硬件层推翻
- **KyberSlash 除法时序** [[raw/paper-bernstein2025-kyberslash]]: 官方参考代码等大量实现的 `poly_frommsg`/`poly_compress` 含秘密依赖除法，远程计时分钟级恢复密钥（TCHES 2025）——实现级漏洞类别的代表
- 详见新概念页 [[concepts/microarchitectural-sca]]

### B. 持久故障/软件层故障注入（新增范式）
- **Crowhammer** [[raw/paper-abouhaidar2025-crowhammer]]: Rowhammer 单比特翻转偏斜 Falcon RCDT → 数亿签名+PCA → 完全密钥恢复（CRYPTO 2025），无需物理注入设备
- **SLasH-DSA**: SWAGE 框架对 OpenSSL SLH-DSA 全安全级别实现通用伪造（8h Rowhammer+36s 后处理）——哈希签名也非物理安全避风港
- **Falcon 平方根故障** [[raw/paper-kaihara2026-falcon-sqrt]]: 单次 glitch+百万签名=100% 密钥恢复且故障签名不可区分——迄今最强 Falcon 故障攻击；同时证明平方根可从算法中整体删除
- 详见 [[concepts/fault-injection]] E2 类别

### C. 高阶掩码防护动态（防护再评估）
- **Tosun 2025** [[raw/paper-tosun2025-nonprofiled-hocpa]]: 非剖析 HOCPA（sin/cos 最优预测函数）在 Cortex-M4 实测二阶/三阶掩码 Dilithium 仅 700/2400 迹、Kyber 2200/14500 迹完全恢复——无需克隆设备，掩码阶数边际防护价值重估
- **bit-dropping 失效**: 通用对策对受保护格实现基本无效

### D. Oracle 攻击效率新纪录
- **LDPC DF 攻击** [[raw/paper-2026-ldpc-df-oracle]]: DF oracle + LDPC 信念传播 + 自适应查询设计，ML-KEM-768 仅 2950 查询（香农比 1.35）**首次超越二进制 PC oracle**；GoFetch 实例化后迹数再降一个数量级且去除格约减后处理
- **PTA 拒绝采样攻击** [[raw/paper-zhao2026-rejection-matters]]: ML-DSA 拒绝+接受尝试泄漏并用公开数据构建模板（无需克隆设备），96 迹恢复 c、约 300 迹恢复密钥（10× 提升），hedged 模式不提供 SCA 防护
- **密钥生成攻击面再确认**: Peng 2025 [[raw/paper-peng2025-adaptive-template-cbd]] 自适应模板（EM 算法）单迹跨设备攻击 Kyber CBD 采样器——继 Avengers 后密钥生成阶段脆弱性二次证实

### E. 防护体系增量
1. **实现级审计工具链**（新增必备项）: Valgrind 变时指令扫描（SUPERCOP 1000+ 实现）+ 形式化验证——KyberSlash 后部署前必查
2. **掩码+实现审计组合**: 掩码防剖析攻击，但不能防实现级泄漏（KyberSlash 类）——两层缺一不可
3. **持久故障对策**: Falcon 拒绝异常短签名（范数检查）、SLH-DSA 哈希重算冗余、Falcon 平方根删除——检测型防护在持久故障场景重新证明价值
4. **微架构缓解**: 密文盲化（算法相关、开销大）、进程隔离（不充分）、硬件选择（Intel DMP 受限）——暂无廉价通用方案，开放难题
5. **高安全部署建议**: 服务器远程场景至少需常时间+抗时序审计；嵌入式抗物理场景需掩码+洗牌+故障冗余+持续跟踪新攻击范式

### F. 遗留研究空白更新
1. ~~Dilithium 类似分析~~: 已填补（2026-08-06）
2. **更强检测型防护**: 仍开放——公钥掩码抗性、持久故障抗性设计
3. **合法密文攻击扩展**: 仍开放
4. **微架构通用防护**: 新增高优先级——DMP/DVFS 类硬件泄漏无廉价软件对策
5. **非剖析攻击下的防护度量**: 新增——掩码阶数与迹数的成本-安全曲线需重新标定（Tosun 2025 数据点）

## 关联
- 相关实体: [[entities/kyber-kem]], [[entities/ravi-research-group]], [[entities/pqm4-library]], [[entities/dilithium]], [[entities/nttru]], [[entities/hertzbleed]]
- 相关概念: [[concepts/sca-classification-kc-vs-cc]], [[concepts/oracle-attacks-pc-fd-df]], [[concepts/ciphertext-sanity-check]], [[concepts/decapsulation-failure-check]], [[concepts/greedy-solver]], [[concepts/masking-and-shuffling]], [[concepts/lwe-hints-framework]], [[concepts/lattice-reduction]], [[concepts/modular-hints]], [[concepts/distribution-hints]], [[concepts/ntt-side-channel-attacks]], [[concepts/fault-injection]], [[concepts/deep-learning-sca]]
- 参见: [[topics/comparison-ravi2024-vs-prior-work]], [[topics/lattice-reduction-attacks-on-lwe]]

## 引用来源
- [1] [[raw/paper-ravi2024-defeating-lcc]] — 综述基础
- [2] [RCDB22] 防护措施综述
- [3] [BGR+21] 掩码 Kyber
- [4] [HKL+22] mkm4 掩码库
- [5] [[raw/paper-hermelink2025-generic-framework]] — 分布提示统一框架（贪心/BP 互补）
- [6] [[raw/paper-may2023-too-many-hints]] — 格约减攻击门槛
- [7] [[raw/paper-cao2025-refined-attack]] — 高斯消元改进
- [8] [[raw/paper-li2025-hertzbleed-hints]] — Hertzbleed + 低维格
- [9] [[raw/paper-ddgr2020-lwe-side-info]] — LWE with Hints 奠基框架
- [10] [[raw/paper-dachman2023-geometric]] — 几何视角扩展
- [11] [[raw/paper-fouque2025-avengers]] — CBD 采样器攻击（密钥生成阶段新攻击面）
- [12] [[raw/paper-hhan2025-perfect-to-approx]] — 稀疏秘密 O(h log²h) 阈值（FHE 防护启示）
- [13] [[raw/paper-primas2017-single-trace-lattice]] — NTT 单迹攻击奠基 (CHES 2017)
- [14] [[raw/paper-pessl2019-practical-ntt]] — 实用化 NTT 攻击 (LATINCRYPT 2019)
- [15] [[raw/paper-hermelink2022-bp-shuffling-ntt]] — BP 突破洗牌 (TCHES 2023)
- [16] [[raw/paper-ravi2022-sca-fia-survey]] — SCA/FIA 综述 (ACM TECS 2024)
- [17] [[raw/paper-ravi2022-fiddling-twiddle-ntt]] — NTT 故障注入 (2022)
- [18] [[raw/paper-bock2023-breaking-dpa-kyber]] — 不完整 NTT 弱点 (ACNS 2024)
- [19] [[raw/paper-jendral2023-single-trace-masked-kyber]] — VFI+DL 组合 (HOST 2024)
- [20] [[raw/paper-qiao2023-ntt-meets-sis]] — SIS 辅助恢复 (2023)
- [21] [[raw/paper-ravi2024-blind-sca-kyber]] — 盲 SCA (ICCAD 2023)
- [22] [[raw/paper-zhang2025-cc-sca-shuffled-kyber]] — CC-SCA 突破洗牌 (2025)
- [23] [[raw/paper-wang2023-single-trace-dilithium]] — Dilithium DL 单迹 (2023)
- [24] [[raw/paper-wang2024-single-trace-dilithium]] — Dilithium 高效单迹 (2024)
- [25] [[raw/paper-hermelink2025-masked-mldsa-attack]] — 掩码 ML-DSA 攻击 (CRYPTO 2025)
- [26] [[raw/paper-coron2023-masked-dilithium-gadgets]] — Dilithium 掩码 gadgets (TCHES 2023)
- [27] [[raw/paper-raj2024-mldsa-hardware-masking]] — ML-DSA 硬件掩码 (2024)
- [28] [[raw/paper-wang2024-keccak-fault]] — Keccak 故障攻击 (2024)
- [29] [[raw/paper-chen2024-gofetch]] — GoFetch DMP 微架构攻击 (USENIX Security 2024)
- [30] [[raw/paper-bernstein2025-kyberslash]] — KyberSlash 除法时序漏洞 (TCHES 2025)
- [31] [[raw/paper-abouhaidar2025-crowhammer]] — Crowhammer Rowhammer 持久故障 (CRYPTO 2025)
- [32] [[raw/paper-kaihara2026-falcon-sqrt]] — Falcon 平方根单故障攻击 (2026)
- [33] [[raw/paper-tosun2025-nonprofiled-hocpa]] — 高阶非剖析攻击 (IACR CiC 2025)
- [34] [[raw/paper-zhao2026-rejection-matters]] — ML-DSA 拒绝采样公开模板攻击 (ePrint 2026/056)
- [35] [[raw/paper-2026-ldpc-df-oracle]] — DF oracle LDPC 混合攻击 (ePrint 2026/070)
- [36] [[raw/paper-peng2025-adaptive-template-cbd]] — CBD 采样器自适应模板攻击 (TCHES 2025)
- [37] [[raw/paper-zhao2026-horizontal-fusion]] — 水平融合非剖析攻击 (CCS 2026 主会)
- [38] [[raw/paper-elghamrawy2026-ilwe]] — ILWE 软解析求解 (ePrint 2026/2091)
- [39] [[raw/paper-jaiswal2026-default-correct]] — FO 比较布尔化故障 (ePrint 2026/2069)
- [40] [[raw/paper-wang2025-onepiece]] — 掩码解码器单比特故障 (SAC 2025)
- [41] [[raw/paper-jahandideh2026-too-small]] — ML-KEM KG 单迹攻击 (ACTIVE 2026 @ CCS)
- [42] [[raw/paper-active2026-workshop]] — ACTIVE 2026 论文集（编译器泄漏/集成学习/掩码 NTT）
- [43] [[raw/paper-nie2026-hit]] — HIT 层次推断树：SASCA 范式跃迁 + 首个 ML-DSA NTT 单迹分析攻击（2026）
- [44] [[raw/paper-yang2026-lwe-hints-optimized]] — LWE with Hints 两步攻击优化：190 提示 7 分钟（2026）

## 变更记录
- 2026-08-05: 初始创建，来源 [[raw/paper-ravi2024-defeating-lcc]]
- 2026-08-05: 更新——添加 DDGR 和几何视角两篇奠基论文来源
- 2026-08-05: 更新——添加 Fouque (CBD 采样器新攻击面) 和 Hhan (FHE 稀疏秘密) 来源
- 2026-08-06: 大幅更新——添加 16 篇 SCA/FIA 论文，新增 NTT 攻击/Dilithium SCA/故障注入/DL SCA 四条攻击路线，填补 Dilithium 知识空白
- 2026-11-25: 大幅更新——对照 2025-2026 最新文献补入微架构攻击（GoFetch/KyberSlash）、持久故障范式（Crowhammer/SLasH-DSA/Falcon-sqrt）、高阶掩码非剖析攻破（Tosun）、DF oracle 效率翻案（LDPC）、拒绝采样攻击（PTA）、CBD 自适应模板六条路线，防护体系新增实现级审计工具链与微架构缓解小节
- 2026-11-26: 补遗——用户巡检发现 CCS 2026 批次遗漏，补入 G 节 6 篇（水平融合/ILWE/Default Correct/OnePiece/Too-Small-to-Hide/ACTIVE 论文集），引用来源扩至 42 篇
- 2026-12-07: 更新——用户投放两篇新论文（HIT 求解器范式跃迁、LWE Hints 两步攻击优化），补入 H 节，引用来源扩至 44 篇
