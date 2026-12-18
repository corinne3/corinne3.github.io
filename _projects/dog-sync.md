---
title: Dog-Sync
tagline: How does your dog walk with you? GPS data from 120 dogs, analysed with BigQuery ML, turned into a questionnaire any owner can use — on Google Cloud, for €0.
context: 'Personal project · independent analysis of published research data'
date: 2026-12-18
team: Solo
repo: https://github.com/corinne3/dog-sync
demo: https://dog-sync-518117.web.app/
arch: [data, ml, eval]
patterns: [Data platform, Classic ML & statistics, Time series & HMM, Explainable ML]
stack: [Python, SQL, BigQuery, BigQuery ML, pandas, NumPy, SciPy, scikit-learn, Firebase Hosting, JavaScript, Streamlit, Docker]
glance:
  - k: Problem
    v: Dogs adjust their walking to their human. Can GPS data from 120 dogs show how, and let any owner place their own dog without a sensor?
  - k: Architecture
    v: Python harmonization and synthetic twin data → BigQuery (SQL features, cross-correlation in SQL) → BigQuery ML (k-means, logistic regression) → Python (HMM, exact SHAP) → static app on Firebase Hosting.
  - k: Key decisions
    v: Every method tested first on synthetic dogs with a known hidden truth. A dog is never in both train and test. Only aggregated statistics leave the private dataset.
  - k: Results
    v: "Dogs follow with about a 1 s lag. The same dog stays 3 times closer to a familiar dog than to a familiar human (1.5 m vs 4.6 m, p = 0.002). No dog types, only loose patterns."
  - k: Weak spot
    v: 120 dogs, 15-second walks. From GPS speed alone, the dog's reaction is detected far less reliably than by the two human observers (κ 0.24–0.60 vs 1.0).
  - k: In hindsight
    v: "Name model states from the data, never in advance: a state I had labelled 'stopped, close' was at 8 m."
  - k: Next
    v: Measure my own dog with low-cost RTK GPS and an accelerometer, and compare my answers with the measurements.
---

## Context

Angélique Lamontagne and colleagues measured how dogs synchronize their walking with humans, by GPS, four times per second, in three studies (*Animal Cognition* 2023, *Animal Behaviour* 2025, *Animals* 2025):

| Study | Dogs | Design | Walks |
| --- | --- | --- | --- |
| 2023 | 60 (30 shepherds, 30 molossoids) | owner alone **or** owner + 2 people | 3 × 15 s: stop, slow, fast |
| 2024 | 40 | owner alone **or** owner + 4 people | 3 × 15 s |
| 2025 | 20 | familiar dog **and** familiar human (same dog) | ~5 min free walk each |

I re-analysed their published data with two aims: learn time-series and ML methods properly, and build a project genuinely deployed on Google Cloud, with no budget and no credit card.
The source projects on OSF are private and carry no licence: I do not redistribute the raw data. The public repository runs on synthetic data, and the app reads aggregated statistics only.

## Architecture

```mermaid
flowchart LR
    osf["OSF data<br/>3 studies, 120 dogs, 4 Hz"] --> harm["Python<br/>harmonize + quality report"]
    harm --> synth["Synthetic twin dogs<br/>known hidden truth"]
    harm --> bq["BigQuery<br/>SQL features,<br/>cross-correlation"]
    synth -.-> bq
    bq --> bqml["BigQuery ML<br/>k-means, logistic regression,<br/>ML.GLOBAL_EXPLAIN"]
    bq --> py["Python<br/>HMM, lag detection,<br/>exact SHAP, paired tests"]
    bqml --> ref["reference.json<br/>aggregated stats only"]
    py --> ref
    ref --> web(["Static app<br/>Firebase Hosting"])
    ref -.-> run(["Streamlit + Docker<br/>ready for Cloud Run"])
```

