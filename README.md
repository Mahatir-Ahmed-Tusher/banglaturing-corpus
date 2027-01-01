# BanglaTuring Corpus

[](https://creativecommons.org/licenses/by/4.0/)

**BanglaTuring** is a contamination-aware, multi-engine benchmark dataset for Bengali AI-generated text detection, released alongside our ICEEICT 2027 paper:

> **BanglaTuring: A Contamination-Aware Benchmark Dataset for Bengali AI-Generated Text Detection**  
> Mahatir Ahmed Tusher and Sagar Chandra Dey  
> *2027 7th International Conference on Electrical Engineering and Information & Communication Technology (ICEEICT)*, MIST, Dhaka, Bangladesh (IEEE)

## Overview

BanglaTuring comprises **20,000 unique Bengali documents** (~2.61M whitespace-delimited words) across **45 academic and literary disciplines**: 10,000 human-authored documents temporally bounded to **2010–November 2022** (strictly pre-ChatGPT) and 10,000 AI-generated documents sampled equally across **five survey-grounded LLM engines** (2,000 documents each). Document length is matched across classes, grammatical person and register are controlled, and residual formatting cues are explicitly audited.

In our benchmark evaluation of four publicly available detectors (three supervised classifiers and a Binoculars-style zero-shot scorer) on a balanced 2,000-document sample, accuracy falls to **50.0–59.2%**, recall at **1% FPR** drops to **0.0–3.7%**, and per-engine default-threshold recall spans **2.9–92.8%** across supervised detectors (**0.0–92.8%** including Binoculars).

| Property | Value |
|---|---|
| Total documents | 20,000 (all unique) |
| Human documents | 10,000 (open Bengali web & Banglapedia, 2010–Nov 2022, pre-ChatGPT) |
| AI documents | 10,000 (2,000 per generator) |
| Generators | ChatGPT (GPT-5.6 Luna), Google (Gemini 3.1 Pro), Claude (Sonnet 5), DeepSeek (DeepSeek-V4), Grok (Grok 4.5) |
| Disciplines | 45 (all 45 present in both Human and AI classes) |
| Total words | 2,605,322 (whitespace-delimited; 3,484,289 BanglaBERT subwords) |
| Mean document length | Human: 130.55 words · AI: 129.98 words (Cohen's *d* = −0.048) |
| Language | Bengali (Bangla) |

## Dataset File

- `BanglaTuring Human vs AI Dataset.xlsx` — the complete 20,000-document corpus, one row per document.

## Column Schema

| Column | Type | Description |
|---|---|---|
| `id` | integer | Row index (`0`–`19999`) |
| `text` | string | Document content (Bengali) |
| `label` | integer | `0` = Human, `1` = AI |
| `source_type` | string | `Human` or `AI` |
| `generator_model` | string | `Human` for human documents; otherwise the generating engine label (`ChatGPT`, `Gemini`, `Claude`, `Deepseek`, `Grok`) |
| `topic` | string | Discipline label (one of 45; listed below) |
| `original_id` | string | Zero-padded source identifier from the construction pipeline |

## Class & Generator Distribution

| `generator_model` | Generator Model & Version | Survey Adoption (*N* = 1,466) | Count |
|---|---|---:|---:|
| Human | Human-authored web texts (2010–Nov 2022) | n/a | 10,000 |
| ChatGPT | ChatGPT (GPT-5.6 Luna) | 86.2% | 2,000 |
| Gemini | Google (Gemini 3.1 Pro) | 44.7% | 2,000 |
| Claude | Claude (Sonnet 5) | 20.2% | 2,000 |
| Deepseek | DeepSeek (DeepSeek-V4) | 10.1% | 2,000 |
| Grok | Grok (Grok 4.5) | 4.8% | 2,000 |

## Disciplines (45)

Agriculture, Archaeology, Architecture, Artificial Intelligence, Astronomy, Biography, Biology, Chemistry, Climate, Communication, Computer Science, Culture, Cybersecurity, E-governance, Economics, Education, Energy, Environment, Ethics, Fiction, Freelancing, Geography, Health, History, Journalism, Language, Literature, Mathematics, Media, Philosophy, Physics, Psychology, Public health, Robotics, Science, Sociology, Space exploration, Technology, Textile industry, Transportation, Travel, Urban farming, Urbanization, Water resources, Wildlife.

Every discipline appears in both the Human and AI classes (no topic is exclusive to either label).

## Construction Notes

- **Temporal boundary:** Human documents were collected from openly accessible Bengali web sources (including news, editorials, blogs, literary prose, academic entries, and Banglapedia) published between **2010 and November 2022**, strictly prior to ChatGPT's public release. Bengali Wikipedia was excluded because continuous editing prevents guaranteeing a pre-cutoff state.
- **Survey-grounded generator selection:** The five LLM engines were selected based on a multi-select adoption survey of *N* = 1,466 Bengali writers. Exactly 2,000 documents were collected per engine so usage-weighted metrics can be computed by re-weighting with the survey percentages reported in the paper.
- **Length and stylistic balancing:** Mean document length is closely matched across classes (130.55 vs. 129.98 words), and genre-conditioned prompts across six genres controlled grammatical person, register (*Sādhu* and *Cholito*), and native mathematical notation. Full distributional statistics, residual-signal audits, and shortcut baselines are reported in the paper.

## Scope & Limitations

- **Controlled short-text regime:** Documents average ~130 words and do not mix adversarial paraphrases or human–AI co-written text. Longer-document generalisation, adversarial paraphrasing, and code-mixed Bengali remain directions for future work.
- **Source attribution & incidental details:** Human texts were compiled from publicly accessible Bengali web sources; redistribution should respect original source rights. A small number of human articles contain incidental institutional contact details from the original web pages that are unrelated to the authors.

## Authors

- **Mahatir Ahmed Tusher** (First Author)  
  School of Computer Science and Engineering (SCOPE)  
  VIT-AP University, Guntur, Andhra Pradesh, India  
  Email: `mahatirtusher@gmail.com`

- **Sagar Chandra Dey** (Second Author)  
  Department of Educational Technology and Engineering  
  University of Frontier Technology, Bangladesh, Gazipur, Bangladesh  
  Email: `sagardey9876@gmail.com`

## Citation

If you use BanglaTuring in your research, please cite:

```bibtex
@inproceedings{tusher2027banglaturing,
  title     = {BanglaTuring: A Contamination-Aware Benchmark Dataset for Bengali AI-Generated Text Detection},
  author    = {Tusher, Mahatir Ahmed and Dey, Sagar Chandra},
  booktitle = {2027 7th International Conference on Electrical Engineering and Information \& Communication Technology (ICEEICT)},
  year      = {2027},
  organization = {IEEE},
  url       = {https://github.com/Mahatir-Ahmed-Tusher/banglaturing-corpus}
}
```

## License

This dataset and accompanying documentation are released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.
