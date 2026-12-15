---
title: Packaging Plant Lakehouse
tagline: Joining shop-floor and business data on Databricks, then adding what a dashboard alone cannot do — multivariate SPC, an explainable scrap model, and questions in plain English.
context: Personal project
date: 2026-11-08
team: Solo
repo: https://github.com/corinne3/plant-ai-databricks
arch: [ml, data]
patterns: [Data platform, Classic ML & statistics, LLM in SQL, Natural-language BI]
stack: [Databricks Free Edition, Delta Lake, Unity Catalog, Lakeflow, MLflow, Genie, AI functions in SQL, PCA, Hotelling's T², EWMA, gradient boosting]
glance:
  - k: Problem
    v: Plants keep BI on business data and production data apart. The costly problems hide where the two meet.
  - k: Architecture
    v: Medallion lakehouse (bronze → silver → gold) joining customer orders, production orders, sheet rolls and material lots. SPC and a scrap model on top; Genie and AI functions in SQL for language.
  - k: Key decisions
    v: Statistics before AI. Data-quality expectations in the pipeline. Genie given business definitions before use.
  - k: Results
    v: Four planted problems found without being told where to look. Largest gain is a setpoint — ~30 t and ~€52k of material over 16 weeks. Scrap model test R² 0.91.
  - k: Weak spot
    v: Fictional plant, synthetic data (fixed seed).
  - k: In hindsight
    v: "Try the pipeline on real plant data: synthetic data with planted effects only proves the plumbing."
  - k: Next
    v: Same pipeline on real plant data.
---

## Context

Personal project on **Databricks Free Edition**. A fictional food-packaging plant: two sheet extrusion lines feeding four thermoforming lines, 16 weeks, raw material price +70 % in March. No real company data.

## Problem

BI dashboards show orders, prices and margins. Machines and quality checks live elsewhere.
Four problems are planted in the data. Can the pipeline find them without being told where to look?

## Architecture

```mermaid
flowchart LR
    CSV["9 CSV files"] --> B["Bronze<br/>raw Delta tables"]
    B --> S["Silver<br/>cleaned, joined<br/>order ↔ production order ↔ rolls ↔ material lot"]
    S --> G["Gold<br/>OEE, scrap, margin, delivery"]
    S --> SPC["Multivariate SPC<br/>PCA + Hotelling's T², EWMA, capability"]
    S --> ML["Scrap model<br/>gradient boosting, MLflow,<br/>registered in Unity Catalog"]
    S --> AIF["AI functions in SQL<br/>read customer claims"]
    G --> DASH["Dashboard + Genie<br/>questions in plain English"]
    LF["Lakeflow declarative pipeline<br/>+ data-quality expectations"] -.same flow.-> S
```

## Results

| Hidden problem | What finds it | Result |
| --- | --- | --- |
| Supplier C's recycled PET is irregular | PCA + T² on the 12-point thickness profile | 22 % of supplier C's rolls out of control, 0 % for A and B |
| A dryer runs cold on night shifts | T² on process settings | night shift out of control weeks 10–13, invisible on thickness |
| One line aims 8 % above spec | Capability (Cpk 0.54 vs 2.34) | **~30 t and ~€52k** of material over 16 weeks |
| Small batches on one line | OEE, stops Pareto | availability 0.66 vs 0.93; late orders only there |

- Customer claims read with `ai_classify`, `ai_extract`, `ai_query`: ~4 claims in 10 come from orders made with wet PET, which only 1 order in 6 used.
- The Lakeflow expectations flag the same 159 cold-dryer rolls that the T² chart found.
- Scrap model: test R² 0.91; drivers are sheet uniformity, viscosity, mould changes, moisture.

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Multivariate SPC on profiles and settings | Univariate charts | The cold dryer is invisible on thickness alone. |
| Expectations in the pipeline | Clean data by hand | Gauge dropouts dropped and cold rolls flagged automatically. |
| Four lines of instructions for Genie | Use Genie as is | It read 0.08 as 80 microns, picked a one-day week, and compared counts instead of rates. |
| Model tracked and registered (MLflow, Unity Catalog) | Notebook-only model | Reproducible, used in batch, lineage visible. |

## Limits

- Synthetic data; the planted effects are listed in the generator script.

## Key points

- "The largest gain is a setpoint, found by statistics on data the plant already has."
- Medallion architecture with quality expectations and lineage.
- LLMs where they help (claims in SQL, questions in English) — after definitions are given.
