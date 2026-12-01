<div align="center">

<a href="https://github.com/ms-seven/clinical-trial-glossary/blob/main/README_CN.md"><img src="https://img.shields.io/badge/中文-Chinese-e74c3c?style=for-the-badge" alt="中文" /></a>
<a href="https://github.com/ms-seven/clinical-trial-glossary/blob/main/README.md"><img src="https://img.shields.io/badge/EN-English-2ea043?style=for-the-badge" alt="English" /></a>

# Clinical Research Glossary

> A bilingual (EN / 中文) reference of clinical research terms, built for CRCs, CRAs and trial operations teams. Plain-language definitions, acronyms, and the context you actually need on site.

[![License: MIT](https://img.shields.io/badge/License-MIT-2ea043?style=flat-square)](LICENSE)
[![Data: synthetic / public standards](https://img.shields.io/badge/Data-synthetic%20%2F%20public%20standards-blue?style=flat-square)](#data-note)
[![Maintainer: Ms. Seven](https://img.shields.io/badge/Maintainer-Ms.%20Seven-e74c3c?style=flat-square)](https://github.com/ms-seven)

</div>

---

## Why this exists

Clinical research runs on acronyms. I built this glossary after years of watching new CRCs stumble over the same terms — in monitoring visits, in EDC queries, in ethics submissions. It is deliberately **practical**: each entry gives you the acronym, the formal definition, a plain-language 中文释义, and an "in practice" note describing how the term shows up in day-to-day site work.

**Every field is bilingual** — switch the whole interface between EN and 中文 with one click. No patient data. No sponsor documents. Everything here is either a published regulatory term or a synthetic example.

---

## What's inside

| Category / 分类 | Entries | Examples |
| :--- | :---: | :--- |
| Governance & Ethics / 治理与伦理 | 18 | GCP, ICH-GCP, IRB/IEC, ICF |
| Trial Design / 试验设计 | 16 | Protocol, Phase I–IV, RCT, Blinding |
| Site Operations / 中心运营 | 22 | CRC, CRA, Site Activation, SDV |
| Data Management / 数据管理 | 20 | CRF, eCRF, EDC, Query, DBL |
| Safety / 安全性 | 14 | AE, SAE, SUSAR, DSMB |
| Regulatory / 注册法规 | 12 | NMPA, IND, CSR, Inspection |
| Statistics / 统计学 | 10 | ITT, PP, p-value, CI |

**Total: 112 terms**, each with EN definition + 中文释义 + "in practice / 实务提示" note in both languages.

---

## Browse

- **[Interactive glossary](https://ms-seven.github.io/clinical-trial-glossary/)** — searchable, filterable, EN / 中文 toggle, dark-mode UI
- **[terms.json](terms.json)** — structured source data (112 entries, fully bilingual)
- **[glossary.md](glossary.md)** — plain Markdown version with bilingual notes

---

## Quick examples

| Term | Definition | 中文释义 | In practice / 实务提示 |
| :--- | :--- | :--- | :--- |
| **SDV** | Source Data Verification — checking that CRF data matches original source records. | 源数据核查：核对 CRF 数据与原源文件是否一致。 | CRA compares every eCRF field against the medical record. Keep source docs complete and legible. / CRA 会逐项核对，务必保持源文件完整清晰。 |
| **ICF** | Informed Consent Form — signed after the subject is fully informed. | 知情同意书：受试者充分知情后签署。 | Never back-date; sign before any trial-specific procedure. / 绝不倒签，须在任何试验操作前签署。 |
| **AE** | Adverse Event — any unfavorable medical occurrence, regardless of causality. | 不良事件：任何不利医学事件，无论因果关系。 | Record it even if you think it's unrelated. / 即便认为无关也要记录。 |
| **EOS** | End of Study — the final visit or procedure in the protocol. | 研究结束：方案规定的末次访视或操作。 | Confirm all EOS assessments done before DBL. / 锁库前确认所有 EOS 评估完成。 |

---

## Structure

```
clinical-trial-glossary/
├── README.md        # this file (EN)
├── README_CN.md     # 中文版
├── terms.json       # structured data (112 terms, bilingual)
├── glossary.md      # Markdown reference (bilingual)
├── index.html       # interactive search UI (GitHub Pages)
└── LICENSE
```

---

## Data note

All definitions are paraphrased from **publicly available regulatory standards** (ICH-GCP E6, NMPA guidelines, ICMJE, CDISC terminology). No sponsor-specific, sponsor-confidential, or patient-identifiable content is included. "In practice" notes are synthetic illustrations drawn from general CRC experience and do not describe any real study or subject.

---

## Built by

**Ms. Seven** — Clinical Research Coordinator Supervisor, 10+ years in multi-center trials, GCP compliance and data integrity.

- GitHub: [@ms-seven](https://github.com/ms-seven)
- Site: [ms-seven.github.io](https://ms-seven.github.io)

---

## License

MIT — use it, adapt it, share it with your team.
