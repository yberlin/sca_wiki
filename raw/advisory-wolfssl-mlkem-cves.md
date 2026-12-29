# wolfSSL ML-KEM 实现漏洞案例集：CVE-2026-10097（FO 比较不完整）与 CVE-2026-122046（KyberStar UMULL 时序）

> **作者**: 发现者：007bsd（CVE-2026-10097）、Sébastien Riou / PQShield（CVE-2026-122046，KyberStar）；厂商：wolfSSL Inc.
> **发表**: NVD 2026-06-25（CVE-2026-10097）、2026-12-19（CVE-2026-122046）
> **类型**: ML-KEM 实现级漏洞 — 两个真实部署库中的 PC oracle（逻辑缺陷 + 指令时序）
> **原始资料**: https://nvd.nist.gov/vuln/detail/CVE-2026-10097 ；https://nvd.nist.gov/vuln/detail/CVE-2026-122046 ；修复 PR：wolfSSL #10430、#11652

## 摘要

本页汇总 2026 年公开的两个 **wolfSSL ML-KEM 实现漏洞**，二者均把理论上的 IND-CCA2 安全降级为可远程利用的**明文检查（PC）oracle**，但机制截然不同：**CVE-2026-10097** 是 AVX2 优化代码中的**确定性逻辑错误**——FO 重加密比较只比对 1568 字节密文中的 1536 字节，攻击者改动末尾 32 字节即可绕过隐式拒绝，PoC 用约 **350 个选择密文**以约 **98%** 成功率恢复完整 ML-KEM-1024 私钥（CVSS v4 8.3 HIGH，CWE-697）；**CVE-2026-122046（KyberStar）** 是**指令级时序泄漏**——在无 DSP 扩展的 ARMv7-M 核心（如 Cortex-M3）上，密文压缩宏被编译为 **UMULL 指令**，系数为零时快一个周期，解封装时间因此泄露"有多少系数为零"，长期密钥场景下可作 PC oracle 恢复完整私钥（CVSS v4 4.1 MEDIUM，CWE-208）。

## 核心贡献（漏洞档案）

### CVE-2026-10097：FO 比较不完整
| 项目 | 内容 |
|------|------|
| 组件 | wolfSSL AVX2 ML-KEM（`mlkem_cmp_avx2`） |
| 缺陷 | 只比较 1536/1568 字节（末 32 字节 1536–1567 未比对） |
| 后果 | 仅末尾字节不同的密文被接受 → IND-CCA2 破坏 |
| 利用 | 选择密文 + 观察真实/隐式拒绝共享密钥 → PC oracle |
| PoC | ~350 选择密文，~98% 恢复 ML-KEM-1024 私钥 |
| 性质 | **确定性逻辑错误**，不依赖时序 |
| 评分 | CVSS v4 **8.3 HIGH**（AV:N/AC:H），CWE-697 |
| 影响 | wolfSSL 5.7.0 – 5.9.1；修复 5.9.2（PR #10430） |

### CVE-2026-122046：KyberStar UMULL 时序
| 项目 | 内容 |
|------|------|
| 组件 | wolfCrypt `wc_mlkem_poly.c`（`TO_COMP_WORD_10/11` 宏） |
| 缺陷 | 无 DSP 扩展 ARMv7-M 上编译为 **UMULL**，操作数为零时快 1 周期 |
| 后果 | 解封装时间泄露"重加密压缩向量中零系数个数" |
| 利用 | 长期密钥 + 选择密文 + 计时 → PC oracle → 完整私钥 |
| 不受影响 | 有 DSP 扩展核心（Cortex-M4/M7/M33）；临时密钥（TLS 1.3 单次解封装） |
| 注意 | `CONV_WITH_DIV` **不是**变通方案（除法在 Cortex-M3 上同样变时） |
| 评分 | CVSS v4 **4.1 MEDIUM**，CWE-208 |
| 影响 | wolfSSL 5.8.0 – 5.9.4；修复 5.9.6（PR #11652） |

## 与已有工作的关系
- 与 [[raw/paper-jaiswal2026-default-correct]]（FO 比较布尔化 FI）**同指 FO 比较是单点故障**：Default Correct 用 glitch，CVE-10097 是纯软件逻辑错误——**无需物理接触即可攻破**
- 与 [[raw/paper-bernstein2025-kyberslash]]（KyberSlash 除法时序）**同类**：KyberStar 是 UMULL 乘法时序，KyberSlash 是除法时序；两者共同证明"**指令级变时**"是 ML-KEM 实现的系统性风险
- 与 [[raw/paper-huang2025-mulleak]]（乘法指令功耗泄漏）呼应：乘法指令既是功耗泄漏源（MulLeak）又是时序泄漏源（KyberStar）
- 与 [[raw/paper-pessl2021-fault-cca-kem]]（FO FI 奠基）对照：FO 变换的攻击面已从**物理故障**扩展到**纯软件缺陷**
- 为 [[concepts/oracle-attacks-pc-fd-df]] 新增"实现漏洞型 PC oracle"类别
- 为 [[concepts/microarchitectural-sca]] 新增"ISA 级指令时序（UMULL）"路线
- 为 [[concepts/ciphertext-sanity-check]] 新增警示：**密文比较必须覆盖全部字节且恒时**

## 关联
- 相关实体: [[entities/kyber-kem]]
- 相关概念: [[concepts/oracle-attacks-pc-fd-df]]、[[concepts/microarchitectural-sca]]、[[concepts/ciphertext-sanity-check]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-jaiswal2026-default-correct]]、[[raw/paper-bernstein2025-kyberslash]]、[[raw/paper-huang2025-mulleak]]、[[raw/paper-pessl2021-fault-cca-kem]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 NVD/CVE/GitHub Advisory；本页为漏洞档案，无论文 PDF）
