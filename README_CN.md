<div align="center">

<a href="https://github.com/ms-seven/clinical-trial-glossary/blob/main/README.md"><img src="https://img.shields.io/badge/EN-English-2ea043?style=for-the-badge" alt="English" /></a>
<a href="https://github.com/ms-seven/clinical-trial-glossary/blob/main/README_CN.md"><img src="https://img.shields.io/badge/中文-Chinese-e74c3c?style=for-the-badge" alt="中文" /></a>

# 临床试验术语表

> 面向 CRC、CRA 及试验运营团队的临床试验术语双语速查，含通俗释义、缩写与现场实用说明。

[![License: MIT](https://img.shields.io/badge/License-MIT-2ea043?style=flat-square)](LICENSE)
[![Data: synthetic / public standards](https://img.shields.io/badge/Data-synthetic%20%2F%20public%20standards-blue?style=flat-square)](#数据来源说明)
[![Maintainer: Ms. Seven](https://img.shields.io/badge/Maintainer-Ms.%20Seven-e74c3c?style=flat-square)](https://github.com/ms-seven)

</div>

---

## 为什么做这个

临床试验是由缩写堆砌而成的。多年间我看到新 CRC 在监查访视、EDC 疑问、伦理递交中反复卡在同一批术语上，于是整理了这个术语表。它刻意追求**实用**：每条都给出缩写、正式定义、通俗中文释义，以及描述该术语在日常中心工作中如何出现的「实务提示」。

**所有字段均为双语**——一键即可在 EN / 中文之间切换整个界面。不含患者数据，不含申办方文件；这里的一切要么是公开的法规术语，要么是合成示例。

---

## 内容概览

| 分类 | 条数 | 示例 |
| :--- | :---: | :--- |
| 治理与伦理 | 18 | GCP、ICH-GCP、IRB/IEC、ICF |
| 试验设计 | 16 | 方案、I–IV 期、RCT、盲法 |
| 中心运营 | 22 | CRC、CRA、中心启动、SDV |
| 数据管理 | 20 | CRF、eCRF、EDC、疑问、DBL |
| 安全性 | 14 | AE、SAE、SUSAR、DSMB |
| 注册法规 | 12 | NMPA、IND、CSR、核查 |
| 统计学 | 10 | ITT、PP、p 值、CI |

**共 112 条术语**，每条都有英文定义 + 中文释义 + 双语「实务提示」。

---

## 浏览方式

- **[交互式术语表](https://ms-seven.github.io/clinical-trial-glossary/)**——可搜索、可筛选、EN / 中文 一键切换、深色界面
- **[terms.json](terms.json)**——结构化源数据（112 条，全双语）
- **[glossary.md](glossary.md)**——含双语提示的 Markdown 版本

---

## 示例

| 术语 | 定义 | 中文释义 | 实务提示 |
| :--- | :--- | :--- | :--- |
| **SDV** | 源数据核查：核对 CRF 数据与原源文件是否一致。 | Source Data Verification — checking that CRF data matches original source records. | CRA 会逐项核对 eCRF 与病历，务必保持源文件完整清晰。 |
| **ICF** | 知情同意书：受试者充分知情后签署。 | Informed Consent Form — signed after the subject is fully informed. | 绝不倒签，须在任何试验操作前签署。核查时版本章很重要。 |
| **AE** | 不良事件：任何不利医学事件，无论因果关系。 | Adverse Event — any unfavorable medical occurrence, regardless of causality. | 即便认为无关也要记录；完整与及时是你的职责，因果关系由研究者判断。 |
| **EOS** | 研究结束：方案规定的末次访视或操作。 | End of Study — the final visit or procedure in the protocol. | 锁库前确认所有 EOS 评估完成，缺失 EOS 数据是典型核查发现。 |

---

## 目录结构

```
clinical-trial-glossary/
├── README.md        # 英文版
├── README_CN.md     # 本文件
├── terms.json       # 结构化数据（112 条，双语）
├── glossary.md      # Markdown 速查（双语）
├── index.html       # 交互式搜索界面（GitHub Pages）
└── LICENSE
```

---

## 数据来源说明

所有定义均改写自**公开的法规标准**（ICH-GCP E6、NMPA 指导原则、ICMJE、CDISC 术语）。不含申办方专有、保密或可识别患者的内容。「实务提示」是基于一般 CRC 经验的合成示例，不描述任何真实研究或受试者。

---

## 作者

**77（Ms. Seven）**——临床试验协调员主管，10+ 年多中心试验、GCP 合规与数据完整性经验。

- GitHub: [@ms-seven](https://github.com/ms-seven)
- 个人站点: [ms-seven.github.io](https://ms-seven.github.io)

---

## 许可

MIT——随意使用、改造并分享给你的团队。
