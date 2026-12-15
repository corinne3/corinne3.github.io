---
title: Quartier Flex
tagline: Demand response for a district (connected appliances, second-life EV batteries, solar). Does the AI that steers it save more than it consumes?
context: Hackathon · Aclimakathon 2026, challenge #4
date: 2026-10-01
team: Team project
role: AI design and development.
award: Participants' Choice Award, Aclimakathon 2026
repo: https://github.com/corinne3/quartier-flex-en
linkedin: https://lnkd.in/p/e8uQAfgu
arch: [agents, deterministic, ml, eval, local]
patterns: [Optimisation core, Agent + tools, Classic ML & statistics, AI energy measurement]
stack: [Python, pandas, NumPy, scikit-learn, SciPy (HiGHS), Pydantic, Ollama, Qwen 2.5, Streamlit, matplotlib]
glance:
  - k: Problem
    v: The grid operator asks a district to shed load at peak hours. An aggregator must share the effort between homes, batteries and solar, without hurting comfort.
  - k: Architecture
    v: 11 modules (weather, solar, batteries, usage, appliances, grid…) feed an aggregator with three levels — rules, a linear optimiser, an LLM agent. The AI's own energy is measured.
  - k: Key decisions
    v: Compare every AI option with the best rule. Call the LLM agent only at the strategic level (8 times a week), never every 15 minutes.
  - k: Results
    v: The optimiser beats the best rule by +€75/week, rebound ÷ 6.5, no added discomfort, for < 1 mWh of compute. The LLM agent uses ~330× more energy for a slightly worse result.
  - k: Weak spot
    v: Simulated homes. CO₂ gain underestimated (average, not marginal, grid intensity).
  - k: In hindsight
    v: "Use marginal grid intensity for CO₂ from the start."
  - k: Next
    v: Real household data; marginal CO₂ intensity.
---

## Context

Aclimakathon 2026, challenge #4. Team project, 🏆 Participants' Choice Award.
It follows two earlier projects of mine on self-consumption and AI net balance.

## Problem

On very cold days, RTE (the French transmission system operator) asks for consumption to be shed at peak hours (6–8 pm).
RTE activates an aggregator, which shares out the effort between:

- **sheddable groups**: occupant type × connected appliance (heating cut 30 min max, water heater, delayed EV charging);
- **second-life EV batteries**, whose state is reported to RTE;
- **solar panels** and the grid (Tempo tariff).

The challenge question: *does the AI consume more than it saves?*

## Architecture

```mermaid
flowchart LR
    RTE["RTE<br/>requests X kW, 6-8 pm"] --> AG["Aggregator<br/>rules · linear optimiser · LLM agent"]
    AG -- "declared flexibility<br/>+ battery state" --> RTE
    M["Weather"] --> S["Solar"]
    U["Usage<br/>occupant types"] --> A["Connected appliances<br/>learned thermal model"]
    A --> AG
    S --> AG
    B["Second-life batteries<br/>SOC, SOH, BMS"] --> AG
    R["Grid<br/>Tempo, CO₂, stress days"] --> AG
    AG --> BI["Net AI balance<br/>€, comfort, rebound, CO₂"]
    ME["Measurement<br/>AI compute energy"] --> BI
```

- Each of the 11 modules has its own demo command, tests and doc.
- Real weather (Open-Meteo) and grid data (RTE éCO2mix); simulated homes and batteries, always flagged.

## Tech stack

| Where | Technique |
| --- | --- |
| Appliances | system identification (regression): insulation and thermal inertia of each home |
| Demand response | forecast of the district's flexibility |
| Aggregator | "shadow homes" + linear optimisation (HiGHS) |
| Aggregator | LLM agent (Ollama, Qwen 2.5) with a tool, Pydantic-validated output, budget, safe fallback |
| Solar, usage, batteries | gradient boosting, k-means, robust regression |

100 % CPU, 100 % open source.

## Results

Week of 15–21 January 2024, 60 homes, 8 RTE requests:

| | Cut everything | Prepared round-robin (best rule) | AI optimiser | LLM agent |
| --- | --- | --- | --- | --- |
| Delivered | 58 % | 91 % | 89 % | 87 % |
| Rebound | 633 kWh | 460 kWh | 70 kWh | 61 kWh |
| Added discomfort | +239 °C·h | +70 °C·h | −33 °C·h | −37 °C·h |
| Profit | €38 | €279 | €354 | €344 |
| AI compute energy | ~0 | ~0 | 0.72 mWh | 238 mWh |
| Net AI gain vs best rule | | reference | +€74.76 | +€64.30 |

- **The sober optimiser wins.**
- **Prompt language matters**: in the French version, the same agent needed 18 calls (1,242 mWh) instead of 8, because of retries after malformed answers. One run each: an observation, not a benchmark.

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Linear optimiser for the 15-minute decisions | LLM agent at every step | Better result for ~330× less energy. |
| LLM agent only the day before (8 calls a week) | No LLM at all | Acceptable at strategic level; it handles open requests. |
| Measure the AI's own energy | Ignore compute cost | It is the challenge question. |
| Validated output, budget and safe fallback for the agent | Free-form agent | A malformed answer must not break the dispatch. |

## Limits

- Homes, appliances and batteries are simulated (personal data is not public).
- Stress days approximated from national consumption.
- CO₂ gain underestimated (average grid intensity, not marginal).

## Key points

- "Does the AI save more than it consumes?" answered with numbers.
- Optimiser > LLM agent for operational decisions; the agent only where it adds value.
- Every AI option compared with the best rule-based baseline.
