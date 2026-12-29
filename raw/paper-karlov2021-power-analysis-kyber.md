# Power analysis attack on Kyber

> **作者**: Alexandre Karlov, Natacha Linard de Guertechin（CySec）
> **发表**: IACR ePrint 2021/1311（2021-09-28）
> **类型**: ML-KEM 侧信道 — 解封装多项式乘法 CPA，半静态设置（早期奠基）
> **原始资料**: 待手动下载（ePrint 直链被 Cloudflare 拦截）：https://eprint.iacr.org/2021/1311.pdf

## 摘要

本文描述了对 CRYSTALS-Kyber 密钥封装机制的**实际侧信道功耗分析**。作者特别分析了**解封装阶段的多项式乘法**，以在**半静态设置**下恢复密钥。功耗分析攻击针对运行在 STM32F3（Cortex-M4）上的 pqm4 仓库中的 **KYBER512 实现**进行。

## 核心贡献

### 1. 解封装多项式乘法 CPA
- 目标：Decaps 中 s 与密文的点乘（pair-pointwise / basemul）
- 半静态设置：密钥固定、密文可观察 → CPA 逐系数恢复

### 2. 实验设置
| 项目 | 数据 |
|------|------|
| 目标 | KYBER512（pqm4） |
| 平台 | STM32F3 Cortex-M4 |
| 方法 | CPA（相关功耗分析） |
| 设置 | 半静态 |

### 3. 历史地位
- 2021 年早期 Kyber 功耗分析奠基工作之一
- 确立"解封装多项式乘法 = Kyber 主要功耗泄漏点"，被后续 Ravi 2024、Bock 2024、MulLeak 2025 等持续深化

## 与已有工作的关系
- 与 [[raw/paper-ravi2024-defeating-lcc]]（Ravi CC-SCA）同属解封装乘法攻击，本文为早期 CPA 版本
- 与 [[raw/paper-huang2025-mulleak]]、[[raw/paper-bock2023-breaking-dpa-kyber]]、[[raw/paper-nkotto2025-pair-pointwise-ta-cpa]] 构成 pair-pointwise 攻击谱系起点
- 与 [[raw/paper-primas2017-single-trace-lattice]]（NTT 单迹奠基，CHES 2021 前身）互补：Primas 攻 NTT，本文攻 NTT 后的乘法
- 为 [[concepts/ntt-side-channel-attacks]] 时间线补充 2021 软件功耗 CPA 节点

## 关联
- 相关实体: [[entities/kyber-kem]]、[[entities/pqm4-library]]
- 相关概念: [[concepts/sca-classification-kc-vs-cc]]、[[concepts/ntt-side-channel-attacks]]
- 相关主题: [[topics/sca-countermeasures-for-lattice-pqc]]
- 相关: [[raw/paper-ravi2024-defeating-lcc]]、[[raw/paper-huang2025-mulleak]]、[[raw/paper-bock2023-breaking-dpa-kyber]]、[[raw/paper-nkotto2025-pair-pointwise-ta-cpa]]

## 变更记录
- 2026-12-29: 初始创建（系统检索补遗，元数据来自 ePrint 摘要页，PDF 待手动下载）