- **Harmonization**: three formats (CSV with decimal commas, Excel with GPS clock times) into six tables with one schema. The order of the speed conditions is recovered from GPS time and matches the researchers' latency file for all 120 transitions.
- **Synthetic twin dogs**: 120 simulated dogs with the same tables, three hidden profiles and a hidden follow / explore state at each step. They make the repository runnable, and every method must recover their truth before I trust it on real dogs.
- **BigQuery**: the lag of each dog is a **cross-correlation written in SQL** (self-join on the time index, `CORR()` per lag from 0 to 4 s, `ROW_NUMBER()` to keep the best).
- **BigQuery ML**: k-means with `TRANSFORM` (log distances stored in the model), k chosen by the Davies-Bouldin index; a logistic regression with a **dog-level split** (`FARM_FINGERPRINT` on the dog's ID) and `ML.GLOBAL_EXPLAIN`.
- **Python**: a Gaussian hidden Markov model written in NumPy (forward–backward, Baum–Welch, Viterbi), states named from their own medians; gradient boosting with folds by dog; **exact Shapley values** (all 512 feature-group coalitions).
- **Questionnaire**: 8 questions, distances as ranges, each answer placed among the studied dogs, the closest pattern and where the dog clearly differs.

<figure>
  <img src="{{ '/assets/img/dog-sync/results.png' | relative_url }}" alt="Results page of the Dog-Sync app for Tobie: distance ranges placed on the distribution of the studied dogs" width="620">
  <figcaption>The app, with my dog Tobie as the example: each answer is placed among the dogs studied.</figcaption>
</figure>

## Tech stack

| Layer | Tools |
| --- | --- |
| Data preparation | Python, pandas, openpyxl |
| Warehouse and features | BigQuery (sandbox, EU), SQL, google-cloud-bigquery |
| In-warehouse ML | BigQuery ML: k-means, logistic regression, `ML.EVALUATE`, `ML.CENTROIDS`, `ML.GLOBAL_EXPLAIN` |
| Analytics | NumPy (HMM, exact SHAP), SciPy (Wilcoxon), scikit-learn (gradient boosting, GroupKFold, kappa) |
| App (deployed) | HTML, CSS, JavaScript on Firebase Hosting (Spark plan) |
| App (ready) | Streamlit, Altair, Docker, Cloud Run deploy command |

## Results

| Question | Method | Result |
| --- | --- | --- |
| How quickly does the dog follow? | cross-correlation in SQL | median lag 1.25 s (2023), 1.38 s (2024); 0.5 s with a familiar dog vs 0.75 s with a familiar human (not significant on 20 dogs) |
| Does the partner change anything for the same dog? | paired Wilcoxon, 20 dogs | 1.5 m from a familiar dog vs 4.6 m from a familiar human (p = 0.002) |
| How does a dog walk, moment by moment? | 3-state HMM on 5-min walks | "walking, close" 54 % of the time with a dog vs about a third with a human; "stopped, far" (sniffing) 27 % vs 44 % |
| Are there dog types? | k-means, BigQuery ML | no: Davies-Bouldin 1.6–2.1 (1.06 on synthetic dogs that do have profiles); 3 loose patterns and 1 atypical dog |
| Can GPS speed alone detect the dog's reaction? | automatic detection vs 2 observers | κ 0.24–0.60; the observers, who also used video, agree perfectly (κ = 1.0) |

Checked on synthetic dogs first: the HMM finds the true hidden state 85 % of the time; the SQL cross-correlation finds the exact lag for 74 % of the dogs. Total cost: €0 (about 8 MB processed in BigQuery per run).

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| Static app on Firebase Hosting | Streamlit on Cloud Run | Cloud Run needs a billing account. The questionnaire logic is light, so it runs in the browser; the Python version is tested to give exactly the same text and is ready to deploy. |
| Synthetic twin data | Publishing the raw data | The source projects have no licence. Synthetic dogs keep the repository runnable and test the methods. |
| HMM and SHAP written in NumPy | hmmlearn, shap | No extra dependency, every step understood, exact Shapley values. In production I would use the tested libraries. |
| 3 HMM states | 4 states (best BIC) | 20 dogs: interpretability first. |
| Split by dog everywhere | Random split of rows | Two transitions of the same dog in train and test would inflate the score. |
| States named from their medians | Labels fixed in advance | A fixed label was wrong on real data. |

## Limits

- 120 dogs, 15-second walks in 2023 and 2024, one study per design.
- Alone vs in a group compares different dogs: no group effect within the same dog.
- No x/y coordinates: walking ahead or behind cannot be measured.
- The questionnaire places an impression from memory, not a measurement, and says nothing about attachment.
- Predicting whether a reaction is detectable reaches AUC ≈ 0.6 only: the SHAP ranking is a lead, not a finding.

## Key points

- An end-to-end Google Cloud pipeline (BigQuery, BigQuery ML, Firebase Hosting) built for €0, without a credit card.
- Methods proven on synthetic data with a known truth before being used on real dogs.
- Dog-level validation everywhere, effect sizes and weak spots stated next to the results.
- Data: Lamontagne et al. (2023, 2025, 2025) and Lamontagne's veterinary thesis (Toulouse, 2021); an independent analysis, not affiliated with the authors.
