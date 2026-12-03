---
author: baem1n
pubDatetime: 2026-12-03T18:00:00.000+09:00
title: "Raon, Gemma 4, Qwen3.8 — Eight Korean and Reasoning Benchmarks on the Same Items, Graded the Same Way"
description: "I evaluated KRAFTON Raon-1 mini (Q4, Q6, Q8), Gemma 4 31B and Qwen3.8-Flash-Next on in-house hardware with one harness and one fixed sample. Quantization made no statistically detectable difference, and model gaps were significant only on Korean knowledge, Korean math and GPQA. Most of Raon's GPQA shortfall against its official score came from thinking length."
tags:
  - benchmark
  - llm
  - local-llm
  - korean
  - llama-cpp
  - quantization
  - methodology
aiAssisted: true
articleType: TechArticle
proficiencyLevel: "advanced"
dependencies: "llama.cpp (KRAFTON fork for Raon), Python 3.12, math-verify, lm-eval, Docker"
---

> **TL;DR**: I ran three models (Raon in three quants) through eight benchmarks with **the same item files, the same prompts and the same grader**. ① The differences between Raon **Q4_K_M, Q6_K and Q8_0 were not significant on any of the eight** (paired McNemar test, p > 0.09). On a 24GB GPU, Q4 — which fits entirely on the GPU — is the right choice. ② Raon scored **significantly lower than Gemma 4 31B and Qwen3.8-Flash-Next on KMMLU, HRM8K-KSM and GPQA**, with no significant gap on the other five. ③ Raon's GPQA came out at 68–70% against an official 86.0, because **20% of the items did not finish thinking within 32,768 tokens**. On the items that finished it scored 87%, and doubling the budget to 65,536 with longer thinking lifted it to **79–81%**. ④ Gemma 4 31B thought the least (4.4K tokens on average for GPQA) and still came first on six of eight. One caveat up front: **every score is a single run per condition**, not an average over repeated runs.

## Table of contents

## What you'll get from this post

- A checklist of **what to hold fixed** when comparing local LLMs fairly.
- Real numbers on **how much the token limit moves scores** for thinking models.
- A way to tell **whether a score gap on a sampled benchmark is real** (paired tests).
- **Two sampling mistakes we made** and what they did to the results.

## Why I ran this

KRAFTON released Raon-1 mini (28.8B total, 4.3B active MoE) together with official GGUF files. When I started serving it on an in-house RTX 3090 box, two questions came up.

1. **How far down can I quantize?** Q8_0 (30.7GB) does not fit in 24GB, so some expert layers have to move to the CPU, which cuts generation speed by more than half. Q4_K_M (19.7GB) fits entirely on the GPU.
2. **How does it compare with what we already run?** The same office serves Gemma 4 31B (RTX 3090 ×2) and Qwen3.8-Flash-Next (AMD Ryzen AI MAX+ 395).

Running the full official benchmarks would take close to a month on a single 3090, so I **compared on a fixed sample first** and left the full evaluation for when a larger GPU arrives.

## Experiment design

### Principle: hold everything fixed except the model

| Held fixed | How |
|---|---|
| Items | One item file per benchmark, built once; every model answers the same file (checked by SHA256) |
| Prompt | No system prompt. Multiple choice ends with "write `정답: X` on the last line"; math ends with "put the answer in `\boxed{}`" |
| Grader | One script. Multiple choice: last `정답: X`. Math: `math-verify` equivalence. Code: run in an isolated container. IFEval: the official `lm-eval` scoring function |
| Thinking | On for all. Raon and Qwen get `reasoning_effort: high`; Gemma gets `enable_thinking` |
| Sampling | Each model card's recommended values (all temperature 1.0, top_p 0.95) |
| Token limit | `max_tokens` 32,768. Hitting it counts as **wrong**, and the truncation rate is recorded separately |

Using each vendor's recommended sampling was deliberate: I wanted to compare "each model used the way its maker recommends". On the other hand, I did not fix seeds, and **each condition was run once**. At temperature 1.0 the same item can get a different answer every time, so rerunning the same condition moves scores by ±1–2 points. Properly, each condition should be run n times and reported as a mean with a spread. One pass of eight benchmarks takes more than a day per model, so this round is a single run, and the comparisons below lean on **paired tests** instead.

