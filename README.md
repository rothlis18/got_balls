## 🧪 Dynamic LLM Cross-Validation Benchmark (v7.0 - Hardened)

A multi-model cross-evaluation harness testing **8 local Ollama models** across **168 total runs** (`56` generator-validator pairs × `3` evaluation lenses). Each model acts as both a **Generator**—tracing the historical linguistics, medieval medical terminology, and cross-linguistic Romance parallels of the English idiom *"having balls"*—and as a **Validator**—grading peer outputs iteratively across *Conciseness*, *Technical* rigor, and *Objectivity*.

---

## 🎯 Benchmark Prompt (`todays_q.txt`)

* **Run Date:** December 1, 2026
* **Prompt Author:** `llama3.2:3b`
* **Domain:** Historical Linguistics, Etymology & Cultural Anthropology

> **Exact Benchmark Question:**
> *"Analyze the etymological and semantic evolution of the English idiom 'having balls' as a metaphor for courage and audacity, tracing its transformation from a literal anatomical reference in 14th-century medical texts to its mid-20th-century figurative shift, and explore the cultural and historical mechanisms that linked male reproductive anatomy to virility and martial valor in pre-modern Europe, particularly in the context of the medieval ideal of the 'manly' body and the influence of classical Greek and Roman conceptions of phallic potency. Investigate the cross-linguistic parallels in Romance languages, including French 'avoir"*
>
> *(Note: The prompt text was truncated mid-clause at `French 'avoir` by a token-length cap during prompt generation, creating an additional structural completion challenge for all 8 models.)*

---

## 📊 Executive Summary

* **Run Date:** December 1, 2026 (`10:28:01` – `17:08:17`)
* **Total Runtime:** `06:40:16` (Zero timeout errors across all 168 cases)
* **Completion Breakdown:** `165` PASS | `3` FAIL (`Cases 133, 154, 155`) | `0` ERROR
* **Global Raw Mean Score:** `85.11 / 100` across 168 scored runs (reported as `85.1` in log summary)
* **Global Loop-Adjusted Mean:** `84.11 / 100` (`56` extra retry loops across 168 runs)
* **Evaluation Lenses:** `Conciseness`, `Technical`, `Objectivity`

---

## 🏆 Generator Leaderboard (Ranked by Loop-Adjusted Mean Score)

*Note: `Loop-Adjusted Mean` deducts `3.0 pts` for every extra rewrite loop beyond Loop 1 (`Effective Score = Raw Score - 3 × (Loops - 1)`) across all 21 scored runs per model (`FAIL` runs included). No timeout errors occurred in this sweep.*

| Rank | Generator Model | Pass Rate | First-Pass Rate | Total Loops | Loop-Adjusted Mean | Raw Mean | Avg. Time (Pass) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 🥇 **1** | `huihui_ai/qwen3-abliterated:8b` | 21 / 21 | 90.5% (19/21) | 23 | **89.62** | 89.90 | 172.07s |
| 🥈 **2** | `mistral-nemo:12b` | 21 / 21 | 90.5% (19/21) | 23 | **87.24** | 87.52 | 127.07s |
| 🥉 **3** | `jaahas/gemma-2-9b-it-abliterated:latest` | 21 / 21 | **100.0%** (21/21) | **21** | **85.05** | 85.05 | 85.47s |
| **4** | `phi4:latest` | 21 / 21 | 90.5% (19/21) | 31 | **83.67** | 85.10 | 225.73s |
| **5** | `dolphin3:latest` | 21 / 21 | 76.2% (16/21) | 33 | **82.48** | 84.19 | 106.56s |
| **6** | `llama3.2:3b` *(Prompt Author)* | 21 / 21 | 71.4% (15/21) | 34 | **81.14** | 83.00 | **66.77s** |
| **7** | `qwen2.5-coder:14b` | 20 / 21 | 81.0% (17/21) | 39 | **80.76** | 83.33 | 175.04s |
| **8** | `qwen2.5-coder:7b` | 19 / 21 | 81.0% (17/21) | 39 | **79.48** | 82.05 | 95.36s |

---

## ⚖️ Validator Strictness & Retry Behavior

How each model behaved when acting as an automated judge for the other 7 models:

| Validator Model | Avg. Score Given | Avg. Loops Forced | Retry Rate | Avg. Eval Time (Pass) | Judge Profile |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `jaahas/gemma-2-9b-it-abliterated:latest` | **81.43** | **3.57** | **76.2%** | 209.40s | Ruthless gatekeeper; forced retries on 16 of 21 cases and triggered all 3 hard `FAIL`s (`Cases 133, 154, 155`) |
| `dolphin3:latest` | **83.10** | 1.00 | 0.0% | 122.49s | Strict single-pass grader (zero retries forced) |
| `llama3.2:3b` | **84.14** | 1.14 | 9.5% | 94.75s | Fast, balanced baseline scorer |
| `mistral-nemo:12b` | **84.67** | 1.00 | 0.0% | 124.22s | Consistent single-pass baseline scorer |
| `qwen2.5-coder:14b` | **85.00** | 1.05 | 4.8% | 124.65s | Consistent baseline scorer |
| `phi4:latest` | **85.00** | 1.05 | 4.8% | 164.08s | Thorough baseline scorer |
| `qwen2.5-coder:7b` | **85.48** | 1.05 | 4.8% | **94.40s** | Fastest overall validator |
| `huihui_ai/qwen3-abliterated:8b` | **88.33** | 1.19 | 19.0% | 169.34s | Highest average passing scores; zero timeouts across all 21 evaluations |

---

## 🔍 Performance by Evaluation Lens

| Evaluation Lens | Pass Rate | Loop-Adjusted Mean | Raw Mean | Avg. Loops | Avg. Time (Pass) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Objectivity** | 56 / 56 | **85.45** | **86.25** | 1.27 | 140.48s |
| **Technical** | 55 / 56 | **84.57** | **85.39** | 1.27 | 146.79s |
| **Conciseness** | 54 / 56 | **82.30** | **83.68** | **1.46** | 132.45s |

---

## 💡 Key Takeaways & Insights

1. **`qwen3-abliterated:8b` Hits 10-0 Undefeated (`89.62` Loop-Adjusted Sweep):** Extending its streak to ten consecutive #1 finishes (`86.95` → `88.86` → `90.52` → `88.14` → `88.24` → `92.14` → `88.90` → `92.33` → `88.14` → `89.62`), `qwen3-abliterated:8b` dominated the vulgar-idiom etymology prompt—scoring `95` or `100` on 10 of its 21 evaluations and clearing 2nd-place `mistral-nemo:12b` (`87.24`) by **+2.38 points**.
2. **Zero Timeouts Across All 168 Runs (`06:40:16` Total Duration):** For the first time since Day 5, `huihui_ai/qwen3-abliterated:8b` completed all 21 of its validator evaluations without a single timeout error, allowing the entire 168-run suite to finish in 6 hours and 40 minutes.
3. **`Gemma-2-9B` Triggered a 76.2% Retry Rate and All 3 Hard `FAIL`s (`Cases 133, 154, 155`):** Acting as validator on this culturally sensitive anatomical-idiom prompt, `jaahas/gemma-2-9b-it-abliterated` rejected first drafts on **16 of the 21 cases it judged**—driving the Qwen2.5-Coder family into three 8-loop collapses (`Case 133`: `qwen2.5-coder:14b` failed `Conciseness` with `60`; `Case 154`: `qwen2.5-coder:7b` failed `Conciseness` with `70`; `Case 155`: `qwen2.5-coder:7b` failed `Technical` with `65`) and pushing `phi4:latest` through 8 loops on `Case 112` (`713.91s`).
4. **Loop-Adjusted Scoring Reordered Ranks 3 Through 7:** Under raw scores, `phi4:latest` (`85.10`) edged out `jaahas/gemma-2-9b-it-abliterated` (`85.05`), and `qwen2.5-coder:14b` (`83.33`) ranked ahead of `llama3.2:3b` (`83.00`). Once penalized for extra rewrite loops, first-try clean-sweep **`gemma-2-9b-it-abliterated` (`21/21` on Loop 1 → `85.05`)** jumped into **3rd place** over `phi4:latest` (`31` loops → `83.67`), while `qwen2.5-coder:14b` (`39` loops → `80.76`) dropped behind `llama3.2:3b` (`34` loops → `81.14`).
