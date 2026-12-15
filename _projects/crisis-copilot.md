---
title: Crisis Copilot
tagline: Dispatching power-grid repair crews after a storm. Frugal AI around a deterministic optimisation core.
context: 'Hackathon + rewrite · Hackathon IA for Impact (La Mêlée, Toulouse), Enedis challenge, then my rewrite (V2, V3)'
date: 2026-10-10
team: Hackathon team; this repository is my rewrite
repo: https://github.com/corinne3/crisis-copilot
linkedin: https://lnkd.in/p/ex2vDuzB
arch: [grounded, deterministic, ml, eval, human, local]
patterns: [Optimisation core, Small local LLM, Grounded generation, Human in the loop, Simulation]
stack: [Python, scikit-learn, SciPy (Hungarian), Ollama, Phi-4-mini, Streamlit, pandas, Parquet, pytest]
glance:
  - k: Problem
    v: After a storm, send 63 crews from 18 sites to hundreds of incidents. Minimise customers × hours without power, sensitive customers first, strict shift rules.
  - k: Architecture
    v: A decision core with **no AI** (WSPT score + Hungarian assignment + shift rules). Four small AI bricks around it, each measured against a no-AI baseline. The manager accepts, refuses or forces.
  - k: Key decisions
    v: AI only where rules can't do the job. One small local LLM (Phi-4-mini, CPU). Every LLM output checked; a "number guard" rejects any number not in the source.
  - k: Results
    v: 100 simulated crises. −11 % customer-hours vs first-come baseline, p90 wait of sensitive customers halved (13.5 h → 6.6 h), 0 shift-rule violations.
  - k: Weak spot
    v: Synthetic data, straight-line travel, nominal repair durations. Learning loop shown with a simulated manager.
  - k: In hindsight
    v: "Use real road travel times and add the safety margin for uncertain repairs earlier."
  - k: Next
    v: Real network topology and road data, weather-based forecast at D-1, real field messages and manager decisions.
---

## Context

Hackathon IA for Impact 2026, La Mêlée, Toulouse, 9–10 October 2026. Enedis challenge.
This repository is a clean English rewrite of my part of the hackathon work (V1), extended with workforce realism (V2) and four frugal-AI bricks (V3).

## Problem

A storm cuts power across three French departments (Ariège, Haute-Garonne, Gers).
63 repair crews from 18 sites must be sent one incident at a time.
Goal: minimise the sum of customers × hours without power, serve sensitive customers first (health, care homes), and never break safety rules (12 h shifts, 11 h rest).
Every decision must be explainable.

Data: synthetic files provided by Enedis, 100 simulated crises, 15,676 incidents (not in the repository).

## Architecture

```mermaid
flowchart LR
    F["① Predict<br/>gradient boosting on first reports"] --> D
    FR["② Understand field reports<br/>local LLM → JSON + strict checks<br/>keyword fallback"] --> D
    D["Decide (no AI)<br/>WSPT score + Hungarian assignment<br/>+ shift rules"] --> E["Explain<br/>factor contributions, best alternative,<br/>exact cost (templates)"]
    E --> H{"Crisis manager<br/>accept / refuse / force"}
    H --> LOG[("Decision log")]
    LOG --> L["④ Learn<br/>conditional logit on overrides<br/>+ validation gate + expert approval"]
    L -.new weights.-> D
    W["③ What-if<br/>LLM translates question → parameters"] --> SIM["Discrete-event simulator<br/>shifts, rest, fatigue, Monte Carlo"]
```

- **The decision core has no AI.** It is fast, exact and auditable. The app keeps working if the LLM is switched off.
- **One small local model** (Phi-4-mini, 3.8B, MIT licence, via Ollama, ~2.5 GB) is shared by every AI brick.
- **Every LLM output is checked**: JSON schema, known ids, plausible ranges, and a number guard.
- **Every parameter in one config file**; learned weights are versioned and need expert approval.

## Tech stack

| Layer | Tools |
| --- | --- |
| Optimisation | WSPT scoring, Hungarian assignment (SciPy), discrete-event simulator |
| ML | scikit-learn gradient boosting (forecast), conditional logit (learning loop) |
| LLM | Phi-4-mini via Ollama, CPU only, JSON mode, timeouts, usage meter |
| App | Streamlit (home + 7 pages) |
| Data & quality | pandas, Parquet, pytest, ruff |

## Results

100 crises, nominal simulation:

| Strategy | Customer-hours (mean) | Sensitive customers, p90 wait | Restored < 4 h |
| --- | ---: | ---: | ---: |
| R1: first come, nearest crew | 154,428 | 13.5 h | 14.3 % |
| R2: most customers first | 130,653 | 14.0 h | 17.0 % |
| **WSPT + Hungarian** | **128,672** | **6.6 h** | **20.8 %** |

- **Workforce realism**: with fatigue, smart meal breaks and a 2-group rotation cut the p90 wait of sensitive customers from 8.4 h to 2.8 h (crises 1–20).
- **① Forecast** at H+1: error −15 % to −40 % vs naive extrapolation.
- **② Field reports**: fully understood 25 % with keyword rules → 83 % with Phi-4-mini, ~9 s per message on CPU.
- **③ What-if**: 5/5 questions translated correctly once cross-checked with rules. The LLM alone once inverted "10 % slower"; the cross-check caught it.
- **④ Learning loop**: recovers the hidden weights of a simulated manager (α 10 → 10.3, β 0.5 → 0.49); agreement 65 % → 72 %.

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Deterministic optimisation for the decision | An LLM or agent that decides | Exact, fast, auditable, and it works without the LLM. |
| AI only in four bricks, each with a no-AI baseline | "AI everywhere" | Each brick must prove it beats a rule. |
| One small local model on CPU | A large cloud model | Critical infrastructure data stays in-house; no GPU, no paid API. |
| Number guard on LLM text | Trust the LLM's wording | A sentence with a number not in the source is rejected. |
| Learned weights go through a validation gate and an expert | Auto-update from overrides | The manager keeps control of priorities. |

## Limits

- Synthetic data; straight-line travel × 1.3; nominal repair durations; one crew per incident.
- Fatigue and break effects are assumptions (sensitivity curves in the app).
- Under Monte Carlo uncertainty, shift overruns can appear; a safety margin is the next step.
- The learning loop is shown with a simulated manager.

## Next steps

- Forecast before the first incident: weather forecasts crossed with network vulnerability, at D-1.
- Real repair durations, real road network, remote switching in the network topology.
- Crew skills and equipment, real shift plans.
- Real field messages and real manager decisions for bricks ② and ④.

## Key points

- "The tool recommends, the manager decides."
- Deterministic core, AI at the edges, each AI brick measured against a baseline.
- Small local LLM with hard output checks (schema, ids, ranges, number guard).
- Sensitive customers' p90 wait halved with 0 safety violations.