### The eight benchmarks

| Benchmark | What it measures | Sample |
|---|---|---|
| KMMLU | Korean professional knowledge (45 subjects from national certification and professional exams) | 430 (10 per subject, 43 subjects) |
| CLIcK | Korean culture and language (CSAT Korean, Korean history, naturalization exam, etc.) | 300 of 1,995, random |
| HRM8K-KSM | Korean math reasoning (KMO, CSAT, teacher-certification math) | 200 of 1,428, random |
| IFEval | Format instruction following ("no commas, at least 300 words") | all 541 |
| HumanEval | Write a Python function → pass hidden tests | all 164 |
| MMLU-Pro | English general knowledge and reasoning (10 options) | 300 |
| MATH-500 | English competition math | 250 |
| GPQA Diamond | Graduate-level physics, chemistry and biology | all 198 |

I read them in three groups: Korean (3), practical skills (2) and English reasoning (3).

### Models and serving

| Model | Weights | Engine | Hardware | Concurrent requests |
|---|---|---|---|---|
| Raon-1 mini Q4_K_M | Official GGUF, 19.7GB | KRAFTON llama.cpp fork | RTX 3090 24GB, all on GPU | 8 |
| Raon-1 mini Q6_K | Official GGUF, 25.8GB | Same | 3090 + 5 expert layers on CPU | 4 |
| Raon-1 mini Q8_0 | Official GGUF, 30.7GB | Same | 3090 + 9 expert layers on CPU | 4 |
| Gemma 4 31B | Q8_0 GGUF | Upstream llama.cpp | RTX 3090 ×2 | 2 |
| Qwen3.8-Flash-Next | unsloth UD-IQ4_XS | Strata (MTP speculative decoding) | Ryzen AI MAX+ 395 | 3 |

Because the hardware differs, **speed comparison is out of scope**; this post looks at accuracy only. Upstream llama.cpp does not support Raon yet, so I built KRAFTON's fork separately.

### The harness in brief

The request body differs by only a few fields per profile.

```python
body = {"model": model, "messages": [{"role": "user", "content": prompt}],
        "max_tokens": 32768, "temperature": 1.0, "top_p": 0.95, "min_p": 0.0}
if profile == "raon":   # model card: presence 0 for math/code, 1.5 otherwise
    body.update(top_k=20, presence_penalty=pp, reasoning_effort="high")
elif profile == "gemma":
    body.update(top_k=64, chat_template_kwargs={"enable_thinking": True})
elif profile == "qwen":
    body.update(top_k=20, presence_penalty=0.0, reasoning_effort="high",
                chat_template_kwargs={"enable_thinking": True})
```

Results are written one line per item (JSONL). Each line keeps the gold answer, the extracted answer, correctness, `finish_reason`, the number of generated tokens and the full response, so I can **regrade without regenerating** when a grading rule changes, and an interrupted run resumes by skipping finished items. With more than a day per model, resuming was essential.

HumanEval code never runs on the host.

```bash
docker run --rm --network none --read-only --memory 512m --pids-limit 128 --cpus 1 \
  python:3.12-slim timeout 20 python -I /prog.py
```

## Results

| Benchmark | Raon Q4 | Raon Q6 | Raon Q8 | Gemma 4 31B | Qwen3.8-FN | Raon official |
|---|---|---|---|---|---|---|
| KMMLU (430/35,030) | 74.7 | 75.1 | 76.1 | **82.8** | 82.1 | – |
| CLIcK (300/1,995) | 84.7 | 85.3 | 87.7 | **91.0** | 89.0 | – |
| HRM8K-KSM (200/1,428) | 78.5 | 77.5 | 77.5 | **91.5** | 87.0 | – |
| IFEval (541/541, prompt strict) | 92.1 | 90.6 | 92.4 | **94.1** | 92.8 | – |
| HumanEval (164/164) | 96.3 | 98.2 | 98.8 | **99.4** | 96.3 | – |
| MMLU-Pro (300/12,032) † | 88.0 | 87.3 | 87.3 | **90.7** | 90.0 | 82.7 |
| MATH-500 (250/500, 160 unique) † | **88.0** | 85.6 | 84.8 | 84.4 | 87.2 | – |
| GPQA Diamond (198/198) | 68.2 | 69.7 | 69.7 | 85.9 | **89.4** | 86.0 |

