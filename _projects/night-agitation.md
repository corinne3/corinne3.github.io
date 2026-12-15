---
title: Night Agitation
tagline: Can an under-mattress sensor feel a night-time get-up coming, minutes before a radar sees it? Fall prevention without a camera.
context: 'Hackathon follow-up · Hackathon IA en Santé, Toulouse, challenge 1 (night-time falls)'
date: 2026-12-06
team: Hackathon team of 6 ("Guardian 60 GHz", see Veillance); this repository is my own follow-up
repo: https://github.com/corinne3/night-agitation
linkedin: https://lnkd.in/p/eie2tumD
arch: [grounded, edge, ml, human, local]
patterns: [Edge / on-device, Sensor fusion, Classic ML & statistics, Small local LLM, Human in the loop]
stack: [Python, SPC (EWMA, CUSUM), PointNet, PyTorch CPU, gradient boosting, Ollama, Vosk, phyphox, Streamlit]
glance:
  - k: Problem
    v: Most falls happen at night when a confused person gets up alone. A radar bed-exit alarm fires seconds before standing — too late for a carer.
  - k: Architecture
    v: Three sensors, no camera (under-mattress accelerometer, 60 GHz radar, microphone without recording) → 5-second indices → fusion → control charts (EWMA + CUSUM) → graded alert 0–3 → calming message + carer alert.
  - k: Key decisions
    v: Three horizons (hours, minutes, seconds), each with its own signal and actor. Each person is their own baseline. The LLM drafts the alert from a closed list and never decides the level.
  - k: Results
    v: Real session — alert 154 s before getting up, 0 false alert in 5 min of calm. PointNet posture 83.6 ± 2.2 % on unseen people vs 76.3 % for hand-made features.
  - k: Weak spot
    v: One person, a sofa, acted restlessness. Several parts simulated. Not clinically validated.
  - k: In hindsight
    v: "Record real nights, with several people, before simulating the missing parts."
  - k: Next
    v: Replace the simulated parts (posture, second person, learned habits, radar tracking) with real recordings, on more people.
---

## Context

Hackathon IA en Santé, Toulouse, 3–4 December 2026, challenge 1: preventing night-time falls.
Our team of six presented *Guardian 60 GHz* (radar + ML + rules), 100 % edge, no camera: see [Veillance]({{ '/projects/veillance/' | relative_url }}).
This repository is my personal follow-up: what an **under-mattress accelerometer** adds to the radar.

> Research prototype. Not a medical device. Simulated parts are labelled as such everywhere.

## Problem

At night, 1 nurse and 1 care assistant look after 20 patients. Market solutions detect the fall *after* it happens.
A radar sees the person sitting up — seconds before standing. The sponsors asked for weak signals, **before** the get-up.

## Architecture

```mermaid
flowchart LR
    A["Accelerometer<br/>under the mattress"] --> I["Indices per 5 s"]
    R["60 GHz radar<br/>posture, presence, pets"] --> I
    MIC["Microphone<br/>sound levels only, nothing recorded"] --> I
    I --> F["Fusion<br/>'speech ≠ restlessness'<br/>'small shape moving → ignore'"]
    F --> C["Control charts<br/>EWMA + CUSUM<br/>each person = own baseline"]
    C --> LV["Level 0–3<br/>anti-flicker"]
    P["Profile<br/>carer form (home)<br/>or patient file (hospital)"] --> LV
    LV --> MSG["Calming message<br/>(offline voice, light if deaf)"]
    LV --> AL["Carer alert<br/>local LLM drafts from a closed list"]
```

| Horizon | Signal | Who acts | Result |
| --- | --- | --- | --- |
| Hours | the person's own get-up times, learned | carer plans a visit | 82 ± 2 % of sudden get-ups warned ≥ 5 min ahead (**simulated**) |
| Minutes | rising restlessness during sleep | carer has time to come | **real session: alert 154 s before getting up** |
| Seconds | movement before posture, real radar | the device ("stay seated, someone is coming") | movement precedes posture by ~2 s in 93 % of 624 get-ups (public mm-ADL dataset) |

## Tech stack

| Layer | Tools |
| --- | --- |
| Sensors (demo) | phone with phyphox as the mattress sensor, webcam reduced to motion energy as the radar, PC microphone (levels only) |
| Target hardware | ESP32 + accelerometer (BLE), bedside box with radar, mic, speaker, LED ring |
| Detection | SPC: EWMA + CUSUM control charts |
| Posture (real radar data) | PointNet (PyTorch CPU) vs 32 hand-made features + gradient boosting |
| Language | Vosk keyword spotting (closed list), Ollama for alert drafting, pyttsx3 offline voice |
| App | Streamlit (carer, device, admin, replay) |

## Results

- **Minutes horizon (real)**: alert 154 s before getting up, 0 false alert in 5 min of calm.
- **Raw point clouds beat hand-made features**: PointNet 83.6 ± 2.2 % posture accuracy on two unseen people (3 seeds) vs 76.3 %; "bed edge" precision 62 % vs 34 %.
- **Talking is not restlessness**: the microphone removes the ambiguity; 0 false alert while speaking.
- **The dog**: my 13-kg dog shakes the sofa ~8× harder than I do. Accelerometer alone → false alert in 15 s. With the radar rule, no alert when the radar recognises the dog.
- **LLM on a leash**: 8/8 guardrail tests.

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| No camera; sound levels only, nothing recorded | Video monitoring | Privacy, acceptability at home and in hospital. |
| Each person is their own baseline (SPC) | One threshold for all | Restlessness differs a lot between people. |
| Start from home care, then hospital | Hospital first | What works at low cost at home transfers to hospital; not the reverse. |
| Mode-dependent rules (nurse in room → hold; home → alert anyway) | Same rule everywhere | A spouse should not become a night watchman. |
| LLM drafts from a closed list and must quote the file | LLM decides the alert level | Generative AI on a leash. |
| Failed ideas kept on record | Hide them | "Empty bed" from the accelerometer alone failed; my simulation made the patient invisible to radar 83 % of the time, real data says 2.9 %. |

## Limits

- One person, a sofa, acted restlessness.
- Posture, second person, learned habits and radar tracking are simulated; the dog test is a montage.
- Nothing is clinically validated.

## Key points

- Three horizons, three actors: hours (habits), minutes (restlessness), seconds (posture).
- Multi-sensor fusion, no camera, edge-first.
- Statistical process control instead of a black box; LLM only for wording, from a closed list.
- Honest reporting: what is real, what is simulated, what failed.
