# bosnian-llm-eval

Bosnian (`bs`) SuperGLUE-BS adaptation (`cb` + `copa`) and a 400-output dialect-drift test across four open LLMs.

Dataset on Hugging Face: [Faris-Skopljak/superglue-bs](https://huggingface.co/datasets/Faris-Skopljak/superglue-bs)

## 1. SuperGLUE-BS (806 items)
* **Tasks:** `cb` (250 train, 56 validation = 306) and `copa` (400 train, 100 validation = 500).
* **Source:** Localized into standard Bosnian from [`permitt/superglue-hr`](https://huggingface.co/datasets/permitt/superglue-hr) and checked against English [`aps/super_glue`](https://huggingface.co/datasets/aps/super_glue). `idx`, row order, and `label` are untouched. `test` splits are excluded because `superglue-hr-private` is gated.
* **Edit rate vs. Croatian:** **74.5%** of `cb` (`228/306`) and **58.8%** of `copa` (`294/500`) required changes.
* **Checks:** Verified 100% ID/label match and scanned for leftover Croatian words in Python. Single-annotator curated (no second-reader score yet).
* **License:** `CC-BY-4.0` overall; `CC-BY-SA-4.0` kept for `copa` (`classla/copa_hr`).

## 2. Bosnian LLM Probe (100 prompts x 4 models = 400 outputs)
Ran `Qwen2.5-7B-Instruct`, `Llama-3.1-8B-Instruct`, `Gemma-2-9B-it`, and `Mistral-7B-Instruct-v0.3` (all `unsloth/*-bnb-4bit`, `do_sample=False` on Colab T4 GPU) on 100 Bosnian prompts across 5 categories (`probes_100.csv`), asking for standard Bosnian (ijekavica, Latin script). Graded all 400 outputs by hand.

### Quality Tiers (% of 100 prompts)
| Model | Pure Bosnian | Minor Style / Calque | Coherent Drift | Structural / Fluency Failure* |
| :--- | :---: | :---: | :---: | :---: |
| **Gemma-2-9B-it** | **10%** | **12%** | 7% | 71% |
| **Llama-3.1-8B-Instruct** | 4% | 4% | 4% | 88% |
| **Mistral-7B-Instruct-v0.3** | 2% | 3% | 1% | 94% |
| **Qwen2.5-7B-Instruct** | 2% | 2% | 2% | 94% |

*\*Any output with >=1 grammar/case, semantic, hallucination, wrong-fact, code-switch, or truncation error.*

### Error & Drift Rates (% of 100 prompts)
| Model | `HR_DRIFT` | `SR_DRIFT` | `GRAMMAR` | `SEMANTIC` | `HALLUC.` | `WRONG_FACT` | `ENG_CALQUE` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Qwen2.5-7B-Instruct** | 27% | 22% | 76% | 55% | 53% | 13% | 20% |
| **Llama-3.1-8B-Instruct** | 42% | 15% | 66% | 48% | 14% | 19% | 24% |
| **Gemma-2-9B-it** | 28% | 5% | 64% | 21% | 5% | 5% | 38% |
| **Mistral-7B-Instruct-v0.3** | 46% | 14% | 81% | 56% | 42% | 1% | 31% |

### Main Observations
* **Months:** 0 of 4 models wrote the 12 months in standard Bosnian (all defaulted to Croatian *siječanj, veljača...*; Qwen dropped June, Gemma wrote *prosinac* twice, Mistral invented *prosincan*).
* **Croatian vs. Serbian drift:** Every model drifted into Croatian (`27%–46%`) more often than Serbian (`5%–22%`).
* **Failure patterns:** `Qwen2.5-7B` broke down into pseudo-BCMS gibberish (`53%` hallucinations), `16%` code-switching, and `3%` Chinese characters; `Mistral-7B` had the worst grammar (`81%`) and Croatian drift (`46%`); `Gemma-2-9B` hallucinated the least (`5%`) but relied heavily on literal English calques (`38%`).

![Quality Tiers](chart1_quality_tiers.png)
![Error Rates](chart2_error_rates.png)
![Category Breakdown](chart3_category_bs_rate.png)

## Files
* `Untitled3.ipynb` - SuperGLUE-BS verification & parquet export
* `02_dialect_drift_probe.ipynb` - 100-prompt generation & 4-model T4 inference
* `Untitled5.ipynb` - Tag normalization & charts
* `probes_100.csv` - 100 Bosnian prompts (5 categories x 20)
* `dialect_drift_grading_flagged.xlsx` - All 400 outputs, tags, and notes
* [Bosnian_NLP_Report_TEMPLATE.pdf](Bosnian_NLP_Report_TEMPLATE.pdf) - Full technical report

## Credits
Adapted from [`permitt/superglue-hr`](https://huggingface.co/datasets/permitt/superglue-hr) and [`aps/super_glue`](https://huggingface.co/datasets/aps/super_glue):
* Wang et al. (2019), *SuperGLUE: A Stickier Benchmark for General-Purpose Language Understanding Systems* (NeurIPS 2019).
* Perović & Mihajlov (2026), *Serbian SuperGLUE: Towards an Evaluation Benchmark for South Slavic Language Models* (LoResLM 2026, ACL Anthology `2026.loreslm-1.30`).
* Perović et al. (2026), *BalkanBench SuperGLUE-HR* (`balkanbench.com`).
* Ljubešić & Lauc (2021), *BERTić - The Transformer Language Model for Bosnian, Croatian, Montenegrin and Serbian* (`CoRR abs/2104.09243`).