(n/N) is items used / items in the original set. † marks a benchmark with a sampling defect (see "What we got wrong"). Usable for comparing models with each other, but not directly comparable to official scores.

### Are these gaps real? — paired tests

On sampled benchmarks a 3–4 point gap can easily be chance. Fortunately every model answered **the same items**, so I can count "only A correct / only B correct" per item and run an exact McNemar test.

| Benchmark | Q4 vs Q8 | Raon Q8 vs Gemma | Raon Q8 vs Qwen | Gemma vs Qwen |
|---|---|---|---|---|
| KMMLU | 27 / 33, p=0.52 | 20 / 49, **p=0.001** | 23 / 49, **p=0.003** | 30 / 27, p=0.79 |
| CLIcK | 7 / 16, p=0.09 | 10 / 20, p=0.10 | 12 / 16, p=0.57 | 17 / 11, p=0.35 |
| HRM8K-KSM | 12 / 10, p=0.83 | 1 / 29, **p<0.001** | 7 / 26, **p=0.001** | 14 / 5, p=0.06 |
| IFEval | 16 / 18, p=0.86 | 17 / 26, p=0.22 | 18 / 20, p=0.87 | 26 / 19, p=0.37 |
| HumanEval | 0 / 4, p=0.13 | 0 / 1, p=1.00 | 5 / 1, p=0.22 | 5 / 0, p=0.06 |
| MMLU-Pro | 8 / 6, p=0.79 | 8 / 18, p=0.08 | 6 / 14, p=0.12 | 6 / 4, p=0.75 |
| MATH-500 | 13 / 5, p=0.10 | 18 / 17, p=1.00 | 4 / 10, p=0.18 | 12 / 19, p=0.28 |
| GPQA | 14 / 17, p=0.72 | 7 / 39, **p<0.001** | 3 / 42, **p<0.001** | 7 / 14, p=0.19 |

(items only the first model got right / items only the second got right, two-sided p)

Reading it is simple.

- **Quantization**: no benchmark shows p < 0.05 between Q4 and Q8, and the same holds for Q6 vs Q8 and Q4 vs Q6. The KL divergence I measured before serving (against Q8, on Korean Wikipedia) was also small: 0.005 for Q6 and 0.011 for Q4. **On a single 3090, use Q4_K_M.** It fits entirely on the GPU and generates at about 134 t/s, more than twice Q8 with experts offloaded to the CPU (about 61 t/s).
- **Raon vs the others**: the significant gaps are only **KMMLU, HRM8K-KSM and GPQA**. On CLIcK, IFEval, HumanEval, MMLU-Pro and MATH-500 the sample size cannot separate them.
- **Gemma vs Qwen**: no significant difference on any benchmark.

## What's behind Raon's 68% on GPQA: thinking length

Raon's GPQA came out 16–18 points below its official 86.0, so at first I suspected the prompt or the grader. Opening the responses showed a simple cause.

| Model | Avg. generated tokens on GPQA | Truncated at 32,768 |
|---|---|---|
| Raon Q4 | 14,004 | **21.2%** |
| Raon Q8 | 13,610 | **20.2%** |
| Qwen3.8-FN | 10,382 | 0% |
| Gemma 4 31B | 4,393 | 0% |

On one item in five, Raon **did not finish thinking within 32,768 tokens**. A truncated response has no answer line, so it counts as wrong. On the items that finished, Q8 got 138/158 = **87.3%** and Q4 135/156 = **86.5%**, almost exactly the official score. HRM8K-KSM was also 12–14% truncated, and about 88–90% on the items that finished.

