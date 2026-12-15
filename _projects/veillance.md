---
title: Veillance
tagline: A camera-free, cloud-free bedside device that sees a patient getting up and speaks to them before they fall.
context: 'Hackathon · Hackathon IA en Santé, Toulouse, challenge 1 (night-time falls)'
date: 2026-12-04
team: Hackathon team of 6 ("Guardian 60 GHz")
repo: https://github.com/corinne3/veillance
linkedin: https://lnkd.in/p/eS63zMh8
arch: [deterministic, edge, ml, human, local]
patterns: [Edge / on-device, Classic ML & statistics, Rule engine, No LLM in the loop, Human in the loop, Local-first (CPU)]
stack: [Python, scikit-learn (HistGradientBoosting), FastAPI, WebSocket, Three.js, React, TypeScript, Vite, PWA, ElevenLabs (pre-generated voices)]
glance:
  - k: Problem
    v: Most hospital falls happen at night, when a patient gets up alone. Cameras are not acceptable in a room, and the alarm must not wake the ward for nothing.
  - k: Architecture
    v: 60 GHz radar point cloud → on-device posture model (5 classes) → deterministic clinical engine → one of 9 closed voice prompts, a light, or a carer alert. No camera, no cloud.
  - k: Key decisions
    v: No free LLM text in the room. Pre-recorded voices in 4 languages. Carer presence (2 radar targets) silences pre-alerts. Hendrich II fall-risk score sets each patient's threshold.
  - k: Results
    v: "On 2 people never seen in training (public mm-ADL dataset): 90.7 % frame accuracy, 121/121 falls detected, 0 lying frame taken for a fall. 1.45 MB model, about 8 ms per frame on CPU."
  - k: Weak spot
    v: Trained and tested on a public dataset, not on hospital beds. 30 fictitious patients. Not clinically validated.
  - k: In hindsight
    v: "Test on a real hospital bed, with a duvet and bed rails, as early as possible."
  - k: Next
    v: My follow-up, Night Agitation, adds an under-mattress sensor to warn minutes earlier.
---

## Context

Hackathon IA en Santé, Toulouse, December 2026, challenge 1: preventing night-time falls in hospital.
We were a team of six. This repository is the public copy of our hackathon code.
My personal follow-up is [Night Agitation]({{ '/projects/night-agitation/' | relative_url }}).

> Hackathon prototype. Not a medical device. All patients are fictitious.

## Problem

At night, a few carers look after a whole ward. A confused patient gets up alone, and falls.
A camera in the room is not acceptable. A bed alarm that rings for every turn in bed is soon ignored.
We needed to detect the get-up early, speak to the patient in their language, and call a carer only when it matters.

## Architecture

```mermaid
flowchart LR
    R["60 GHz radar<br/>3D point cloud, no image"] --> M["TinyML posture model<br/>lying, sitting, bed edge,<br/>standing, fall"]
    L["Light sensor"] --> E
    IMU["Accelerometer<br/>device tilted? → maintenance"] --> E
    M --> E["Deterministic clinical engine<br/>vote, dwell time,<br/>carer present → silence"]
    P["Patient profile in RAM<br/>Hendrich II score,<br/>deaf, language, bed rest"] --> E
    E --> V["Closed list of 9 actions<br/>pre-recorded voice, LED light"]
    E --> N["Carer pager<br/>and ward dashboard"]
```

1. **Perception.** A 60 GHz radar gives a point cloud, not an image. A gradient boosting model on 58 bed-relative features, then a small temporal filter, classifies the posture.
2. **Decision.** A rules engine, not a model, decides. It needs a majority vote and a dwell time before acting. Two radar targets means a carer is in the room: pre-alerts stop.
3. **Action.** The engine picks one of 9 fixed actions. Voices were generated once (4 languages, female and male) and play offline. For a deaf patient, sound is off and the screen turns high-contrast.
4. **Profile.** Each of the 30 fictitious patients gets a Hendrich II fall-risk score. The nurse sets the alert threshold: as soon as they sit up, at the bed edge, once standing, or fall only.

## Results

Measured on the public mm-ADL radar dataset (TI IWR6843, 11 people), testing on 2 people never seen in training (31,466 frames):

| Measure | Value |
| --- | --- |
| Frame accuracy | 90.7 % |
| Falls detected (episodes) | 121 / 121 |
| Bed-edge episodes detected | 163 / 163 |
| Lying frames taken for a fall | 0 / 1,848 |
| Model size | 1.45 MB |
| CPU latency | about 8 ms per frame |

An end-to-end script replays 9 scenarios (2 of them real radar recordings) through the engine and the API. All pass: no alert when a patient turns in bed or a carer visits, an alert on every fall.

## Trade-offs

| Decision | Alternative rejected | Why |
| --- | --- | --- |
| A rules engine decides | A model decides | Easy to audit, no hallucination in the room. The cost: every new case is a new rule. |
| Pre-recorded voices | Speech synthesis | Zero latency, works offline, a human voice. The cost: only 6 messages per language. |
| Fixed bed calibration (5 numbers at install) | No room-specific calibration | Makes the features robust. The cost: a moved bed needs a new calibration. |

## Limits

- **Not real hospital data.** The radar data come from a public dataset; the patients are fictitious. Accuracy on a real hospital bed, with a duvet and bed rails, is unknown.
- Not clinically validated.

## Key points

- In health, the decision layer must be deterministic and auditable. ML perceives, rules decide.
- Fewer false alarms matters as much as detection: carers switch off a noisy alarm.
- The follow-up question was mine: can we warn **minutes** earlier? That became [Night Agitation]({{ '/projects/night-agitation/' | relative_url }}).

## Credits

mm-ADL dataset: Han, Wang & Bolic (2026), CC BY 4.0, [doi:10.5281/zenodo.22405011](https://doi.org/10.5281/zenodo.22405011).
