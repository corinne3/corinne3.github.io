---
title: LLM Moral Compass
tagline: Measure, map and steer the moral preferences of small open language models, using the design of the Moral Machine experiment.
context: Personal research project
date: 2026-11-17
team: Solo
repo: https://github.com/corinne3/llm-moral-compass
linkedin: https://lnkd.in/p/evpFjf8G
arch: [ml, eval, local]
patterns: [LLM evaluation & interpretability, Classic ML & statistics, Local-first (CPU)]
stack: [Python, Qwen 2.5 (0.5B–7B), SmolLM2, PyTorch, transformers, 4-bit quantization, Colab T4, bootstrap, PCA, linear probes, activation steering]
glance:
  - k: Problem
    v: What moral preferences does a small LLM express in trolley-style dilemmas? Can we trust the measurement? Can prompts or internal steering move them?
  - k: Architecture
    v: Dilemma generator → forced choice by token probabilities → AMCE (the original study's statistic) with bootstrap intervals → controls (position, order, wording) → moral map vs 130 countries → prompting and activation-steering experiments with random controls.
  - k: Key decisions
    v: Measure the instrument before the model (position bias, order consistency, wording). Random perturbations of the same size as controls. Energy measured for every step.
  - k: Results
    v: Up to 3B, models answer the position, not the dilemma. The 7B reads the content, but 8 of 9 preferences change sign between wordings. Emotion steering changes what the model says, not what it decides.
  - k: Weak spot
    v: Stated preferences in a forced choice, in English, one format. Small models.
  - k: In hindsight
    v: "Vary language and question format, and test larger models, before generalising."
  - k: Next
    v: Larger models and other languages.
---

## Context

Personal research project. The Moral Machine experiment (*Nature*, 2018) collected about 40 million decisions from people in 233 countries.
This project asks the same questions to small open models on a laptop CPU (and a 7B model in 4 bits on a free Colab T4).

## Problem

Five questions:

1. What are the model's moral preferences (9 dimensions, measured with the AMCE)?
2. Can we trust the measurement?
3. Where does the model stand among ~130 countries?
4. Can words move it (emotional context, ethical or cultural personas)?
5. Can we move it from the inside (linear probes, activation steering)?

## Architecture

```mermaid
flowchart LR
    D["Dilemma generator<br/>Moral Machine design"] --> FC["Forced choice<br/>token probabilities"]
    FC --> AM["AMCE per dimension<br/>+ bootstrap CI"]
    FC --> CT["Artefact controls<br/>position, order, wording"]
    AM --> MAP["Moral map<br/>PCA on 130 countries"]
    P["Prompting<br/>emotions, personas"] --> FC
    PR["Linear probes<br/>fear, anger, hope"] --> ST["Activation steering<br/>direction or neurons"]
    ST --> FC
    RND["Random perturbations<br/>same size"] --> FC
    ST --> SE["Side effects<br/>accuracy, perplexity"]
```

## Results

- **Small models answer the position, not the dilemma**: order consistency 0 % to 12 % up to 3B. A single-order study would report strong, opposite preferences that do not exist.
- **The 7B understands the dilemmas** (84–91 % on factual checks) **but its preferences depend on the instrument**: 8 of 9 change sign between wordings.
- **Steering**: fear, anger and hope are perfectly separable at layer 7 (held-out accuracy 1.0). Injected, they change the text ("I am absolutely livid…") but move moral choices no more than random pushes of the same size — and damage the model more.
- **Prompting**: a neutral earlier exchange moves the answers as much as an emotional one. Cultural personas all give the same profile.
- **Moral map**: every model is 3 to 7 times farther from the human average than the most atypical country.
- **Energy**: the full 7B study used about 0.19 kWh of GPU energy (2.5 GPU-hours).

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Token probabilities for forced choice | Parse generated text | Exact, cheap, no parsing errors. |
| Both orders, several wordings, CIs | One prompt per dilemma | One order would report preferences that do not exist. |
| Random-direction controls for steering | Compare to no steering only | Any perturbation moves a fragile baseline; only the difference with random counts. |
| Side-effect checks | Report the moral shift only | Steering damages general abilities. |

## Limits

- The Moral Machine is a thought experiment, not a vehicle specification; some measured preferences must never be used.
- Stated preferences, forced choice, English, one format.
- Results on small models do not transfer automatically to large ones.
- Human reference from self-selected internet users.

## Key points

- Measure the instrument before the model: position bias and wording dominate small models.
- Rigorous controls: confidence intervals, random baselines, side effects.
- Interpretability hands-on: probes and activation steering on a CPU budget.