That "finished items only" number should not be taken at face value, though. Harder items make the model think longer and get truncated, so dropping truncated items skews toward the easy ones. The fair number is the score that includes answering within the budget, which is the 68–70% in the table. **With the same 32K budget, Qwen finished every item and Gemma finished in a third of the length.**

So does a bigger thinking budget close the gap to the official score? I reran GPQA on Raon Q4 with the limit raised to 65,536, varying the thinking length (`reasoning_effort`) and the presence penalty.

| Thinking length | Presence | Limit | Accuracy | Truncated | Avg. tokens |
|---|---|---|---|---|---|
| high (baseline) | 1.5 | 32,768 | 68.2 | 21.2% | 14,004 |
| max | 0 | 65,536 | 79.8 | 7.6% | 21,219 |
| max | 1.5 | 65,536 | 79.8 | 9.1% | 19,697 |
| xhigh | 0 | 65,536 | **81.3** | 8.1% | 17,961 |
| xhigh | 1.5 | 65,536 | 78.8 | 8.1% | 19,628 |

- Doubling the limit lifted the score **from 68 to 79–81, a gain of 11–13 points**. Most of the baseline shortfall was the thinking budget.
- Even at 65K about 8% of items were still truncated, leaving it **about 5 points short of the official 86.0**. On items that finished, accuracy is 86–88%. The official evaluation appears to use a larger budget than this.
- Presence 0 vs 1.5 and max vs xhigh differ by 2.5 points at most, which a single run over 198 items cannot separate. **The limit mattered more than the thinking-length setting.**

I'm running the same sweep on MMLU-Pro and will add it to this post when it finishes.

KMMLU, by contrast, was truncated at 0.5% or less, so this explanation does not apply there. **The 6–7 point gap on Korean professional knowledge is a real capability gap**, not thinking length.

## What we got wrong

While writing this up I reopened the sample files and found two defects. Both files had been reused from an experiment a few months earlier.

**1. The MMLU-Pro sample contained only 5 of its 14 categories.** The original set is sorted by category, and the sampler read five contiguous 100-item windows at random offsets and drew from those. The result: math 104, psychology 60, economics 59, computer science 59, physics 18. That skew is also the likely reason Raon's 88.0% came out above its official 82.7%.

**2. The MATH-500 sample had only 160 unique problems among its 250 items.** The windows overlapped and nothing removed duplicates, so some problems appear up to four times. Rescoring Raon Q4 on the 160 unique problems gives 87.3%, not far off, but duplicates make confidence intervals look narrower than they are.

Two lessons. **A "random sample" isn't random until you've checked how the source is ordered.** And **print the distribution and duplicate count of a sample file when you create it, and keep that output.** The next full evaluation will use stratified sampling by category.

Other known limitations:

- English benchmarks also got the Korean instruction ("write `정답: X` on the last line"), which differs from the official evaluation prompts.
- **Each condition was run once**, without fixed seeds. A paired test only looks at differences on the same items between two models; it does not capture how much a single model varies from run to run. The next full evaluation will run each condition several times and report the mean and standard deviation.
- Qwen was measured with MTP speculative decoding on.
- The hardware differs, so speed was not compared.

## Summary

| Question | Answer |
|---|---|
| Is Q4 enough for Raon? | **Yes.** No significant difference from Q8 on all eight, and more than twice the speed on 24GB |
| Where is Raon weaker than Gemma 4 31B and Qwen3.8? | Korean professional knowledge (KMMLU), Korean math (HRM8K-KSM), science reasoning (GPQA) |
| Is the GPQA gap about capability? | Mostly **thinking length**. 20% doesn't finish at 32K; at 65K it rises to 79–81 |
| How much should I trust these numbers? | One run per condition. I treat only gaps with p < 0.01 in the paired test as solid |
| Which one as the default? | If Korean work and short responses matter, Gemma 4 31B. It thinks briefly and was first on six benchmarks |

A benchmark score is ultimately a function of the budget and prompt it was measured with. The same model scored 68% at 32K and 81% at 65K. When quoting a number, I think the conditions belong right next to it.
