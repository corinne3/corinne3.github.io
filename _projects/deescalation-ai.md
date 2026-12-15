---
title: De-escalation AI
tagline: Helping nurses spot early signs of aggression and train in verbal de-escalation. 100 % local, CPU only.
context: 'Personal project · preparation for Hackathon IA en Santé, challenge 2'
date: 2026-11-29
team: Solo
repo: https://github.com/corinne3/deescalation-ai
arch: [agents, rag, ml, eval, human, local]
patterns: [Trustworthy ML, Uncertainty (conformal), Fairness audit, Hybrid RAG, LLM agent simulation, Reinforcement learning, Local-first (CPU)]
stack: [DistilCamemBERT, TF-IDF, conformal prediction, SHAP, spaCy, CamemBERT-NER, faster-whisper, openSMILE, BM25, Ollama, Qwen 2.5, Q-learning, PPO, Streamlit]
glance:
  - k: Problem
    v: Pre-fill a validated 6-item violence risk checklist from nursing notes, say when unsure, and train staff in de-escalation.
  - k: Architecture
    v: Pseudonymisation first → 4 scoring models compared → calibration + conformal prediction + SHAP → 3-shift trend → app. Separately, an LLM patient simulator + coach with hybrid RAG on health-authority guidelines, and an RL agent.
  - k: Key decisions
    v: Decision support only, uncertainty routed to the clinician (90 % coverage guarantee). Privacy by design. EU AI Act — no emotion recognition of staff. Fairness measured.
  - k: Results
    v: macro-F1 0.86 [0.70–0.94]; 0 % high-risk patients missed in every group; 94 % of notes decidable without review; 0 % risk change on gender swap.
  - k: Weak spot
    v: Synthetic, homogeneous notes, so scores are likely optimistic. Confidence intervals overlap with the TF-IDF baseline.
  - k: In hindsight
    v: "Get more varied notes before fine-tuning: on homogeneous synthetic data, the TF-IDF baseline was not clearly beaten."
  - k: Next
    v: Test on more varied notes than the synthetic set, since homogeneous data makes the scores optimistic.
---

## Context

Preparation of challenge 2 of the Hackathon IA en Santé (Toulouse, 3–4 December 2026): *preventing aggression and risky interactions*.
Built solo, on an 8 GB laptop, CPU only, zero budget.

> Research prototype, trained on synthetic data only. Not a medical device. Decisions stay with the clinician.

## Problem

Aggression against care staff often has early signs in the notes.
The validated Brøset Violence Checklist (6 items) could be pre-filled from written or dictated notes — if the system says when it is unsure and never decides alone.
Staff also need a safe place to practise verbal de-escalation.

## Architecture

```mermaid
flowchart LR
    G["Controlled synthetic generation"] --> QC["Quality control<br/>rules, near-duplicates, LLM judge"]
    QC --> P
    T["Written note"] --> P["Pseudonymisation"]
    V["Dictation"] --> W["Whisper"] --> P
    P --> M["Checklist scoring<br/>4 models compared"]
    M --> C["Calibration + conformal + SHAP"]
    M --> TR["3-shift trend"]
    M --> EQ["Fairness audit"]
    S["LLM patient simulator"] <--> CO["Coach: guideline checklist"]
    RAG[("Hybrid RAG on<br/>health-authority guidelines")] --> CO
    RL["RL agent"] -.hint.-> S
    C --> APP["Streamlit app"]
    TR --> APP
    S --> APP
```

## Tech stack

| Module | Techniques |
| --- | --- |
| Detect | fine-tuned DistilCamemBERT, TF-IDF, LLM zero-shot with cited evidence |
| Know when unsure | split conformal prediction (☑ / ☐ / ❓ per item), isotonic calibration |
| Explain | SHAP (linear), occlusion (transformer) |
| Protect | regex + business rules + spaCy + CamemBERT-NER, leak rate measured |
| Audit | equalized odds, counterfactual fairness (gender, name) |
| Train | LLM agent with explicit state, hybrid RAG (BM25 + embeddings + RRF) |
| Voice | faster-whisper (int8), openSMILE eGeMAPS |
| RL | Q-learning, PPO, reward-hacking and sim-to-real experiments |

## Results (synthetic test set)

| | |
| --- | --- |
| Best model (fine-tuned DistilCamemBERT) | macro-F1 **0.86** [95 % CI 0.70–0.94] |
| High-risk patients missed | **0 %**, in every demographic group |
| False alarms on "no aggression" trap notes | **0 %** |
| Notes decidable without human review | **94 %** (conformal, α = 0.10) |
| Gender-swap counterfactual: risk level changed | **0 %** (vs 3 % for TF-IDF) |
| Identifier leak after pseudonymisation | 0–2 % |
| RL agent de-escalation rate (simulated) | 100 % (random policy: 3 %) |

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Conformal prediction with a "❓" answer | A single prediction | Uncertainty goes to the clinician, with a coverage guarantee. |
| Pseudonymise before any analysis | Analyse raw notes | The model never sees a name. |
| No emotion recognition of staff (opt-in research module only) | Voice emotion coaching | EU AI Act Art. 5(1)(f); coaching reports objective signals (pace, loudness, pitch). |
| Compare 4 models, keep baselines | Pick the transformer | Intervals overlap with TF-IDF: honest comparison. |
| Local inference (Ollama), optional free cloud key | Cloud API | No patient data leaves the machine. |

## Limits

- Synthetic notes are homogeneous (median cosine similarity 0.84): scores are likely optimistic.
- Confidence intervals overlap between the fine-tuned model and TF-IDF.
- Voice models trained on acted speech.

## Key points

- Trustworthy clinical AI: calibrated, uncertain when it should be, explained, audited for fairness.
- Privacy and EU AI Act by design.
- Full stack on CPU: NLP, conformal, RAG, voice, RL.
- Honest caveats stated next to the numbers.
